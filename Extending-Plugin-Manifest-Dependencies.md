# Plugin Manifest Dependencies

[Prev: Writing Lua Plugins](Extending-Writing-Lua-Plugins) | [Up: Extending ReqPack](Extending-ReqPack) | [Next: Lua Plugin Cookbook](Extending-Lua-Plugin-Cookbook)

ReqPack now supports plugin-owned `reqpack.lua` manifests in two ways:

1. **Declarative bundle dependencies** in the plugin root `reqpack.lua`
2. **Runtime lookup from plugin Lua** through `reqpack.manifest`

This page explains how plugin authors declare dependencies and how ReqPack resolves nested manifest files inside a plugin bundle.

This is separate from:

- **Project manifests** used by `rqp install .` and `rqp audit .`
- **Native `.rqp` package hook manifests** used inside `.rqp` archives

Those formats live in the user guide. This page is for plugin authors.

## Three `reqpack.lua` Roles

ReqPack uses the filename `reqpack.lua` in several places, but not always with the same schema.

| Location | Schema | Used for |
| --- | --- | --- |
| Project directory | `packages = { ... }` | `rqp install .`, `rqp audit .`, snapshots |
| Plugin bundle root | `apiVersion = 1`, optional `depends`, `packages`, `manifests` | Plugin dependency provisioning |
| Nested path inside plugin bundle | `packages = { ... }` | Driver-specific or feature-specific plugin requirements |
| Native `.rqp` package | `hooks = { ... }` | Install/remove/update hooks for `.rqp` packages |

Do not mix these schemas in one file unless you know exactly which fields belong together.

## Declarative Plugin Dependencies

Every valid plugin bundle still needs a root `reqpack.lua` with:

```lua
return {
  apiVersion = 1,
}
```

On top of that, ReqPack supports three dependency surfaces in the same plugin-root manifest.

### 1. `depends`

Compact dependency specs for the planner.

```lua
return {
  apiVersion = 1,
  depends = {
    "curl",
    "dnf:python3@3.12",
    "npm:typescript",
  },
}
```

Accepted forms:

- `package`
- `package@version`
- `system:package`
- `system:package@version`

ReqPack expands these into ENSURE dependency packages before your plugin runs.

### 2. `packages`

Project-style manifest entries declared directly in the plugin root manifest.

```lua
return {
  apiVersion = 1,
  packages = {
    { system = "dnf", name = "gcc" },
    { system = "npm", name = "typescript", version = "5.6.0" },
  },
}
```

Each entry must contain at least:

- `system`
- `name`

Optional fields:

- `version`
- `flags`

ReqPack treats these the same way as entries loaded from nested project manifests.

### 3. `manifests`

Relative paths to additional project-style manifest files inside the plugin bundle.

```lua
return {
  apiVersion = 1,
  manifests = {
    "drivers/ffmpeg/reqpack.lua",
    "drivers/vllm/reqpack.lua",
  },
}
```

Each referenced file should use the normal project manifest format:

```lua
return {
  packages = {
    { system = "dnf", name = "ffmpeg" },
  },
}
```

ReqPack resolves these paths relative to the plugin bundle directory, not relative to the current working directory.

Example layout:

```text
plugins/
  wuji/
    metadata.json
    reqpack.lua
    run.lua
    scripts/
      install.lua
      remove.lua
    drivers/
      ffmpeg/
        reqpack.lua
      vllm/
        reqpack.lua
```

Example root manifest:

```lua
return {
  apiVersion = 1,
  depends = {
    "dnf:lua",
  },
  manifests = {
    "drivers/ffmpeg/reqpack.lua",
    "drivers/vllm/reqpack.lua",
  },
  packages = {
    { system = "dnf", name = "curl" },
  },
}
```

When a user runs:

```bash
rqp install wuji demo-package
```

ReqPack plans:

- the requested `wuji` package
- `dnf:lua` from `depends`
- `dnf:curl` from root `packages`
- all packages from nested driver manifests

All of these are provisioned as plugin dependency ENSURE steps before the main install work runs.

## Runtime Lookup From Plugin Lua

Inside `run.lua`, plugins can resolve and load manifest files from their own bundle through the global `reqpack.manifest` namespace.

Available functions:

| Function | Returns | Purpose |
| --- | --- | --- |
| `reqpack.manifest.resolve(path)` | absolute path string or `nil` | Resolve a manifest path relative to `REQPACK_PLUGIN_DIR` |
| `reqpack.manifest.load(path)` | table or `nil` | Resolve and parse a project-style manifest |

Path rules:

- explicit paths starting with `.` or `/` are resolved normally
- bare paths such as `drivers/ffmpeg/reqpack.lua` are resolved relative to the plugin directory
- directory arguments such as `drivers/ffmpeg` resolve to `drivers/ffmpeg/reqpack.lua`

