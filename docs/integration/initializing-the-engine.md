---
title: Initializing the Engine
description: Learn how to initialize the Amplitude Engine with a given project at runtime through this tutorial.
diataxis: how-to
---

!!! note
    You will need to have an Amplitude project to follow these instructions. Please read the [project setup](../project/project-architecture.md) documentation to create a project. You can also get one of the [sample projects](https://github.com/AmplitudeAudio/sdk/tree/develop/samples) provided in the GitHub repository.

Amplitude is built with several components, which should be initialized separately before to start playing audio or interacting with your game.

## Logger

Amplitude comes with a default [`ConsoleLogger`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_console_logger.md) and a set of shortcut macros for you to use. You are able to change the default logger by implementing the [`Logger`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_logger.md) interface.

```cpp
// Implement the Logger interface
class MyLogger : public Logger
{
protected:
  void Log(eLogMessageLevel level, const char* file, int line, const AmString& message) override
  {
    // Write the log message where you want here, maybe a file, or a network buffer
  }
};

// Create a global instance to your logger class
MyLogger gLogger;

// Set your logger as the default one
Logger::SetLogger(&gLogger);
```

Setting the logger is optional, as it is not a required component. But if you want to use it, it is usually better to initialize it first, as it is used in every part of the SDK.

## Memory Manager

The memory manager is the first **required** component to initialize. It is responsible for all the allocations occurring in the SDK (even the ones due to other components' initialization), and in your application.

By default, the memory manager uses the [allocator of the SDK](../deep-dive/memory-management.md). You can also provide your own implementation of the [`MemoryAllocator`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_memory_allocator.md) interface. The SDK then calls into it for every allocation, including the ones triggered by other engine components.

A typical memory manager initialization code will look like this:

```cpp
#include <SparkyStudios/Audio/Amplitude/Amplitude.h>

using namespace SparkyStudios::Audio::Amplitude;

int main(int argc, char* argv[])
{
  // Initialize the memory manager with the default allocator
  MemoryManager::Initialize();

  // ... your code ...

  MemoryManager::Deinitialize();

  return 0;
}
```

To use the allocator of your game, implement the [`MemoryAllocator`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_memory_allocator.md) interface, and give it to the memory manager:

```cpp
class MyAllocator : public MemoryAllocator
{
public:
  AmVoidPtr Malloc(eMemoryPoolKind pool, AmSize size) override;
  AmVoidPtr Realloc(eMemoryPoolKind pool, AmVoidPtr address, AmSize size) override;
  AmVoidPtr Malign(eMemoryPoolKind pool, AmSize size, AmUInt32 alignment) override;
  AmVoidPtr Realign(eMemoryPoolKind pool, AmVoidPtr address, AmSize size, AmUInt32 alignment) override;
  void Free(eMemoryPoolKind pool, AmVoidPtr address) override;
  AmSize SizeOf(eMemoryPoolKind pool, AmVoidPtr address) override;
};
```

```cpp
MemoryManager::Initialize(std::make_unique<MyAllocator>());
```

## FileSystem

The file system component is responsible to read/write resources as needed by the SDK. Amplitude comes shipped with a `DiskFileSystem` implementation allowing you to access files on disk, and a `PackageFileSystem` implementation allowing you to read files bundled in an Amplitude Package file (`.ampk`). You can easily create your own file system implementation to fit your needs (eg: accessing assets from the network).

The used file system implementation should be set as the default one in the engine after the initialization. For example, if you use the `DiskFileSystem` implementation, a typical usage will look like:

```cpp
auto fs = AmSharedPtr<DiskFileSystem, eMemoryPoolKind_IO>::Make();
fs->SetBasePath(AM_OS_STRING("./my_project")); // Set the base path of the file system. For the DiskFileSystem, this path is the path to your Amplitude project build files.

amEngine->SetFileSystem(fs); // Set the file system implementation to use in the engine.
```

According to the implementation, the file system may be opened in a background thread to do a heavy operation (e.g. unpacking an archive). If it's the case for you, it is necessary to wait for the file system to load before continuing. You can do this using the following code:

```cpp
// Open the file system
amEngine->StartOpenFileSystem();
while (!amEngine->TryFinalizeOpenFileSystem()) // While the file system is still opening
    Thread::Sleep(1); // Wait for the file system to open
```

The process is similar if you want to close your file system after the engine is being deinitialized or your application
is being closed:

```cpp
// Close the file system
amEngine->StartCloseFileSystem();
while (!amEngine->TryFinalizeCloseFileSystem()) // While the file system is still closing
    Thread::Sleep(1); // Wait for the file system to close
```

## Plugins

Plugins allow you to extend the functionalities of the engine (eg: adding codecs, filters, faders, pipeline nodes, etc...), and therefore, they should be loaded before the engine itself is initialized. Loading one afterwards is refused.

### Default extensions

Amplitude comes shipped with default extensions: its codecs, driver, faders, filters, resamplers, and pipeline nodes. Register them with the following function:

```cpp
// Register all the default extensions shipped with the engine
Engine::RegisterDefaultExtensions();
```

!!! info
    Unless you are not going to use any of the bundled features of the engine, it is **highly** recommended registering the default extensions.

### Shared plugins

Plugins built as shared libraries are loaded at runtime by the engine.

!!! warning
    When loading shared plugins, you **must** link Amplitude as a shared library to your program. Otherwise, your program and your plugins will each have their own engine. If you link Amplitude statically, use [static plugins](#static-plugins).

The SDK allows you to set the paths in which to search for plugins:

```cpp
// The path is relative to the working directory, which is usually the same path as the executable.
Engine::AddPluginSearchPath(AM_OS_STRING("./my_project/plugins"));
```

You must add all the search paths before loading plugins, as you cannot load a plugin using a path, either relative or absolute.

!!! info
    The engine searches first in the directory of the executable, then in the working directory, and finally in the added search paths.

Once the search paths have been added, the engine can now load your plugins:

```cpp
Engine::LoadPlugin(AM_OS_STRING("AmplitudeCodecVorbis")); // Official plugin for Vorbis/OGG codec
Engine::LoadPlugin(AM_OS_STRING("MyCustomPlugin")); // Any other awesome plugin you will build
```

!!! info
    Note that plugins are loaded using the name of their library, without prefix (eg: `lib` on UNIX platforms) and without extension (eg: `.dll` on Windows platforms). Amplitude will add them for you automatically. The debug builds of the official plugins have the `_d` suffix, like `AmplitudeCodecVorbis_d`.

### Static plugins

iOS and Android games can't load shared plugins. Link them statically instead, on these platforms or on any other. Each plugin must be referenced once at global scope in a source file of your game, with the identifier it was defined with, then all of them are registered with a single call:

```cpp
// At global scope
AM_STATIC_LINK_PLUGIN(VorbisCodec)

// Before the initialization of the engine
Engine::RegisterStaticPlugins();
```

### Official plugins

| Plugin | Library | Identifier |
| ------ | ------- | ---------- |
| [FLAC codec](https://github.com/AmplitudeAudio/plugin-flac) | `AmplitudeCodecFlac` | `FlacCodec` |
| [Vorbis/OGG codec](https://github.com/AmplitudeAudio/plugin-vorbis) | `AmplitudeCodecVorbis` | `VorbisCodec` |
| [libsamplerate resampler](https://github.com/AmplitudeAudio/plugin-libsamplerate) | `AmplitudeLibsamplerateResampler` | `LibsamplerateResampler` |

### Creating a plugin

A plugin describes itself with one `PluginDescriptor`, defined with the `AM_DEFINE_PLUGIN` macro. The same source code gives a shared or a static plugin, according to how it is built:

```cpp
#include <SparkyStudios/Audio/Amplitude/Amplitude.h>

using namespace SparkyStudios::Audio::Amplitude;

static std::shared_ptr<MyCodec> gCodec = nullptr;

static bool Register(const PluginHost* host)
{
  gCodec = Engine::RegisterExtension<MyCodec>();
  return true;
}

static bool Unregister(const PluginHost* host)
{
  Engine::UnregisterExtension(gCodec);
  return true;
}

static constexpr PluginDescriptor kDescriptor = {
  .abiVersion = AM_PLUGIN_ABI_VERSION,
  .structSize = sizeof(PluginDescriptor),
  .name = "My Codec",
  .version = "1.0.0",
  .Register = Register,
  .Unregister = Unregister,
};

AM_DEFINE_PLUGIN(MyCodec, kDescriptor)
```

Read the [Plugin Architecture](../deep-dive/plugin-architecture.md) page to learn how plugins work. Build yours with the `AM_BUILDSYSTEM_BUILDING_PLUGIN` definition, and with `AM_BUILDSYSTEM_STATIC_PLUGIN` too for a static plugin. The [plugin template](https://github.com/AmplitudeAudio/plugin-template) has everything set up for you.

!!! warning
    The engine refuses the plugins built for another version of the plugin interface (`AM_PLUGIN_ABI_VERSION`). Plugins made before the version 1.0.0 of the SDK must be ported to the descriptor and rebuilt.

## Amplitude Engine

The Amplitude engine is initialized with a specific configuration, from the ones available in your Amplitude project:

```cpp
// The path to the configuration file is relative to the base path of the file system
if (!amEngine->Initialize(AM_OS_STRING("./pc.config.amconfig")))
  return 1; // There is usually nothing more to do if the engine has failed initializing...
```

Once the engine is initialized, you can start to interact with audio files and with your loaded Amplitude project.

## Wrapping Up

A full example of the SDK initialization may look like this:

```cpp {title="main.cpp"}
#include <SparkyStudios/Audio/Amplitude/Amplitude.h>

using namespace SparkyStudios::Audio::Amplitude;

// Implement the Logger interface
class MyLogger : public Logger
{
protected:
  void Log(eLogMessageLevel level, const char* file, int line, const AmString& message) override
  {
    // Write the log message where you want here, maybe a file, or a network buffer
  }
};

// Create a global instance to your logger class
MyLogger gLogger;

int main(int argc, char* argv[])
{
  // Set your logger as the default one
  Logger::SetLogger(&gLogger);

  // Initialize the memory manager with the default allocator.
  // Pass a std::unique_ptr<MemoryAllocator> to use a custom allocator.
  MemoryManager::Initialize();

  auto fs = AmSharedPtr<DiskFileSystem, eMemoryPoolKind_IO>::Make();

  // Set the base path of the file system. Usually the path to your Amplitude project.
  fs->SetBasePath(AM_OS_STRING("./my_project"));

  // Set the file system implementation to use in the engine.
  amEngine->SetFileSystem(fs);

  // Open the file system
  amEngine->StartOpenFileSystem();
  while (!amEngine->TryFinalizeOpenFileSystem()) // While the file system is still opening
      Thread::Sleep(1); // Wait for the file system to open

  // Register all the default extensions shipped with the engine
  Engine::RegisterDefaultExtensions();

  // The path is relative to the working directory, which is usually the same path as the executable.
  Engine::AddPluginSearchPath(AM_OS_STRING("./my_project/plugins"));

  Engine::LoadPlugin(AM_OS_STRING("AmplitudeCodecVorbis")); // Official plugin for Vorbis/OGG codec
  Engine::LoadPlugin(AM_OS_STRING("MyCustomPlugin")); // Any other awesome plugin you will build

  // The path to the configuration file is relative to the base path of the file system
  if (amEngine->Initialize(AM_OS_STRING("./pc.config.amconfig")))
  {
    // ... Can now play audio files and access project data ...

    // Deinitialize the Amplitude engine
    amEngine->Deinitialize();
  }

  // Close the file system
  amEngine->StartCloseFileSystem();
  while (!amEngine->TryFinalizeCloseFileSystem()) // While the file system is still closing
      Thread::Sleep(1); // Wait for the file system to close

  // Unregister all default extensions
  Engine::UnregisterDefaultExtensions();

  // Destroy the Amplitude engine instance
  Engine::DestroyInstance();

  // Release the file system: the memory manager allocated it
  fs.reset();

  // Deinitialize the memory manager
  MemoryManager::Deinitialize();

  return 0;
}
```
