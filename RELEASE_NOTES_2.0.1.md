# Aion Engine SDK 2.0.1 Release Notes

**Release Date:** 2026-12-03  
**Version:** `2.0.1` (`v2.0.1`, patch upgrade from `2.0.0`)  
**License:** MIT License ([`LICENSE`](LICENSE))  
**Target Platforms:**
- **Windows (`x86_64`):** MSVC 2019 / 2022 (`/std:c++20`)
- **Linux (`x86_64`):** GCC 10+ / Clang 10+ (`-std=c++20`)
- **WebAssembly (`wasm32`):** Emscripten SDK `3.1.50` through `3.1.64+` (`-std=c++20` + Ninja)

**Graphics Backends:**
- **Desktop OpenGL:** Attempts **OpenGL 4.3 Core Profile** by default with automatic fallback to **OpenGL 3.3 Core Profile** (`AION_FORCE_GL33=1` forces 3.3 Core)
- **Vulkan (Optional Desktop Backend):** **Vulkan 1.1 / 1.3** (`-DAION_ENABLE_VULKAN=ON`, `GraphicsAPI::Vulkan`)
- **WebAssembly:** **WebGL 2.0 / OpenGL ES 3.0** (`GraphicsAPI::WebGL2`)

---

## 1. Highlights

Aion Engine SDK **2.0.1** is a backward-compatible C++20 patch release building on the multi-backend `2.0.0` architecture (`be-rizky-ak/aion` PRs `#219`–`#222`). It delivers three high-impact cross-platform runtime capabilities alongside MSVC and WebGL 2.0 RHI portability fixes with **zero breaking changes**:

- **Cross-Platform & WebAssembly Persistent Save Storage (`Aion::FileSystem`):** Unified per-application persistent save directories (`FileSystem::GetSaveDirectory(appName)`), a traversal-clamped `save://` virtual URI scheme, `RemoveFile`, `FlushPersistentStorage`, `Application::Close()`, and automatic Emscripten `IDBFS` `/save` pre-`main()` hydration (`aion_idbfs_pre.js` + `-lidbfs.js`) paired with a `<= 512 KB` synchronous `window.localStorage` mirror and ~250 ms debounced IndexedDB commits on file close.
- **RHI-Agnostic Post-Tone-Mapping 2D Overlay Pass (`Aion::Renderer2D`):** Backend-independent 2D HUD, UI, sprite-atlas, outline, line, and scissor-clipped rendering (`<Aion/Renderer/Renderer2D.h>`, `Application::OnOverlayRender()`) executing deterministically **after** `PostProcessPipeline` (HDR exposure, Bloom, SSAO, ACES/Reinhard tone mapping) and **before** frame presentation across Vulkan 1.1/1.3, OpenGL 4.x / 3.3 Core, and WebGL 2.0 with zero graphics-driver header leakage.
- **Smooth Dual-Cubemap Environment Transitions (`Renderer::SetEnvironmentTransition`):** Real-time skybox, diffuse irradiance, and roughness-LOD GGX specular prefilter blending between two pre-convolved `EnvironmentMap` instances across Vulkan, OpenGL, and WebGL 2.0 (with automatic `AION_SINGLE_IBL_ONLY` fallback on strict 16-sampler WebGL 2.0 hardware) with zero runtime cubemap regeneration stalls.
- **MSVC `C2026` & WebGL 2.0 RHI Portability Fixes:** Compile-time chunking for oversized GLSL string literals in `BuiltinShaders` under Visual Studio 2019/2022 `/std:c++20`, `OpenGLDevice` RHI state/resource cache synchronization on `GraphicsAPI::WebGL2`, `1x1` black fallback cubemaps when IBL is disabled, portable `UintBitsToFloat` bit-reinterpretation in `SceneVisibilitySystem`, and `-sMINIFY_HTML=0` Web export configuration.

If you are upgrading from **`1.2.0`** rather than `2.0.0`, review **[Release Notes 2.0.0](RELEASE_NOTES_2.0.0.md)** and the **[1.2.0 -> 2.0.0 Migration Guide (`docs/MIGRATION_2.0.0.md`)](docs/MIGRATION_2.0.0.md)** first.

---

## 2. Cross-Platform & WebAssembly Persistent Save Storage (`Aion::FileSystem`)

