---
title: Memory Management
description: Understand how Amplitude manages memory with pools, aligned allocations, and leak detection.
diataxis: explanation
---

Amplitude includes a custom memory management system designed for predictable performance, debugging, and integration with game engine memory budgets. This document explains how it works and how to use it effectively.

## Why Custom Memory Management?

Standard `malloc`/`free` have several drawbacks for game audio:

- **Unpredictable allocation times**: General-purpose allocators can stall during defragmentation.
- **No usage tracking**: It's hard to know how much memory audio is using.
- **Platform differences**: Console platforms often require custom allocators.
- **Alignment requirements**: SIMD operations need specifically aligned buffers.

Amplitude's memory system addresses these issues with pool-based allocation, alignment support, and optional leak tracking.

## Memory Pools

All allocations are categorized into one of seven pools:

| Pool | Purpose | Typical Lifetime |
|------|---------|------------------|
| `Engine` | Core engine state | Application lifetime |
| `Amplimix` | Mixer buffers and state | Per-frame |
| `SoundData` | Decoded audio data | Sound duration |
| `Filtering` | DSP effect instances | Sound duration |
| `Codec` | Codec internal buffers | File operation |
| `IO` | File system buffers | File operation |
| `Default` | Uncategorized | Varies |

Separating allocations by pool allows:

- **Accurate statistics**: See exactly which subsystem uses memory.
- **Targeted optimization**: Optimize the allocator per pool.
- **Budgets**: A [custom allocator](#default-allocator) can limit the memory of each subsystem.

## Allocation Macros

Amplitude provides macros that wrap the memory manager:

```cpp
// Raw allocation
void* buffer = ampoolmalloc(eMemoryPoolKind_SoundData, 4096);
ampoolfree(eMemoryPoolKind_SoundData, buffer);

// Aligned allocation (for SIMD)
void* aligned = ampoolmalign(eMemoryPoolKind_Amplimix, 4096, 32);
ampoolfree(eMemoryPoolKind_Amplimix, aligned);

// C++ object construction
MyClass* obj = ampoolnew(eMemoryPoolKind_Engine, MyClass, args);
ampooldelete(eMemoryPoolKind_Engine, MyClass, obj);
```

### Smart Pointers

Pool-aware smart pointers ensure correct deallocation:

```cpp
// Unique pointer
AmUniquePtr<MyClass, eMemoryPoolKind_Engine> ptr =
    ampoolunique(eMemoryPoolKind_Engine, MyClass, args);

// Shared pointer
AmSharedPtr<MyClass, eMemoryPoolKind_Engine> shared =
    AmSharedPtr<MyClass, eMemoryPoolKind_Engine>::Make(args);
```

## Default Allocator

The default allocator (`DefaultMemoryAllocator`) serves the small blocks (up to 64 bytes) from buckets, and the larger ones from the system. It is suitable for most desktop and mobile use cases.

You can replace it with a custom allocator:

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

MemoryManager::Initialize(std::make_unique<MyAllocator>());
```

The [Memory Tuning Guide](../integration/memory-pool-tuning.md#custom-allocators) has a complete example.

## Leak Detection

The debug builds of the SDK track every allocation with its file and line number:

```cpp
// This allocation is tracked
void* buffer = ampoolmalloc(eMemoryPoolKind_Engine, 1024);
// File: MyGame.cpp, Line: 42
```

Before deinitializing the memory manager, ask it for the allocations which remain:

```cpp
#if !defined(AM_NO_MEMORY_STATS)
amLogInfo("%s", amMemory->InspectMemoryLeaks().c_str());
#endif

MemoryManager::Deinitialize();
```

The release builds don't track memory, to stay fast. To get the statistics of each pool there, build the SDK with the `memory_stats` option. The allocations are then counted, but not tracked one by one.

!!! warning
    The `AM_NO_MEMORY_STATS` and `AM_NO_MEMORY_TRACKING` definitions must have the same value in your game and in the SDK it links to. The [CMake](../integration/cmake-setup.md) script and the [XMake](../integration/xmake-setup.md) package set them for you: don't define them yourself.

## Scoped Allocations

For temporary buffers, use `ScopedMemoryAllocation`:

```cpp
{
    ScopedMemoryAllocation scoped(eMemoryPoolKind_Amplimix, 4096, __FILE__, __LINE__);
    void* temp = scoped.Address();

    // Process audio...

} // Automatically freed here
```

This prevents leaks and reduces manual `free` calls.

## Alignment

SIMD operations (SSE, AVX, NEON) require aligned memory. Amplitude's `AmAlignedReal32Buffer` uses `ammalign` internally:

```cpp
AmAlignedReal32Buffer buffer;
buffer.Resize(1024); // Allocates 1024 floats, aligned for SIMD

// Safe for SIMD
ProcessSIMD(buffer.GetBuffer(), 1024);
```

Always align audio buffers to at least 16 bytes (32 bytes for AVX).

## Best Practices

- **Always use pool macros**: Never use raw `malloc`/`free` for Amplitude-related allocations.
- **Choose the right pool**: This makes debugging and optimization much easier.
- **Use scoped allocations for temporaries**: Prevents leaks and simplifies code.
- **Check stats in development**: Monitor pool usage to catch unexpected growth.

## Next Steps

- Review the [Memory Tuning Guide](../integration/memory-pool-tuning.md).
- Explore the [MemoryManager API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_memory_manager.md).
