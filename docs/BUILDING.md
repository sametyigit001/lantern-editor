# Building the engine and editor

## Requirements

- Windows x64 with a GPU and driver supporting OpenGL 3.3 or later.
- Visual Studio 2022 with **Desktop development with C++** and **.NET desktop development** installed. Include the MSVC v143 x64 build tools and a Windows SDK.
- The **.NET 8 SDK**. The editor targets `net8.0-windows`.
- CMake 3.24 or later if building Assimp from source or using the CMake alternative below.

GLAD, GLM, and stb_image are already included. Assimp headers and libraries must be supplied separately. The steps below use Release builds for the engine and its dependencies.

## Manual setup with Visual Studio

### 1. Get the project

Clone the repository or download and extract its source archive. Open [refactored_engine_code.sln](../refactored_engine_code.sln) in Visual Studio 2022. The solution contains two projects:

| Project | Produces |
| --- | --- |
| `refactored_engine_code` | The native engine DLL |
| `rendererUI` | The WPF editor executable |

Select **Release** and **x64** in the solution toolbar. Start with these configurations; `UI-debug` and `release2` are existing development configurations with different settings.

### 2. Prepare Assimp

Use an Assimp build made with **Visual Studio 2022 / v143, x64, Release, and the dynamic C runtime (`/MD`)**. Headers and libraries must come from the same Assimp version. If you already have a matching static build, continue to step 3.

To build it yourself:

