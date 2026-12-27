---
title: Troubleshooting
description: Common issues and solutions when integrating and using the Amplitude Audio SDK.
diataxis: reference
---

This reference documents common issues encountered when using the Amplitude Audio SDK and their recommended solutions.

## Engine Initialization

### Issue: `amEngine->Initialize()` returns false

| Cause | Solution |
|-------|----------|
| File system not initialized | Call `StartOpenFileSystem()` and `TryFinalizeOpenFileSystem()` before `amEngine->Initialize()`. |
| Missing engine config file | Verify the path to the loaded config file and ensure it exists. |
| Invalid JSON in config | Validate the config against the [Engine Configuration schema](../project/engine-config.md). |
| Missing codec, driver, or pipeline node | Call `Engine::RegisterDefaultExtensions()`, and register your own extensions **before** `amEngine->Initialize()`. |
| Memory manager not initialized | Call `MemoryManager::Initialize()` first. |
| Assets refused because of their version | They were compiled for another version of the SDK. Compile them again with `am project build --clean`. |

### Issue: Crash during `amEngine->Initialize()`

| Cause | Solution |
|-------|----------|
| Null file system pointer | Ensure `SetFileSystem()` is called with a valid pointer. |
| Plugin ABI mismatch | Rebuild plugins with the same compiler and SDK version. |
| Corrupt project files | Try to regenerate project files with `am project build`. |

## Audio Playback

### Issue: No sound output

| Cause | Solution |
|-------|----------|
| Driver not found | Verify the `driver` field in the engine config, and ensure its value is not `"null"` and references a registered driver. |
| Master bus gain is 0 | Check bus configuration and `Bus::SetGain()`. |
| Sound bank not loaded | Call `Engine::LoadSoundBank()` and verify the path. |
| All channels virtualized | Increase `active_channels` in the mixer config or reduce concurrent sounds. |
| Entity too far from listener | Check attenuation model `max_distance`. |

### Issue: Sound is distorted or clipping

| Cause | Solution |
|-------|----------|
| Gain too high | Reduce sound object gain or bus gain. |
| Multiple sounds summing above 0 dB | The engine limits the final mix, so it never clips. If you hear the limiter work, lower the gain of the [buses](../project/buses-config.md). |
| Clipping in the source file | Check the file in an audio editor. |
| Interleaved vs de-interleaved mismatch | Ensure your custom codec outputs de-interleaved float32. |

### Issue: Sound cuts off abruptly

| Cause | Solution |
|-------|----------|
| Sound bank unloaded too early | Collections and switch containers stop when their bank is unloaded. Keep it loaded until they finish playing. |
| Channel stolen by higher priority | Increase the sound's `priority` or `active_channels`. |
| Stream buffer underrun | Increase [`streaming.buffer_ms`](../project/engine-config.md#buffer_ms). |

## Spatial Audio

### Issue: HRTF spatialization sounds flat

| Cause | Solution |
|-------|----------|
| `spatialization` not set to `HRTF` | Change the sound object's `spatialization` field. |
| `panning_mode` is `Stereo` | Change mixer `panning_mode` to `BinauralHighQuality`. |
| Missing `.amir` file | Verify the `hrtf.amir_file` path in the engine config. |
| Listener not updated | Call `listener.SetLocation()` and `listener.SetOrientation()` each frame. |

### Issue: Front/back confusion

| Cause | Solution |
|-------|----------|
| Low-resolution HRIR dataset | Use SADIE or high-resolution SOFA data. |
| Wrong listener orientation | Verify the up and forward vectors are orthonormal. |

### Issue: Ambisonic decoding sounds wrong

| Cause | Solution |
|-------|----------|
| No reverberation in a room | Set the gain and the walls of the room, and use the `Entity` scope for the sound. See [Rooms](../integration/managing-game-objects.md#rooms). |
| Missing `AmbisonicRotator` | Ensure the pipeline includes `AmbisonicRotator` after `AmbisonicPanning`. |
| Binaural decoder on speakers | Use a pipeline with `AmbisonicSpeakerDecoder`: see [Surround Output Setup](../integration/surround-output-setup.md). |

## Performance

### Issue: High CPU usage

| Cause | Solution |
|-------|----------|
| Too many active channels | Reduce `active_channels` or use virtual channels. |
| HRTF with many sources | Switch `panning_mode` to `BinauralMediumQuality` or `BinauralLowQuality`. |
| Long HRIR files | Use shorter IRs (128–512 samples). |
| Custom nodes work when they have nothing to play | Override `ShouldSkip()` for these cases. A skipped node is silent: it does not pass its input through. |

### Issue: Audio dropouts or stuttering

| Cause | Solution |
|-------|----------|
| Buffer size too small | Increase [`buffer_size`](../project/engine-config.md#buffer_size). It counts the samples of all the channels: `2048` is 1024 frames in stereo. |
| Custom extension blocking the audio thread | Don't lock, allocate memory, or read files in your effects and nodes. |
| Too much work per buffer | Reduce `active_channels`, or use a simpler pipeline. |
| Streaming file I/O too slow | Increase [`streaming.buffer_ms`](../project/engine-config.md#buffer_ms), and stream only the long sounds. |

## Asset Pipeline

### Issue: am project build fails

| Cause | Solution |
|-------|----------|
| SDK not found | Set `AM_SDK_PATH` to your SDK installation; see [Compiling Amplitude Projects](../integration/compiling-amplitude-project.md). |
| Invalid JSON syntax | Validate all `.json` files with a JSON linter, or run `am project validate` for a detailed report. |
| Missing sound file | Verify all `path` references in sound assets exist. |
| Duplicate IDs | Ensure all asset IDs are unique across the project. |

### Issue: Sound bank loads but files are silent

| Cause | Solution |
|-------|----------|
| Codec not registered | Register the codec before `amEngine->Initialize()`. |
| Unsupported file | Codecs recognize files by their content. Check the format of the file, whatever its extension. |
| Sound files not loaded | Sound files need to be manually loaded after sound bank. |

## Memory

### Issue: Memory leaks reported on shutdown

| Cause | Solution |
|-------|----------|
| Sound banks not unloaded | Call `amEngine->UnloadSoundBank()` before `amEngine->Deinitialize()`. |
| Objects not destroyed | Use `amdelete` / `ampooldelete` for all `amnew` / `ampoolnew` allocations. |

### Issue: Out of memory on mobile

| Cause | Solution |
|-------|----------|
| All sounds loaded into memory | Enable `stream: true` for large sound assets. |
| Too many virtual channels | Reduce `virtual_channels` in the mixer config. |
| Large HRIR sphere | Use a smaller `.amir` file or `NearestNeighbor` sampling. |

## Platform-Specific

### Android

| Issue | Solution |
|-------|----------|
| High latency | Use the AAudio driver path in MiniAudio (enabled by default). |
| Assets not found when packaged in the APK | Use `AssetManagerFileSystem` with a valid `AAssetManager*` to read assets bundled inside the APK. |

### iOS

| Issue | Solution |
|-------|----------|
| No sound after a call | The engine starts the device again by itself once the interruption ends. Check that your game is still active. |

## Getting Help

If your issue is not listed here:

1. Check the [API Reference](../api/index.md) for detailed behavior.
2. Set a [logger](../integration/initializing-the-engine.md), and review its output.
3. Run with the `null` driver to isolate audio device issues.
4. Join the [Discord server](https://discord.gg/QR2uBpzJ5f) for community support.
5. Open a [GitHub issue](https://github.com/AmplitudeAudio/sdk/issues) with a minimal reproduction.
