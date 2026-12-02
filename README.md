# SausageMan

## Overview

Android native C++ project with a game-specific module tree and JNI support. The repository combines C++ feature modules, class definitions, NDK build metadata, bundled native libraries, supporting data, and a C# source artifact.

## Feature areas

- `features/role/` contains role-related modules, split into presentation, list, and supporting logic files.
- `features/car/` contains vehicle-related presentation and list modules.
- `features/pickitem/` contains pickup-related presentation, list, and supporting logic modules.
- `features/misc/` contains camera, hotkey, and about-screen components.
- `CLASS/` holds game-domain class definitions used across these modules.

## Native architecture

- `jni/` contains the Android native entry point, IL2CPP support, UI/rendering code, and JNI integration.
- `jni/Android.mk` defines the `MEOW` native module, uses C++17, and references ABI-specific static curl, OpenSSL, and Dobby libraries.
- ImGui sources and native helper libraries are tracked under `jni/`.
- `libs/` contains additional native libraries.

## Repository files

- `build.sh` and `Inject.sh` are project scripts; this README does not define a verified runtime procedure.
- `item.txt` contains supporting item data.
- `com.GlobalSoFunny.Sausage_23.56.cs` is a large C# source artifact tracked at the repository root.

## Compatibility

The repository does not declare a verified NDK toolchain, supported application version, or tested device/ABI matrix. Treat compatibility as unverified until tested against the intended build.