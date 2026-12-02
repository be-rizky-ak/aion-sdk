# Changelog

All notable changes to the Aion SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-11-24

### Added
- **Unified Multi-Backend RHI & Optional Vulkan 1.1 / 1.3 Backend**:
  - Internal Render Hardware Interface (`IRHIDevice`, `IRHICommandList`, `IRHIPipelineState`, `IRHIRenderTarget`, `IRHIBuffer`, `IRHITexture`, `IRHISampler`, `IRHIResourceBinding`) decoupling public SDK headers under `include/Aion/` from `<glad/glad.h>`, `<GLES3/gl3.h>`, `<GLFW/glfw3.h>`, and `<vulkan/vulkan.h>`.
  - Public backend-neutral RHI descriptor headers `Aion/Renderer/RHI/RHIDefinitions.h` and `Aion/Renderer/RHI/RHISynchronization.h` (`GraphicsAPI::OpenGL`, `GraphicsAPI::Vulkan`, `GraphicsAPI::WebGL2`).
  - Optional desktop Vulkan 1.1 / 1.3 backend (`-DAION_ENABLE_VULKAN=ON`) with Vulkan Memory Allocator (VMA), embedded SPIR-V shaders, swapchain presentation (`FIFO`, `MAILBOX`, `IMMEDIATE`), `0x0` window minimization handling, and verified visual parity against OpenGL (`0.466 / 255` MAE, `36.78 dB` PSNR, zero Khronos validation errors).
  - Synchronized hardware capability probing (`GpuCapabilities` and `BackendCapabilities` with `DisabledFeatureReasons`) across Vulkan, OpenGL 4.x, OpenGL 3.3 Core (`AION_FORCE_GL33=1`), and WebGL 2.0.
- **Backend-Specific GPU Optimizations (`BackendOptimizationConfig` & `BackendOptimizationStats`)**:
  - Global bindless descriptor indexing on Vulkan (`VulkanBindlessManager` `Set 1` partially-bound update-after-bind table + `standard_bindless.frag`) with automatic fallback to cached per-material `VkDescriptorSet`s.
  - Optional `GL_ARB_bindless_texture` resident handle caching on desktop OpenGL verified via a live GLSL `#extension GL_ARB_bindless_texture : require` compile probe.
  - Vulkan `LoadOp::DontCare` / `StoreOp::DontCare` attachment ops, folded `VkRenderPass` `finalLayout` transitions eliminating standalone `vkCmdPipelineBarrier` calls, lazily-allocated transient attachments, and optional `VK_KHR_dynamic_rendering`.
  - Device-owned `VkPipelineCache`, command/device state caching on OpenGL and Vulkan with resource-destruction cache invalidation, OpenGL pass-invariant uniform hoisting, opaque draw state sorting `(Shader, Material, Mesh, quantized depth)`, `MultiDraw*IndirectCount` (`vkCmdDrawIndexedIndirectCount` / `glMultiDrawElementsIndirectCount`), and empty Two-Phase occlusion early-out.
- **Advanced Rendering Subsystems**:
  - **GPU Instancing**: `InstancedMesh`, `InstancedMeshComponent`, and octree-based `HierarchicalInstanceBatcher` supporting per-instance world transforms and color tints.
  - **GPU-Driven Visibility & Two-Phase HZB Occlusion Culling**: `SceneVisibilitySystem`, `HZBPyramid`, `GPUCullingPipeline`, `VisibilityConfig`, and `IndirectDrawBuffer` executing spatial cluster culling, HZB occlusion testing, and indirect draw compaction on Vulkan / OpenGL 4.3+ with automatic CPU fallback on OpenGL 3.3 Core and WebGL 2.0.
  - **Cascaded & Point-Light Shadow Mapping**: Directional Cascaded Shadow Maps (`DirectionalShadowConfig`, up to 4 cascades in `Texture2DArray`, practical log/uniform splits, texel-snapped stability, cascade blending) and omnidirectional point-light cubemap shadows (`PointShadowConfig`, up to 4 `TextureCube` linear radial depth maps with 3D tangent-disk PCF).
  - **HDR Post-Processing Pipeline (`PostProcessPipeline` & `PostProcessingConfig`)**: Opt-in offscreen `RGBA16F` HDR rendering (with `RGBA8` fallback), exposure and `ACES` / `Reinhard` / `None` tone mapping, thresholded multi-resolution `Bloom`, and view-space ambient-only bilateral `SSAO`.
  - **3D Clustered Forward Lighting (`ClusteredLightCuller` & `ClusteredLightingConfig`)**: View-frustum 3D cluster grid scaling up to 4,096 active local point and spot lights using GPU compute + SSBOs on Vulkan 1.1+ / OpenGL 4.3+ and CPU cluster assignment + `RGBA32F` texture fallback on OpenGL 3.3 Core and WebGL 2.0.
