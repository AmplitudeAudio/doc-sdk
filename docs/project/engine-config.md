---
title: Engine Configuration
description: Amplitude has been built to let you have complete freedom on the behavior of the engine at runtime, and everything is specified in the configuration file.
diataxis: reference
---

Amplitude has been built in a way to let you have complete freedom on the behavior of the engine at runtime. You can create several configuration files per device (PC, mobile, console), per platform (Windows, Android, XBOX, PlayStation), or any other criteria your project has to suit, then pick and load the right settings file at runtime.

!!! info
    The flatbuffers schema of this file can be found [here](https://github.com/AmplitudeAudio/sdk/blob/main/schemas/engine_config_definition.fbs).

The config file will let you customize:

- The playback device ([output])
- The Amplitude Mixer, called **Amplimix** ([mixer])
- The HRTF and Ambisonics binauralization settings ([hrtf])
- The synchronization with the game ([game])
- The streaming of sounds ([streaming])
- The path to the buses file ([buses_file])
- The name of the driver implementation to use ([driver])

[output]: #output
[mixer]: #mixer
[hrtf]: #hrtf
[game]: #game
[streaming]: #streaming
[buses_file]: #buses_file
[driver]: #driver

## output

`object` `required`

The `output` property helps you define how Amplitude should communicate with the physical audio device. It takes as value an object with the following properties:

### frequency

`uint` `default: 48000`

The `frequency` property defines the audio frequency in Hertz (`Hz`) of the audio data sent to the audio device by Amplitude. This value may differ from the frequency of the audio device, in such a scenario, the audio data will be resampled from this value to the device's frequency.

### buffer_size

`uint` `default: 1024`

The number of audio samples processed for each output, **for all the channels together**: with the default value, a stereo output processes 512 frames at a time, about 10.7 ms at 48 kHz. Multiply it by the same factor as the number of channels to keep the same latency with a surround output. It is highly recommended to use a power of two for the buffer size. Lower values reduce latency but increase the load on the audio thread; higher values are more tolerant to system jitter at the cost of latency.

### format

`enum` `default: Float32`

The `format` property specifies the audio format in which Amplitude will send the audio data to the output device. It can take as value the name of the audio format or the audio format ID:

| ID  | Name    | Description                                                                          |
| --- | ------- | ------------------------------------------------------------------------------------ |
| 0   | Default | Uses the default format available on the audio device.                               |
| 1   | UInt8   | Send data as `unsigned 8-bit fixed-point numbers` to the audio device.   |
| 2   | Int16   | Send data as `signed 16-bit fixed-point numbers` to the audio device.    |
| 3   | Int24   | Send data as `signed 24-bit fixed-point numbers` to the audio device.    |
| 4   | Int32   | Send data as `signed 32-bit fixed-point numbers` to the audio device.    |
| 5   | Float32 | Send data as `signed 32-bit floating-point numbers` to the audio device. |

!!! info
    Amplitude always mixes in 32-bit floating-point numbers, whatever the value of this setting. The final mix is then converted to the requested format before it is given to the driver, with dither for `UInt8` and `Int16`. If the audio device is consuming a format different from the one set here, the role is to the driver to deal with the final format conversion. Most of the time, `Float32` or `Default` is the best thing to use.

### channels

`enum` `default: Stereo`

The `channels` property sets the output channel layout. It can take as value the name of the layout or its ID:

| ID  | Name         | Description                                                                 |
| --- | ------------ | ---------------------------------------------------------------------------- |
| 0   | Default      | Uses the largest of Mono, Stereo, Quad, 5.1 and 7.1 that fits the device's native layout. |
| 1   | Mono         | Single channel.                                                            |
| 2   | Stereo       | Left and right channels.                                                  |
| 4   | Quad         | Front left/right and back left/right.                                     |
| 6   | Surround_5_1 | Front left/right/center, LFE, and back/side left/right.                   |
| 8   | Surround_7_1 | 5.1 plus side left/right.                                                  |

A layout the audio device cannot open is refused and the engine falls back to `Stereo`, with the reason logged. [`Engine::GetOutputLayout()`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_engine.md#public-functions) reports the layout actually in use. See the [Surround Output Setup](../integration/surround-output-setup.md) guide to render to this layout correctly.

## mixer

`object` `required`

The `mixer` property configures the Amplitude Mixer (Amplimix). It takes as value an object with the following properties:

### active_channels

`uint` `required`

Specifies the maximum number of sound channels to render by Amplimix. It equals to the number of sounds playing simultaneously in the game. If the maximum number of channels is reached, Amplitude will prioritize the most important channels and virtualize the others.

### virtual_channels

`uint` `required`

Specifies the maximum number of virtual channels to use in addition to active channels. Amplimix doesn't render virtual channels, but all the information about them are still tracked.

### panning_mode

`enum` `default: Stereo`

The `panning_mode` attribute defines how Amplitude will render spatial sounds to speakers. It can take as value the name of the panning mode, or its ID. There are four values available:

| ID  | Name                  | Description                                                                                                                                                                                                     |
| --- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0   | Stereo                | 2D stereo (left/right) panning. Spatialized sounds will be panned based on their horizontal (the XY plane) position in listener space.                                                                          |
| 1   | BinauralLowQuality    | HRTF based panning using first-order Ambisonics, over a virtual array of 8 loudspeakers arranged in a cube configuration around the listener.                                                                   |
| 2   | BinauralMediumQuality | HRTF based panning using second-order Ambisonics, over a virtual array of 20 loudspeakers arranged on the vertices of a dodecahedron, which preserves elevation.                                                 |
| 3   | BinauralHighQuality   | HRTF based panning using third-order Ambisonics, over a virtual array of 26 loudspeakers arranged in a [Lebedev grid](https://people.sc.fsu.edu/~jburkardt/m_src/sphere_lebedev_rule/sphere_lebedev_rule.html). |

### pipeline

`string` `required`

The property is used to set the name of the pipeline asset Amplimix will use. You should give the name of the binary pipeline asset (`.ampipeline`), with its extension. Amplitude will look up the asset in the appropriate directory.

### resampler

`string` `optional`

The name of the resampler used when the frequency of a sound differs from the one of the output, and to change the pitch of sounds. Built-in names, from cheapest to best: `linear`, `cubic`, `sinc`, `sinc_best`. `default` is an alias for `sinc_best`. If omitted, or if the given name is not registered, the default resampler (`sinc_best`) is used instead. You can add other resamplers with [plugins](../integration/initializing-the-engine.md#official-plugins), or [write your own](../tutorials/custom-resampler.md).

### max_instance_pipelines

`uint` `default: 32`

When a Channel plays from [many positions](../integration/playing-audio.md#multi-position-channels), each with its own playback position, each of these instances is processed by its own pipeline. This property limits their number for each sound. The instances beyond the limit share one pipeline. Set it to `0` to always share one pipeline.

## hrtf

`object` `optional`

The `hrtf` property configures HRTF (Head-Related Transfer Function) and Ambisonics binauralization. This block is required as soon as the [`mixer.panning_mode`](#panning_mode) is set to one of the `Binaural*` values; otherwise it can be omitted.

### amir_file

`string` `required`

The path to the AMIR (Amplitude Impulse Response) asset file containing the HRIR sphere data. AMIR files are produced from raw HRIR datasets using the [`amir`](../reference/cli-tools.md) CLI tool. See the [HRTF Setup](../integration/hrtf-setup.md) guide for details on generating and selecting an AMIR file.

### hrir_sampling

`enum` `default: Bilinear`

Defines how the engine samples the HRIR sphere when binauralizing Ambisonics output. The possible values of this enumeration are:

| ID  | Name            | Description                                                                                                                                              |
| --- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0   | Bilinear        | Provides the most accurate binauralization. HRIR data are smoothly interpolated between sphere sample points. This is the default.                       |
| 1   | NearestNeighbor | Provides a more efficient binauralization. The closest sphere point to the current direction is always picked, with no interpolation.                    |

## streaming

`object` `optional`

The `streaming` property configures the [streamed](./sound.md#stream) sounds. It takes as value an object with the following properties:

### buffer_ms

`uint` `default: 500`

The duration of the audio decoded ahead for each streamed sound, in milliseconds. Increase it if streamed sounds are interrupted on slow storage.

### prefill_ms

`uint` `default: 60`

The duration of the audio to decode before a streamed sound starts, or before a seek takes effect, in milliseconds.

### synchronous

`bool` `default: false`

Decodes the sounds on the rendering thread instead of the streaming thread. Use it for offline rendering only.

## game

`object` `required`

This setting is used by Amplitude to understand how it should synchronize with the game, how to handle game and sound objects, and how to render sounds in the game environment. This is achieved by specifying a set of inner values in this setting.

### listener_fetch_mode

`enum` `default: Nearest`

Since Amplitude allows you to define many listeners at the same time, but only one can render data for a single sound object, this setting is used to define how the engine will pick the right listener for each rendered sound object. Available values are:

| ID  | Name     | Description                                                                                     |
| --- | -------- | ----------------------------------------------------------------------------------------------- |
| 0   | None     | Do not fetch for listeners. This mute all spatialized sound sources, but keeps processing data. |
| 1   | Nearest  | Fetches for the nearest listener to the currently processed sound source.                       |
| 2   | Farthest | Fetches for the farthest listener to the currently processed sound source.                      |
| 3   | Default  | Always use the default listener set in the engine at runtime for every sound source.            |
| 4   | First    | Always use the first available listener of the list for every sound source.                     |
| 5   | Last     | Always use the last available listener of the list for every sound source.                      |

By using `Nearest` or `Farthest`, different listeners may be used at the same time for each sound source. Using `Default`, `First`, or `Last` may ensure that the same listener is used for every sound sources.

### listeners

`uint` `default: 1`

The `listeners` property specifies the maximum number of listeners to pre-allocate. You will not be able to create more [Listener] objects than this value at runtime.

### entities

`uint` `default: 4096`

The `entities` property specifies the maximum number of game entities to pre-allocate. This value does not represent all the entities of your game or scene but only the approximate number of entities managed by the Amplitude Engine. You will not be able to create more [Entity] objects than that value at runtime.

### environments

`uint` `default: 64`

The `environments` property specifies the maximum number of sound environments to pre-allocate. Sound environments are spaces in the 3D environment of the game where Amplitude may process specific effects and attenuation models. You will not be able to create more [Environment] objects than that value at runtime.

### rooms

`uint` `default: 1024`

The `rooms` property specifies the maximum number of rooms to pre-allocate. Rooms are used to simulate sound reflections and reverberation in closed spaces. You will not be able to create more [Room] objects than that value at runtime.

### sound_speed

`float` `default: 343.0`

This property sets the speed of sound in the game, in game units per second. The default value supposes that a unit is a meter: with other units, convert it (`34300.0` for centimeters). This value will be used by the engine to process some effects like the [Doppler effect](https://en.wikipedia.org/wiki/Doppler_effect). If the value is not defined, it will default to `343.0`, which is the approximated value of the real speed of sound in air.

### doppler_factor

`float` `default: 1.0`

This property takes a float value greater or equal to `0.0`. It will affect how much power is given to the Doppler effect. A value of `0.0` will disable the Doppler effect, while a value of `1.0` will render it as it should. Any other value will affect the effect's pitch.

The engine measures the velocity of the entities, listeners and positioned sounds from their locations on each frame. An object that moves faster than the speed of sound is considered teleported, and its movement is not heard. The Doppler effect does not apply to sounds without spatialization, nor to channels that play from many positions.

### obstruction

`object` `required`

The `obstruction` property lets you set up the way Amplitude will compute sound obstruction in the game. It takes as value an object with the following properties:

- **lpf_curve**: Set the Low-Pass Filter [curve](./api.md#curve-definition) for the obstruction sound processor.
- **gain_curve**: Set the gain [curve](./api.md#curve-definition) for the obstruction sound processor.

### occlusion

`object` `required`

The `occlusion` property works the same as the `obstruction` property, but it's used instead to instruct Amplitude on how to process sound occlusion in the game.

### track_environments

`boolean` `default: true`

Defines whether the game is tracking environments. This means that the game will compute and send the environment amounts to the engine. This implies that the shapes defined in environments (if any) will not be used.

Setting this value to `false` will instruct Amplitude to track environment amounts by itself. This way, Amplitude will use environment shapes and sound positions to compute the environment amounts.

### track_rooms

`boolean` `default: false`

Defines whether the game is tracking rooms. This means that the game will compute and send the room of each entity to the engine, through `Entity::SetRoom()`. This implies that the shapes defined in rooms will not be used to assign a room to the sounds played by an entity.

By default (`false`), Amplitude assigns each entity the room whose shape contains its location — the opposite default direction from [`track_environments`](#track_environments), which defaults to the game tracking instead.

## buses_file

`string` `required`

The `buses_file` property defines the path to the binary (`.ambus`) file that contains the buses definitions. Only one bus file can be loaded per engine configuration.

## driver

`string` `optional`

The `driver` property indicates the name of the audio [Driver](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_driver.md) implementation to use for communication with the physical audio device. You can implement multiple audio drivers as needed and register them in the engine with the plugin API. If empty, or if the given name is not registered, the default driver is used instead: the one given to `Driver::SetDefault()`, or `miniaudio`. The built-in `null` driver plays no sound, for tests and servers.

## Example

The following example describes an engine configuration file:

```json {title="pc.config.json"}
{
  "output": {
    "frequency": 44100,
    "buffer_size": 4096,
    "format": "Float32",
    "channels": "Stereo"
  },
  "mixer": {
    "panning_mode": "BinauralHighQuality",
    "active_channels": 50,
    "virtual_channels": 100,
    "pipeline": "default.ampipeline",
    "resampler": "sinc_best"
  },
  "hrtf": {
    "amir_file": "default.amir",
    "hrir_sampling": "Bilinear"
  },
  "game": {
    "listener_fetch_mode": "Nearest",
    "track_environments": true,
    "track_rooms": false,
    "listeners": 100,
    "entities": 4096,
    "environments": 512,
    "rooms": 1024,
    "sound_speed": 333,
    "doppler_factor": 1.0,
    "obstruction": {
      "lpf_curve": {
        "parts": [
          {
            "start": {
              "x": 0,
              "y": 0
            },
            "end": {
              "x": 1,
              "y": 1
            },
            "fader": "Linear"
          }
        ]
      },
      "gain_curve": {
        "parts": [
          {
            "start": {
              "x": 0,
              "y": 1
            },
            "end": {
              "x": 1,
              "y": 1
            },
            "fader": "Linear"
          }
        ]
      }
    },
    "occlusion": {
      "lpf_curve": {
        "parts": [
          {
            "start": {
              "x": 0,
              "y": 0
            },
            "end": {
              "x": 1,
              "y": 1
            },
            "fader": "Linear"
          }
        ]
      },
      "gain_curve": {
        "parts": [
          {
            "start": {
              "x": 0,
              "y": 1
            },
            "end": {
              "x": 1,
              "y": 0
            },
            "fader": "Linear"
          }
        ]
      }
    }
  },
  "buses_file": "pc.buses.ambus",
  "driver": "miniaudio"
}
```

[Listener]: ../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_listener.md
[Entity]: ../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_entity.md
[Environment]: ../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_environment.md
[Room]: ../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_room.md
