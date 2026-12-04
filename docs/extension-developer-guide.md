# Extension Developer's Guide

`container` supports an extensible plugin architecture that allows both upstream contributors and community developers to add new CLI subcommands and background daemon services.

## Plugin Types

Plugins fall into two broad categories based on their `config.toml` configuration:

1. **CLI Plugins** (`servicesConfig` omitted):
   - Provide a command-line interface integrated as a subcommand of `container`.
   - Invoked directly by the CLI when the user runs `container <plugin-name> [args...]`.
   - Example: `Sources/Plugins/ContainerBuild` (`build`).

2. **Daemon (Service) Plugins** (`servicesConfig` present):
   - Managed by `launchd` via `ServiceManager` and expose one or more XPC Mach services.
   - Supported `DaemonPluginType` values:
     - `runtime`: Provides an XPC API to manage the lifecycle of a **single** container (one instance per container).
     - `network`: Provides an XPC API to manage IP address allocations on a given network (one instance per network).
     - `core`: Provides an XPC API as a **singleton** whose lifecycle is tied to the API server.
     - `auxiliary`: Reserved for future use (currently behaves like `core`).
   - Example: `Sources/Plugins/RuntimeLinux` (`container-runtime-linux`), `Sources/Plugins/NetworkVmnet` (`container-network-vmnet`).

## Plugin Directory Structure

A plugin is packaged as a directory named after the plugin:

```text
<plugin-name>/
├── bin/
│   └── <plugin-name>       # Executable binary (must match the directory/plugin name)
├── config.toml             # Plugin metadata and service configuration (or legacy config.json)
└── resources/              # Optional resources directory
```

## Configuration (`config.toml`)

`PluginConfig` reads `config.toml` (falling back to `config.json` if present).

### CLI Plugin Example

```toml
abstract = "Build an image from a Dockerfile or Containerfile"
author = "Apple"
```

### Daemon Plugin Example

```toml
abstract = "Linux container runtime plugin"
author = "Apple"

[servicesConfig]
loadAtBoot = false
runAtLoad = false
defaultArguments = []

[[servicesConfig.services]]
type = "runtime"
description = "Optional description of this service"
```

### Configuration Fields

- `abstract` (`String`, required): Short description displayed in CLI help text and API responses.
- `author` (`String?`, optional): Plugin author metadata.
- `servicesConfig` (`ServicesConfig?`, optional): Omit for CLI-only plugins.
  - `loadAtBoot` (`Bool`): Load the plugin into `launchd` when the API server starts.
  - `runAtLoad` (`Bool`): Launch the plugin binary as soon as it is loaded into `launchd`.
  - `defaultArguments` (`[String]`): Default CLI arguments passed to the plugin binary when loaded.
  - `services` (`[Service]`): List of XPC services exposed by the plugin, each with `type` (`runtime`, `network`, `core`, `auxiliary`) and optional `description`.

### MachService & Launchd Naming

For daemon plugins, the API server registers `launchd` jobs and expects Mach services using the following conventions:

- **Launchd label**: `com.apple.container.<name>` (or `com.apple.container.<name>.<instanceId>` for per-instance plugins like `runtime` and `network`).
- **Mach service name**: `com.apple.container.<type>.<name>` (or `com.apple.container.<type>.<name>.<instanceId>`).

## Adding an Upstream Plugin

To add a built-in plugin to `apple/container`:

1. **Create the plugin target** under `Sources/Plugins/<PluginName>/` containing your Swift source files and `config.toml`.
2. **Register the target** in `Package.swift` (adding `"ContainerPlugin"` and any required SDK dependencies such as `"ContainerClient"`).
3. **Install the binary and config** in `Makefile`:
   - Install the built binary to `$(join $(STAGING_DIR), libexec/container/plugins/<plugin-name>/bin/<plugin-name>)`.
   - Install `config.toml` to `$(join $(STAGING_DIR), libexec/container/plugins/<plugin-name>/config.toml)`.
   - Install any `Resources/` to `$(join $(STAGING_DIR), libexec/container/plugins/<plugin-name>/resources/)`.
4. **Build and test** with `swift build` and `swift test`.

## Creating & Distributing a Community Plugin

Community (user) plugins are discovered from `<application-root>/user-plugins/<plugin-name>/`.

1. **Create a Swift package** (or any executable) that produces a binary named `<plugin-name>`.
   - CLI plugins can use `swift-argument-parser` and `ContainerClient` to interact with container services.
   - Daemon plugins can use `ContainerXPC` / `ContainerPlugin` to expose Mach services matching `com.apple.container.<type>.<name>[.<id>]`.
2. **Test locally** by placing the compiled binary and `config.toml` into `<application-root>/user-plugins/<plugin-name>/`:
   ```text
   <application-root>/user-plugins/<plugin-name>/
   ├── bin/<plugin-name>
   └── config.toml
   ```
   Verify CLI plugins with `container <plugin-name> --help`, or restart the container system (`container system stop && container system start`) to load daemon plugins.
3. **Package & distribute** as an archive (e.g., `.tar.gz` or `.zip`) containing the `<plugin-name>/` directory (`bin/<plugin-name>`, `config.toml`, and optional `resources/`), or via a Homebrew formula that installs into the user-plugins directory.