- **Asset Pipeline, Cooked Packages v2 & Resource Streaming**:
  - **KTX2 & Basis Universal Compressed Textures**: `KTX2Loader`, `TextureCapabilities`, and `TextureFormat` supporting `ETC1S` and `UASTC` transcoding, Zstandard (`Zstd`) supercompression decompression, hardware block-compressed uploads (`BC1`–`BC7`, `ETC2`/`EAC`, `ASTC` 4x4–12x12), and software `RGBA8` fallback.
  - **Offline Asset Cooker (`aion-cooker`) & `.aionpkg` v1/v2**: Standalone headless CLI tool (`bin/aion-cooker` supporting `cook`, `inspect`, `validate`) and `.aionpkg` (`FORMAT_VERSION = 2`) adding random-access `StreamingIndex` and `StreamingPayloads` with header, section, and per-slice IEEE 802.3 CRC32 verification while retaining backward compatibility with v1 packages.
  - **Progressive Resource Streaming (`ResourceStreaming`)**: `AssetManager::LoadModelObjectStreamed`, `LoadModelStreamed`, and `LoadTextureStreamed` with coarse mip-tail / base-LOD immediate residency, prioritized `TaskSystem` (`Low`, `Normal`, `High`, `Critical`), bounded per-frame GPU uploads, priority-aware VRAM budget eviction (`StreamingPriority::Pinned` never evicted), and Vulkan dedicated transfer queue + reusable staging pool + VMA `VK_EXT_memory_budget` queries.

### Improved
- **Desktop OpenGL Context Creation**: Attempts OpenGL 4.3 Core Profile first to enable compute shaders, SSBOs, and indirect drawing, falling back automatically to OpenGL 3.3 Core Profile when 4.3 is unavailable (`AION_FORCE_GL33=1` forces 3.3 Core).
- **Material & Scene Capabilities**: Added ambient occlusion texture slot (`Material::SetAOTexture`), per-renderer shadow toggles (`MeshRenderer::CastShadows` / `ReceiveShadows`), `PointLight::CastShadows`, `Object3D::SetVisible`, and backend-agnostic `Renderer::RequestScreenshot`.
- **SDK Distribution & Runtime Shaders**: Expanded `Common/shaders/` from 2 shaders to 20 runtime GLSL shaders, bundled `bin/aion-cooker` in native SDK distributions, and updated `THIRD-PARTY-NOTICES.txt` with Basis Universal, Zstandard Decompressor, and Vulkan Memory Allocator (VMA).

### Changed
- **Default Rendering Modes**: `DirectionalShadowConfig::Mode` now defaults to `DirectionalShadowMode::Cascaded` (4 cascades), and `ClusteredLightingConfig::Enabled` now defaults to `true`. `PostProcessingConfig::Enabled` remains `false` by default.
- **Vulkan CMake Dependency Resolution**: When consuming an SDK built with `AION_ENABLE_VULKAN=ON`, `AionEngineConfig.cmake` requires the Vulkan loader (`find_dependency(Vulkan REQUIRED)`). Default OpenGL SDK builds (`AION_ENABLE_VULKAN=OFF`) require no Vulkan dependencies.

### Breaking Changes
- **Major Semantic Version Increment (`2.0.0`)**: `AionEngineConfigVersion.cmake` enforces `SameMajorVersion`; downstream projects pinning `find_package(AionEngine 1.2.0 ...)` must update their requested version to `2.0.0` (or omit the version constraint).
- **`RenderStateGuard.h` Header Decoupling**: Removed `#include <glad/glad.h>` and raw OpenGL state member variables from `Aion/Renderer/RenderStateGuard.h` in favor of a backend-neutral pImpl (`IRHIDevice` / `RenderStateSnapshot`). Consumer `.cpp` files relying on transitive GLAD includes from `RenderStateGuard.h` must `#include <glad/glad.h>` directly.
- **Custom Shader Copy Rules**: Projects manually copying only `standard.vert` and `standard.frag` from `Common/shaders/` must copy the full 20-shader `Common/shaders/` directory when deploying external shader assets.

