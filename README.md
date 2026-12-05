# OpenWave Clang Toolchain

The official prebuilt LLVM/Clang-based toolchain for **OpenWave OS**.

## Overview

This repository hosts precompiled LLVM toolchains designed for building OpenWave OS, its Linux kernel, system services, native applications, and platform components.

The toolchain is derived from the OpenWave LLVM Project fork, incorporating platform-specific modifications to support OpenWave's native compilation environment and target architecture requirements.

## Components

- **Clang** — C, C++, and Objective-C compiler.
- **LLVM** — Compiler infrastructure and optimization tools.
- **LLD** — LLVM-based linker.
- **LLVM Utilities** — Binary inspection, manipulation, and debugging utilities.
- **Compiler-RT** — Compiler runtime libraries and sanitizer infrastructure.

## Objectives

- Provide a standardized compilation environment across OpenWave.
- Support native and cross-architecture compilation.
- Maintain consistent and reproducible system builds.
- Reduce build preparation time by distributing precompiled toolchains.
- Integrate OpenWave-specific compiler and target platform support.
- Minimize dependencies on host-distributed toolchains.

## Supported Target Architectures

OpenWave targets the following CPU architectures:

| Architecture | Target triple |
|---|---|
| x86-64 | `x86_64-unknown-openwave` |
| ARM64 (coming soon) | `aarch64-unknown-openwave` |

Prebuilt availability and architecture support may vary between releases.

## Versioning

Toolchain releases follow their corresponding upstream LLVM version, with additional OpenWave-specific revisions where necessary.

Each release is intended to provide a consistent compiler environment for OpenWave platform development.

## Source Code

The source code and platform-specific LLVM modifications are maintained separately:

- [OpenWave LLVM Project](https://github.com/OpenWavePhone/llvm-project)
- [Upstream LLVM Project](https://github.com/llvm/llvm-project)

This repository is dedicated to the distribution of prebuilt toolchain binaries rather than compiler source code.


## License

LLVM and its associated components are primarily licensed under the Apache License 2.0 with LLVM Exceptions. Individual bundled components may be subject to additional licensing terms.

---

**OpenWave Project — Platform Engineering and Toolchain Infrastructure.**