Example inside `plugin.install()`:

```lua
function plugin.install(context, packages)
  local manifest = reqpack.manifest.load("drivers/ffmpeg")
  if manifest == nil then
    context.tx.failed("ffmpeg driver manifest missing")
    return false
  end

  for _, entry in ipairs(manifest.packages) do
    context.log.info("driver requires " .. entry.system .. ":" .. entry.name)
  end

  -- continue with install logic
  return true
end
```

`reqpack.manifest.load(path)` returns a table like:

```lua
{
  path = "/home/user/.local/share/reqpack/plugins/wuji/drivers/ffmpeg/reqpack.lua",
  packages = {
    {
      system = "dnf",
      name = "ffmpeg",
    },
  },
}
```

If the file is missing, invalid, or has no `packages` table, the function returns `nil`.

Use this API when plugin logic needs manifest contents at runtime, for example:

- choosing a driver-specific dependency set,
- validating that a bundled manifest exists before install,
- reading feature flags from nested manifest entries.

If you only want ReqPack to provision dependencies automatically, prefer declarative `depends`, `packages`, or `manifests` in the plugin root manifest instead of loading them manually in Lua.

## How Resolution Works

ReqPack resolves plugin manifest paths in the core layer.

Resolution order for `reqpack.manifest.resolve(path)` and planner dependency expansion:

1. If the argument is an explicit path (`.` or `/`), resolve it from the current filesystem context.
2. Otherwise resolve it relative to the plugin bundle directory.
3. If the resolved path is a directory, append `/reqpack.lua`.
4. If the resolved path is already a `reqpack.lua` file, use it directly.

Core entry points:

- `resolve_manifest_path(...)` for general manifest path resolution
- `resolve_plugin_manifest_path(...)` for plugin-relative resolution
- `ManifestLoader::load(...)` for strict project-manifest parsing
- `plugin_bundle_project_packages(...)` for planner dependency expansion

The CLI reuses the same core resolver for project manifest arguments such as:

```bash
rqp install .
rqp audit ./reqpack.lua
```

That CLI path is still project-oriented. Plugin-relative resolution is primarily for plugin bundles and `reqpack.manifest`.

## Recommended Patterns

### Thin wrapper with one tool dependency

Use `depends`:

```lua
return {
  apiVersion = 1,
  depends = { "curl" },
}
```

### Plugin with multiple internal drivers

Use nested manifests:

```lua
return {
  apiVersion = 1,
  manifests = {
    "drivers/ffmpeg/reqpack.lua",
    "drivers/vllm/reqpack.lua",
  },
}
```

### Plugin that needs both compact specs and structured entries

Combine all three surfaces:

```lua
return {
  apiVersion = 1,
  depends = { "dnf:lua" },
  packages = {
    { system = "dnf", name = "make" },
  },
  manifests = {
    "profiles/server/reqpack.lua",
  },
}
```

### Runtime-only inspection

Use `reqpack.manifest.load(...)` inside action methods when install logic must branch on manifest contents.

Do not duplicate the same dependency list in both declarative manifest fields and manual Lua provisioning unless you have a deliberate reason.

## Keep `plugin.getRequirements()` Aligned

`plugin.getRequirements()` is still part of the runtime plugin contract.

Best practice:

- treat plugin root `reqpack.lua` as source of truth for shipped dependencies
- keep `plugin.getRequirements()` consistent with that manifest
- use nested manifests when different plugin features need different dependency sets

If bundle manifest and `getRequirements()` diverge, planning and recovery behavior becomes harder to reason about.

## Testing

Hermetic plugin tests can assert manifest lookup directly:

```lua
function plugin.install(context, packages)
  local resolved = reqpack.manifest.resolve("drivers/tool/reqpack.lua")
  local manifest = reqpack.manifest.load("drivers/tool")
  return resolved ~= nil
    and manifest ~= nil
    and manifest.packages[1].name == "curl"
end
```

For dependency provisioning behavior, run a real smoke test:

```bash
rqp install <your-plugin> <package>
```

Then verify that ENSURE steps for declared dependencies appear before the main plugin action.

## Related Pages

- [Writing Lua Plugins](Extending-Writing-Lua-Plugins)
- [Lua Plugin Cookbook](Extending-Lua-Plugin-Cookbook)
- [Getting Started](User-Guide-Getting-Started)
- [Execution Flow](Architecture-Execution-Flow)

[Prev: Writing Lua Plugins](Extending-Writing-Lua-Plugins) | [Up: Extending ReqPack](Extending-ReqPack) | [Next: Lua Plugin Cookbook](Extending-Lua-Plugin-Cookbook)