### Compatibility and Requirements
- **Native Desktop Requirements**: Standard C++20 compiler (MSVC 2019/2022 on Windows, GCC 10+/Clang 10+ on Linux) and CMake 3.16+. Neither Emscripten nor Ninja is required for native builds. Vulkan SDK / loader is required only when linking against an SDK compiled with `AION_ENABLE_VULKAN=ON`.
- **WebAssembly Requirements**: Emscripten SDK (`emsdk` 3.1.50 through 3.1.64+) and Ninja (`-G Ninja`), required only when building for WebGL 2.0.
- **Asset & API Compatibility**: Core C++20 APIs (`Application`, `Window`, `Renderer::Init`, `TaskSystem`, `Mesh`, `Material`, `AssetManager`) retain source compatibility via defaulted parameters, and `.aionpkg` v1 packages continue to load cleanly without recooking.

### Known Limitations
- **Skeletal Skinning Limit**: Skeletal animation shaders support up to 128 joints per mesh skin across OpenGL, Vulkan, and WebGL 2.0; models exceeding 128 joints log a warning and fall back to unskinned rendering.
- **WebGL 2.0 Platform Constraints**: WebAssembly / WebGL 2.0 builds run single-threaded on the main browser thread (no `SharedArrayBuffer` / `pthreads`) and do not support Vulkan, compute shaders, SSBOs, indirect draws, bindless textures, or `glPolygonMode` wireframe rendering.
- **Vulkan Sandbox `DebugOverlay`**: Under `--vulkan`, `DebugOverlay` bypasses `imgui_impl_opengl3` 2D widgets while keeping `DebugRenderer` 3D world-space debug lines active.

## [1.2.0] - 2026-11-12

### Added
- **WebAssembly & WebGL 2 Platform Support**:
  - Full support for compiling Aion Engine and applications to WebAssembly via Emscripten and rendering via WebGL 2 (OpenGL ES 3.0).
  - Emscripten OpenGL header mapping using `<GLES3/gl3.h>` and GLAD emulation when targeting Web.
  - Non-blocking browser main loop integration via `emscripten_set_main_loop_arg` in `Application::Run()`.
  - Automated shader adaptation (`AdaptShaderSourceForWebGL2`) converting GLSL 330 core shaders to GLSL ES 3.00 with precision qualifiers.
  - WebGL 2 rendering pipeline adjustments (graceful skipping of desktop-only `glPolygonMode` wireframe rendering, fallback from `glDrawBuffer` to `glDrawBuffers`, texture clamp adaptation to `GL_CLAMP_TO_EDGE` for depth textures, and shadow map filtering compatibility).
  - Synchronous main-thread model loading fallback for `AssetManager::LoadModelAsync` under Web to comply with single-threaded browser environments without `SharedArrayBuffer`.
  - Emscripten Virtual File System (VFS) integration with asset preloading (`--preload-file`).
- **Web Export Workflow & Automation Scripts**:
  - Cross-platform web build and packaging scripts: `build_web.sh` (Linux/macOS) and `build_web.ps1` (Windows PowerShell).
  - Automatic toolchain detection and environment configuration for Emscripten SDK (`emsdk`) and Ninja build generator.
  - Isolated web export directory (`build_web/export/`) producing ready-to-host static files (`index.html`, `sandbox.html`, `sandbox.js`, `sandbox.wasm`, `sandbox.data`, and `export_manifest.json`).
  - Responsive HTML5 shell template (`web/shell.html`) with WebGL 2 feature detection and interactive loading status indicator.
- **Unified SDK Distribution Architecture**:
  - Canonical SDK distribution root: `dist/sdk/AionSDK/`.
  - Structured platform subdirectories: `Windows/`, `Linux/`, `Web/`, and `Common/`.
  - Shared engine shaders, Web shell template, and developer examples housed in `Common/`.
  - Bundled complete prebuilt WebGL 2 Sandbox demonstration in `Examples/Sandbox/Web/`, enabling static web hosting without any compiler or SDK tools installed.
