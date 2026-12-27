---
title: Installation
description: Step by step process to install Amplitude in your machine and make the SDK available for your projects.
diataxis: how-to
---

Follow these steps to install Amplitude Audio SDK from official releases or by building from sources.

## Download from releases

Download the archive of your platform from the [GitHub releases](https://github.com/AmplitudeAudio/sdk/releases), and extract it anywhere on your machine. Then follow the [last step](#install-the-sdk).

## Use the xmake package

Projects built with [xmake](https://xmake.io) don't need to install the SDK. xmake downloads and builds it from the Amplitude package repository:

```lua
add_repositories("amplitude-audio https://github.com/AmplitudeAudio/repo-xmake.git")
add_requires("amplitudeaudiosdk", { configs = { shared = true } })

target("game")
  set_kind("binary")
  set_languages("c++20")
  add_files("src/*.cpp")
  add_packages("amplitudeaudiosdk")
```

Read the [XMake Setup](../integration/xmake-setup.md) guide to learn more.

The official plugins are available as `amplitude-plugin-flac`, `amplitude-plugin-vorbis`, and `amplitude-plugin-libsamplerate`. Use the same `shared` value for the SDK and its plugins. The libraries are static when you do not set it.

!!! note
    On Windows, the SDK uses the `MD` runtime. Add `set_runtimes("MD")` to your project, and `runtimes = "MD"` to the `configs` of the package, even in debug mode.

## Nightly builds

You have access to nightly builds through [GitHub Actions](https://github.com/AmplitudeAudio/sdk/actions/workflows/build.yml?query=branch%3Adevelop++). The nightly builds are intended for development only and are not recommended for production environments.

## Build from sources

!!! warning Caution
    If you are facing issues during installation, we encourage you to [join our Discord server](https://discord.gg/QR2uBpzJ5f) and ask for support.

To build Amplitude from sources, you will need:

- [XMake](https://xmake.io) 3.0.4 or later - The cross-platform build system used by the SDK. It also downloads and builds the libraries on which Amplitude depends, including the [flatc](https://google.github.io/flatbuffers/) compiler.
- A C++20 compiler.

If you compile your Amplitude projects with a separate installation of `flatc`, install the version 26.12.11, the one the SDK requires. If XMake does not find that version, update its package list with `xmake repo -u`.

Once you have installed them you can clone the repository from GitHub using `git`, and build the SDK:

```bash
git clone https://github.com/AmplitudeAudio/sdk.git
cd sdk
xmake f -m release
xmake build
```

Use `-m debug` instead of `-m release` to get the debug libraries, whose names have the `_d` suffix.

??? note "Build with samples"
    You can optionally build the SDK with the provided samples, by adding `--build_samples=y` to the `xmake f` command. The samples depend on `SDL2`, which will be automatically fetched by xmake for you.

And then deploy it with:

```bash
xmake install -o sdk
```

This installs the SDK in the `sdk` directory. You can install the release and the debug builds in the same directory.

## Install the SDK

Once you have a copy of the SDK, to install it you just need to add a `AM_SDK_PATH` environment variable in your system, that points to the path of the `sdk` directory you have extracted or installed.

!!! info
    By installing the SDK through [Amplitude Studio](https://studio.amplitudeaudiosdk.com), the environment variable will be automatically set.

That's it! You can now use Amplitude Audio SDK in your projects!
