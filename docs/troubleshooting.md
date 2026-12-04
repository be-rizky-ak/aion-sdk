# Troubleshooting Guide

This guide covers common issues encountered when configuring, building, and running projects with **Aion SDK 2.0.1** across native desktop (**Windows** and **Linux**, OpenGL 4.3/3.3 Core and Vulkan 1.1/1.3) and **WebAssembly (WebGL 2.0)**.

---

## 1. CMake Configuration & Version Issues

### Symptom: `Could not find a configuration file for package "AionEngine" that is compatible with requested version "1.2.0"`

```text
CMake Error at CMakeLists.txt:X (find_package):
  Could not find a configuration file for package "AionEngine" that is
  compatible with requested version "1.2.0".
  The following configuration files were considered but not accepted:
    .../AionSDK/AionEngineConfig.cmake, version: 2.0.1
```

**Cause:** `AionEngineConfigVersion.cmake` enforces **`SameMajorVersion`** semantic versioning. A `1.x` version constraint does not match `2.x` (`2.0.0` / `2.0.1`).  
**Solution:** Update `find_package` to `2.0.1` (or `2.0.0`, or remove the version pin) and review [`docs/MIGRATION_2.0.0.md`](MIGRATION_2.0.0.md):
```cmake
find_package(AionEngine 2.0.1 CONFIG REQUIRED)
```

---

### Symptom: `Could not find a package configuration file provided by "AionEngine"` (Native Desktop)

**Cause:** CMake cannot locate `AionEngineConfig.cmake`.  
**Solution:** Point `-DCMAKE_PREFIX_PATH` to the extracted unified `AionSDK` root directory (which contains `AionEngineConfig.cmake`):
```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/AionSDK
```

---

### Symptom: `Could not find a package configuration file provided by "AionEngine"` (Emscripten Web)

**Cause:** Emscripten's toolchain defaults `CMAKE_FIND_ROOT_PATH_MODE_PACKAGE=ONLY`, ignoring host `CMAKE_PREFIX_PATH` entries.  
**Solution:** Add `-DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH` when invoking `emcmake cmake`:
```bash
emcmake cmake -S . -B build_web \
    -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH \
    -DCMAKE_PREFIX_PATH=/path/to/AionSDK
```

---

### Symptom: `Could NOT find Vulkan (missing: Vulkan_LIBRARY Vulkan_INCLUDE_DIR)`

**Cause:** You are configuring against an Aion SDK package built with `-DAION_ENABLE_VULKAN=ON`, which invokes `find_dependency(Vulkan REQUIRED)` in `AionEngineConfig.cmake`, on a machine without the Vulkan loader/headers installed.  
**Solution:**
- **Windows:** Install the LunarG Vulkan SDK and verify the `VULKAN_SDK` environment variable is set (reopen your terminal/IDE after installation).
- **Linux (Debian/Ubuntu):**
  ```bash
  sudo apt-get install -y libvulkan-dev vulkan-tools mesa-vulkan-drivers vulkan-validationlayers
  ```
- Alternatively, use the standard OpenGL SDK build (`AION_ENABLE_VULKAN=OFF`), which has zero Vulkan dependencies.

---

### Symptom: Missing OpenGL Symbols (`GLuint`, `glEnable`) After Upgrading from `1.2.0`

**Cause:** In `2.0.x`, public headers under `include/Aion/` (including `Aion/Renderer/RenderStateGuard.h`) no longer transitively `#include <glad/glad.h>`.  
**Solution:** Add `#include <glad/glad.h>` directly in any desktop `.cpp` file that makes raw OpenGL calls, or migrate 2D UI/HUD rendering to `<Aion/Renderer/Renderer2D.h>` (`Application::OnOverlayRender()`) so it runs portably across Vulkan, OpenGL, and WebGL 2.0.

---

## 2. Desktop OpenGL & Vulkan Runtime Issues

### Symptom: Driver Quirks with OpenGL 4.3 Compute / Indirect / Bindless Paths (`AION_FORCE_GL33=1`)

