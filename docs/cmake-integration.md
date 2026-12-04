# Integrating Aion SDK with CMake

This guide explains how to integrate **Aion SDK 2.0.1** into an external C++20 project using modern CMake across native desktop (**Windows** and **Linux**, OpenGL 4.3/3.3 Core and optional Vulkan 1.1/1.3) and **WebAssembly (WebGL 2.0)** targets.

---

## 1. Requirements

### Native Desktop Development (Windows & Linux)
- **CMake:** Version 3.16 or newer.
- **C++ Standard:** Standard C++20 strictly required (`set(CMAKE_CXX_STANDARD 20)`).
- **Compilers:**
  - **Windows:** MSVC from Visual Studio 2019 / 2022 (`/std:c++20`).
  - **Linux:** GCC 10+ or Clang 10+ (`-std=c++20`).
- **Vulkan Dependency (Only if SDK built with `AION_ENABLE_VULKAN=ON`):** When consuming a Vulkan-enabled SDK build, `AionEngineConfig.cmake` calls `find_dependency(Vulkan REQUIRED)` and links `Vulkan::Vulkan` automatically. Default OpenGL SDK builds (`AION_ENABLE_VULKAN=OFF`) require **no** Vulkan SDK or loader.
- *Neither Emscripten nor Ninja is required for native desktop development.*

### WebAssembly Target (Web / WebGL 2.0)
Required **only** when compiling for web browsers:
- **Emscripten SDK (`emsdk`):** Supported versions `3.1.50` through `3.1.64+`.
- **Build System:** Ninja (`-G Ninja`) and CMake 3.16+.

---

## 2. Project `CMakeLists.txt` Setup

The Aion SDK exports a standard CMake package named `AionEngine` (also aliased as `AionSDK`). Because `AionEngineConfigVersion.cmake` enforces **`SameMajorVersion`** compatibility, version-pinned projects can request `2.0.1` (or `2.0.0`, or omit the version constraint):

```cmake
cmake_minimum_required(VERSION 3.16)
project(MyAionGame CXX)

# Enforce C++20 standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Find AionEngine 2.0.1 (or use `find_package(AionEngine CONFIG REQUIRED)` if unpinned)
find_package(AionEngine 2.0.1 CONFIG REQUIRED)

# Define application executable
add_executable(MyAionGame
    src/main.cpp
)

# Link against the imported Aion::AionEngine target
target_link_libraries(MyAionGame PRIVATE Aion::AionEngine)

# Platform-specific asset and shader packaging
if(EMSCRIPTEN)
    # Configure Web executable with HTML5 shell, IDBFS /save persistence, VFS preloaded assets, and initial heap
    aion_configure_web_executable(MyAionGame
        ASSETS_DIR "${CMAKE_CURRENT_SOURCE_DIR}/assets"
        INITIAL_MEMORY 128MB
    )
elseif(DEFINED AION_COMMON_DIR AND EXISTS "${AION_COMMON_DIR}/shaders")
    # Native desktop: copy all 22 runtime shaders from Common/shaders/ to output assets/shaders/
    add_custom_command(
        TARGET MyAionGame POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:MyAionGame>/assets/shaders"
        COMMAND ${CMAKE_COMMAND} -E copy_directory_if_different
            "${AION_COMMON_DIR}/shaders"
            "$<TARGET_FILE_DIR:MyAionGame>/assets/shaders"
        COMMENT "Copying Aion 2.0.1 runtime shaders to output assets directory..."
    )
endif()
```

---

## 3. Configuring and Building

### 3.1 Native Desktop Build (Windows & Linux)

Point `CMAKE_PREFIX_PATH` to the extracted unified `AionSDK` directory:

#### On Linux:
```bash
# Configure
cmake -S . -B build -DCMAKE_PREFIX_PATH=/opt/AionSDK/AionSDK -DCMAKE_BUILD_TYPE=Release

# Build
cmake --build build --config Release

# Run (OpenGL 4.3 Core with automatic 3.3 Core fallback)
./build/MyAionGame
```

#### On Windows:
```cmd
:: Configure pointing to the unified SDK
cmake -S . -B build -DCMAKE_PREFIX_PATH=C:/AionSDK/AionSDK

:: Build in Release configuration (automatically links Windows/lib/Release/)
cmake --build build --config Release

:: Or build in Debug configuration (automatically links Windows/lib/Debug/)
cmake --build build --config Debug

:: Run
.\build\Release\MyAionGame.exe
```

---

### 3.2 WebAssembly Build (Emscripten / WebGL 2.0)