### 2.1 Public Save Directory, `save://` URI & File Management APIs
Declared in `<Aion/Core/FileSystem.h>` and `<Aion/Core/Application.h>`:
- **`FileSystem::GetSaveDirectory(const std::string& appName)`:** Resolves **and creates** a sanitized per-application persistent directory so standard file writes (`FileSystem::WriteFileFromString`, `WriteFileFromBytes`, or raw `std::ofstream` / `FILE*`) work immediately across platforms without mutating any custom root set via `SetSaveDirectory(path)`:
  - **WebAssembly (`__EMSCRIPTEN__`):** `/save/<sanitizedAppName>` (or `/save` if `appName` is empty), backed by Emscripten `IDBFS`.
  - **Windows (`_WIN32`):** `%APPDATA%/<sanitizedAppName>` (falling back to `%LOCALAPPDATA%` or `%USERPROFILE%/AppData/Roaming`).
  - **Linux:** `$XDG_DATA_HOME/<sanitizedAppName>` or `~/.local/share/<sanitizedAppName>`.
  - **macOS (`__APPLE__`):** `~/Library/Application Support/<sanitizedAppName>`.
- **`FileSystem::SetSaveDirectory(const std::string& path)` & `FileSystem::GetSaveDirectory()`:** Configure and query the active root directory backing `save://` (defaults to `/save` on WebAssembly and `GetUserSaveDirectory("Aion")` on desktop).
- **`FileSystem::GetUserSaveDirectory(const std::string& appName = "Aion")`:** Returns the sanitized platform-specific user save path without creating directories on disk.
- **Virtual `save://` URI Scheme:** `ResolvePath`, `Exists`, `IsFile`, `IsDirectory`, `GetFileSize`, `CreateDirectories`, `RemoveFile`, `ReadFile*`, and `WriteFile*` resolve `save://<subpath>` against `FileSystem::GetSaveDirectory()` while clamping relative `..` segments so save URIs cannot escape the save root.
- **`FileSystem::RemoveFile(const std::string& path)`:** Deletes regular files safely (rejecting directories) and records deletion tombstones in Web persistent storage so deleted save files do not resurrect on browser reload.
- **`FileSystem::FlushPersistentStorage()` & `Application::Close()`:** Explicitly commits pending save writes (`true` immediate no-op on desktop; immediate serialized non-blocking `FS.syncfs(false, ...)` + `localStorage` sync on WebAssembly). `Application::Close()` stops the main loop, marks the `Window` to close, and flushes persistent storage automatically.

### 2.2 Emscripten `IDBFS` Pre-`main()` Hydration & Dual-Tier Persistence
- **Automatic CMake Wiring (`Web.cmake` & `aion_idbfs_pre.js`):** `Web/lib/cmake/AionEngine/` now installs `aion_idbfs_pre.js` alongside `Web.cmake`. Both `AionEngineConfig.cmake` (`Aion::AionEngine` `INTERFACE_LINK_OPTIONS`) and `aion_configure_web_executable` automatically link `-lidbfs.js` and `SHELL:--pre-js .../aion_idbfs_pre.js`.
- **Pre-`main()` Hydration:** During `Module.preRun`, `aion_idbfs_pre.js` mounts `IDBFS` at `/save`, registers `addRunDependency('aion_idbfs_save_init')` (with a 3,000 ms timeout fallback for restricted/private contexts), hydrates `/save` asynchronously via `FS.syncfs(true, ...)` from IndexedDB, overlays any newer `localStorage` entries or deletion tombstones, and releases the run dependency **before** `main()` executes—making both small (`<= 512 KB`) and large (`> 512 KB`) save files synchronously readable on Frame 0 without blocking the browser main thread.
- **Write Tracking & Lifecycle Flushing:** Closing any writable file under `/save` (including raw C++ `std::ofstream` or C `FILE*` streams tracked via `FS.trackingDelegate['onCloseFile']` and `FS.close`) synchronously mirrors payloads `<= 512 KB` to `window.localStorage` and schedules a ~250 ms debounced non-blocking `FS.syncfs(false, ...)` flush to IndexedDB. `Application::Close()`, `WindowClose` events, main-loop exit, `FileSystem::Shutdown()`, and browser `visibilitychange` / `pagehide` / `beforeunload` listeners automatically trigger `FlushPersistentStorage()`. IndexedDB or storage-quota errors log diagnostics via `console.warn` and recover cleanly without uncaught JS/C++ exceptions.

---

## 3. RHI-Agnostic Post-Tone-Mapping 2D Overlay Pass (`Aion::Renderer2D`)