**Cause:** On desktop Windows and Linux, Aion 2.0.1 requests an **OpenGL 4.3 Core Profile** context first (falling back automatically to **3.3 Core** if 4.3 context creation fails). On older or buggy drivers with incomplete OpenGL 4.3 compute/SSBO/indirect implementations, forcing the battle-tested OpenGL 3.3 Core path isolates driver issues immediately.  
**Solution:** Set `AION_FORCE_GL33=1` in the environment before launching the executable:
- **Linux:**
  ```bash
  AION_FORCE_GL33=1 ./build/MyAionGame
  ```
- **Windows (PowerShell):**
  ```powershell
  $env:AION_FORCE_GL33 = "1"
  .\build\Release\MyAionGame.exe
  ```
You can also inspect `Renderer::GetCapabilities().DisabledFeatureReasons` (`<Aion/Renderer/RHI/RHIDefinitions.h>`) or toggle individual optimizations in `Aion::BackendOptimizationConfig` (`PreferConventionalBinding = true`, `EnableStateCaching = false`, etc.).

---

### Symptom: `[Application] Vulkan backend requested but AION_ENABLE_VULKAN is not enabled. Falling back to OpenGL.`

**Cause:** Application code requested `GraphicsAPI::Vulkan` (or passed `--vulkan`), but the linked `AionEngine` library was compiled with `-DAION_ENABLE_VULKAN=OFF` (the default OpenGL-only build).  
**Solution:** Link against an SDK built with `-DAION_ENABLE_VULKAN=ON` and ensure a Vulkan 1.1+ ICD driver (hardware GPU driver or Mesa `lavapipe`/`llvmpipe` on headless Linux) is installed. Check `vulkaninfo --summary` to confirm the Vulkan loader sees a valid physical device.

---

### Symptom: Sandbox ImGui `DebugOverlay` or Custom Raw-GL 2D UI Does Not Appear Under `--vulkan`

**Cause:** `DebugOverlay` binds `imgui_impl_opengl3` (and `Shader` / `VertexArray` / `RenderCommand` issue direct OpenGL calls). Under `GraphicsAPI::Vulkan`, 2D ImGui widget calls are intentionally bypassed so rendering proceeds cleanly without validation errors, while `DebugRenderer` 3D world-space lines/axes/AABBs remain active.  
**Solution:** Run with OpenGL (default / `--opengl`) when interactive ImGui `DebugOverlay` panels are needed, and build application 2D HUDs, panels, sprites, outlines, and clipped UI layers with `Aion::Renderer2D` (`<Aion/Renderer/Renderer2D.h>`) inside `Application::OnOverlayRender()`, which renders natively after HDR tone mapping across Vulkan, OpenGL, and WebGL 2.0.

---

### Symptom: Application Failed to Initialize Window or Graphics Context on Headless Linux / CI

**Cause:** No active X11 display server is available for GLFW window/context creation (affects both OpenGL and Vulkan surface creation).  
**Solution:** Run under `xvfb-run`:
```bash
xvfb-run -a -s "-screen 0 1280x720x24" ./build/MyAionGame --test
```

---

### Symptom: Console Logging Is Silent in `Release` Builds

**Cause:** `AION_ENABLE_CONSOLE_LOG` defaults to `AUTO` (`1` in `Debug`, `0` in `Release`/`RelWithDebInfo`/`MinSizeRel`).  
**Solution:** Set `.EnableConsoleLogging = true` in `ApplicationSpecification`, call `Aion::Log::SetConsoleLoggingEnabled(true)`, or pass `-DAION_ENABLE_CONSOLE_LOG=ON` at CMake configure time.

---

## 3. Windows MSVC Build Issues

### Symptom: `error LNK2038: mismatch detected for 'RuntimeLibrary'`

**Cause:** Mixing `/MDd` (Debug) and `/MD` (Release) static libraries.  
**Solution:** Link via `find_package(AionEngine CONFIG REQUIRED)` and `Aion::AionEngine`. The SDK automatically maps `Debug -> Windows/lib/Debug/` (`/MDd`) and `Release`, `RelWithDebInfo`, and `MinSizeRel -> Windows/lib/Release/` (`/MD`).

---

## 4. Asset Cooking, `.aionpkg` & Resource Streaming Issues

