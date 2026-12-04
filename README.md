# Aion SDK

[![Version: 2.0.1](https://img.shields.io/badge/Version-2.0.1-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Standard: C++20](https://img.shields.io/badge/Standard-C%2B%2B20-blue.svg)](https://en.wikipedia.org/wiki/C%2B%2B20)
[![Graphics: OpenGL 4.3 / 3.3 Core](https://img.shields.io/badge/Graphics-OpenGL%204.3%20%2F%203.3%20Core-green.svg)](https://www.khronos.org/opengl/)
[![Graphics: Vulkan 1.1 / 1.3](https://img.shields.io/badge/Graphics-Vulkan%201.1%20%2F%201.3-red.svg)](https://www.vulkan.org/)
[![Graphics: WebGL 2](https://img.shields.io/badge/Graphics-WebGL%202-orange.svg)](https://www.khronos.org/webgl/)
[![Platforms: Windows | Linux | Web](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux%20%7C%20Web-lightgrey.svg)](#supported-platforms--compilers)

**Aion** is a modular, multi-backend 3D engine and framework written in standard C++20 supporting **OpenGL 4.3 / 3.3 Core Profile** and optional **Vulkan 1.1 / 1.3** for desktop rendering, alongside **WebGL 2.0 (OpenGL ES 3.0)** for WebAssembly. Aion SDK **2.0.1** provides a clean application lifecycle, an internal Render Hardware Interface (RHI) with zero graphics-API header leakage in public SDK headers, an RHI-backed post-tone-mapping 2D overlay pass (`Renderer2D`), GPU instancing, Two-Phase GPU Hierarchical Z-Buffer (HZB) occlusion culling, Cascaded & Point-Light Shadow Maps, 3D Clustered Forward Lighting, smooth dual-cubemap skybox & IBL environment transitions, an opt-in HDR Post-Processing Pipeline, KTX2/Basis Universal compressed textures, offline `.aionpkg` v2 asset cooking (`aion-cooker`), progressive resource streaming, cross-platform & Emscripten `IDBFS` persistent save storage, spatial 3D audio, and modern CMake integration.

This repository distributes the public Aion Software Development Kit (SDK), including public C++20 headers, prebuilt static libraries, CMake package configurations, 22 runtime shaders, offline tooling, comprehensive documentation, and external consumer examples.

---

## Supported Features

The Aion SDK 2.0.1 provides verified, fully implemented functionality:

- **Unified RHI & Multi-Backend Rendering:** Clean internal RHI isolating public `include/Aion/` headers from `<glad/glad.h>`, `<GLES3/gl3.h>`, and `<vulkan/vulkan.h>` (exposing only `RHIDefinitions.h` and `RHISynchronization.h`). Supports Desktop OpenGL 4.3 Core with automatic 3.3 Core fallback (`AION_FORCE_GL33=1`), optional Vulkan 1.1/1.3 (`AION_ENABLE_VULKAN=ON`, VMA, SPIR-V) with verified OpenGL/Vulkan visual parity (`0.466/255` MAE, `36.78 dB` PSNR), and WebGL 2.0 on Emscripten.
- **Backend-Specific GPU Optimizations (`BackendOptimizationConfig`):** Capability-driven Vulkan bindless descriptor indexing, optional `GL_ARB_bindless_texture`, `DontCare` attachment load/store ops and folded render-pass layout transitions, optional `VK_KHR_dynamic_rendering`, `VkPipelineCache`, GL/Vulkan command-state caching, OpenGL pass-invariant uniform hoisting, opaque state sorting, and `MultiDraw*IndirectCount`.
- **GPU-Driven Visibility & Instancing:** High-throughput `InstancedMesh` and `HierarchicalInstanceBatcher`, plus `SceneVisibilitySystem`, `HZBPyramid`, `GPUCullingPipeline`, and `IndirectDrawBuffer` for Two-Phase GPU HZB occlusion and spatial cluster culling with automatic CPU fallback on OpenGL 3.3 Core and WebGL 2.0.
- **Advanced Lighting, Shadows & Post-Processing:**
  - **Cascaded & Point-Light Shadows:** Default 4-cascade `DirectionalShadowMode::Cascaded` with practical splits and texel snapping, plus up to 4 omnidirectional `PointLight` depth cubemaps.
  - **3D Clustered Forward Lighting (`ClusteredLightCuller`):** Enabled by default, scaling up to 4,096 active local point/spot lights via GPU compute + SSBOs (Vulkan / GL 4.3+) or CPU + `RGBA32F` texture fallback (GL 3.3 / WebGL 2.0).
  - **HDR Post-Processing (`PostProcessPipeline`):** Opt-in (`PostProcessingConfig::Enabled = false` by default) `RGBA16F` HDR target (`RGBA8` fallback), ACES / Reinhard / None tone mapping, multi-resolution Bloom, and bilateral ambient-only SSAO.
  - **PBR, Image-Based Lighting (IBL) & Environment Transitions:** 5-slot PBR materials (Albedo, Normal, Metallic-Roughness, Emissive, Ambient Occlusion), procedural HDR sky, irradiance convolution, GGX prefiltered environment maps, split-sum BRDF LUT, and zero-stall dual-cubemap skybox + IBL blending (`Renderer::SetEnvironmentTransition`).
  - **Post-Tone-Mapping 2D Overlay Pass (`Renderer2D`):** Backend-independent 2D HUD, UI, sprite-atlas UV sub-rect, rotated quad, outline, thick line, and scissor-clipped rendering (`Application::OnOverlayRender()`, `<Aion/Renderer/Renderer2D.h>`) executing after HDR tone mapping across Vulkan, OpenGL, and WebGL 2.0.
- **Cooked Asset Pipeline & Progressive Resource Streaming:**
  - **KTX2 / Basis Universal (`KTX2Loader`):** `ETC1S` and `UASTC` transcoding + Zstandard decompression into native GPU `BC1`–`BC7`, `ETC2`/`EAC`, or `ASTC` formats with software `RGBA8` fallback (`TextureCapabilities`).
  - **Offline Asset Cooker (`aion-cooker`) & `.aionpkg` v1/v2:** Headless CLI (`bin/aion-cooker`) producing deterministic `.aionpkg` v2 packages with `StreamingIndex`, `StreamingPayloads`, and per-slice CRC32 integrity checks while preserving v1 compatibility.
  - **Resource Streaming (`ResourceStreaming`):** `AssetManager::LoadModelObjectStreamed` and `LoadTextureStreamed` provide immediate coarse residency with background mip/LOD refinement, priority-aware VRAM budget eviction (`Pinned` assets never evicted), and Vulkan dedicated transfer queue + VMA `VK_EXT_memory_budget` integration.
- **Application, Scene Graph, Persistent Storage, Audio & Concurrency:**
  - Lifecycle hooks (`OnCreate`, `OnUpdate`, `OnOverlayRender`, `OnRender`, `OnEvent`, `OnDestroy`, `Close`), hierarchical `Object3D` transforms, cameras (`PerspectiveCamera`, `OrthographicCamera`), `MeshFactory` primitives, glTF 2.0 / GLB skinning (up to 128 joints) and clip blending, SVG rasterization, cross-platform & WebAssembly `IDBFS` persistent save storage (`FileSystem::GetSaveDirectory`, `save://`, `FlushPersistentStorage`), 3D spatial `AudioSystem` (WAV/MP3/OGG via miniaudio), and prioritized `TaskSystem` worker queues.
- **Optional Platform-Toolchain & Unified SDK Architecture:**
  - Consolidated `AionSDK/` layout (`Windows/`, `Linux/`, `Web/`, `Common/`) with target-aware `AionEngineConfig.cmake` routing, `aion_configure_web_executable`, and automatic `aion_idbfs_pre.js` Web `/save` pre-initialization.
  - **Zero Web Toolchain Lock-In:** Native Windows and Linux builds never require Emscripten or Ninja.

---

## Supported Platforms & Compilers

- **Windows (`x86_64`):** Microsoft Visual C++ (MSVC) from Visual Studio 2019 or Visual Studio 2022 (`/std:c++20`), OpenGL 4.3 / 3.3 Core, and optional Vulkan 1.1 / 1.3.
- **Linux (`x86_64`):** GCC 10+ or Clang 10+ (`-std=c++20`), OpenGL 4.3 / 3.3 Core, and optional Vulkan 1.1 / 1.3.
- **WebAssembly (`wasm32`):** Emscripten SDK (`emsdk` `3.1.50` through `3.1.64+`) using `-std=c++20` and Ninja (`-G Ninja`), rendering via WebGL 2.0 (OpenGL ES 3.0).

---

## Graphics API & Technical Limitations

- **Desktop Backends:** OpenGL attempts **4.3 Core Profile** first and falls back automatically to **3.3 Core Profile** (`AION_FORCE_GL33=1` forces 3.3 Core). **Vulkan 1.1 / 1.3** is available on Windows and Linux when built with `-DAION_ENABLE_VULKAN=ON` (`ApplicationSpecification::Backend = Aion::GraphicsAPI::Vulkan`).
- **WebGL 2.0 Platform Constraints:** WebAssembly / WebGL 2.0 builds execute single-threaded on the browser main thread (requiring **no** `SharedArrayBuffer` or `COOP`/`COEP` headers) and do **not** support Vulkan, compute shaders, SSBOs, indirect draws, bindless textures, or `glPolygonMode` wireframe rendering. Engine subsystems automatically use CPU / texture fallbacks on WebGL 2.0.
- **Skeletal Skinning Limit:** Skeletal animation shaders support up to **128 joints** per mesh skin across OpenGL, Vulkan, and WebGL 2.0; models exceeding 128 joints log a warning and fall back to unskinned rendering.
- **Vulkan Sandbox `DebugOverlay`:** Under `--vulkan`, the Sandbox `DebugOverlay` bypasses `imgui_impl_opengl3` 2D widgets while keeping `DebugRenderer` 3D world-space lines active; application 2D HUDs and UI overlays run natively across Vulkan, OpenGL, and WebGL 2.0 via `Aion::Renderer2D`.
- **Browser Compatibility:** Web applications require a modern WebGL 2 browser (Chrome, Edge, Firefox, Safari 15+).

---

## SDK Installation Overview

1. Download the unified **2.0.1** release archive for your platform from GitHub Releases (e.g., `AionSDK-2.0.1-linux-x86_64-Release.tar.gz` or `AionSDK-2.0.1-windows-x86_64.zip`).
2. Verify the archive against official SHA-256 checksums in [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt):
   - Linux:
     ```bash
     sha256sum -c checksums/SHA256SUMS.txt
     ```
   - Windows (PowerShell):
     ```powershell
     Get-FileHash -Algorithm SHA256 .\AionSDK-2.0.1-windows-x86_64.zip
     ```
3. Extract the archive into your preferred installation directory (e.g., `C:\AionSDK` or `/opt/AionSDK`).
4. In your project's `CMakeLists.txt`, find and link `Aion::AionEngine`:
   ```cmake
   cmake_minimum_required(VERSION 3.16)
   project(MyGame CXX)

   set(CMAKE_CXX_STANDARD 20)
   set(CMAKE_CXX_STANDARD_REQUIRED ON)

   find_package(AionEngine 2.0.1 CONFIG REQUIRED)

   add_executable(MyGame main.cpp)
   target_link_libraries(MyGame PRIVATE Aion::AionEngine)

   if(EMSCRIPTEN)
       aion_configure_web_executable(MyGame
           ASSETS_DIR "${CMAKE_CURRENT_SOURCE_DIR}/assets"
           INITIAL_MEMORY 128MB
       )
   elseif(DEFINED AION_COMMON_DIR AND EXISTS "${AION_COMMON_DIR}/shaders")
       add_custom_command(
           TARGET MyGame POST_BUILD
           COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:MyGame>/assets/shaders"
           COMMAND ${CMAKE_COMMAND} -E copy_directory_if_different
               "${AION_COMMON_DIR}/shaders"
               "$<TARGET_FILE_DIR:MyGame>/assets/shaders"
       )
   endif()
   ```
5. Configure and build your project by pointing `CMAKE_PREFIX_PATH` to the unified `AionSDK` root:
   - **Native Desktop (Windows / Linux — no Emscripten or Ninja required):**
     ```bash
     cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/AionSDK
     cmake --build build --config Release
     ```
   - **WebAssembly (Emscripten):**
     ```bash
     emcmake cmake -S . -B build_web -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH -DCMAKE_PREFIX_PATH=/path/to/AionSDK
     cmake --build build_web
     ```

---

## Documentation

Detailed guides and release history are available in this repository:

- **[API Reference (`docs/API_REFERENCE.md`)](docs/API_REFERENCE.md)** — Comprehensive C++20 public API reference covering all subsystems, headers, signatures, ownership/concurrency rules, backend compatibility, and compilable examples.
- **[Release Notes 2.0.1](RELEASE_NOTES_2.0.1.md)** — Patch release notes covering cross-platform & Web `IDBFS` persistent save storage, `Renderer2D` post-tone-mapping 2D overlays, dual-cubemap environment transitions, and MSVC / WebGL 2.0 RHI fixes.
- **[Migration Guide (1.2.0 -> 2.0.0)](docs/MIGRATION_2.0.0.md)** — Upgrade checklist for projects migrating from `1.2.0` to `2.0.x` (`2.0.0 -> 2.0.1` is 100% source-compatible; see [Release Notes 2.0.1](RELEASE_NOTES_2.0.1.md)).
- **[Changelog](CHANGELOG.md)** — Version-by-version release history (`2.0.1`, `2.0.0`, `1.2.0`, `1.1.0`, `1.0.0`).
- **[Installation Guide](docs/installation.md)** — Prerequisites, Vulkan SDK setup, unified `AionSDK/` directory layout, `aion-cooker`, and archive verification.
- **[CMake Integration Guide](docs/cmake-integration.md)** — `Aion::AionEngine` targets, platform routing, Vulkan dependency behavior, 22-shader bundling, and `aion_configure_web_executable` / `aion_idbfs_pre.js`.
- **[Getting Started Guide](docs/getting-started.md)** — Build your first 2.0.1 application, select OpenGL or Vulkan, draw 2D HUD overlays, configure shadows/post-processing, and stream `.aionpkg` v2 assets.
- **[Troubleshooting Guide](docs/troubleshooting.md)** — Solutions for CMake discovery, `AION_FORCE_GL33=1`, Vulkan loader/validation diagnostics, and WebGL 2.0 / `IDBFS` deployment.
- **[Basic Application Example](examples/basic-application/)** — Minimal standalone consumer project with headless `--test` and `--vulkan` CLI support.
- Historical Release Notes: [2.0.0](RELEASE_NOTES_2.0.0.md) | [1.2.0](RELEASE_NOTES_1.2.0.md) | [1.1.0](RELEASE_NOTES_1.1.0.md)

---

## Example Project

A minimal, independently buildable application demonstrating SDK consumption is provided in [`examples/basic-application/`](examples/basic-application/).

- **Linux:**
  ```bash
  cd examples/basic-application
  cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/AionSDK -DCMAKE_BUILD_TYPE=Release
  cmake --build build
  ./build/basic-application
  ```

- **Windows:**
  ```cmd
  cd examples\basic-application
  cmake -S . -B build -DCMAKE_PREFIX_PATH=C:/AionSDK
  cmake --build build --config Release
  .\build\Release\basic-application.exe
  ```

---

## License

The Aion SDK is open-source software licensed under the **[MIT License](LICENSE)**.

Third-party libraries distributed with or utilized by the SDK (GLFW, GLAD, GLM, TinyGLTF, nlohmann/json, stb_image, miniaudio, stb_vorbis, Basis Universal, Zstandard Decompressor, Vulkan Memory Allocator, and Sandbox-only Dear ImGui) retain their respective original licenses and copyrights. Detailed attribution and full license texts are provided in **[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)**.
