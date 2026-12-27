---
title: Sound Objects
description: Sound objects are the core assets of an Amplitude project. They define the various audio samples to be played and how to play them.
diataxis: reference
---

Sound objects are the core assets of an Amplitude project. They define the various audio samples to be played and how to play them.

Amplitude supports three kinds of sound objects:

- [Sound](./sound.md): The most basic sound object. It references a single audio file.
- [Collection](./collection.md): A container sound object. It manages a set of sounds and decides how and when to play them through a [scheduler](./collection.md#scheduler).
- [Switch Container](./switch-container.md): A container sound object. It can automatically play or schedule the playback of a sound object (Sound or Collection), according to the active state of a specific [switch](./switch.md).

Each of those sound objects has in common the following set of properties:

## id

`uint64` `required`

A unique identifier for the sound object. This will be used later by the engine and other sound objects to get a reference to this one. This value should be different from `0`.

## name

`string` `required`

A unique name for the sound object. This may be used in runtime to access the sound object's instance from the engine.

## effect

`uint64` `optional`

With this property you can specify a special [effect](./effect.md) to apply to the sound object when played, by giving the `id` of that effect.

## gain

`RtpcCompatibleValue` `required`

The `gain` property stores the value of the gain (the volume) of the sound object. The value should match the schema of a [RtpcCompatibleValue] object.

## pitch

`RtpcCompatibleValue` `optional`

The `pitch` property applies a custom pitch multiplier to the sound object on top of the runtime pitch (e.g., from the Doppler effect). The value should match the schema of a [RtpcCompatibleValue] object. A value of `1.0` is neutral.

## bus

`uint64` `required`

This property stores the `id` of a bus object, on which this sound should be played. A sound object can only be played by one bus at a time.

## priority

`RtpcCompatibleValue` `required`

This property affects how the engine will prioritize this sound object relative to all others. When the engine is out of active channels, sound objects with low priority are muted when a play request is made with a sound object with higher priority. A sound object never takes the channel of another one with a higher priority, however quiet or far that one is. Between two sound objects with the same priority, the quietest one loses its channel: the engine compares their current gains, multiplied by the gain their [attenuation](./attenuation-model.md) gives for their distance to the listener. The distance only counts for spatialized sound objects, changes of less than 10% are ignored, and the shape of the attenuation zone does not matter.

!!! tip
    When a RTPC drives this value, prefer a few steps to a continuous curve. Two sound objects whose priorities keep crossing each other take the channel of each other every time.

The value of this property should match the schema of an [RtpcCompatibleValue] object.

## spatialization

`Spatialization` `default: None`

The `spatialization` property specifies how the sound object will be rendered in the 3D space, by applying effects like sound attenuation and panning:

| ID  | Name                | Description                                                                                                                                                                                                                                    |
| --- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0   | None                | No spatialization is made, sound objects are played at their regular gain.                                                                                                                                                                     |
| 1   | Position            | 2D spatialization. The sound source is spatialized by using only its position (sound attenuation and stereo panning can be applied to it).                                                                                                     |
| 2   | PositionOrientation | 2D spatialization. The sound source is spatialized by using its position and orientation (sound attenuation and stereo panning can be applied to it). This means that the [scope](#scope) of this sound object should be set to `Entity`.      |
| 3   | HRTF                | 3D spatialization. The sound source is spatialized by using its position and orientation, through an [HRIR Sphere](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_h_r_i_r_sphere.md) asset. This means that the [scope](#scope) of this sound object should be set to `Entity`. |

## attenuation

`uint64` `default: 0`

Specifies the ID of the [Attenuation Model](./attenuation-model.md) to use on the sound object. This property takes effect only if the sound is spatialized (the `spatialization` property is set to a value different from `None`). A value of `0` disables sound attenuation, even if the sound is spatialized.

## scope

`Scope` `default: World`

With the `scope` property, you can control how the playback data is shared between each sound instance. The allowed values are:

| ID  | Name   | Description                                                                                                          |
| --- | ------ | -------------------------------------------------------------------------------------------------------------------- |
| 0   | World  | All sound instances will be treated as one object, so they will share the same sound data.                           |
| 1   | Entity | Each sound instance will be treated as one object per entity, and will only share sound data within the same entity. |

With the `Entity` scope, the sound object must be played on an [entity](../integration/managing-game-objects.md#entities), and follows it. Only these sound objects hear the [rooms](../integration/managing-game-objects.md#rooms).

## fader

`string` `required`

The `fader` property can be used to specify the fading animation to apply when the playback starts and stops. Its value should be a string containing the name of the animation. Amplitude comes shipped with a various set of faders:

- `Constant`
- `Ease`
- `EaseIn`
- `EaseInOut`
- `EaseOut`
- `Exponential`
- `Linear`
- `SCurveSmooth`
- `SCurveSharp`

!!! info
    You can create more faders as you wish and register them in the engine as plugins. Refer to the [Custom Fader](../tutorials/custom-fader.md) guide to learn more.

## tags

`string[]` `optional`

A list of names of your choice. The engine does not use them, but the pipeline nodes added by plugins can read them.

[RtpcCompatibleValue]: ./api.md#rtpc-compatible-value
