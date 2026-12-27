---
title: Switch Container
description: A switch container is a special container sound object that automatically plays or schedules sounds when a specific switch changes its state.
diataxis: reference
---

A switch container is a special container sound object that automatically plays or schedules sounds when a specific [Switch] changes its state.

!!! info
    The flatbuffers schema of this file can be found [here](https://github.com/AmplitudeAudio/sdk/blob/main/schemas/switch_container_definition.fbs).

Apart from the common properties of [sound object](./sound-object.md) assets, a switch container asset contains the following properties:

## switch_group

`uint64` `required`

Provides the ID of the [Switch] object to listen for changes in this switch container. This value cannot be changed at runtime.

## default_switch_state

`uint64` `required`

The initial state of the switch. This value should be one of the available states you defined in the [Switch] object.

## update_behavior

`SwitchContainerUpdateBehavior` `required`

With this property you can specify the behavior of the switch container when the tracked [Switch] object changes its state. The accepted values are:

| ID             | Description                                                                                                                                                                                                                                                                                                                                    |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| UpdateOnPlay   | The switch container will update the sounds on the next play request after the tracked switch has changed its state.                                                                                                                                                                                                                           |
| UpdateOnChange | The switch container will update the sounds at the time the tracked switch has changed its state. That means if a sound from the container was already playing, it will be stopped and sounds registered for the new state will be played. If the currently playing sound was registered for the old and new states, it will continue playing. |

A switch container stops when the last sound of the current state ends. With `UpdateOnChange`, a switch container can also have no sound for some states: it stays silent in these states, and plays again when the switch leaves them. It keeps its channel meanwhile: stop the ones you no longer need.

## entries

`SwitchContainerEntry[]` `required`

The `entries` property is an array of items (sound objects) you want to register in this switch container. Each entry is an object with the following properties:

### object

`uint64` `required`

The ID of a sound object ([Sound] or [Collection]).

### switch_states

`uint64[]` `required`

The list of states where this entry is assigned. That means the sound object of this entry will play only when one of the assigned states will be active.

### continue_between_states

`bool` `required`

Defines whether the sound object should continue playing when the switch state changes, and both new and old states are assigned to this entry.

- If `true`, the sound object will continue to play when the state will change.
- If `false`, the sound object will stop and start over after the switch has changed its state.

### fade_in

`FadeTransitionSettings` `required`

The fade transition to apply on the sound object when one of the assigned states becomes active. It takes as value a [FadeTransitionSettings] object.

### fade_out

`FadeTransitionSettings` `required`

The fade transition to apply on the sound object when all the assigned states become inactive. It takes as value a [FadeTransitionSettings] object.

!!! note
    `fade_in` and `fade_out` apply when the switch changes its state while the switch container plays, with the `UpdateOnChange` [`update_behavior`](#update_behavior) only. Each sound object follows the `duration` and the `fader` of its own entry. The sound objects of the state in which the switch container starts playing start without a fade. The [`fader`](./sound-object.md#fader) of the switch container is used when you pause, resume or stop it with a fade.

### gain

`RtpcCompatibleValue` `required`

A custom `gain` to apply on the sound object of this entry. The value should match the schema of an [RtpcCompatibleValue](./api.md#rtpc-compatible-value) object.

### pitch

`RtpcCompatibleValue` `optional`

A custom `pitch` multiplier to apply on the sound object of this entry. The value should match the schema of an [RtpcCompatibleValue](./api.md#rtpc-compatible-value) object.

## Example

```json {title="footsteps.json"}
{
  "id": 200,
  "name": "footsteps",
  "priority": {
    "kind": "Static",
    "value": 1.0
  },
  "gain": {
    "kind": "Static",
    "value": 0.0625
  },
  "bus": 2,
  "spatialization": "Position",
  "attenuation": 1,
  "scope": "Entity",
  "fader": "Linear",
  "update_behavior": "UpdateOnChange",
  "switch_group": 1,
  "default_switch_state": 4,
  "entries": [
  {
    "object": 1003,
    "continue_between_states": false,
    "fade_in": {
      "duration": 1000,
      "fader": "Linear"
    },
    "fade_out": {
      "duration": 1000,
      "fader": "Linear"
    },
    "gain": {
      "kind": "Static",
      "value": 1.0
    },
    "switch_states": [
    4
    ]
  },
  {
    "object": 1004,
    "continue_between_states": false,
    "fade_in": {
      "duration": 1000,
      "fader": "Linear"
    },
    "fade_out": {
      "duration": 1000,
      "fader": "Linear"
    },
    "gain": {
      "kind": "Static",
      "value": 1.0
    },
    "switch_states": [
    5
    ]
  },
  {
    "object": 1005,
    "continue_between_states": false,
    "fade_in": {
      "duration": 1000,
      "fader": "Linear"
    },
    "fade_out": {
      "duration": 1000,
      "fader": "Linear"
    },
    "gain": {
      "kind": "Static",
      "value": 1.0
    },
    "switch_states": [
    3
    ]
  }
  ]
}
```

[Sound]: ./sound.md
[Collection]: ./collection.md
[Switch]: ./switch.md
[FadeTransitionSettings]: ./api.md#fade-transition-settings
