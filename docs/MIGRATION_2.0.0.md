# Migration Guide: Upgrading from Aion SDK 1.2.0 to 2.0.0

Aion Engine SDK **2.0.0** introduces a unified internal Render Hardware Interface (RHI), optional Vulkan 1.1/1.3 desktop rendering, desktop OpenGL 4.3+ capability tiering, GPU-driven visibility and instancing, Cascaded Shadow Maps, Clustered Forward Lighting, an opt-in HDR Post-Processing Pipeline, KTX2/BasisU texture compression, and `.aionpkg` v2 progressive resource streaming.

Most application-level C++20 code (`Application`, `Scene`, `Object3D`, `MeshRenderer`, `Material`, `AudioSystem`, `TaskSystem`, and `AssetManager`) **compiles and runs without source edits**. However, because `2.0.0` increments the major semantic version, decouples public headers from raw OpenGL state, updates several rendering defaults, and expands the runtime shader set, review the migration items below when upgrading an existing `1.2.0` project. For complete `2.0.0` signatures and usage examples, see the **[Public C++20 API Reference](API_REFERENCE.md)**.

---

## 1. CMake Version Check (`SameMajorVersion`)

`AionEngineConfigVersion.cmake` (and `AionSDKConfigVersion.cmake`) enforces CMake's **`SameMajorVersion`** compatibility policy. Any consumer `CMakeLists.txt` that explicitly pins major version `1` (such as `1.2.0` or `1.1`) will reject Aion SDK `2.0.0` at configure time.

### Before (`1.2.0`)
```cmake
find_package(AionEngine 1.2.0 CONFIG REQUIRED)
```

### After (`2.0.0`)
```cmake
# Recommended when version-pinning to the 2.x release series:
find_package(AionEngine 2.0.0 CONFIG REQUIRED)

# Or unpinned (accepts any installed AionEngine major version on CMAKE_PREFIX_PATH):
find_package(AionEngine CONFIG REQUIRED)
```

---

## 2. `RenderStateGuard.h` RHI Decoupling (Breaking Change for Raw GL Consumers)

To guarantee that public SDK headers under `include/Aion/` remain 100% free of `<glad/glad.h>`, `<GLES3/gl3.h>`, and `<vulkan/vulkan.h>`, `Aion/Renderer/RenderStateGuard.h` was refactored from inline OpenGL state queries into an RHI-backed pImpl (`IRHIDevice::CaptureState()` / `RestoreState()` using `RenderStateSnapshot`).

- **Removed:** Transitive `#include <glad/glad.h>` and `#include <array>` from `Aion/Renderer/RenderStateGuard.h`, as well as private OpenGL fields (`m_DepthTest`, `m_DepthFunc`, `m_Blend`, `m_CullFace`, `m_CullFaceMode`, `m_PolygonMode`, `m_Viewport`).
- **Added:** Move constructor and move assignment operator (`RenderStateGuard(RenderStateGuard&&) noexcept`); copy construction/assignment remain deleted.

### Action Required
1. **Standard RAII Usage:** If you only instantiate `Aion::RenderStateGuard guard;` around custom rendering scopes, **no code change is needed**—it now works transparently across OpenGL, Vulkan, and WebGL 2.0.
2. **Transitive GLAD Includes:** If your application `.cpp` files relied on `Aion/Renderer/RenderStateGuard.h` (or other `Aion/Renderer/*.h` headers) to transitively pull in OpenGL types (`GLuint`, `GLenum`, `glEnable`, etc.), explicitly add `#include <glad/glad.h>` in those desktop OpenGL `.cpp` translation units.

---

## 3. Optional Vulkan Build Dependency (`AION_ENABLE_VULKAN`)

Aion 2.0.0 keeps Vulkan **optional** at engine build time (`-DAION_ENABLE_VULKAN=OFF` by default; `ON` when building Vulkan-enabled desktop SDKs):

- **Default OpenGL SDK (`AION_ENABLE_VULKAN=OFF`):** Downstream consumers only need `Threads` and `OpenGL` (resolved automatically). **No Vulkan SDK, headers, or loader library is required.** If application code sets `spec.Backend = Aion::GraphicsAPI::Vulkan` against an OpenGL-only SDK, `Application` logs a warning and falls back cleanly to `GraphicsAPI::OpenGL`.
- **Vulkan-Enabled SDK (`AION_ENABLE_VULKAN=ON`):** `AionEngineConfig.cmake` executes `find_dependency(Vulkan REQUIRED)` and transitively links `Vulkan::Vulkan` to `Aion::AionEngine`. Workstations configuring CMake against a Vulkan-enabled SDK build must have the Vulkan loader and development headers installed:
  - **Windows:** Install the LunarG Vulkan SDK (`VULKAN_SDK` environment variable set).
  - **Linux (Debian/Ubuntu):** `sudo apt-get install libvulkan-dev vulkan-tools mesa-vulkan-drivers` (plus `vulkan-validationlayers` for debug validation).

