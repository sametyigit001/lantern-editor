# Lantern

**A small 3D engine and scene editor for Windows, written in C++17, OpenGL, and C#/WPF.**

My first C++ and graphics programming project, built to learn how engines work. Open a 3D model, look inside its hierarchy, click any part of it, and edit the scene in a live viewport.

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C) ![OpenGL 3.3](https://img.shields.io/badge/OpenGL-3.3-5586A4) ![.NET 8 WPF](https://img.shields.io/badge/.NET_8-WPF-512BD4) ![License: MIT](https://img.shields.io/badge/License-MIT-green)

![Lantern editor with a chess set in the viewport, the scene hierarchy, and a light selected in the inspector](media/editor-hierarchy-inspector.png)

[Watch the editor workflow](media/editor-camera-workflow.mp4) (32 s, earlier interface) · [Watch the Stanford Lucy renderer demo](media/lucy-renderer-demo.mp4) (7 s, earlier standalone renderer) · [Asset credits](#showcase-assets)

## Highlights

- **Fast picking on detailed meshes.** Each detailed mesh gets a triangle BVH built from Morton codes, so a click skips the geometry its ray cannot hit.
- **Native engine, managed editor.** A C++ DLL owns the OpenGL context and render thread. The WPF editor hosts its window and talks to it through a C bridge and P/Invoke.
- **Entity hierarchy.** Create and parent entities, then attach a model, camera, or light to each.
- **Lighting.** Blinn-Phong shading with directional, point, and spot lights, edited live in the inspector.
- **Model import.** OBJ, glTF, GLB, and FBX static meshes through Assimp, with diffuse, specular, and opacity textures.

## Quick start

You need Windows x64, Visual Studio 2022 (C++ and .NET desktop workloads), the .NET 8 SDK, CMake 3.24+, and [vcpkg](https://github.com/microsoft/vcpkg). Replace `C:/dev/vcpkg` with your own path.

```powershell
cmake --preset x64-release -DCMAKE_TOOLCHAIN_FILE="C:/dev/vcpkg/scripts/buildsystems/vcpkg.cmake" -DVCPKG_TARGET_TRIPLET=x64-windows
cmake --build --preset x64-release --target editor
& ".\editor\bin\x64\Release\net8.0-windows\rendererUI.exe"
```

Manual Visual Studio setup, Debug builds, and common errors are covered in [docs/BUILDING.md](docs/BUILDING.md). The solution and DLL still use the earlier name, `refactored_engine_code`.
## Using the editor

1. Click **Import...** and open a local model. Keep external material and texture files with the asset.
2. Expand its hierarchy and select a model or node. The inspector shows its transform.
3. Edit the position, rotation, or scale fields, or toggle **Wireframe Mode** for the selected model.
4. Use the **Pick** controls (**Entity**, **Model**, or **Node**) to choose what a viewport click selects. Clicking a hierarchy node selects that node directly.
5. Click **New entity** to create an entity without a model. Imported models appear beneath their own entity rows.
6. Select an entity and use **+ Model**, **+ Camera**, or **+ Light** to attach one. Select a camera or light row to edit its settings; the **Viewport** tab switches between the selected camera and the editor camera.
7. Drag one entity row onto another to change its parent, or onto empty hierarchy space to move it to the root.
8. Select an entity row and click **Delete Entity** to remove it. Select a model, camera, or light row and use its own delete button to remove only that part and keep the entity. Node rows do not offer an inspector delete action; the hierarchy context menu can delete the owning entity.

With the viewport focused:

| Input | Action |
| --- | --- |
| `W` / `A` / `S` / `D` | Move forward / left / back / right |
| `Left Shift` / `Left Ctrl` | Move up / down |
| Hold right mouse button and move the mouse | Look around |
| Left mouse button | Pick a model or node |

## How it works

```text
WPF editor (C#)  --P/Invoke-->  C bridge  -->  Scene (C++)  -->  OpenGL
hierarchy, inspector,                          entities, models,
viewport input                                 cameras, lights
```
### Picking and transform updates

Picking first checks model and mesh bounds. For detailed meshes, the importer builds a triangle bounding volume hierarchy (BVH): triangle centroids are ordered with Morton codes, grouped into leaves, and enclosed by parent bounds. Traversal skips groups the ray cannot hit and tests triangles in the remaining leaves.

Rays are transformed into model and mesh space to intersect the stored geometry. Node transforms, inverse matrices, and mesh bounds are cached and rebuilt when node transforms change. The same transform cache is used by rendering and picking.

Viewport picking is dispatched outside the WPF UI thread, and large hierarchies are added in batches. Entity world transforms update their descendants and attached cameras. Camera and lighting uniforms are uploaded once per frame before drawing the models.

### Assets and memory

Models retain their node hierarchy and CPU vertex/index data for picking, alongside GPU buffers used for drawing. Repeated external texture references within one model reuse cached texture objects. Importing the same model again currently creates another model with its own data; there is no shared model asset cache yet.

## Status

Lantern is a learning project in active development.

Not implemented yet: scene saving and loading, undo/redo, transform gizmos, PBR shading, shadows, skeletal animation, and frustum culling. The Move/Rotate/Scale buttons, normal visualization, and shadow controls are visible in the editor but not connected.

Known limits: large imports pause rendering while they load, and importing the same model twice stores its data twice.
## Repository layout

```text
editor/                 WPF application, hierarchy, and inspector
  Interop/              Native DLL declarations
  Viewport/             Hosted OpenGL viewport and input handling
src/
  host/                 C bridge, render thread, and Windows child window
  scene/                Scene, camera, and lights
  model/                Models, meshes, materials, textures, and triangle BVHs
  render/               Shader and OpenGL buffer wrappers, GLAD loader
  spatial/              Bounding boxes and ray helpers
  shaders/              GLSL source files
cmake/                  Runtime dependency copy helper
dependencies/           Vendored sources and optional local libraries
assets/                 Local development assets (ignored)
media/                  Editor and renderer showcase images and videos
```

The WPF application is the entry point. The former standalone `main.cpp` and GLFW window implementation have been retired.

## Showcase assets

- **Editor screenshot:** [A Beautiful Game from the Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets/blob/main/Models/ABeautifulGame/README.md), a chess set by Moeen Sayed and Mujtaba Sayed, released through the MaterialX project and converted to glTF by Ed Mackey. It is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This renderer does not support its transmission and volume extensions, so the glass pawn tops look opaque white.
- **Editor workflow video:** [Antique Camera from the Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets/blob/main/Models/AntiqueCamera/README.md), credited to Maximillan Kamps / UX3D and released under [CC0](https://creativecommons.org/publicdomain/zero/1.0/). The model includes a UX3D logo on the tripod. The video was recorded with an earlier version of the interface. The renderer does not yet implement glTF metallic-roughness shading.
- **Earlier renderer captures:** Stanford Lucy from the [Stanford 3D Scanning Repository](https://graphics.stanford.edu/data/3Dscanrep/). Credit for the scan and reconstruction belongs to the Stanford Computer Graphics Laboratory.

The showcase models and textures are not included in this repository. Supply your own local assets to try the editor.

## License

MIT. See [LICENSE.txt](LICENSE.txt). Third-party dependencies and demonstration assets retain their own licenses.