When compiling for WebAssembly, use `emcmake cmake` with the Ninja build generator and pass `-DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH` so CMake searches host paths in `CMAKE_PREFIX_PATH` alongside the Emscripten sysroot:

```bash
# 1. Activate Emscripten environment
source ~/emsdk/emsdk_env.sh

# 2. Configure with emcmake pointing to the same unified SDK root
emcmake cmake -S . -B build_web \
    -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH \
    -DCMAKE_PREFIX_PATH=/opt/AionSDK/AionSDK

# 3. Build static web deliverables
cmake --build build_web
```

On Windows PowerShell:
```powershell
& $env:USERPROFILE\emsdk\emsdk_env.ps1

emcmake cmake -S . -B build_web `
    -G Ninja `
    -DCMAKE_BUILD_TYPE=Release `
    -DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH `
    -DCMAKE_PREFIX_PATH=C:/AionSDK/AionSDK

cmake --build build_web
```

The build outputs `MyAionGame.html`, `MyAionGame.js`, `MyAionGame.wasm`, and `MyAionGame.data` in `build_web/`.

---

## 4. Exported CMake Targets, Variables & Platform Routing

The root `AionEngineConfig.cmake` automatically detects the active target platform and forwards to the matching subdirectory:

```text
AionSDK/
├── Windows/  <-- Selected when WIN32 is active
├── Linux/    <-- Selected when CMAKE_SYSTEM_NAME STREQUAL "Linux"
└── Web/      <-- Selected when EMSCRIPTEN is active
```

### Exported Variables (Unified SDK Root)
- `AION_SDK_ROOT`: Absolute path to the unified `AionSDK/` root directory.
- `AION_COMMON_DIR`: Absolute path to `AionSDK/Common/` (containing `shaders/` and `web/shell.html`).
- `AION_RUNTIME_SHADER_VERT` / `AION_RUNTIME_SHADER_FRAG`: Paths to `standard.vert` and `standard.frag`.
- `AION_WEB_SHELL_FILE`: Path to `Common/web/shell.html`.

### Exported Imported Targets (`Aion::` Namespace)

| Target | Target Type | Supported Platforms | Description |
|---|---|---|---|
| `Aion::AionEngine` | `STATIC IMPORTED` | Windows, Linux, Web | Primary engine static library. Automatically links `Threads`, `OpenGL::GL`, `Aion::glad`, `Aion::glfw`, `(when built with AION_ENABLE_VULKAN=ON)` `Vulkan::Vulkan`, and `(on Emscripten)` `-lidbfs.js` + `--pre-js aion_idbfs_pre.js`. |
| `Aion::glad` | `STATIC IMPORTED` | Windows, Linux | Vendored GLAD OpenGL loader (not needed on Web). |
| `Aion::glfw` | `STATIC IMPORTED` | Windows, Linux | GLFW 3 windowing and input library (Emscripten `-sUSE_GLFW=3` used on Web). |

### Automatic MSVC Runtime Selection on Windows
- `Debug` links `Windows/lib/Debug/` (`/MDd`).
- `Release` links `Windows/lib/Release/` (`/MD`).
- `RelWithDebInfo` and `MinSizeRel` map automatically to `Release` via `MAP_IMPORTED_CONFIG_*` to prevent `LNK2038` runtime mismatches.

---

## 5. Offline Asset Cooking (`aion-cooker`) Integration in CMake

Native SDK distributions include the headless offline cooker binary at `${AION_SDK_ROOT}/Linux/bin/aion-cooker` (Linux) or `${AION_SDK_ROOT}/Windows/bin/aion-cooker.exe` (Windows). You can invoke `aion-cooker` during asset build steps to convert `.glb`/`.gltf` models into streamable `.aionpkg` v2 packages:

```cmake
find_program(AION_COOKER_EXECUTABLE
    NAMES aion-cooker
    HINTS
        "${AION_SDK_ROOT}/Linux/bin"
        "${AION_SDK_ROOT}/Windows/bin"
)

if(AION_COOKER_EXECUTABLE)
    # Example custom target cooking assets/models -> build/cooked_assets
    add_custom_target(cook_assets
        COMMAND "${AION_COOKER_EXECUTABLE}" cook
            "${CMAKE_CURRENT_SOURCE_DIR}/assets/models"
            -o "${CMAKE_CURRENT_BINARY_DIR}/assets/models"
            --force
        COMMENT "Cooking glTF/GLB models into .aionpkg v2 streaming packages..."
    )
endif()
```

---