- **Cross-Platform CMake Package Integration**:
  - Target-aware CMake discovery via `AionEngineConfig.cmake` and `AionEngineConfigVersion.cmake` at the SDK root.
  - Automatic platform routing: native consumers link native static libraries (`AionEngine`, `glad`, `glfw`), while Emscripten consumers link the Web target.
  - Dedicated CMake helper module `cmake/platform/Web.cmake` providing `aion_configure_web_executable` for external downstream projects compiling to WebAssembly.

### Improvements
- **Optional Platform-Toolchain Architecture**:
  - Strict decoupling of native and Web development requirements.
  - Native Windows and Linux development workflows require zero Web tools (neither Emscripten nor Ninja is needed).
  - Packaging scripts support `--native-only` flag to build and stage native SDK packages cleanly without Web toolchains present.
  - Missing Web tools produce clear, actionable diagnostic messages only when Web export or packaging is requested.
- **CMake & Packaging Verification**:
  - Robust platform compatibility enforcement in SDK version checks to prevent accidental mixing of native and Web SDK distributions.
  - Packaging scripts (`package.bat`, `package.sh`) automatically clean competing or legacy SDK roots and verify archive checksums, file structure, source path cleanliness, and consumer linking.

### Compatibility and Requirements
- **Native Development Requirements**: Standard C++20 compiler (MSVC 2019/2022 on Windows, GCC 10+/Clang 10+ on Linux) and CMake 3.16+. Emscripten and Ninja are not required.
- **Web Development Requirements**: Emscripten SDK (`emsdk` versions 3.1.50 through 3.1.64+) and Ninja build generator (`-G Ninja`).
- **Backward Compatibility**: Fully backward compatible with Aion SDK 1.1.0 and 1.0.0. All existing native APIs and application code remain compatible without changes.

### Known Limitations
- **Web Single-Threaded Execution**: WebAssembly builds execute on the browser's main thread without multi-threading or worker pools, avoiding `SharedArrayBuffer` cross-origin isolation requirements.
- **Skeletal Skinning Limit**: Skeletal animation shaders support up to 128 joints per model across desktop and Web targets; models exceeding 128 joints fallback to unskinned rendering with a diagnostic warning.

## [1.1.0] - 2026-11-09

### Added
- **Audio Subsystem**:
  - Reusable, low-latency audio subsystem (`Aion::AudioSystem`, `AudioClip`, `AudioSource`, `AudioListener`, `AudioCategory`).
  - Decoding support for WAV, MP3, and OGG Vorbis audio formats via integrated miniaudio and stb_vorbis.
  - Spatial 3D audio listener and positional source components (`AudioListener`, `AudioSource`) with 3D attenuation and directional orientation.
  - Independent volume categories and mixing channels (`Master`, `Music`, `SFX`).
  - Concurrent one-shot sound effect playback (`AudioSystem::PlayOneShot`).
  - Audio clip caching (`AssetManager::LoadAudioClip`) and streaming for background music.
  - Graceful fallback and dummy device handling for headless Linux / CI environments without physical audio hardware.
  - Automated test suite `AudioSystemTest` validating audio subsystem lifecycle and controls.
- **Task System and Concurrency**:
  - Multi-threaded worker pool (`Aion::TaskSystem`) with task queue synchronization, worker thread lifecycle, and `std::future` task tracking.
  - Safe thread shutdown and task completion barriers.
- **Configurable Console Logging**:
  - Centralized diagnostic sink (`Aion::Log`) with build-time and runtime toggling (`AION_ENABLE_CONSOLE_LOG`).
  - Per-configuration defaults: enabled in Debug builds, suppressed in Release builds.
  - Runtime override via `Aion::Log::SetConsoleLoggingEnabled` and `ApplicationSpecification.EnableConsoleLogging`.
- **Animation System Extensions**:
  - Configurable playback speed multiplier (`SetPlaybackSpeed`, `GetPlaybackSpeed`).
  - Playback control and telemetry queries (`Reset()`, `IsPlaying()`, `GetClipNames()`).
