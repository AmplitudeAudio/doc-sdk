---
title: Plugin Architecture
description: Understand how Amplitude's plugin system enables extensible codecs, drivers, effects, faders, reverbs, and pipeline nodes.
diataxis: explanation
---

Amplitude is built around a plugin architecture that allows you to extend the engine with custom codecs, drivers, filters, faders, resamplers, reverbs, and pipeline nodes without modifying the engine source code.

## Registry Pattern

Every extension type in Amplitude uses the same registry pattern:

```mermaid
graph TD
    A[Your Extension] -->|Register| B[Registry]
    C[Built-in Extension] -->|Register| B
    D[Engine] -->|Find/Lock| B
    B -->|Factory| E[Instance]
```

Each extension type has:

1. A **base class** (e.g., `Codec`, `Filter`, `Driver`) that defines the interface.
2. A **static registry** that stores all registered extensions by name. A name can only be used once.
3. **Factory methods** (`CreateDecoder()`, `CreateInstance()`, etc.) that produce runtime objects.
4. **Lock/Unlock** mechanisms that prevent registration after engine initialization.

## Extension Types

| Type | Base Class | Factory Method | Use Case |
|------|-----------|----------------|----------|
| **Codec** | `Codec` | `CreateDecoder()`, `CreateEncoder()` | Audio format support |
| **Driver** | `Driver` | `Open()`, `Close()` | Audio hardware abstraction |
| **Filter** | `Filter` | `CreateInstance()` | DSP effects |
| **Fader** | `Fader` | `CreateInstance()` | Transition curves |
| **Resampler** | `Resampler` | `CreateInstance()` | Sample rate conversion |
| **Reverb** | `Reverb` | `CreateInstance()` | Room reverberation |
| **Node** | `Node` | `CreateInstance()` | Pipeline processing |

## Registration

Extensions are registered before `amEngine->Initialize()`:

```cpp
// Register built-in extensions
Engine::RegisterDefaultExtensions();

// Register custom extensions
Codec::Register(std::make_shared<MyCodec>());
Filter::Register(std::make_shared<MyFilter>());
Fader::Register(std::make_shared<MyFader>());

// Lock happens automatically during Engine initialization
amEngine->Initialize(AM_OS_STRING("config.amconfig"));
```

Once the engine is initialized, the registry is locked. Registering a new extension then does nothing, without any error.

`Engine::RegisterExtension<T>()` creates the extension, registers it, and returns it, so you can give it to `Engine::UnregisterExtension()` later.

## Factory Pattern

The base class acts as a factory for runtime instances:

```cpp
// Look up the extension by name
auto codec = Codec::Find("wav");

// Create a runtime instance
auto decoder = codec->CreateDecoder();

// Use the instance
decoder->Open(file);
decoder->Load(&buffer); // An AudioBuffer
```

This ensures that each sound, channel, or layer gets its own independent state while sharing the extension's metadata.

## The Plugin Descriptor

You can register your extensions from the code of your game, as above. To share them between projects, put them in a **plugin**: a library which gives the engine a `PluginDescriptor`, with the `AM_DEFINE_PLUGIN` macro.

```cpp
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

The engine calls `Register()` when the plugin is loaded, and `Unregister()` when the engine is destroyed. The same source code gives a shared or a static plugin.

A plugin can also:

- **Run code at each frame**: call `PluginHost::RegisterFrameCallback()` from `Register()`. The callback runs before or after the update of the game objects, on the thread that calls `AdvanceFrame()`.
- **Give an API to the game**: set `GetInterface` in the descriptor. The game gets the interface with `Engine::GetPluginInterface()`.

## Shared vs. Static Plugins

### Shared Plugins

Loaded from shared libraries at runtime:

```cpp
Engine::AddPluginSearchPath(AM_OS_STRING("./plugins"));
Engine::LoadPlugin(AM_OS_STRING("AmplitudeCodecVorbis"));
amEngine->Initialize(AM_OS_STRING("config.amconfig"));
```

- **Pros**: Can be updated without recompiling the game.
- **Cons**: Windows, Linux and macOS only. The game must link Amplitude as a shared library too.

### Static Plugins

Linked into the executable:

```cpp
// At global scope, in one source file of the game
AM_STATIC_LINK_PLUGIN(VorbisCodec)

// Before the initialization of the engine
Engine::RegisterStaticPlugins();
```

- **Pros**: No library to ship, works on all platforms, including iOS and Android.
- **Cons**: Requires building the game again to update.

See the [Plugins Guide](../integration/dynamic-plugins.md) for details.

## Memory Management

Plugins should use Amplitude's pool-aware allocation macros:

```cpp
// Good: tracked allocation
void* buffer = ampoolmalloc(eMemoryPoolKind_Codec, size);

// Good: pool-aware smart pointer
auto instance = ampoolshared(eMemoryPoolKind_Filtering, MyFilterInstance);
```

This allows the engine to track memory usage per subsystem and detect leaks.

## Version Compatibility

The descriptor holds the version of the plugin interface it was built for (`AM_PLUGIN_ABI_VERSION`). The engine refuses a plugin built for another version, with an error in the log.

This doesn't cover everything: build your plugins with the same version of the SDK, the same compiler, and the same mode (debug or release) as the engine. The classes of the SDK cross the boundary between the plugin and the engine, so a different layout can cause crashes.

## Thread Safety

Register all your extensions from the main thread, before initializing the engine.

Their instances are then used by other threads:

- `Decoder::Load()` runs on the threads which load the sounds.
- `Decoder::Stream()` and `Decoder::Seek()` run on the streaming thread.
- `FilterInstance::Process()`, `NodeInstance`, `ResamplerInstance`, and `ReverbInstance` run on the audio thread. They must not block, allocate memory, or read files.

See the [Threading Model](threading-model.md) for more.

## Best Practices

- **One purpose per plugin**: Keep each plugin focused on a single feature.
- **Fail gracefully**: Return `false` from `Register()` when the plugin can't work, after logging the reason.
- **Document dependencies**: List any third-party libraries your plugin requires.
- **Use unique names**: Prefix the names of your extensions to avoid collisions (e.g., `MyGame_Tremolo`). The engine refuses an extension whose name is already registered.

## Next Steps

- Learn how to write [custom codecs](../tutorials/custom-codec.md), [effects](../tutorials/custom-effect.md), [drivers](../tutorials/custom-driver.md), and [faders](../tutorials/custom-fader.md).
- Follow the [Plugins Guide](../integration/dynamic-plugins.md) to load plugins in your game.
- Start yours from the [plugin template](https://github.com/AmplitudeAudio/plugin-template).
