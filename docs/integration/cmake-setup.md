---
title: CMake Setup
description: Amplitude provides scripts to quickly be integrated in any CMake-based projects.
diataxis: how-to
---

!!! note
    Make sure you followed the [installation instructions](../getting-started/installation.md) first before continuing this setup. If you encounter problems, please ask for support in our [Discord server](https://discord.gg/QR2uBpzJ5f).

After the SDK has been successfully installed, it can be used into any CMake-based projects. You should make sure the `AM_SDK_PATH` environment variable is set before configuring your project. If not, you can manually set it as a CMake variable using the CLI:

```bash
cmake -DAM_SDK_PATH=/path/to/amplitude/sdk -S /path/to/sources -B /path/to/build
```

Or directly in your `CMakeLists.txt` file:

```cmake
set(AM_SDK_PATH "/path/to/amplitude/sdk" CACHE PATH "The path to Amplitude Audio SDK libraries.")
```

After the `AM_SDK_PATH` variable is set, you should add the path to CMake scripts provided by the SDK to the current `CMAKE_MODULE_PATH` variable. For example:

```cmake
# If using the environment variable
list(APPEND CMAKE_MODULE_PATH "$ENV{AM_SDK_PATH}/cmake")

# If using the CMake variable
list(APPEND CMAKE_MODULE_PATH "${AM_SDK_PATH}/cmake")
```

This will make available the `FindAmplitudeAudioSDK.cmake`, the `DetectPlatform.cmake`, and the `DetectAmplitudeVersion.cmake` scripts.

!!! note
    The `DetectAmplitudeVersion.cmake` script can be used to detect the version of the Amplitude Audio SDK libraries. It sets the `AM_SDK_VERSION` variable to the version number (as a string value, e.g. `"1.0.0"`).

The `DetectPlatform` script initializes the CMake variables Amplitude uses to detect the target platform, and to enable platform-specific features. `FindAmplitudeAudioSDK.cmake` includes it for you. Include it yourself with `include(DetectPlatform)` only if you need these variables before. You may also make use of them to customize the build process. The generated variables are:

- `AM_PLATFORM_WIN`
- `AM_PLATFORM_LINUX`
- `AM_PLATFORM_APPLE`
- `AM_PLATFORM_MACOS`
- `AM_PLATFORM_IOS`
- `AM_PLATFORM_ANDROID`
- `AM_PLATFORM_UNIX`
- `AM_PLATFORM_EMSCRIPTEN`
- `AM_COMPILER_CLANG`
- `AM_COMPILER_GCC`
- `AM_COMPILER_MSVC`
- `AM_ARCH_X86`
- `AM_ARCH_X86_64`
- `AM_ARCH_ARM_64`
- `AM_ARCH_ARM_V7`
- `AM_ARCH_ARM`

Call the `find_package` CMake function to make the SDK libraries available to your project:

```cmake
find_package(AmplitudeAudioSDK REQUIRED)
```

The script detects the platform you build for. If you want to set the platform yourself, you can use the `AM_SDK_PLATFORM` CMake variable with the following values:

- `x64-windows`
- `x86_64-linux`
- `x86_64-macosx`, `arm64-macosx`
- `arm64-iphoneos`
- `arm64-v8a-android`, `armeabi-v7a-android`, `x86_64-android`, `x86-android`

These are the names of the directories in the `lib` directory of the SDK.

!!! warning
    If defined, the `AM_SDK_PLATFORM` variable should be set before calling the CMake `find_package` function.

!!! info
    You need to make sure your SDK installation has the libraries for the requested platform.

After the call to `find_package`, 2 libraries will be available:

- `SparkyStudios::Audio::Amplitude::SDK::Shared`: Amplitude Audio SDK as a shared library. Link to this library if you intend to load plugins at runtime, or you don't want static linking.
- `SparkyStudios::Audio::Amplitude::SDK::Static`: Amplitude Audio SDK as a static library. Linking to this library will make your project unable to load plugins at runtime, but you can still use [static plugins](./initializing-the-engine.md#static-plugins). You also have to link the libraries on which Amplitude depends: `lz4`, `dylib` (except on iOS and Android), and the system libraries of your platform.

!!! note
    On Windows, the SDK is built with the release C runtime (`/MD`) in every configuration. Your project must use the same one:

    ```cmake
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreadedDLL")
    ```

You just have to pick the one which suits the best to your needs and link your project with it:

```cmake
# Shared library
target_link_libraries(my_project
    PRIVATE SparkyStudios::Audio::Amplitude::SDK::Shared
)

# Static library
target_link_libraries(my_project
    PRIVATE SparkyStudios::Audio::Amplitude::SDK::Static
)
```

Now you can use the SDK in your project!