### Symptom: `[aion-cooker] Unsupported newer package version` or CRC32 Validation Failure

**Cause:** The `.aionpkg` file is corrupted, truncated, or generated by an incompatible newer format version (`> FORMAT_VERSION (2)`). Note that `FORMAT_VERSION = 1` packages load automatically in `2.0.x` without recooking.  
**Solution:** Run `aion-cooker validate <path.aionpkg>` to diagnose header, section, or mip/LOD slice CRC32 errors, and re-cook from source `.glb`/`.gltf` with `--force`:
```bash
aion-cooker cook assets/models/model.glb -o assets/models/model.aionpkg --force
```

---

### Symptom: Streamed Assets Stay at Coarse Resolution

**Cause:** Either `AssetManager::Update()` is not being called in a custom loop (note: `Application::Run()` calls it automatically), or `StreamingConfig` VRAM budgets (`GlobalMemoryBudgetBytes` / `TextureMemoryBudgetBytes` / `GeometryMemoryBudgetBytes`) are saturated by higher-priority or `Pinned` assets.  
**Solution:** Inspect `AssetManager::GetStreamingStats()` (`OverGlobalBudget`, `OverTextureBudget`, `OverGeometryBudget`, `PendingRequests`, `ResidentTextureBytes`) and raise `StreamingConfig` budgets or unpin non-essential assets (`AssetManager::UnpinTexture` / `UnpinModel`).

---

## 5. WebAssembly & WebGL 2.0 Issues

### Symptom: Browser Fails to Load `.wasm` or `.data` (`Failed to fetch` or MIME Type Error)

**Cause:** Opening `.html` via `file://` (blocked by browser CORS policies) or serving `.wasm` without `application/wasm`.  
**Solution:** Serve over HTTP (`python3 -m http.server 8080 -d build_web`) and configure production web servers with `.wasm -> application/wasm`, `.data -> application/octet-stream`, and `.js -> application/javascript`.

---

### Symptom: Compute Shaders, Indirect Draws, Wireframe, or Worker Threads Inactive on Web

**Cause:** By design, WebGL 2.0 (OpenGL ES 3.0) does **not** support Vulkan, compute shaders, SSBOs, `MultiDraw*Indirect`, bindless textures, or `glPolygonMode` wireframe rendering, and Aion Web builds run single-threaded on the main browser thread so standard static web hosts work **without** `SharedArrayBuffer` or `Cross-Origin-Opener-Policy` / `Cross-Origin-Embedder-Policy` (`COOP`/`COEP`) headers.  
**Solution:** No action is required—`SceneVisibilitySystem` uses CPU culling, `ClusteredLightCuller` packs clusters into an `RGBA32F` texture, `KTX2Loader` transcodes to WebGL 2-supported `ETC2` / `BC` / `ASTC` / `RGBA8`, and `AssetManager` executes deterministic main-thread loading automatically.

---

### Symptom: Web Save Files (`> 512 KB`) Not Persisted Across Abrupt Browser Tab Termination

**Cause:** On WebAssembly, `FileSystem` mounts Emscripten `IDBFS` at `/save` via `aion_idbfs_pre.js` (`-lidbfs.js`). Files `<= 512 KB` are mirrored synchronously to `window.localStorage` on close, whereas larger files (`> 512 KB`) persist exclusively through asynchronous IndexedDB commits (`~250 ms` debounced `FS.syncfs(false, ...)`).  
**Solution:** Write user saves under `FileSystem::GetSaveDirectory("MyApp")` or `save://...` (rather than volatile paths outside `/save`), and call `Aion::FileSystem::FlushPersistentStorage()` immediately after critical checkpoints or large (`> 512 KB`) save writes so the IndexedDB sync begins right away without waiting for the debounce timer.

---

## 6. Model Importing & Skeletal Skinning Limitations

### Symptom: `[ModelImporter] Warning: Mesh skin exceeds 128 joints`

**Cause:** Skeletal animation shaders across OpenGL, Vulkan, and WebGL 2.0 support up to **128 joints** per mesh skin.  
**Solution:** Split or author rigged glTF/GLB meshes within 128 joints per skin; meshes exceeding 128 joints safely render unskinned.