### 3.1 Deterministic Frame Execution Order
`Renderer2D` (`#include <Aion/Renderer/Renderer2D.h>`) executes **after** 3D scene rendering, HDR exposure, SSAO, Bloom, and ACES/Reinhard tone mapping (`PostProcessPipeline`) and **before** `IRHIDevice::EndFrame()` / swapchain presentation:

```text
Application::RunFrame()
  ├── Scene::Update(dt) -> OnUpdate()
  ├── Renderer::BeginFrame()                 (resets Renderer2D frame stats & ring-buffer cursors)
  ├── Renderer::Render(scene)                (Shadows -> SSAO -> 3D Forward/Skybox/Debug -> Bloom -> ToneMap -> OverlayRenderCallback)
  ├── Application::OnOverlayRender()         (virtual hook for cross-backend 2D UI / HUD submission)
  ├── Renderer::FlushOverlayPass()           (executes RHI 2D Overlay Pass onto display target)
  ├── Application::OnRender()                (optional developer/debug hooks, e.g. OpenGL ImGui)
  └── Renderer::EndFrame()                   (flushes any late overlays, captures RequestScreenshot, presents)
```

### 3.2 Public `Renderer2D`, `Application` & `Renderer` Overlay APIs
- **Drawing Primitives (`Aion::Renderer2D`):**
  - `DrawQuad(position, size, color, layer = 0)` and `DrawQuad(position, size, texture, tintColor = Vector4(1.0f), uvRect = Vector4(0.0f, 0.0f, 1.0f, 1.0f), layer = 0)`
  - `DrawRotatedQuad(position, size, rotationRadians, color, layer = 0)` and `DrawRotatedQuad(position, size, rotationRadians, texture, tintColor = Vector4(1.0f), uvRect = Vector4(0.0f, 0.0f, 1.0f, 1.0f), layer = 0)`
  - `DrawRectOutline(position, size, color, thickness = 1.0f, layer = 0)` and `DrawLine(start, end, color, thickness = 1.0f, layer = 0)` (quad-backed geometry avoiding `glLineWidth` / Vulkan `wideLines` driver limits)
- **Projections, Clipping & Telemetry:**
  - Top-left pixel screen-space coordinates `(0, 0) -> (viewportWidth, viewportHeight)` by default (`UseScreenSpaceProjection()`, `BuildScreenSpaceProjection(w, h)`), or custom orthographic projection via `SetCustomProjection(const Matrix4&)` (`IsUsingCustomProjection()`) with automatic Vulkan clip-Y compensation.
  - Nested top-left pixel scissor stack: `PushScissor(x, y, width, height)`, `PopScissor()`, `ClearScissors()`.
  - Batch & frame diagnostics: `Renderer2D::GetStats()` (`Overlay2DStats`: `DrawCalls`, `QuadCount`, `VertexCount`, `BatchCount`) and `RenderStats::OverlayDrawCalls` / `RenderStats::OverlayQuadCount` on `Renderer::GetStats()`.
  - Lifecycle & standalone loop hooks: `Application::OnOverlayRender()`, `Renderer::SetOverlayRenderCallback(std::function<void()>)`, and `Renderer::FlushOverlayPass()`.
- **Color Fidelity, Pure-2D Scenes & Screenshots:**
  - `overlay2d.vert` and `overlay2d.frag` preserve perceptual sRGB UI colors across `RGBA8` and hardware-sRGB (`IsSRGBTextureFormat`) textures as well as `UNORM` and `_SRGB` swapchains without tone-mapping color shifts or double-gamma.
  - Scenes without an active `CameraComponent` clear the swapchain target cleanly across Vulkan, OpenGL, and WebGL 2.0 with zero `VK_LAYER_KHRONOS_validation` errors, and `Renderer::RequestScreenshot(filepath)` captures both the 3D scene and 2D overlay pass identically on all backends.

---

## 4. Dual-Cubemap Environment Transitions (`Renderer::SetEnvironmentTransition`)