### Selecting Vulkan at Runtime
```cpp
#include "Aion/Core/Application.h"

Aion::ApplicationSpecification spec{
    .Name = "My Aion 2.0 App",
    .Width = 1280,
    .Height = 720,
    .VSync = true,
    .Backend = Aion::GraphicsAPI::Vulkan // Defaults to Aion::GraphicsAPI::OpenGL
};
```

---

## 4. Runtime Shader Assets Expansion (`Common/shaders/`)

In `1.2.0`, `Common/shaders/` contained only 2 files (`standard.vert` and `standard.frag`). In `2.0.0`, `Common/shaders/` expands to **20 runtime GLSL shader files** supporting cascaded/point shadows, HDR post-processing (SSAO, Bloom, tone mapping), clustered light culling, HZB mip generation, and GPU visibility/instance culling:

- `standard.vert`, `standard.frag`
- `shadow.vert`, `shadow.frag`, `point_shadow.vert`, `point_shadow.frag`
- `postfx_fullscreen.vert`, `tonemap.frag`, `bloom_downsample.frag`, `bloom_upsample.frag`
- `ssao_geometry.vert`, `ssao_geometry.frag`, `ssao.frag`, `ssao_blur.frag`
- `cluster_light_cull.comp`, `hzb_downsample.comp`, `hzb_downsample.frag`
- `instance_cull.comp`, `visibility_cluster_cull.comp`, `visibility_object_cull.comp`

### Action Required
Although `AionEngine` embeds synchronized fallback shader sources in `BuiltinShaders.h` (and SPIR-V modules in `VulkanBuiltinShaders.h`), any project whose `CMakeLists.txt` or deployment script manually copies individual shader files from `${AION_COMMON_DIR}/shaders/` should copy the **entire directory** instead:

```cmake
# Before (1.2.0 — copied only standard.vert and standard.frag):
# COMMAND ${CMAKE_COMMAND} -E copy_if_different
#     "${AION_COMMON_DIR}/shaders/standard.vert"
#     "${AION_COMMON_DIR}/shaders/standard.frag"
#     "$<TARGET_FILE_DIR:MyGame>/assets/shaders/"

# After (2.0.0 — copies all 20 runtime shaders):
if(NOT EMSCRIPTEN AND DEFINED AION_COMMON_DIR AND EXISTS "${AION_COMMON_DIR}/shaders")
    add_custom_command(
        TARGET MyGame POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:MyGame>/assets/shaders"
        COMMAND ${CMAKE_COMMAND} -E copy_directory_if_different
            "${AION_COMMON_DIR}/shaders"
            "$<TARGET_FILE_DIR:MyGame>/assets/shaders"
        COMMENT "Copying Aion 2.0.0 runtime shaders to output assets directory..."
    )
endif()
```

---

## 5. Default Rendering Behavior Changes

Several renderer subsystems have upgraded defaults in `2.0.0`. Review these if your application relies on `1.2.0` visual baselines or strict OpenGL 3.3 driver behavior:

| Subsystem / Setting | `1.2.0` Behavior | `2.0.0` Default | How to Restore `1.2.0` Behavior (If Needed) |
|---|---|---|---|
| **Desktop OpenGL Context** | Requested OpenGL 3.3 Core directly | Requests **OpenGL 4.3 Core** first; automatically falls back to **3.3 Core** if unavailable | Set env var `AION_FORCE_GL33=1` before window creation |
| **Directional Shadows (`DirectionalShadowConfig::Mode`)** | Single `2048x2048` shadow map | **`DirectionalShadowMode::Cascaded`** (4 cascades, `2048x2048` array) | `renderer->SetDirectionalShadowMode(Aion::DirectionalShadowMode::SingleMap);` |
| **Clustered Forward Lighting (`ClusteredLightingConfig::Enabled`)** | Fixed 8 point + 8 spot uniform loop | **`true`** (up to `1,024` local lights by default, configurable up to `4,096`) | `auto cfg = renderer->GetClusteredLightingConfig(); cfg.Enabled = false; renderer->SetClusteredLightingConfig(cfg);` |
| **GPU Visibility & Indirect Drawing** | Frustum culling only | **Enabled** (`VisibilityExecutionMode::Auto`: GPU HZB + MDI on Vulkan/GL 4.3+, CPU fallback on GL 3.3/WebGL 2) | `renderer->SetGPUDrivenRenderingEnabled(false);` or `VisibilityExecutionMode::CPUFallback` |
| **HDR Post-Processing (`PostProcessingConfig::Enabled`)** | Not present | **`false`** (unchanged visual baseline; opt-in via `SetPostProcessingEnabled(true)`) | Already `false` by default (`<Aion/Renderer/PostProcessConfig.h>`) |

