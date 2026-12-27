---
title: Plugins
description: Load shared plugins at runtime, or link static ones, to add codecs, drivers, filters, faders, and more to the engine.
diataxis: how-to
---

This guide explains how to use **plugins** with Amplitude. A plugin is a library that extends the engine with new codecs, drivers, filters, faders, resamplers, reverbs, or pipeline nodes.

| | Shared plugins | Static plugins |
|---|---|---|
| **Platforms** | Windows, Linux, macOS | All |
| **Amplitude library** | Must be shared | Must be static |
| **Added with** | `Engine::LoadPlugin()` | `AM_STATIC_LINK_PLUGIN()`, then `Engine::RegisterStaticPlugins()` |

The official plugins are listed in [Initializing the Engine](initializing-the-engine.md#official-plugins).

## Load Shared Plugins

Shared plugins are `.dll` files on Windows, `.so` files on Linux, and `.dylib` files on macOS.

First, tell the engine where to look for them. You can add several paths:

```cpp
Engine::AddPluginSearchPath(AM_OS_STRING("./plugins"));
```

The engine always searches in the directory of the executable, then in the working directory, and finally in the paths you added.

Then load each plugin by the name of its library, without prefix nor extension:

```cpp
Engine::LoadPlugin(AM_OS_STRING("AmplitudeCodecVorbis"));

// The engine looks for:
// - AmplitudeCodecVorbis.dll (Windows)
// - libAmplitudeCodecVorbis.so (Linux)
// - libAmplitudeCodecVorbis.dylib (macOS)
```

`LoadPlugin()` returns `nullptr` when it fails, and logs the reason.

## Link Static Plugins

iOS and Android games can't load shared plugins. Link the static library of the plugin to your game, then reference the plugin once at global scope, in one source file, with its identifier:

```cpp
#include <SparkyStudios/Audio/Amplitude/Amplitude.h>

AM_STATIC_LINK_PLUGIN(VorbisCodec)
AM_STATIC_LINK_PLUGIN(FlacCodec)
```

A single call then registers all of them:

```cpp
Engine::RegisterStaticPlugins();
```

## Registration Order

Add your plugins **before** initializing the engine. Once it is initialized, loading or registering a plugin is refused with an error.

```cpp
int main()
{
    MemoryManager::Initialize();
    // ... initialize file system, etc.

    // Register built-in extensions
    Engine::RegisterDefaultExtensions();

    // Load the plugins
    Engine::AddPluginSearchPath(AM_OS_STRING("./plugins"));
    Engine::LoadPlugin(AM_OS_STRING("AmplitudeCodecVorbis"));

    // Now initialize the engine
    amEngine->Initialize(AM_OS_STRING("config.amconfig"));
}
```

## Build Your Own Plugin

Start from the [plugin template](https://github.com/AmplitudeAudio/plugin-template): it builds with XMake as a shared or as a static library, and has a test for each.

To write one from scratch, define the [descriptor](../deep-dive/plugin-architecture.md#the-plugin-descriptor) of the plugin in one of its source files, then set these definitions:

| Definition | When |
|------------|------|
| `AM_BUILDSYSTEM_BUILDING_PLUGIN` | Always |
| `AM_BUILDSYSTEM_STATIC_PLUGIN` | For a static plugin |

For example with XMake, using the [Amplitude packages](xmake-setup.md):

```lua
add_repositories("amplitudeaudio https://github.com/AmplitudeAudio/repo-xmake")
add_requires("amplitudeaudiosdk", { configs = { shared = true } })

target("MyPlugin")
    set_kind("shared")
    set_languages("c++20")
    add_files("src/*.cpp")
    add_defines("AM_BUILDSYSTEM_BUILDING_PLUGIN")
    add_packages("amplitudeaudiosdk")
```

Or with CMake, once the [CMake setup](cmake-setup.md) is done:

```cmake
list(APPEND CMAKE_MODULE_PATH "$ENV{AM_SDK_PATH}/cmake")
find_package(AmplitudeAudioSDK REQUIRED)

add_library(MyPlugin SHARED src/MyPlugin.cpp)
target_compile_features(MyPlugin PRIVATE cxx_std_20)
target_compile_definitions(MyPlugin PRIVATE AM_BUILDSYSTEM_BUILDING_PLUGIN)
target_link_libraries(MyPlugin PRIVATE SparkyStudios::Audio::Amplitude::SDK::Shared)
```

## Platform-Specific Notes

### Windows

Build your plugins with the same compiler as the engine, and with the `/MD` runtime, even in debug mode: it is the one the SDK uses.

Place the `.dll` files in the same directory as the executable, or in a directory added with `AddPluginSearchPath()`.

### Linux

A plugin depends on the Amplitude library. Make sure it is found, with an `rpath` or with `LD_LIBRARY_PATH`:

```bash
# Check plugin dependencies
ldd libMyPlugin.so
```

### macOS

Plugins must be signed with the same team ID as the main application if running with hardened runtime.

Use `@rpath` or `@loader_path` for library paths. `otool` shows the ones a plugin uses:

```bash
otool -L libMyPlugin.dylib
```

## Debugging Plugins

If a plugin is not available, check the engine log:

| Message | Cause | Solution |
|---------|-------|----------|
| The plugin '…' cannot be found in any of the search paths. | Wrong name, or missing search path | Use the name of the library, without `lib` nor extension, and check the search paths |
| Failed to open the plugin library '…' | A library the plugin depends on is missing, or it was built for another architecture | Check its dependencies |
| The plugin '…' is already loaded. | `LoadPlugin()` was called twice | Load each plugin once |
| Cannot register the plugin '…': it was built for the plugin ABI version … | The plugin was built with another version of the SDK | Build it again with the version of the game |
| Plugins cannot be loaded from shared libraries on this platform. | `LoadPlugin()` was called on iOS or Android | [Link it statically](#link-static-plugins) |

!!! warning
    A game linked with the static Amplitude library must not load shared plugins. The plugin would have its own copy of the engine, and register its extensions there.

## Next Steps

- Learn how to write [custom codecs](../tutorials/custom-codec.md), [effects](../tutorials/custom-effect.md), [drivers](../tutorials/custom-driver.md), and [faders](../tutorials/custom-fader.md).
- Review the [Plugin Architecture](../deep-dive/plugin-architecture.md) explanation for deeper understanding.