- **Public API (`<Aion/Renderer/Renderer.h>` & `<Aion/Renderer/EnvironmentMap.h>`):**
  - `Renderer::SetEnvironmentTransition(const std::shared_ptr<EnvironmentMap>& envA, const std::shared_ptr<EnvironmentMap>& envB, float blend)` interpolates smoothly from `envA` (`blend = 0.0f`) to `envB` (`blend = 1.0f`), clamping `blend` to `[0.0f, 1.0f]` and sanitizing `NaN` to `0.0f`.
  - Read-only state queries: `Renderer::GetSecondaryEnvironmentMap()`, `Renderer::GetEnvironmentBlend()`, and `Renderer::IsEnvironmentTransitionActive()`.
  - `EnvironmentMap::BindIBLCubemaps(uint32_t irradianceSlot, uint32_t prefilterSlot)` and `UnbindIBLCubemaps(uint32_t irradianceSlot, uint32_t prefilterSlot)` bind/unbind diffuse irradiance and specular prefilter cubemap pairs without rebinding the shared `u_BRDFLUT`.
- **Cross-Backend Skybox + IBL Blending:**
  - Blends both the background skybox (`u_EnvironmentMap` / `u_EnvironmentMapB`) and PBR indirect lighting (`u_IrradianceMap` / `u_IrradianceMapB` + roughness-LOD `u_PrefilterMap` / `u_PrefilterMapB`) across Vulkan (`Set 0` bindings `2..3` & `14..15`), Desktop OpenGL 4.x / 3.3 Core (texture units `6..7` & `16..17`), and WebGL 2.0 (`>= 18` fragment texture units).
  - On strict 16-texture-unit WebGL 2.0 GPUs (`MaxSampledTexturesPerStage < 18`), `Shader` automatically injects `#define AION_SINGLE_IBL_ONLY 1`, preserving smooth dual-cubemap skybox blending while selecting the dominant IBL cubemap (`blend >= 0.5f`) without exceeding hardware sampler limits.
- **Zero Runtime Regeneration & Deterministic Fallbacks:**
  - Adjusting `blend` updates uniforms/UBOs/descriptors against already-convolved GPU cubemaps with zero HDR reloading or convolution stalls.
  - If `envA == envB`, or if one map is `nullptr`/invalid while the other is valid, rendering collapses deterministically to single-map mode using the valid map; if both are `nullptr`/invalid, skybox rendering is skipped and IBL falls back cleanly to `u_AmbientColor`.

---

## 5. Compiler, RHI & WebGL 2.0 Portability Fixes

- **MSVC `C2026` Fix (`BuiltinShaders`):** Refactored oversized embedded GLSL raw string literals (`Aion::Shaders::StandardFragment` and `Aion::Shaders::VisibilityObjectCullCompute`) into `<= 8,000`-byte compile-time chunks concatenated into `.rodata` in `BuiltinShaders.cpp` (enforced via `static_assert`), eliminating Visual Studio 2019/2022 `/std:c++20` `error C2026: string too big, trailing characters truncated` while keeping every `Aion::Shaders::*` `const char*` symbol intact.
- **WebGL 2.0 `OpenGLDevice` State & Resource Cache Synchronization:** Enabled `OpenGLDevice` cached binding and destruction-invalidation paths (`OpenGLBuffer`, `OpenGLPipelineState`, `OpenGLRenderTarget`, `OpenGLSampler`, `OpenGLTexture`, `Shader`, `Texture`) when `GetBackendAPI() == GraphicsAPI::WebGL2`, preventing stale GL state caches when combining RHI pipelines (such as `Renderer2D` and `PostProcessPipeline`) on WebAssembly.
- **Fallback Environment Cubemaps (`GL_INVALID_OPERATION` Fix):** `Renderer` now binds valid `1x1` black fallback cubemaps to cubemap sampler units whenever IBL is disabled or no valid `EnvironmentMap` is bound, eliminating sampler-type validation errors on strict OpenGL and WebGL 2.0 drivers.
- **Emscripten & Compiler Cleanups:** Replaced `std::bit_cast<float>` in `SceneVisibilitySystem` with a `std::memcpy`-based `UintBitsToFloat` helper for broader Emscripten `libc++` portability, added `-sMINIFY_HTML=0` to `aion_configure_web_executable` in `Web.cmake`, avoided JS regex literals inside `EM_JS` / `aion_idbfs_pre.js`, and added a `default:` case in `Application::OnEvent` for `-Wswitch` cleanliness.

---

## 6. SDK Packaging & Distribution Updates

- **Expanded Runtime Shader Suite (`Common/shaders/` — `22` GLSL Files):**
  - `Common/shaders/` (and `share/Aion/shaders/`) adds `overlay2d.vert` and `overlay2d.frag`, bringing the total from `20` to **`22` runtime GLSL shader files** alongside synchronized embedded fallbacks in `BuiltinShaders.h` / `BuiltinShaders.cpp` and pre-compiled SPIR-V bytecode in `VulkanBuiltinShaders.h`.