---

## 6. `.aionpkg` v2 & `aion-cooker` Compatibility

- **Backward-Compatible Package Reading:** `.aionpkg` format version `2` (`Aion::Cooked::FORMAT_VERSION = 2`) adds random-access `StreamingIndex` and `StreamingPayloads` sections for progressive mip/LOD streaming. `PackageReader` maintains `MIN_SUPPORTED_FORMAT_VERSION = 1`, so **existing v1 `.aionpkg` files load without recooking** (falling back automatically to full non-streamed residency).
- **Enabling Progressive Streaming:** To take advantage of `AssetManager::LoadModelObjectStreamed` / `LoadModelStreamed` progressive LOD and mip streaming on existing cooked assets, re-cook source `.glb`/`.gltf` models with the `2.0.0` `aion-cooker` CLI (`bin/aion-cooker`):
  ```bash
  aion-cooker cook assets/models/scene.glb -o assets/models/scene.aionpkg --force
  aion-cooker validate assets/models/scene.aionpkg
  ```
  Pass `--no-streaming` to `aion-cooker cook` if you want a self-contained v2 package without streaming payload slices.

---

## 7. Source-Compatible APIs & Release-Build Verification Notes

### Preserved Source-Compatible C++20 APIs
All core `1.2.0` entry points preserve source compatibility via defaulted parameters and additive overloads:
- **`Aion::Application` & `ApplicationSpecification`:** `Backend` defaults to `GraphicsAPI::OpenGL` (overridden automatically to `GraphicsAPI::WebGL2` under `__EMSCRIPTEN__`). `Application::Run()` automatically pumps `AssetManager::Update()` and `Renderer::BeginFrame()` / `EndFrame()`.
- **`Aion::Window`:** `Window(int width, int height, const std::string& title, GraphicsAPI api = GraphicsAPI::OpenGL)` preserves the 3-argument call signature.
- **`Aion::Renderer::Init`:** `Init(GraphicsAPI api = GraphicsAPI::OpenGL, Window* window = nullptr)` preserves zero-argument `Init()` compatibility for existing OpenGL callers while passing `Window*` when using `Application` or Vulkan swapchains.
- **`Aion::TaskSystem`:** `TaskSystem::Run(...)`, `PostToMainThread(...)`, and `ExecuteMainThreadQueue(uint32_t maxTasks = 0)` remain compatible alongside new `TaskPriority` APIs (`Submit`, `RunWithPriority`, `WaitForAll`).
- **`Aion::Mesh`, `Aion::Material`, & `Aion::AssetManager`:** Existing `Mesh(vertices, indices)` constructors, `Material` PBR factor/texture setters (extended with `SetAOTexture`), and synchronous/async `AssetManager::LoadModel`, `LoadModelAsync`, `LoadTexture`, and `LoadAudioClip` calls remain source-compatible alongside new `*Streamed` methods.

### Packaging & Release-Build Verification Checklist (Pre-Release Maintainer Notes)
Before publishing final `v2.0.0` binary archives from `be-rizky-ak/aion`:
1. **Engine CMake & Packaging Version Stamp:** Verify that `project(Aion VERSION 2.0.0)` and `set(AION_ENGINE_VERSION "2.0.0")` in `CMakeLists.txt`, as well as `VERSION="2.0.0"` in `package.sh` and `package.bat`, are updated from `1.2.0` to `2.0.0` so generated `AionEngineConfigVersion.cmake` files satisfy `find_package(AionEngine 2.0.0 CONFIG REQUIRED)` and `export_manifest.json` stamps `"engine_version": "2.0.0"`.
2. **Cross-Platform Binary Verification:** Execute full native + Web packaging on Windows (`package.bat --clean All`) and Linux (`./package.sh --clean --config All`), plus Vulkan-enabled builds (`-DAION_ENABLE_VULKAN=ON`) if distributing Vulkan-enabled native binaries, and populate [`checksums/SHA256SUMS.txt`](../checksums/SHA256SUMS.txt) with the resulting archive digests.
