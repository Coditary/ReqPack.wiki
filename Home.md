# ReqPack Wiki

[Next: User Guide](User-Guide) | [Jump: Extending ReqPack](Extending-ReqPack) | [Jump: Architecture](Architecture)

ReqPack is a universal package-manager orchestrator.
It gives you one CLI, one planning layer, and one audit/export surface across multiple ecosystems. In most cases ReqPack delegates real package-manager work to plugins that wrap existing tools; `rqp` is the exception because it is built into ReqPack itself.

This wiki is organized from three viewpoints:

1. **Using ReqPack**: how to install, configure, audit, automate, and operate it day to day.
2. **Extending ReqPack**: how to add plugins, registries, `rqp` packages, and custom ecosystems.
3. **Understanding ReqPack internals**: how the system is structured, where things live, and how components work together.

## Quick Overview

- ReqPack is not one universal package format. It is one CLI and orchestration layer across many package ecosystems.
- ReqPack is user-first: install, remove, update, audit, export SBOMs, snapshot environments, and automate package operations from one CLI.
- ReqPack is extension-friendly: you can add thin Lua wrapper plugins, proxy plugins, native `rqp` packages, custom repositories, and native C++ plugins.
- ReqPack is layered: CLI -> config -> registry -> planner -> validator -> executor -> plugin runtime.

## Key Terms

- **System**: user-facing ecosystem name in commands such as `apt`, `dnf`, `npm`, `rqp`, or proxy names such as `java`.
- **Plugin**: code ReqPack loads for a system. Today this usually means a Lua plugin; `rqp` is built-in native plugin.
- **Registry**: metadata and source map that tells ReqPack where plugins come from and what trust data they carry.
- **Wrapper plugin**: thin plugin that delegates to an existing package manager.
- **Native `rqp` package**: package installed directly by ReqPack instead of by another package manager.
- **Remote profile**: named client connection definition in `remote.lua`.

## Recommended Reading Order

If your goal is **using ReqPack**:

1. [User Guide](User-Guide)
2. [Getting Started](User-Guide-Getting-Started)
3. [Configuration](User-Guide-Configuration)
4. [Security, Audit, and SBOM](User-Guide-Security-Audit-and-SBOM)
5. [Remote Mode](User-Guide-Remote-Mode)
6. [Using Native `rqp` Packages](User-Guide-RQP-Packages)

If your goal is **adding your own ecosystem or package manager**:

1. [Extending ReqPack](Extending-ReqPack)
2. [Choosing an Extension Model](Extending-Choosing-an-Extension-Model)
3. [Writing Lua Plugins](Extending-Writing-Lua-Plugins)
4. [Building Registry Entries](Extending-Building-Registry-Entries)
5. [Building `rqp` Packages and Repositories](Extending-Building-RQP-Repositories-and-Packages)
6. [Building Native C++ Plugins](Extending-Building-Native-Cpp-Plugins)

If your goal is **understanding the system**:

1. [Architecture](Architecture)
2. [Architecture Overview](Architecture-Overview)
3. [Execution Flow](Architecture-Execution-Flow)
4. [Data, State, and Trust](Architecture-Data-State-and-Trust)

## Section Map

### User-first documentation

- [User Guide](User-Guide)
- [Getting Started](User-Guide-Getting-Started)
- [Configuration](User-Guide-Configuration)
- [Security, Audit, and SBOM](User-Guide-Security-Audit-and-SBOM)
- [Remote Mode](User-Guide-Remote-Mode)
- [Using Native `rqp` Packages](User-Guide-RQP-Packages)

### Extension documentation

- [Extending ReqPack](Extending-ReqPack)
- [Choosing an Extension Model](Extending-Choosing-an-Extension-Model)
- [Writing Lua Plugins](Extending-Writing-Lua-Plugins)
- [Building Registry Entries](Extending-Building-Registry-Entries)
- [Building `rqp` Packages and Repositories](Extending-Building-RQP-Repositories-and-Packages)
- [Building Native C++ Plugins](Extending-Building-Native-Cpp-Plugins)

### Architecture documentation

- [Architecture](Architecture)
- [Architecture Overview](Architecture-Overview)
- [Execution Flow](Architecture-Execution-Flow)
- [Data, State, and Trust](Architecture-Data-State-and-Trust)

## What This Wiki Covers

- Where config, cache, registry, plugin, history, and security data live.
- How to start ReqPack locally, through stdin automation, or as a remote server.
- How to configure security policies and test vulnerability workflows locally.
- How to create wrapper plugins, proxy plugins, native `rqp` packages, repositories, and native built-in package managers.
- How request resolution, planning, validation, execution, and output rendering fit together.

[Next: User Guide](User-Guide) | [Jump: Extending ReqPack](Extending-ReqPack) | [Jump: Architecture](Architecture)
