# Publishing a Fabric workspace from git into a brand-new workspace with fabric-cicd

You have a full Microsoft Fabric workspace with lakehouses, warehouses, notebooks, pipelines,
semantic models and reports, synced to a git repo. Now you want the same thing in a new, empty
workspace: a dev or test copy, or the first stage of a proper release pipeline.

[fabric-cicd](https://microsoft.github.io/fabric-cicd/) looks like a one-liner for this: point
`publish_all_items` at the repo and the new workspace and you're done. In practice a single call
either fails, or succeeds and gives you a workspace that quietly reads from and writes to the
original one.

The fix is mostly about **order**. Each stage needs something the stage before it creates. This
post walks through the sequence that works and why each step is where it is.

## What actually changes in a new workspace

When fabric-cicd publishes an item into a new workspace, it creates a **new item**. It has the
same name and definition as the original, but:

- **Every item gets a new ID.** The definitions in git are full of the source workspace's IDs:
  notebook default lakehouses, pipeline activities, Direct Lake connection strings, dataflow
  sources and destinations.
- **The SQL host changes.** All warehouses and lakehouse SQL endpoints in a workspace share one
  host (`<something>.datawarehouse.fabric.microsoft.com`), and it's different in every workspace.
- **The workspace ID and name change.** These appear in OneLake paths, often as
  `abfss://<workspace name>@onelake.dfs.fabric.microsoft.com/...`.

Names stay the same, and that's what makes this tractable. fabric-cicd's
[dynamic replacement variables](https://microsoft.github.io/fabric-cicd/latest/how_to/parameterization/#dynamic-replacement)
such as `$items.Lakehouse.Bronze.$id` and `$items.Warehouse.Sales_WH.$sqlendpoint` look items up
**by name in the target workspace** at deploy time.

Connections are different. They live at tenant level, outside any workspace, and fabric-cicd
never creates them. A connection GUID in a definition is still valid in the new workspace, so
nothing errors. But if that connection points at the original warehouse, your new workspace is
now using production data.

## The sequence

1. Deploy the storage items (lakehouses, warehouses, SQL databases, eventhouses).
2. Wait for their SQL endpoints to finish provisioning.
3. Deploy the SQL schema with SqlPackage.
4. Create the connections that point at specific items.
5. Generate `parameter.yml`.
6. Deploy everything else with fabric-cicd, including lakehouse shortcuts.
7. Load data, then refresh, and retry any shortcuts that couldn't be created.
8. Finish what deployment doesn't cover: access, a few manual connections, a smoke test.

### 1. Deploy the storage items first

Publish only the storage item types (lakehouses, warehouses, SQL databases, and eventhouses if
you have them) **without a parameter file**:

```python
from azure.identity import AzureCliCredential
from fabric_cicd import FabricWorkspace, publish_all_items

def publish(types, param=None):
    ws = FabricWorkspace(
        workspace_id=TARGET_ID,
        environment="DEV",
        repository_directory="./fabric",
        item_type_in_scope=types,
        token_credential=AzureCliCredential(),
        **({"parameter_file_path": param} if param else {"skip_parameterization": True}),
    )
    publish_all_items(ws)

publish(["Lakehouse", "Warehouse", "SQLDatabase", "Eventhouse"])
```

`skip_parameterization=True` matters if a `parameter.yml` already sits in the repo root.
fabric-cicd would otherwise pick it up and try to resolve `$items` variables for items that don't
exist yet.

Know what you're getting: fabric-cicd creates lakehouses, warehouses and SQL databases as **empty
shells**. There are no warehouse tables, views or procedures, and no data anywhere. That comes
later.

Don't turn on shortcut publishing yet. fabric-cicd publishes a lakehouse's shortcuts at the same
time as the lakehouse, and at this point two things are missing:

- **There's no parameter file**, so shortcuts would keep prod's connection GUIDs and point at
  prod's workspaces.
- **There's no data**, so shortcuts to tables in another lakehouse may fail to create.

Shortcuts come in step 6.

### 2. Wait for the SQL endpoints

A lakehouse's SQL analytics endpoint takes a few minutes to provision after the lakehouse is
created. This matters because fabric-cicd resolves `$sqlendpoint` and `$sqlendpointid` **eagerly**.
As soon as your parameter file uses any dynamic variable, it looks up the SQL endpoint of every
lakehouse and warehouse in the target. If any is still provisioning, the whole deployment fails
before anything is published.

Poll the lakehouse and warehouse APIs until each one reports a connection string, or just give it
a few minutes.

### 3. Deploy the SQL schema

Since fabric-cicd only creates the warehouse shell, the schema needs its own deployment:

- **Warehouses.** Fabric's git integration stores each warehouse as a SQL database project (a
  `.sqlproj` in the item folder). Build it to a dacpac with `dotnet build`, then publish it to the
  new warehouse with SqlPackage. If warehouses reference each other, or reference a lakehouse
  through three-part names, publish them in dependency order.
- **Lakehouse SQL endpoint objects.** Views, functions and procedures defined on a lakehouse's SQL
  analytics endpoint aren't something fabric-cicd deploys. Extract them from the source endpoint
  with SqlPackage and publish them to the new one. They'll only compile once the lakehouse tables
  they reference exist, so you may need to create those tables first.

### 4. Create the connections that point at specific items

This is the step people skip, and the one that leaks production data into dev.

Not everything that reads a warehouse or lakehouse uses a connection, and not every connection
points at a specific item. Roughly:

| Reader | Connection? | Needs a new one per workspace? |
|---|---|---|
| Pipeline activities on a warehouse (Copy, Lookup, Script) | No. The ID and SQL host are stored in the pipeline | No, swap them in `parameter.yml` |
| Notebooks, reports, Direct Lake models, internal shortcuts | No | No |
| External shortcuts (ADLS, S3 and so on) | Yes, to the outside storage | Usually no, unless each environment has its own storage |
| Dataflow Gen2 Lakehouse/Warehouse connectors | Yes, but it's just a sign-in | No |
| Pipeline Invoke pipeline (new) and Semantic model refresh | Yes, but not tied to an item | No |
| Import/DirectQuery semantic models on a warehouse or SQL endpoint | Yes, `server;database` | **Yes** |
| Paginated reports querying a warehouse directly | Yes | **Yes** |
| Generic SQL connector pointed at a warehouse's host | Yes | **Yes** |
| GraphQL API using saved credentials | Yes | **Yes** |
| User data function connections | Yes | **Yes** |

Only the bottom group needs new connections, created against the new workspace's SQL host. For the
rest, make sure the identity that will run things has access to the existing connections.

Strictly, only `semantic_model_binding` needs its connection to exist *before* deploying, because
fabric-cicd binds models as part of publishing. For everything else the connection is just a GUID
in the definition. Publishing doesn't appear to check it, and a bad one surfaces at run time. You
still want the new GUIDs before step 5, though, because that's where they get swapped in.

The Fabric REST API can create SQL connections (`POST /v1/connections`). One limitation: it can't
create OAuth connections, so use a service principal or workspace identity for the credential.

### 5. Generate `parameter.yml`

Every environment-specific value in the repo is one of the source workspace's values. If you know
what each one was, you can map it to a dynamic variable that resolves in whatever workspace you
deploy to:

| Source value | Replace with |
|---|---|
| Source workspace ID | `$workspace.$id` |
| Source workspace name in OneLake paths | `$workspace.$name` (or `$workspace.$name_encoded`) |
| Item ID | `$items.<Type>.<Name>.$id` |
| Lakehouse SQL endpoint ID | `$items.Lakehouse.<Name>.$sqlendpointid` |
| SQL endpoint host | `$items.<Type>.<Name>.$sqlendpoint` |
| Eventhouse query URI | `$items.Eventhouse.<Name>.$queryserviceuri` |
| Item-specific connection GUID | The new connection's GUID from step 4 |

This is very scriptable. Read the source workspace through the Fabric REST API, scan the repo's
item folders for those values, and emit one `find_replace` rule per value found, under `_ALL_` so
it works for any environment. Use `item_type` / `item_name` filters rather than `file_path`;
fabric-cicd treats `[`, `]`, `*` and `?` in paths as wildcards, which breaks on item names
containing them.

Anything that can't be mapped deserves a look. Usually it's a reference to an item in another
workspace, so decide whether the new workspace should keep pointing there.

Include the lakehouse folders in the scan. Each lakehouse's shortcuts live in its
`shortcuts.metadata.json`, and fabric-cicd runs that file through the parameter file before
creating them. That's where cross-workspace shortcut targets and external shortcuts' connection
GUIDs get swapped. Internal shortcuts to items in the same workspace are rebound by fabric-cicd
itself.

Then add the things a generator won't know about:

- **Turn off schedules.** Otherwise copied pipelines and notebooks start running on their
  production schedules the moment they land:

  ```yaml
  key_value_replace:
    - find_key: $.schedules[*].enabled
      replace_value: {DEV: false}
      file_path: "**/.schedules"
  ```

- **Spark pools.** Environments attached to custom pools need `spark_pool` rules mapping to a pool
  that exists for the target.
- **Variable libraries.** Add a value set named after your environment. fabric-cicd activates the
  value set whose name matches the `environment` you pass it, and falls back to the default
  otherwise.
- **Semantic model bindings.** List the Import/DirectQuery models and the connections from step 4
  under `semantic_model_binding`.

### 6. Deploy everything else in one call, with shortcuts

```python
from fabric_cicd import append_feature_flag

append_feature_flag("enable_shortcut_publish")
append_feature_flag("continue_on_shortcut_failure")

publish(["Lakehouse"] + OTHER_TYPES, "./fabric/parameter.yml")
```

You don't need to sequence the remaining types yourself. Within a call, fabric-cicd publishes item
types in its own dependency order: environments before notebooks, semantic models before reports,
dataflows before pipelines, and so on.

**Shortcuts.** Three details make this work:

- **`enable_shortcut_publish`** turns shortcut publishing on. Feature flags are global, so it
  applies to every later call in the script, which is why it's set here and not before step 1.
- **`"Lakehouse"` is in scope again**, because shortcuts are only published as part of publishing
  lakehouses. Republishing the lakehouses is harmless, since they already exist as shells. This
  time their `shortcuts.metadata.json` goes through the parameter file.
- **`continue_on_shortcut_failure`** turns a failed shortcut into a warning instead of failing the
  whole deploy. That matters here, because a shortcut to a table in another lakehouse can't be
  created while that lakehouse is still empty.

Publishing a lakehouse's shortcuts also **deletes any shortcuts on it that aren't in the repo**.
That's harmless in a fresh workspace. Remember it before you point this at a workspace where people
add shortcuts by hand.

A few other things to watch:

- **Unsupported item types** have to be recreated by hand. Check your repo against fabric-cicd's
  [supported item types](https://microsoft.github.io/fabric-cicd/latest/reference/item_types/).
- **Don't run `unpublish_all_orphan_items`** here. It deletes items of the in-scope types that
  aren't in the repo. That's harmless on an empty workspace, but a habit worth breaking before you
  point it at a shared one.

### 7. Load data, then refresh

The new workspace has no data. Run your ingestion pipelines and notebooks, or copy data across from
the source.

Then retry the shortcuts. Look through step 6's log for shortcut warnings. If there were any, run
the step 6 call again now that their targets have data. Shortcuts are created with "create or
overwrite", so rerunning is safe.

Only then refresh semantic models: Direct Lake and Import models will fail to refresh against empty
or missing tables, and that includes tables that come in through shortcuts.

Turn schedules on when you're ready for the workspace to run by itself.

### 8. Finish what deployment doesn't cover

- **Access.** Workspace roles, item sharing, and RLS role members.
- **Manual connections.** User data function connections and GraphQL saved credentials need
  setting up by hand.
- **Smoke test.** Run one pipeline and refresh one model end to end before calling it done.

## A note on identity

Everything you deploy is owned by the identity that deployed it. Pipeline activities that run with
a user's identity run as whoever last modified the pipeline, which after a deploy is whoever ran
fabric-cicd. That's fine while you deploy from your own machine. Plan for it if you later move
deployments to a service principal: that identity then needs access to every connection your
pipelines and dataflows use.

## Summary

Treat a new workspace as a set of new items that happen to share names with the old ones:

1. Storage first.
2. Wait for the SQL endpoints.
3. Schema.
4. Item-specific connections.
5. A parameter file that maps every source value to its target equivalent, with schedules turned off.
6. Everything else in one fabric-cicd call, with lakehouses back in scope and shortcut publishing on.
7. Data, a retry of any failed shortcuts, then refresh.
8. Access and the manual connections.

Get the order right and fabric-cicd does the heavy lifting. Get it wrong and you'll either fail
halfway through, or succeed and point dev at prod.
