# SausageMan

## Overview

Android native C++ project with a game-specific module tree and JNI support. The repository combines C++ feature modules, class definitions, NDK build metadata, bundled native libraries, supporting data, and a C# source artifact.

## Project behavior

The native UI groups code around role, vehicle, pickup, and miscellaneous components. Role, vehicle, and pickup areas each have separate presentation/list modules and supporting logic. Miscellaneous modules provide camera, hotkey, and about-screen components. The class definitions and IL2CPP helpers provide the shared game-facing types used by these modules.

## Architecture and dependencies

- `SausageManCheat/features/` contains the role, car, pick-item, and misc modules.
- `SausageManCheat/CLASS/` contains game-domain class definitions.
- `jni/` contains the Android native entry point, IL2CPP support, UI/rendering code, and JNI integration.
- `jni/Android.mk` defines the `MEOW` native module, uses C++17, and references ABI-specific static curl, OpenSSL, and Dobby libraries.
- ImGui sources and native helper libraries are tracked under `jni/`; `libs/` contains additional native libraries.

## Repository files

- `build.sh` and `Inject.sh` are project scripts; this README does not define a runtime procedure.
- `item.txt` contains supporting item data.
- `com.GlobalSoFunny.Sausage_23.56.cs` is a large C# source artifact tracked at the repository root.

## Compatibility and status

The repository does not declare a verified NDK toolchain, supported application version, or tested device/ABI matrix. Treat compatibility as unverified until tested against the intended build.