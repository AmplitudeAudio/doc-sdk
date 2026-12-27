---
title: am CLI
description: Reference for the am command-line tool, used to scaffold, author, and build Amplitude projects.
diataxis: reference
---

`am` is the official command-line tool for managing Amplitude projects: scaffolding a new one, authoring its JSON assets, and building them into the binaries the engine loads at runtime. It's a separate tool from the SDK's own [`amac`, `amir`, and `ampk`](./cli-tools.md), which operate on individual files rather than a whole project.

!!! info
    The source is at [github.com/AmplitudeAudio/cli](https://github.com/AmplitudeAudio/cli).

## Installation

Pre-built binaries (`am`, or `am.exe` on Windows) are published on every release at [github.com/AmplitudeAudio/cli/releases](https://github.com/AmplitudeAudio/cli/releases), for Linux (x86_64, aarch64), macOS (Intel, Apple Silicon), and Windows (x86_64).

To build from source, you need Rust 1.88+, [flatc](https://github.com/google/flatbuffers/releases), Python 3, and a clone of the [SDK](https://github.com/AmplitudeAudio/sdk). The code of `am` is generated from the compiled schemas of the SDK:

```bash
git clone https://github.com/AmplitudeAudio/cli.git
git clone https://github.com/AmplitudeAudio/sdk.git

(cd sdk && python3 scripts/build_schemas.py -p . -b schemas)
export AM_SDK_PATH="$(pwd)/sdk"

cd cli
cargo build --release
```

## Global Options

These flags work with every command:

| Flag | Description |
|------|--------------|
| `-v`, `--verbose` | Enable debug and trace logging. |
| `-q`, `--quiet` | Suppress informational output (errors are always shown). |
| `--json` | Output machine-readable JSON instead of formatted text. |
| `--non-interactive` | Disable interactive prompts; fail instead of asking for missing input. |
| `-h`, `--help` | Show help for the current command. |
| `-V`, `--version` | Show the `am` version. |

## am project

Manages the project itself: creation, registration, validation, and building.

| Command | Description |
|---------|-------------|
| `am project init [name] [--template <name>] [--no-register]` | Creates a new project from a template, and registers it unless `--no-register` is given. |
| `am project register [path]` | Registers an existing project directory so other commands (and `am project list`) can find it by name. |
| `am project unregister <name> [--delete-files]` | Unregisters a project, optionally deleting its files. |
| `am project list [--favorite \| --no-favorite] [--json]` | Lists registered projects. |
| `am project favorite <name> [--set \| --unset]` | Marks or unmarks a project as a favorite. |
| `am project info [name]` | Shows details of a project (the current directory's project if `name` is omitted). |
| `am project validate [--sounds-only \| --collections-only \| ...] [--json]` | Validates every asset in the project, or only one asset type. |
| `am project build [--output <dir>] [--clean] [--fail-fast]` | Validates, then compiles the assets which changed into the binaries the engine loads. `--clean` compiles all of them. |

```bash
am project init my_game --template o3de
am project validate --json
am project build --output dist/ --clean
```

!!! info "Build requires the SDK"
    `am project build` needs the Amplitude SDK's FlatBuffers schemas to compile assets, and writes the version of the asset format of that SDK in each of them, so it requires [`AM_SDK_PATH`](#installation) (or an SDK discoverable on your system) the same way building `am` from source does. No separate `flatc` install is needed — see [Compiling Amplitude Projects](../integration/compiling-amplitude-project.md) for the full walkthrough.

## am asset

Authors the JSON asset files a project is made of. Each type of asset has the `create`, `list`, `update`, and `delete` subcommands:

| Type | Maps to | Notes |
|------|---------|-------|
| `sound` | [Sound](../project/sound.md) | |
| `collection` | [Collection](../project/collection.md) | |
| `effect` | [Effect](../project/effect.md) | |
| `switch` | [Switch](../project/switch.md) | |
| `switch-container` | [Switch Container](../project/switch-container.md) | Note the hyphen: `am asset switch-container`. |
| `event` | [Event](../project/event.md) | |
| `soundbank` | [Sound bank](../project/sound-bank.md) | |
| `attenuation` | [Attenuation](../project/attenuation-model.md) | |
| `rtpc` | [RTPC](../project/rtpc.md) | |
| `pipeline` | [Pipeline](../project/pipeline.md) | |
| `bus` | [Bus](../project/buses-config.md) | A bus of a bus file. |
| `bus-file` | [Bus file](../project/buses-config.md) | No `update` subcommand. |
| `engine-config` | [Engine configuration](../project/engine-config.md) | |

`sound` has the most options, and illustrates the general shape:

```bash
am asset sound create explosion --file audio/explosion.wav
am asset sound create footstep --file audio/step.wav --gain 0.8 --loop
am asset sound create ambient --stream --spatialization position

am asset sound update explosion --gain 0.5
am asset sound list --json
```

Assets refer to each other by name or by ID. The asset must exist, and `delete` refuses an asset which is still used. `update` changes only what you ask for.

Any flag omitted from a `create` or `update` call that still needs a value triggers an interactive prompt, unless `--non-interactive` is set — in which case the command fails instead of asking.

A few types have their own shape worth knowing about:

```bash
# switch-container: map switch states to sounds
am asset switch-container create footsteps --switch surface_type --map wood=wood_step --map stone=stone_step

# soundbank: include other assets by "type:name[,name,...]"
am asset soundbank create main_bank --include sound:explosion,footstep
am asset soundbank update main_bank --add sound:newsfx --remove sound:oldsfx

# event: actions as "type:target[,target,...]", or "wait:duration_in_ms"
am asset event create play_music --action play:music
am asset event create skip_intro --action seek:music,position=1500 --action wait:500 --action play:stinger
```

Run `am asset <type> create --help` (or `update`/`list`/`delete`) for the full, current flag list of any one subcommand.

## am template

Manages the project templates `am project init` can scaffold from.

```bash
am template list
am template info default
am template register /path/to/template --name my_template
am template unregister my_template
```

## am sdk

```bash
am sdk check
```

Checks whether an Amplitude SDK installation can be discovered (via `AM_SDK_PATH` or a well-known location), and reports its path.

## am sudo

Administrative operations, destructive by nature and not part of everyday project work:

```bash
am sudo database reset --yes
```

Resets `am`'s own local database (registered projects, templates, favorites) — not anything inside a project. `--yes` skips the confirmation prompt.

## am completions

```bash
am completions bash > ~/.local/share/bash-completion/completions/am
am completions zsh > ~/.zfunc/_am
am completions fish > ~/.config/fish/completions/am.fish
```

Generates a shell completion script for `bash`, `elvish`, `fish`, `powershell`, or `zsh`. Completions cover commands, subcommands, and flags — not asset or project names, which still need to be typed out.
