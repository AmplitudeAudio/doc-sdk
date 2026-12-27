---
title: Custom Fader
description: Learn how to extend the Engine by implementing a custom Fader for volume and parameter transitions.
diataxis: tutorial
---

This tutorial walks you through creating a custom fader for the Amplitude engine. You will build a **Bounce Fader** — a fade curve that overshoots the target and settles back, like a bouncing ball — and learn how to register it so sound objects and buses can use it for smooth transitions.

## Architecture Overview

In Amplitude, a **Fader** defines a transition curve used to move a value (such as volume or gain) from one point to another over time. To create a custom fader, you need two classes:

1. **Fader** — Defines the fader name and the control points of its transition curve.
2. **FaderInstance** — Holds the runtime state and evaluates the curve at a given time.

```mermaid
classDiagram
    class Fader {
        +CreateInstance() shared_ptr~FaderInstance~
        +GetControlPoints() BezierCurveControlPoints
    }

    class FaderInstance {
        +Set(from, to, duration)
        +Start(time)
        +GetFromTime(time) AmReal64
        +GetFromPercentage(t) AmReal64
    }

    Fader --> FaderInstance : creates
```

Amplitude uses a fast one-dimensional cubic Bézier curve evaluator for all faders. The curve's first and last control points are fixed at `(0, 0)` and `(1, 1)`. You only need to define the two middle control points to shape the curve.

## Step 1: Define the Fader Classes

Create a header file for your custom fader:

```cpp
// BounceFader.h

#pragma once

#include <SparkyStudios/Audio/Amplitude/Amplitude.h>

using namespace SparkyStudios::Audio::Amplitude;

// The curve goes 10% above the target after a bit more than half of the duration,
// then settles back to it.
constexpr BezierCurveControlPoints gBounceFaderCurveControlPoints = {
    0.34f, 1.56f, // First control point: y above 1 makes the curve overshoot
    0.64f, 1.00f  // Second control point: settles smoothly on the target
};

class BounceFaderInstance final : public FaderInstance
{
public:
    BounceFaderInstance()
    {
        // Initialize the transition curve with our custom control points
        m_curve = Transition(gBounceFaderCurveControlPoints);
    }
};

class BounceFader final : public Fader
{
public:
    BounceFader()
        : Fader("Bounce")
    {}

    std::shared_ptr<FaderInstance> CreateInstance() override
    {
        return ampoolshared(eMemoryPoolKind_Engine, BounceFaderInstance);
    }

    [[nodiscard]] BezierCurveControlPoints GetControlPoints() const override
    {
        return gBounceFaderCurveControlPoints;
    }
};
```

## Step 2: Register the Fader

Before initializing the engine, register your fader:

```cpp
#include "BounceFader.h"

int main(int argc, char* argv[])
{
    // ... initialize memory manager, file system, etc.

    // Register built-in extensions
    Engine::RegisterDefaultExtensions();

    // Register the custom fader
    Fader::Register(std::make_shared<BounceFader>());

    // Now initialize the engine
    amEngine->Initialize(AM_OS_STRING("pc.config.amconfig"));
}
```

!!! tip "Registration order"
    Faders must be registered **before** `amEngine->Initialize()` is called. Once the engine is initialized, the fader registry is locked.

## Step 3: Use the Fader in a Project Asset

Create a sound object or bus asset that references your custom fader. This is an excerpt of a [sound](../project/sound.md):

```json
{
  "id": 10,
  "name": "explosion",
  "path": "sounds/explosion.wav",
  "fader": "Bounce",
  "gain": {
    "kind": "Static",
    "value": 1.0
  }
}
```

Or assign it to a bus for ducking transitions, in the [buses file](../project/buses-config.md):