- **Web Persistent Storage Pre-JS (`Web/lib/cmake/AionEngine/aion_idbfs_pre.js`):**
  - Installed alongside `Web/lib/cmake/AionEngine/Web.cmake` in the unified `AionSDK/` layout. Downstream Emscripten targets linking `Aion::AionEngine` or calling `aion_configure_web_executable(...)` automatically receive `-lidbfs.js`, `--pre-js .../aion_idbfs_pre.js`, and `-sMINIFY_HTML=0` with no manual linker flags required.

---

## 7. Upgrading from `2.0.0` to `2.0.1` (Compatibility & Migration Notes)

Aion SDK `2.0.1` is **100% source-compatible** with `2.0.0`:

1. **CMake `SameMajorVersion` Compatibility:**
   - `AionEngineConfigVersion.cmake` uses `SameMajorVersion`. A `2.0.1` SDK satisfies `find_package(AionEngine CONFIG REQUIRED)`, `find_package(AionEngine 2.0.0 CONFIG REQUIRED)`, and `find_package(AionEngine 2.0.1 CONFIG REQUIRED)`. Pin to `2.0.1` when your project depends on `Renderer2D`, `SetEnvironmentTransition`, or `FileSystem` save APIs:
     ```cmake
     find_package(AionEngine 2.0.1 CONFIG REQUIRED)
     ```
2. **Runtime Shader Directory Copy (`20` -> `22` Files):**
   - Projects using `copy_directory_if_different "${AION_COMMON_DIR}/shaders" ...` automatically pick up `overlay2d.vert` and `overlay2d.frag`. Any custom deployment script maintaining a hardcoded file list should add `overlay2d.vert` and `overlay2d.frag`.
3. **Cross-Backend 2D UI / HUD Rendering (`OnOverlayRender` vs `OnRender`):**
   - `Application::OnRender()`, `Shader`, `VertexArray`, and `RenderCommand` remain unchanged for existing OpenGL / WebGL 2.0 code. For portable 2D UI/HUD rendering across **Vulkan**, **OpenGL**, and **WebGL 2.0** (and to keep HUD colors unaffected by HDR tone mapping), submit 2D primitives via `Aion::Renderer2D` inside `Application::OnOverlayRender()`.
4. **Environment Map Transitions & Resource Lifetimes:**
   - `Renderer::SetEnvironmentMap(envMap)` continues to work unchanged and cancels any active `SetEnvironmentTransition(...)` (`blend = 0.0f`, clears secondary map). When transitioning repeatedly between environments (such as day/night or indoor/outdoor zones), keep your `std::shared_ptr<EnvironmentMap>` instances alive while the graphics context is active and release them in `Application::OnDestroy()` before `Renderer::Shutdown()`.

---

## 8. Known Limitations

1. **128-Joint Skeletal Skinning Limit:** Skeletal animation shaders across OpenGL, Vulkan, and WebGL 2.0 support up to **128 joints** per mesh skin; models exceeding 128 joints log a warning and fall back safely to unskinned static rendering.
2. **WebGL 2.0 / WebAssembly Platform Constraints:** Web builds execute single-threaded on the browser main thread (requiring **no** `SharedArrayBuffer` or `COOP`/`COEP` headers) and do not support Vulkan, compute shaders, SSBOs, indirect draws, bindless textures, or `glPolygonMode` wireframe rendering. On strict 16-sampler WebGL 2.0 GPUs (`MaxSampledTexturesPerStage < 18`), `SetEnvironmentTransition` automatically uses `AION_SINGLE_IBL_ONLY` (smooth dual-cubemap skybox blend + dominant IBL map). For Web save payloads `> 512 KB` (stored in IndexedDB without the synchronous `localStorage` mirror), call `FileSystem::FlushPersistentStorage()` immediately after critical checkpoints so asynchronous IndexedDB transactions begin before tab closure.
3. **Vulkan Sandbox `DebugOverlay` (ImGui UI):** The Sandbox developer `DebugOverlay` binds `imgui_impl_opengl3` on OpenGL and WebGL 2.0 and is bypassed under `--vulkan` while `DebugRenderer` 3D world-space lines remain active. Application-level 2D HUDs, panels, sprites, and outlines run natively across Vulkan, OpenGL, and WebGL 2.0 via `Aion::Renderer2D`.
