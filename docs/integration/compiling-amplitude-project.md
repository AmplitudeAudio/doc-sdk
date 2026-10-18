---
title: Compiling Amplitude Projects
description: Before using the engine, you need to compile your Amplitude project into binaries.
diataxis: how-to
---

!!! note
    You will need to have an Amplitude project to follow these instructions. `am project init` scaffolds one for you — see the [`am` CLI reference](../reference/am-cli.md) — or read the [project setup](../project/project-architecture.md) documentation to create one by hand. You can also get one of the [sample projects](https://github.com/AmplitudeAudio/sdk/tree/develop/samples) provided in the GitHub repository.

As explained in the [project architecture](../project/project-architecture.md) documentation, an Amplitude project is mainly based on JSON files. Before the engine can load them, they need to be compiled into binaries — the `.ambank`, `.ampipeline`, and other files the rest of this documentation refers to.

## Building a project

From the project's root directory, run:

```bash
am project build
```

This validates every asset in the project, then compiles them into binaries, in the project's build directory by default. Validation runs first regardless — pass `--fail-fast` to stop at the first error instead of collecting every validation failure before compiling.

| Flag | Description |
|------|-------------|
| `-o`, `--output <dir>` | Build into `<dir>` instead of the project's default build directory. |
| `--clean` | Remove existing build output before generating new files. |
| `--fail-fast` | Stop on the first validation error instead of continuing. |

`am project build` reads the FlatBuffers schemas it needs straight from the SDK — set [`AM_SDK_PATH`](../getting-started/installation.md#install-the-sdk) to your SDK installation, and no separate `flatc` install is required.

To check a project without building it, use `am project validate`; see the [`am` CLI reference](../reference/am-cli.md#am-project) for its options.