```json
{
  "buses": [
    {
      "id": 1,
      "name": "master",
      "gain": 1.0,
      "fader": "Linear",
      "child_buses": [2, 3]
    },
    {
      "id": 2,
      "name": "sfx",
      "gain": 1.0,
      "fader": "Linear",
      "duck_buses": [
        {
          "id": 3,
          "target_gain": 0.3,
          "fade_in": {
            "duration": 200,
            "fader": "Bounce"
          },
          "fade_out": {
            "duration": 500,
            "fader": "Bounce"
          }
        }
      ]
    },
    {
      "id": 3,
      "name": "voices",
      "gain": 1.0,
      "fader": "Linear"
    }
  ]
}
```

When the engine applies the fader, it will use your custom bounce curve instead of a linear or ease transition.

!!! warning
    A curve which goes past its target suits a transition between two audible gains, like ducking. When it fades a sound out, the gain goes below `0` before the end: the sound comes back for a moment, with its phase inverted.

## Understanding Bézier Curves

Amplitude faders are powered by cubic Bézier curves with fixed endpoints:

```
(0, 0)  ← fixed start
   ╲
    ╲  P1 = (x1, y1)  ← your first control point
     ╲
      ╲
       ╲  P2 = (x2, y2)  ← your second control point
        ╲
         ● (1, 1)  ← fixed end
```

The `y` coordinate of each control point determines the output value at that point in time. A value well above `1.0` makes the curve go past the target before it comes back. A value below `0.0` makes it start in the opposite direction.

### Built-in Fader Curves

Amplitude ships with several built-in faders. You can use their control points as a reference:

| Fader | Control Points `(x1, y1, x2, y2)` | Description |
|-------|-----------------------------------|-------------|
| **Constant** | `(0, 0, 0, 0)` | Stays at the start value, then jumps to the end value once the duration has elapsed. |
| **Linear** | `(0, 0, 1, 1)` | Straight line from start to end. |
| **Ease** | `(0.25, 0.1, 0.25, 1.0)` | Smooth start and end (default CSS ease). |
| **EaseIn** | `(0.42, 0, 1.0, 1.0)` | Slow start, fast end. |
| **EaseOut** | `(0, 0, 0.58, 1.0)` | Fast start, slow end. |
| **EaseInOut** | `(0.42, 0, 0.58, 1.0)` | Slow start and end, fast middle. |
| **Exponential** | `(1.0, 0, 1.0, 1.0)` | Very slow start, sharp end. |
| **SCurveSmooth** | `(0.64, 0, 0.36, 1.0)` | S-shaped curve. |
| **SCurveSharp** | `(0.9, 0, 0.1, 1.0)` | S-shaped curve, with a steeper middle. |

## When to Use Custom Faders

Custom faders are useful when you want audio transitions to match your game's feel:

- **Overshoot faders**: Great for cartoon-style impacts or bouncy UI sounds.
- **Slow-attack faders**: Perfect for ambient music crossfades.
- **Stepped faders**: Simulate discrete volume steps for retro aesthetics. Override `GetFromPercentage()` in your `FaderInstance`, as a Bézier curve has no steps. The audio thread calls it too: do not lock, allocate memory or log there.
- **Asymmetric faders**: Fast attack, slow release for reverb tails.

## Runtime Behavior

The engine creates a `FaderInstance` from the registered `Fader` for each object which needs one, and gives it the values to go between with `Set()`. Then, it depends on the transition:

| Transition | Method | Called by |
|------------|--------|-----------|
| Fade of a sound (play, pause, resume, stop, state of a switch container) | `GetFromPercentage()` | The audio thread |
| Ducking of a bus | `GetFromPercentage()` | The game thread, in `AdvanceFrame()` |
| Gain of a bus, value of an RTPC | `Start()`, then `GetFromTime()` with a time in milliseconds | The game thread, in `AdvanceFrame()` |
| Part of a curve (attenuation, RTPC, obstruction, occlusion) | `GetFromPercentage()` | The thread which reads the curve |

Buses and RTPCs keep their instances, and use them again for the next transitions.

## Next Steps

- Learn how to write [custom effects](custom-effect.md) to process audio with DSP.
- Explore the [Fader API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_fader.md) for the full interface.
- Experiment with the [Bézier curve visualizer](https://cubic-bezier.com/) to design your own curves.
