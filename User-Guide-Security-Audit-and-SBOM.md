# Security, Audit, and SBOM

[Prev: Configuration](User-Guide-Configuration) | [Up: User Guide](User-Guide) | [Next: Remote Mode](User-Guide-Remote-Mode)

ReqPack adds shared security workflows on top of plugin-managed package operations.
This page covers what audit input means, how exit codes work, and which settings actually change security behavior.

## What Audit Targets Mean

- `ReqPack audit`: audit installed packages across default systems.
- `ReqPack audit <system>`: audit installed packages reported by that system.
- `ReqPack audit <system> <package>` or scoped specs such as `npm:react`: audit explicit requested packages.
- `ReqPack audit .` or `ReqPack audit ./reqpack.lua`: audit manifest contents.

## Audit Basics

ReqPack can audit:

- installed packages,
- explicit package specifiers,
- manifests,
- whole ecosystems.

Examples:

```bash
ReqPack audit
ReqPack audit npm react
ReqPack audit npm:react maven:org.junit:junit
ReqPack audit .
ReqPack audit ./reqpack.lua
ReqPack audit --format cyclonedx-vex-json --output audit.json
ReqPack audit --format sarif --output audit.sarif
```

### Exit-code behavior

- without `--output`, `ReqPack audit` exits with `1` when findings exist,
- with `--output`, export still succeeds and exits with `0`.

This matters in CI.
If you want both a file and a failing pipeline, check the exported results explicitly.

## SBOM Basics

ReqPack can export inventory as table, JSON, or CycloneDX JSON.

```bash
ReqPack sbom
ReqPack sbom apt npm
ReqPack sbom --format json
ReqPack sbom --format cyclonedx-json --output sbom.json
```

Useful flags:

- `--wide`
- `--no-wrap`
- `--force`
- `--sbom-skip-missing-packages`

## Key Security Settings

The most important config keys are:

```lua
security = {
  enabled = true,
  autoFetch = true,
  severityThreshold = "critical",
  scoreThreshold = 0.0,
  onUnsafe = "continue", -- continue | prompt | abort
  onUnresolvedVersion = "continue",
  strictEcosystemMapping = false,
  includeWithdrawnInReport = false,
  ignoreVulnerabilityIds = {},
  allowVulnerabilityIds = {},
  osvFeedUrl = "https://storage.googleapis.com/osv-vulnerabilities",
  osvRefreshMode = "manual", -- manual | periodic | always
  osvRefreshIntervalSeconds = 86400,
  osvDatabasePath = "~/.local/share/reqpack/security/osv",
}
```

CLI overrides exist for the same areas:

```bash
ReqPack install npm react --prompt-on-unsafe --severity-threshold high
ReqPack install npm react --abort-on-unsafe --score-threshold 7.5
ReqPack audit . --osv-feed ./test-data/osv --osv-refresh always
ReqPack audit . --ignore-vuln CVE-2024-0001 --allow-vuln GHSA-1234-5678
```

## How ReqPack Decides Ecosystems

Audit quality depends on correct ecosystem mapping.
ReqPack can get that mapping from plugin security metadata such as `osvEcosystem`, or from config via `security.osvEcosystemMap` / `security.ecosystemMap`.

Example:

```lua
security = {
  strictEcosystemMapping = true,
  osvEcosystemMap = {
    dnf = "RPM",
    maven = "Maven",
    npm = "npm",
  },
}
```

If you enable `strictEcosystemMapping`, missing mappings become hard failures instead of silent gaps.

## Testing Vulnerability Workflows Locally

This is the most useful setup when you are developing new plugins, audit rules, or CI workflows.

### 1. Point ReqPack at a local OSV data source

ReqPack accepts local filesystem paths as well as HTTP URLs for `security.osvFeedUrl` and `--osv-feed`.

```bash
ReqPack audit . --osv-feed ./test-data/osv --osv-refresh always
```

Or in config:

```lua
security = {
  osvFeedUrl = "./test-data/osv",
  osvRefreshMode = "always",
}
```

That lets you run deterministic audit tests without depending on the live upstream feed.

### 2. Use a dedicated local database path

```bash
ReqPack audit . --osv-db /tmp/reqpack-osv-dev --osv-refresh always
```

This avoids polluting your normal local vulnerability database while testing.

### 3. Test mapping failures on purpose

Use `strictEcosystemMapping = true` when bringing up a new plugin.
That will expose missing `osvEcosystem` metadata or bad config mappings quickly.

### 4. Test unresolved-version behavior

If your plugin cannot reliably resolve versions yet, use:

```bash
ReqPack install myplugin foo --fail-on-unresolved-version
```

That forces you to fix `resolvePackage()` or package metadata before treating plugin's audit integration as production-ready.

### 5. Use allow/ignore lists for controlled experiments

```lua
security = {
  ignoreVulnerabilityIds = { "CVE-2024-1111" },
  allowVulnerabilityIds = { "GHSA-abcd-efgh" },
}
```

This is useful for tests, temporary waivers, or incremental rollout.

## Local Development Config Example

```lua
return {
  interaction = {
    interactive = false,
  },
  security = {
    onUnsafe = "abort",
    onUnresolvedVersion = "abort",
    strictEcosystemMapping = true,
    severityThreshold = "high",
    osvFeedUrl = "./test-data/osv",
    osvDatabasePath = "/tmp/reqpack-osv-dev",
    osvRefreshMode = "always",
    osvEcosystemMap = {
      dnf = "RPM",
      maven = "Maven",
      npm = "npm",
    },
  },
}
```

## SBOM Notes That Matter in Practice

- `sbom.defaultFormat` and `sbom.defaultOutputPath` let you standardize local exports.
- `sbom.includeDependencyEdges` controls whether dependency edges are included in JSON/CycloneDX output.
- `sbom.skipMissingPackages` lets you keep exports going when some packages cannot be resolved.

Useful config example:

```lua
sbom = {
  defaultFormat = "cyclonedx-json",
  defaultOutputPath = "~/sbom.json",
  prettyPrint = true,
  includeDependencyEdges = true,
  skipMissingPackages = false,
}
```

## Practical Recommendations

- Use explicit versions when you care about audit accuracy.
- Implement or configure ecosystem mapping before trusting audit results.
- Use table output locally, `sarif` or `cyclonedx-vex-json` in CI.
- Treat `--sbom-skip-missing-packages` as a conscious trade-off, not a default.
- Keep `history.trackInstalled = true` if you rely on snapshot-based reproducibility after audit/remediation work.

## Related Pages

- [Configuration](User-Guide-Configuration)
- [Writing Lua Plugins](Extending-Writing-Lua-Plugins)
- [Data, State, and Trust](Architecture-Data-State-and-Trust)

[Prev: Configuration](User-Guide-Configuration) | [Up: User Guide](User-Guide) | [Next: Remote Mode](User-Guide-Remote-Mode)
