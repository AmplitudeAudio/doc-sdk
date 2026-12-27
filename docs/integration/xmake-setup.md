---
title: XMake Setup
description: Integrate Amplitude into any XMake-based project through the official xrepo package repository.
diataxis: how-to
---

!!! note
    Make sure you have followed the [installation instructions](../getting-started/installation.md) first. If you encounter problems, please ask for support in our [Discord server](https://discord.gg/QR2uBpzJ5f).

The Amplitude Audio SDK and its official plugins are published as [XMake](https://xmake.io) packages through a dedicated repository at [`AmplitudeAudio/repo-xmake`](https://github.com/AmplitudeAudio/repo-xmake). The repository ships:

| Package                       | Purpose                                |
| ----------------------------- | -------------------------------------- |
| `amplitudeaudiosdk`           | The core Amplitude Audio SDK.          |
| `amplitude-plugin-vorbis`     | Official Vorbis/OGG codec plugin.      |
| `amplitude-plugin-flac`       | Official FLAC codec plugin.            |
| `amplitude-plugin-libsamplerate` | Official resampler plugin, based on libsamplerate. |

XMake 3.0.4 or later is required.

## Register the repository

Add the repository to `xrepo` once per machine using the `xrepo` CLI:

```bash
xrepo add-repo amplitudeaudio https://github.com/AmplitudeAudio/repo-xmake
```

Or, for a project-local registration, declare the repository directly in your `xmake.lua`:

```lua
add_repositories("amplitudeaudio https://github.com/AmplitudeAudio/repo-xmake")
```

## Require the SDK in your project

Add the SDK as a project requirement in `xmake.lua`:

```lua
add_requires("amplitudeaudiosdk")
```

You can also pin a specific version:

```lua
add_requires("amplitudeaudiosdk 1.0.0")
```

### Shared or static

The packages are static libraries by default, like the other packages of XMake. To build shared libraries, set `shared` for the SDK **and** for all its plugins:

```lua
add_requires("amplitudeaudiosdk", "amplitude-plugin-vorbis", { configs = { shared = true } })
```

!!! warning
    Use the same value for the SDK and its plugins. Otherwise, the game and the plugins each have their own copy of the engine, and the plugins have no effect. iOS and Android games must use the static libraries.

### Windows runtime

On Windows, the SDK uses the `MD` runtime, even in debug builds. Your project and all its packages must use it too:

```lua
set_runtimes("MD")
add_requireconfs("*", { configs = { runtimes = "MD" } })
```

### Use it in a target

Then attach the package to the targets that need it:

```lua
target("my_game")
    set_kind("binary")
    set_languages("c++20")
    add_files("src/*.cpp")
    add_packages("amplitudeaudiosdk")
```

## Add official plugins

Plugins follow the same flow. Declare them in `add_requires` and link them into the targets that should ship them:

```lua
add_requires("amplitudeaudiosdk", "amplitude-plugin-vorbis", "amplitude-plugin-flac")

target("my_game")
    set_kind("binary")
    set_languages("c++20")
    add_files("src/*.cpp")
    add_packages("amplitudeaudiosdk", "amplitude-plugin-vorbis", "amplitude-plugin-flac")
```

Then add them to the engine, before you initialize it (see [Plugins](dynamic-plugins.md)). The static plugins are referenced once at global scope, and registered with a single call:

```cpp
AM_STATIC_LINK_PLUGIN(VorbisCodec)
AM_STATIC_LINK_PLUGIN(FlacCodec)

// Before amEngine->Initialize()
Engine::RegisterStaticPlugins();
```

The shared plugins are loaded one by one:

```cpp
Engine::LoadPlugin(AM_OS_STRING("AmplitudeCodecVorbis"));
Engine::LoadPlugin(AM_OS_STRING("AmplitudeCodecFlac"));
```

`LoadPlugin()` searches next to the executable first. Copy the shared libraries there after the build:

```lua
target("my_game")
    if is_plat("linux") then
        add_rpathdirs("$ORIGIN")
    elseif is_plat("macosx") then
        add_rpathdirs("@loader_path")
    end

    after_build(function(target)
        for _, pkg in ipairs(target:orderpkgs()) do
            if pkg:name():startswith("amplitude") then
                for _, file in ipairs(pkg:libraryfiles()) do
                    if file:endswith(".dll") or file:endswith(".so") or file:endswith(".dylib") then
                        os.vcp(file, target:targetdir())
                    end
                end
            end
        end
    end)
```

## Install on demand without xmake.lua

If you only want the SDK headers and binaries on disk (for use with another build system or for inspection), install the package directly:

```bash
xrepo install amplitudeaudiosdk
```

`xrepo` resolves dependencies, builds the package for the current platform, and prints the install location. Use `xrepo --help install` for arch / mode / config flags.

## Upgrade or rebuild

When the repository ships a new version, refresh your local cache and rebuild:

```bash
xrepo update-repo
xmake require --upgrade amplitudeaudiosdk
```

## See also

- [CMake Setup](cmake-setup.md) — the equivalent flow for CMake-based projects.
- [Initializing the Engine](initializing-the-engine.md) — the next step after the SDK is linked.
- [Plugins](dynamic-plugins.md) — how to add codec and DSP plugins to the engine.