1. Download a release source archive from the [official Assimp repository](https://github.com/assimp/assimp), or clone it into a separate folder.
2. Open **CMake GUI**. Set the source directory to that Assimp folder and the build directory to a new folder, such as `assimp/build`.
3. Click **Configure**, choose **Visual Studio 17 2022**, and select **x64** as the platform.
4. Set the options below, then configure again until configuration completes.
5. Click **Generate**, then **Open Project**. In the generated solution, select **Release / x64** and build **ALL_BUILD**.
6. Build the **INSTALL** target in that same configuration to collect the headers and libraries under your chosen install prefix.

| Assimp CMake option | Value |
| --- | --- |
| `BUILD_SHARED_LIBS` | `OFF` |
| `USE_STATIC_CRT` | `OFF` |
| `ASSIMP_BUILD_ZLIB` | `ON` |
| `ASSIMP_BUILD_TESTS` | `OFF` |
| `ASSIMP_BUILD_ASSIMP_TOOLS` | `OFF` |
| `ASSIMP_BUILD_ASSIMP_VIEW` | `OFF` |
| `ASSIMP_BUILD_SAMPLES` | `OFF` |
| `ASSIMP_BUILD_DRACO` | `OFF` |
| `ASSIMP_INSTALL` | `ON` |
| `CMAKE_INSTALL_PREFIX` | A writable folder, such as `C:/dev/assimp-install` |

These options produce static Assimp/zlib libraries while using the dynamic MSVC runtime. The [Assimp build guide](https://github.com/assimp/assimp/blob/master/Build.md#cmake-build-options) describes the available switches.

### 3. Place the dependency files

Create `dependencies/libs` if needed. Copy the installed `include/assimp` folder into `dependencies/include/assimp`. Use the installed headers so generated headers such as `config.h` are included.

Copy the Release Assimp and zlib libraries into `dependencies/libs`. Search the Assimp build/install folders for `assimp-vc143-mt.lib` and `zlibstatic.lib`; zlib may remain in the build tree instead of the install directory.

The resulting layout should include:

```text
dependencies/
   include/
     assimp/
       Importer.hpp
       scene.h
       config.h
       ...
     glad/               Already included
     KHR/                Already included
     glm/                Already included
     STB/                Already included
   libs/
     assimp-vc143-mt.lib
     zlibstatic.lib
```

If your Assimp release produces different library names, update the linker entries in the next step to use those exact names. Do not rename an incompatible library to make it match. No GLFW library is needed for the current WPF/WGL application.

### 4. Check the native project settings

Right-click **refactored_engine_code → Properties**, with **Release / x64** selected. The checked-in project already supplies the following values; use this table if configuring a fresh project or resolving a local path issue. Keep inherited values when editing list properties.

| Property | Value |
| --- | --- |
| General → Configuration Type | Dynamic Library (`.dll`) |
| General → Platform Toolset | Visual Studio 2022 (`v143`) |
| C/C++ → Language → C++ Language Standard | ISO C++17 |
| C/C++ → General → Additional Include Directories | `$(ProjectDir)src;$(ProjectDir)dependencies\include` |
| C/C++ → Code Generation → Runtime Library | Multi-threaded DLL (`/MD`) |
| C/C++ → Language → OpenMP Support | Yes (`/openmp`) |
| Linker → General → Additional Library Directories | `$(ProjectDir)dependencies\libs` |
| Linker → Input → Additional Dependencies | `opengl32.lib;assimp-vc143-mt.lib;zlibstatic.lib;gdi32.lib;user32.lib` |

The Windows SDK supplies the OpenGL, GDI, and User32 import libraries. The engine project already compiles GLAD; no additional GLAD library is required.

### 5. Build the engine and editor

1. Right-click **refactored_engine_code → Build**. The standard solution output is `x64/Release/refactored_engine_code.dll`; check the Build Output window for the actual path if you changed output settings.
2. Right-click **rendererUI → Set as Startup Project**.
3. Right-click **rendererUI → Build**. Under the checked-in solution mapping, its executable is `editor/bin/Release/net8.0-windows/rendererUI.exe`.
4. Confirm that `refactored_engine_code.dll` is beside that executable. The native project's Release post-build event copies it there. If you changed configurations or output paths, copy the newly built DLL into the editor's actual output folder manually.
5. Press **F5**, or run `rendererUI.exe` from that folder.

The solution maps `rendererUI` to **Any CPU**, but its project explicitly sets `PlatformTarget` to **x64**. The editor process and native DLL must both remain x64. Building the editor directly with `Platform=x64` instead produces an extra `x64` directory in its output path.

With the static Assimp/zlib setup above, those libraries are linked into the engine DLL. If you choose a shared Assimp build instead, its DLL and any dependent DLLs must also sit beside `rendererUI.exe`.

Keep the source checkout available: shader loading currently derives its paths from the compiled source location. Import a model through the editor after launch; no source-level model path is needed.

### Debug builds

The native Debug configuration uses `/MDd`, while Release uses `/MD`. For a full Debug build, build Assimp and zlib in Debug too, point the engine's **Debug** linker settings at those libraries, and use their actual filenames (often with a debug suffix). Keep the configurations' libraries in separate folders. Debug and Release libraries are not interchangeable.

## Shorter alternative: CMake and vcpkg

This path configures dependencies and builds both projects without manually copying headers and libraries. It uses the [vcpkg manifest](../vcpkg.json) to install Assimp.

If you do not already have vcpkg, clone it into a separate tools directory and bootstrap it on Windows:

```powershell
git clone https://github.com/microsoft/vcpkg.git C:/dev/vcpkg
& C:/dev/vcpkg/bootstrap-vcpkg.bat
```

From this project's root, configure, build, and launch:

```powershell
cmake --preset x64-release -DCMAKE_TOOLCHAIN_FILE="C:/dev/vcpkg/scripts/buildsystems/vcpkg.cmake" -DVCPKG_TARGET_TRIPLET=x64-windows
cmake --build --preset x64-release --target editor
& ".\editor\bin\x64\Release\net8.0-windows\rendererUI.exe"
```

Replace `C:/dev/vcpkg` with your own path. The `editor` target builds the native DLL and WPF application and copies the native runtime dependencies into the editor output folder. It explicitly builds the editor with `Platform=x64`, which explains the different output path from the manual solution build.

After configuration, the build itself is one command:

```powershell
cmake --build --preset x64-release --target editor
```

For Debug, configure with `x64-debug`, build with that same preset, and launch from the corresponding `Debug` directory. Use `--target refactored_engine_code` to build only the native DLL. If the `editor` target is missing, make sure `dotnet` is on `PATH` and rerun configuration.

## Common setup issues

| Symptom | What to check |
| --- | --- |
| Cannot open `assimp/Importer.hpp` or `assimp/config.h` | Copy the installed Assimp headers, and make sure the include path points to their parent `include` directory. |
| `LNK1104` for an Assimp or zlib library | Check the library directory and exact filename under the active configuration. |
| `LNK2038` runtime or iterator debug-level mismatch | Rebuild the dependency and engine with matching Release/Debug and `/MD` or `/MDd` settings. |
| `DllNotFoundException` | Check that the current engine DLL and any shared dependency DLLs are beside the editor executable. A missing dependency can cause this even when the engine DLL exists. |
| `BadImageFormatException` | Confirm that both the editor and all native libraries target x64. |
| `EntryPointNotFoundException` | Replace the editor's old engine DLL with the one just built from the same checkout. |
| Shader file errors after moving the executable | Keep the original source checkout and `src/shaders` available to the build. |
