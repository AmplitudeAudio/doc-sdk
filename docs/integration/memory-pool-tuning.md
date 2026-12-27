---
title: Memory Pool Tuning
description: Configure and monitor Amplitude's pool-based memory allocator for optimal performance.
diataxis: how-to
---

This guide explains how to configure and tune Amplitude's **memory pools** for your game's specific needs. Proper tuning ensures efficient allocation, reduces fragmentation, and helps you stay within platform memory budgets.

## Overview

Amplitude uses a pool-based memory management system. All allocations are tagged with a **pool kind**, allowing the engine to track usage per subsystem and apply platform-specific strategies.

### Memory Pool Kinds

| Pool | Purpose | Typical Usage |
|------|---------|---------------|
| `Engine` | Core engine state | Entities, listeners, channels, buses |
| `Amplimix` | Mixer and pipeline | Audio buffers, layer state, node instances |
| `SoundData` | Sound file data | Decoded audio buffers, streaming chunks |
| `Filtering` | DSP effects | Filter instances, effect state |
| `Codec` | Codecs | Decoder/encoder state, internal buffers |
| `IO` | File system | File handles, read buffers, package data |
| `Default` | Uncategorized | Fallback for untagged allocations |

## Initializing the Memory Manager

The memory manager must be initialized before any other Amplitude subsystem:

```cpp
#include <SparkyStudios/Audio/Amplitude/Core/Memory.h>

int main()
{
    // Initialize with the default allocator
    MemoryManager::Initialize();
}
```

## Using Pool-Aware Allocation

Always use Amplitude's allocation macros when working with the SDK:

```cpp
// Allocate from a specific pool
void* buffer = ampoolmalloc(eMemoryPoolKind_SoundData, 1024);

// Aligned allocation for SIMD
void* aligned = ampoolmalign(eMemoryPoolKind_Amplimix, 4096, 32);

// Reallocate
buffer = ampoolrealloc(eMemoryPoolKind_SoundData, buffer, 2048);

// Free
ampoolfree(eMemoryPoolKind_SoundData, buffer);
```

### C++ Object Construction

Use pool-aware `new` and `delete` macros:

```cpp
// Construct an object in the Engine pool
MyClass* obj = ampoolnew(eMemoryPoolKind_Engine, MyClass, args);

// Destroy it
ampooldelete(eMemoryPoolKind_Engine, MyClass, obj);
```

### Smart Pointers

Amplitude provides pool-aware smart pointers:

```cpp
// Unique pointer
AmUniquePtr<MyClass, eMemoryPoolKind_Engine> ptr = ampoolunique(eMemoryPoolKind_Engine, MyClass, args);

// Shared pointer
AmSharedPtr<MyClass, eMemoryPoolKind_Engine> shared = AmSharedPtr<MyClass, eMemoryPoolKind_Engine>::Make(args);
```

## Memory Statistics

Query memory usage at runtime to monitor pools:

```cpp
for (AmUInt32 i = 0; i < eMemoryPoolKind_COUNT; ++i)
{
    const auto pool = static_cast<eMemoryPoolKind>(i);
    const MemoryPoolStats& poolStats = amMemory->GetStats(pool);

    amLogInfo("Pool %s: maxMemoryUsed=%zu, allocCount=%llu, freeCount=%llu",
        MemoryManager::GetMemoryPoolName(pool).c_str(),
        poolStats.maxMemoryUsed.load(),
        poolStats.allocCount.load(),
        poolStats.freeCount.load());
}
```

### Enabling Statistics

The debug builds of the SDK have the statistics. The release builds don't, unless you build them with the `memory_stats` option:

```bash
xmake f -m release --memory_stats=y
xmake
```

`GetStats()` does not exist when the statistics are disabled. Check `AM_NO_MEMORY_STATS`, which the CMake script and the XMake package of the SDK define for you:

```cpp
#if !defined(AM_NO_MEMORY_STATS)
// ... read the statistics
#endif
```

## Scoped Allocations