- **Asset Pipeline & Importers**:
  - SVG asset rasterization and texture generation (`Aion::SVGImporter`).
  - Standalone 8-bit and floating-point HDR image container abstraction (`Aion::Image`).

### Rendering
- Seamless 360-degree equirectangular skybox mapping and fullscreen quad background rendering pass.
- Aspect ratio (2:1) validation for equirectangular environment textures.
- Render state protection disabling face culling and depth test during cubemap rendering.
- Standalone `RenderCommand` viewport management and `VertexArray` state encapsulation.

### Fixed
- Ensured deterministic cleanup of `TextureLibrary` during renderer shutdown to prevent `glDeleteTextures` segfaults during static destruction after OpenGL context termination.
- Resolved black window rendering in external SDK consumers by standardizing camera aspect ratio and default look-at orientations.

### Build and SDK
- Pinned `external/miniaudio` Git submodule to release 0.11.26 and eliminated duplicate third-party header vendoring.
- Unified SDK packaging scripts (`package.sh` and `package.bat`) with multi-configuration staging (`dist/sdk/<Config>/AionSDK` and `dist/sandbox/<Config>/AionSandbox`).
- Automatic generation of release archives (`.tar.gz`, `.zip`) and SHA-256 checksums (`SHA256SUMS.txt`).
- Exported CMake target `Aion::AionEngine` automatically resolves `Threads::Threads` and `OpenGL::GL` dependencies for downstream consumers.

### Breaking Changes
- **None**. All changes in 1.1.0 are strictly backward compatible additions adhering to minor semantic versioning.

### Known Limitations
- **Skeletal Skinning Limit**: Skeletal animation shaders support up to 128 joints per model; models exceeding 128 joints fallback to unskinned rendering with a diagnostic warning.

## [1.0.0] - 2026-11-03

### Added
- **Core Engine Subsystems**:
  - Modular `Application` lifecycle architecture supporting `OnCreate`, `OnUpdate`, `OnRender`, `OnEvent`, and `OnDestroy` hooks.
  - Scene graph with hierarchical `Object3D` parent-child transforms, world/local matrix caching, and bounding volume computation.
  - Component-based architecture featuring `CameraComponent`, `CameraControllerComponent`, `MeshRenderer`, `ModelComponent`, `AnimationComponent`, and `RotatorComponent`.
  - Event dispatch system for window lifecycle, mouse, keyboard, and resize events.
- **Rendering Subsystem**:
  - OpenGL 3.3 Core Profile forward renderer with depth testing, viewport management, and render state guards.
  - Camera system supporting `PerspectiveCamera` and `OrthographicCamera` with frustum culling.
  - Primitive mesh generation via `MeshFactory` (Cube, Plane, Sphere, Capsule).
  - Material system supporting base color, metallic, roughness, and emissive properties.
  - Image-Based Lighting (IBL) environment map generation and procedural sky lighting.
  - Built-in GLSL 330 standard shaders (`share/Aion/shaders/standard.vert`, `standard.frag`) with embedded C++ fallback shaders.
- **Asset Pipeline**:
  - 3D model importer supporting glTF and binary GLB formats via TinyGLTF.
  - Skeletal mesh skinning support with up to 128 joints per model and animation clip blending.
  - 2D texture loading and GPU uploading via stb_image.
  - Virtual File System (VFS) with deterministic asset catalog manifests (`share/Aion/vfs_manifest.json`).
- **CMake SDK Integration & Distribution**:
  - Standard CMake package export providing `find_package(AionEngine CONFIG REQUIRED)`.
  - Modern CMake imported target `Aion::AionEngine` automatically linking required dependencies.
  - Semantic versioning config `AionEngineConfigVersion.cmake` with `SameMajorVersion` compatibility.
  - Multi-configuration packaging workflow supporting a unified Windows x64 SDK archive (`AionSDK-1.0.0-windows-x86_64.zip`) containing both Debug and Release static libraries in dedicated subdirectories (`lib/Debug/` and `lib/Release/`) with automatic CMake configuration mapping and MSVC runtime compatibility (MSVC only; Linux SDK distribution is out of scope for initial release).
- **Documentation & Examples**:
  - Comprehensive guides for getting started, installation, CMake integration, and troubleshooting.
  - Minimal, standalone external consumer example project (`examples/basic-application/`).