## 6. The `aion_configure_web_executable` Macro

When `EMSCRIPTEN` is active, `Web.cmake` provides `aion_configure_web_executable`:

```cmake
aion_configure_web_executable(TARGET_NAME
    [SHELL_FILE <path-to-shell.html>]
    [ASSETS_DIR <path-to-assets-directory>]
    [INITIAL_MEMORY <size>]
    [EXTRA_PRELOAD_FILES <file1> <file2> ...]
)
```

Configured Emscripten link flags:
- `-sUSE_GLFW=3`, `-sMIN_WEBGL_VERSION=2`, `-sMAX_WEBGL_VERSION=2`, `-sFULL_ES3=1`, `-lidbfs.js`, `-sALLOW_MEMORY_GROWTH=1`, `-sMINIFY_HTML=0`, `-sINITIAL_MEMORY=<size>` (default `128MB`), `"SHELL:--pre-js .../aion_idbfs_pre.js"` (mounts Emscripten `IDBFS` at `/save` and hydrates IndexedDB + `localStorage` persistent save data prior to `main()`), and `"SHELL:--preload-file ..."` for deterministic read-only asset bundling.

---

## 7. Public Header Include Conventions & Isolation

All public engine headers live under `Aion/` and are **completely free of raw OpenGL, GLES, GLFW, or Vulkan header includes**:

```cpp
// Core, Persistent FileSystem & RHI Backend Selection
#include "Aion/Core/Application.h"
#include "Aion/Core/FileSystem.h"
#include "Aion/Core/Window.h"
#include "Aion/Core/TaskSystem.h"
#include "Aion/Renderer/RHI/RHIDefinitions.h"

// Scene, Instancing & Visibility
#include "Aion/Scene/Scene.h"
#include "Aion/Scene/Object3D.h"
#include "Aion/Scene/MeshRenderer.h"
#include "Aion/Scene/InstancedMesh.h"
#include "Aion/Scene/PerspectiveCamera.h"

// Renderer, 2D Overlays, Shadows, PostFX, Clustered Lighting & Capabilities
#include "Aion/Renderer/Renderer.h"
#include "Aion/Renderer/Renderer2D.h"
#include "Aion/Renderer/EnvironmentMap.h"
#include "Aion/Renderer/Material.h"
#include "Aion/Renderer/GpuCapabilities.h"
#include "Aion/Renderer/BackendOptimizationConfig.h"
#include "Aion/Renderer/PostProcessConfig.h"
#include "Aion/Renderer/ClusteredLightingConfig.h"
#include "Aion/Renderer/VisibilityConfig.h"

// Assets, KTX2, Cooker & Progressive Streaming
#include "Aion/Assets/AssetManager.h"
#include "Aion/Assets/ResourceStreaming.h"
#include "Aion/Assets/MeshFactory.h"
#include "Aion/Renderer/KTX2Loader.h"
#include "Aion/Cooker/PackageReader.h"
```

> **Note:** Third-party headers (`glad/glad.h`, `GLFW/glfw3.h`, `glm/glm.hpp`, `nlohmann/json.hpp`, `stb/stb_image.h`, `tiny_gltf.h`) remain available in `include/` if your application `.cpp` code explicitly includes them, but they are never leaked transitively through `Aion/*` headers. For detailed documentation of every public header, class, signature, and ownership rule, see the **[Public C++20 API Reference](API_REFERENCE.md)**.

---

## 8. Runtime Shader Suite (`Common/shaders/`)

`Common/shaders/` contains 22 runtime GLSL shader files (`standard.{vert,frag}`, `shadow.{vert,frag}`, `point_shadow.{vert,frag}`, `postfx_fullscreen.vert`, `ssao_geometry.{vert,frag}`, `ssao.frag`, `ssao_blur.frag`, `bloom_downsample.frag`, `bloom_upsample.frag`, `tonemap.frag`, `overlay2d.{vert,frag}`, `cluster_light_cull.comp`, `hzb_downsample.{comp,frag}`, `instance_cull.comp`, `visibility_cluster_cull.comp`, `visibility_object_cull.comp`).
- On WebGL 2.0, vertex/fragment shaders automatically adapt to `#version 300 es`.
- On Vulkan, pre-compiled SPIR-V bytecode embedded in `AionEngine` is used automatically.
- On OpenGL / WebGL 2.0, if `assets/shaders/` is absent at runtime, `ShaderLibrary` and `Renderer2D` fall back seamlessly to embedded C++ shaders in `BuiltinShaders.h` / `BuiltinShaders.cpp`.