Use `ScopedMemoryAllocation` for temporary buffers that should be freed automatically:

```cpp
{
    ScopedMemoryAllocation scoped(eMemoryPoolKind_Amplimix, 4096, __FILE__, __LINE__);
    void* tempBuffer = scoped.Address();

    // Use tempBuffer...

} // Automatically freed when scope ends
```

## Custom Allocators

You can provide a custom `MemoryAllocator` implementation. The engine frees aligned and regular blocks with the same `Free()` method, so the allocator must accept both. This one keeps the size of each block and its original address before the block:

```cpp
class MyAllocator final : public MemoryAllocator
{
    struct Header
    {
        void* block;
        AmSize size;
    };

    static constexpr AmUInt32 kDefaultAlignment = alignof(std::max_align_t);

public:
    AmVoidPtr Malloc(eMemoryPoolKind pool, AmSize size) override
    {
        return Malign(pool, size, kDefaultAlignment);
    }

    AmVoidPtr Malign(eMemoryPoolKind pool, AmSize size, AmUInt32 alignment) override
    {
        alignment = AM_MAX(alignment, kDefaultAlignment);

        void* block = std::malloc(size + sizeof(Header) + alignment);
        if (block == nullptr)
            return nullptr;

        const auto start = reinterpret_cast<std::uintptr_t>(block) + sizeof(Header);
        const auto address = (start + alignment - 1) & ~static_cast<std::uintptr_t>(alignment - 1);

        auto* header = reinterpret_cast<Header*>(address) - 1;
        header->block = block;
        header->size = size;

        return reinterpret_cast<void*>(address);
    }

    AmVoidPtr Realloc(eMemoryPoolKind pool, AmVoidPtr address, AmSize size) override
    {
        return Realign(pool, address, size, kDefaultAlignment);
    }

    AmVoidPtr Realign(eMemoryPoolKind pool, AmVoidPtr address, AmSize size, AmUInt32 alignment) override
    {
        AmVoidPtr result = Malign(pool, size, alignment);

        if (address != nullptr && result != nullptr)
        {
            std::memcpy(result, address, AM_MIN(size, SizeOf(pool, address)));
            Free(pool, address);
        }

        return result;
    }

    void Free(eMemoryPoolKind pool, AmVoidPtr address) override
    {
        if (address != nullptr)
            std::free((static_cast<Header*>(address) - 1)->block);
    }

    AmSize SizeOf(eMemoryPoolKind pool, AmVoidPtr address) override
    {
        return address != nullptr ? (static_cast<Header*>(address) - 1)->size : 0;
    }
};
```

Give it to the memory manager when you initialize it:

```cpp
MemoryManager::Initialize(std::make_unique<MyAllocator>());
```

!!! warning
    Several threads allocate memory at the same time, so your allocator must be thread-safe.

## Performance Tips

| Tip | Impact |
|-----|--------|
| Use `ampoolmalloc` instead of `malloc` | Enables statistics tracking and pool isolation |
| Pre-allocate large buffers | Avoids runtime allocation during gameplay |
| Use `ScopedMemoryAllocation` for temp data | Prevents leaks and reduces manual free calls |
| Use the release build of the SDK | Allocations are not tracked, which makes them faster |
| Align audio buffers to 32 bytes | Enables SIMD optimizations in the mixer |

## Memory Budgets

Amplitude does not enforce memory limits. A custom allocator can count the memory each pool uses, and tell you when it goes above the budget you planned:

```cpp
// In MyAllocator::Malign(), once the block is allocated
if (_used[pool].fetch_add(size) + size > _budget[pool])
    _overBudget[pool] = true; // Report it from your game loop

// In MyAllocator::Free()
_used[pool] -= SizeOf(pool, address);
```

Don't return `nullptr` to enforce a budget: the engine expects its allocations to succeed.

## Next Steps

- Review the [Memory Management API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_memory_manager.md).
- Learn how [memory management](../deep-dive/memory-management.md) works in Amplitude.
