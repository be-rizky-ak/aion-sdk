# Aion Engine SDK 2.0.0 Release Notes

**Version:** `2.0.0` (`v2.0.0`, upgrading from `1.2.0`)  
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

Aion Engine SDK **2.0.0** represents a generational architectural leap over `1.2.0`, transitioning Aion from a single-backend OpenGL 3.3 / WebGL 2 forward renderer into a **multi-backend, GPU-driven 3D engine and asset-streaming framework** while preserving clean C++20 source ergonomics for application developers:

- **Unified Multi-Backend RHI & Strict Header Isolation:** All rendering subsystems now sit atop an internal Render Hardware Interface (`IRHIDevice`, `IRHICommandList`, `IRHIPipelineState`, `IRHIRenderTarget`, `IRHIBuffer`, `IRHITexture`, `IRHISampler`, `IRHIResourceBinding`). Public SDK headers under `include/Aion/` expose **zero** `<glad/glad.h>`, `<GLES3/gl3.h>`, `<GLFW/glfw3.h>`, or `<vulkan/vulkan.h>` includes, publishing only backend-neutral descriptors in `Aion/Renderer/RHI/RHIDefinitions.h` and `Aion/Renderer/RHI/RHISynchronization.h`.
- **Production Vulkan 1.1 / 1.3 Backend & OpenGL 4.3+ Tiering:** Alongside desktop OpenGL (upgraded to request OpenGL 4.3 Core for compute/SSBO/indirect paths with seamless OpenGL 3.3 Core fallback) and WebGL 2.0, Aion 2.0.0 introduces an optional Vulkan 1.1/1.3 backend backed by Vulkan Memory Allocator (VMA) and pre-compiled SPIR-V shaders with verified visual parity against OpenGL.
- **Capability-Driven Backend Optimizations:** Global bindless descriptor indexing on Vulkan (`VulkanBindlessManager`), optional `GL_ARB_bindless_texture` on OpenGL, folded render-pass layout transitions and `DontCare` attachment ops, optional `VK_KHR_dynamic_rendering`, pipeline/descriptor/command-state caching, OpenGL pass-invariant uniform hoisting, opaque state sorting, and `MultiDraw*IndirectCount`.
- **Advanced Real-Time Rendering Suite:** GPU instancing (`InstancedMesh`, `HierarchicalInstanceBatcher`), Two-Phase GPU Hierarchical Z-Buffer (HZB) occlusion and spatial cluster culling (`SceneVisibilitySystem`, `HZBPyramid`, `GPUCullingPipeline`), Cascaded Shadow Maps (CSM) and omnidirectional point-light cubemap shadows, an opt-in HDR Post-Processing Pipeline (`PostProcessPipeline`: HDR `RGBA16F`, ACES/Reinhard tone mapping, multi-resolution Bloom, bilateral SSAO), and 3D Clustered Forward Lighting (`ClusteredLightCuller`, up to 4,096 local lights).
- **Cooked Asset Pipeline & Progressive Resource Streaming:** KTX2 / Basis Universal (`ETC1S` / `UASTC`) + Zstandard compressed texture loading (`KTX2Loader`), the headless offline `aion-cooker` CLI (`bin/aion-cooker`), random-access `.aionpkg` v2 packages (`StreamingIndex` / `StreamingPayloads` with per-slice CRC32 verification), and priority-aware background texture mip and geometry LOD streaming (`ResourceStreaming`) within explicit VRAM budgets.

For step-by-step upgrade guidance from `1.2.0`, see the **[Migration Guide (`docs/MIGRATION_2.0.0.md`)](docs/MIGRATION_2.0.0.md)**.

---

## 2. Rendering Architecture

### 2.1 Unified Internal RHI & Public SDK Isolation
- **Decoupled Renderer Boundary:** `Aion::Renderer`, `Mesh`, `Material`, `Texture`, `Shader`, `EnvironmentMap`, and `RenderStateGuard` communicate through Aion's internal RHI rather than issuing raw OpenGL calls in public headers.
- **Clean Public Headers:** Installed SDK headers (`include/Aion/**`) exclude internal `Renderer/RHI/OpenGL/*`, `Renderer/RHI/Vulkan/*`, and `IRHI*.h` implementation headers, exposing only `Aion/Renderer/RHI/RHIDefinitions.h` and `Aion/Renderer/RHI/RHISynchronization.h`. `RenderStateGuard` uses a backend-neutral pImpl (`IRHIDevice::CaptureState` / `RestoreState` via `RenderStateSnapshot`).
- **Backend Selection:** Applications select the active graphics API via `ApplicationSpecification::Backend` (`GraphicsAPI::OpenGL`, `GraphicsAPI::Vulkan`, or `GraphicsAPI::WebGL2` on Emscripten). If `GraphicsAPI::Vulkan` is requested on a build compiled without `-DAION_ENABLE_VULKAN=ON`, `Application` logs a clear diagnostic and falls back automatically to `GraphicsAPI::OpenGL`.

### 2.2 Desktop OpenGL 4.3+ with Automatic 3.3 Core Fallback
- On desktop Windows and Linux, `Window` first attempts to create an **OpenGL 4.3 Core Profile** context to unlock compute shaders, shader storage buffer objects (SSBOs), and multi-draw indirect submission.
- If OpenGL 4.3 Core is unavailable on the host driver, `Window` automatically retries and initializes an **OpenGL 3.3 Core Profile** context without crashing.
- Setting the environment variable `AION_FORCE_GL33=1` (or `true`) forces OpenGL 3.3 Core context creation and capability paths for deterministic testing and legacy driver troubleshooting.

### 2.3 Optional Vulkan 1.1 / 1.3 Backend (`AION_ENABLE_VULKAN`)
- Enabled at engine CMake configure time via `-DAION_ENABLE_VULKAN=ON` (default `OFF` to preserve zero Vulkan SDK requirements for OpenGL-only builds; automatically forced `OFF` on Emscripten).
- Integrates **Vulkan Memory Allocator (VMA)** for device-local, host-visible ring, and transient attachment allocations, growable per-frame descriptor pool chains (`MAX_FRAMES_IN_FLIGHT = 2`), swapchain recreation (`FIFO`, `MAILBOX`, `IMMEDIATE`), zero-area window minimization handling (`0x0`), and embedded Vulkan 1.1/1.2 SPIR-V shader modules.
- Coordinate and color conventions are aligned internally (`VK_KHR_maintenance1` negative-height viewport Y-flip on main swapchain passes, `[0, 1]` clip-Z remapping, and linear/sRGB texture format matching) so scene, camera, and gameplay code remain 100% backend-agnostic.

### 2.4 Capability Reporting (`GpuCapabilities` & `BackendCapabilities`)
- `Renderer::GetCapabilities()` and `GpuCapabilities::Get()` (`<Aion/Renderer/GpuCapabilities.h>`) remain synchronized after device initialization, reporting verified device features (`SupportsComputeShaders`, `SupportsStorageBuffers`, `SupportsMultiDrawIndirect`, `SupportsIndirectCount`, `SupportsBindlessTextures`, `SupportsDescriptorIndexing`, `SupportsDynamicRendering`, etc.) and hardware limits.
- Every Vulkan capability reported as `true` reflects a feature actually enabled on the created `VkDevice`. Any unsupported or policy-disabled capability records a human-readable explanation in `BackendCapabilities::DisabledFeatureReasons`.

### 2.5 Verified OpenGL / Vulkan Visual Parity
Quantitative parity verification on `SandboxApplication` at `1280x720` across identical camera, 5-slot PBR materials, alpha-blended geometry, imported `test_box.glb`, 2,500 GPU-instanced cubes, directional + point + spot lights, PCF shadows, procedural HDR IBL, and skybox (`aion/docs/graphics/vulkan-verification.md`):
- **Full-Frame Mean Absolute Error (MAE):** `0.466 / 255` (`0.18%`)
- **Full-Frame Peak Signal-to-Noise Ratio (PSNR):** `36.78 dB`
- **Pixels Within `<= 2 / 255` Channel Delta:** `97.76%`
- **Khronos Validation Layer (`VK_LAYER_KHRONOS_validation`):** `0` errors and `0` warnings across all automated test suites.

---

## 3. Backend-Specific Optimizations

Configured live at runtime via `Aion::BackendOptimizationConfig` (`<Aion/Renderer/BackendOptimizationConfig.h>`) and inspected through `Renderer::GetBackendOptimizationStats()` (`RenderStats::Optimization`):

- **Bindless Textures & Descriptor Indexing:**
  - **Vulkan (`VulkanBindlessManager`):** Maintains a global `Set 1` partially-bound update-after-bind `VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER` table (up to `4,096` slots) paired with `standard_bindless.frag` (`GL_EXT_nonuniform_qualifier`), binding `Set 1` once per forward pass and passing 5 PBR texture indices via `DrawUBO`. Falls back to cached per-material `VkDescriptorSet`s keyed by `(MaterialID, MaterialVersion, 5x image views)` when `PreferConventionalBinding = true` or hardware support is absent.
  - **OpenGL (`GL_ARB_bindless_texture`):** Probed at startup via both extension presence and a live `#version 430 core` `#extension GL_ARB_bindless_texture : require` shader compile check, caching resident `GLuint64` texture-sampler handles with deterministic invalidation on resize/update/destruction.
- **Vulkan Render-Pass, Attachment & Dynamic Rendering Optimizations:**
  - Fullscreen post-processing targets that overwrite every pixel use `RHIAttachmentLoadOp::DontCare`, and transient depth targets use `RHIAttachmentStoreOp::DontCare` (switching automatically to `Store` when sampled by `HZBPyramid`) plus `VK_IMAGE_USAGE_TRANSIENT_ATTACHMENT_BIT` / lazily allocated memory where supported.
  - Offscreen passes fold target layouts (`SHADER_READ_ONLY_OPTIMAL`, `DEPTH_STENCIL_READ_ONLY_OPTIMAL`, `PRESENT_SRC_KHR`) into `VkAttachmentDescription::finalLayout` with outgoing `VK_SUBPASS_EXTERNAL` dependencies, eliminating standalone `vkCmdPipelineBarrier` transitions.
  - Optional **`VK_KHR_dynamic_rendering`** (`EnableDynamicRendering = true`, `OFF` by default) records single-subpass offscreen passes via `vkCmdBeginRendering` / `vkCmdEndRendering` with `0.0000 / 255` MAE vs `VkRenderPass`.
- **Pipeline, State Caching, Uniform Hoisting & Opaque Sorting:**
  - Device-owned `VkPipelineCache`, deduplicated `VkDescriptorSetLayout` cache, and command-list state deduplication across both `VulkanCommandList` and `OpenGLDevice` / `OpenGLCommandList` (with resource-destruction cache invalidation hooks).
  - **OpenGL Pass-Invariant Uniform Hoisting:** Camera, light, shadow, IBL, SSAO, and clustered-lighting uniforms upload once per shader switch rather than once per draw (`PassUniformUploadsAvoided`).
  - **Opaque State Sorting:** `RenderQueue::Sort` orders opaque draws by `(Pipeline/Shader, Material, Mesh, quantized front-to-back depth)` while preserving exact floating-point back-to-front sorting for transparent draws.
- **GPU Command Submission (`MultiDraw*IndirectCount` & Empty Phase-2 Early-Out):**
  - Uses `vkCmdDrawIndexedIndirectCount` / `glMultiDrawElementsIndirectCount` to consume GPU-written visible batch counts directly from `Phase1GroupCountBuffer` / `Phase2GroupCountBuffer`, falling back to `MultiDrawIndexedIndirect` when `SupportsIndirectCount` is unavailable.
  - Skips Phase-2 pass splits and compute dispatches when `SceneVisibilitySystem::HasPhase2CandidateWork()` reports zero Phase-2 candidates while preserving HZB depth pyramid updates for Frame `N + 1`.

### Verified Comparative Measurements (`aion/docs/graphics/backend-optimizations.md`)
> **Measurement Context:** All numbers below were recorded in **Release** builds (`-DCMAKE_BUILD_TYPE=Release`) via `./BackendOptimizationsTest --benchmark` at `640x480` on Linux using Mesa **`llvmpipe (LLVM 20.1.2, 256 bits)`** software rasterization across **Vulkan 1.3** (`VK_LAYER_KHRONOS_validation`: 0 errors, 0 warnings), **OpenGL 4.5 Core**, and **Forced OpenGL 3.3 Core (`AION_FORCE_GL33=1`)**. Absolute frame times reflect CPU-bound `llvmpipe` software rendering rather than discrete GPU hardware.

| Backend (`llvmpipe` Software Renderer) | Workload Scenario | Baseline -> Optimized | Verified Impact |
|---|---|---|---|
| **Vulkan 1.3** | Dense Multi-Material (`1,600` draws, `32` PBR materials) — Bindless + State Cache + Sort | CPU Submit `9.03 ms -> 5.23 ms` (Frame `150.80 ms -> 144.86 ms`) | **`-42.1%` CPU submit** (`6,336` redundant state binds avoided, `34` bindless slots) |
| **Vulkan 1.3** | Dense Multi-Material (`1,600` draws, `32` PBR materials) — Conventional Cached Descriptors | CPU Submit `9.03 ms -> 5.75 ms` | **`-36.3%` CPU submit** (`65` material descriptor cache hits) |
| **Vulkan 1.3** | Fullscreen PostFX Chain (`HDR + SSAO + Bloom + ToneMap`) — `DontCare` + Folded Sync | Frame `105.75 ms -> 79.95 ms`; CPU Submit `5.20 ms -> 3.48 ms` | **`-24.4%` frame time**, **`-33.1%` CPU submit** (`15` explicit barriers avoided) |
| **Vulkan 1.3** | RenderPass Opts OFF vs `VK_KHR_dynamic_rendering` ON (`513` draws) | CPU Submit `4.51 ms -> 4.00 ms` (Frame `79.98 ms -> 79.08 ms`) | **`-11.3%` CPU submit** (`0.0000 / 255` MAE parity) |
| **Vulkan 1.3** | Instanced + GPU Indirect Compaction (`MultiDraw*IndirectCount`) | Frame `60.50 ms -> 55.85 ms`; CPU Submit `3.23 ms -> 1.98 ms` | **`-7.7%` frame time**, **`-38.7%` CPU submit** (`17` `IndirectCount` calls) |
| **OpenGL 4.5 Core** | Dense Multi-Material (`1,600` draws, `32` PBR materials) — Cached + Sorted + Hoisted | Frame `133.43 ms -> 88.77 ms`; CPU Submit `126.60 ms -> 54.59 ms` | **`-33.5%` frame time**, **`-56.9%` CPU submit** (`20,740` state changes & `1,600` uniform blocks avoided) |
| **OpenGL 4.5 Core** | Instanced + GPU Indirect Compaction (`MultiDraw*IndirectCount`) | Frame `65.29 ms -> 55.30 ms`; CPU Submit `21.78 ms -> 16.57 ms` | **`-15.3%` frame time**, **`-23.9%` CPU submit** |
| **OpenGL 3.3 Core (`AION_FORCE_GL33=1`)** | `225` Objects + Shadows + PostFX (`786` draws) — State-Cached + Sorted + Hoisted | Frame `92.94 ms -> 88.12 ms`; CPU Submit `87.87 ms -> 83.34 ms` | **`-5.2%` frame & CPU submit** (`4,028` state changes & `228` uniform blocks avoided) |

---

## 4. Advanced Rendering

- **GPU Instancing (`InstancedMesh`, `InstancedMeshComponent`, `HierarchicalInstanceBatcher`):**
  - Renders thousands of instances sharing a `Mesh` and `Material` with per-instance world transforms (`mat4`) and tint colors (`vec4`), dynamic instance buffer updates, and octree-based spatial batching (`HierarchicalInstanceBatcher`).
- **Two-Phase GPU HZB Occlusion & Spatial Cluster Culling (`SceneVisibilitySystem`, `HZBPyramid`, `GPUCullingPipeline`, `IndirectDrawBuffer`):**
  - Combines spatial cluster frustum/occlusion culling (`visibility_cluster_cull.comp`), per-object culling and indirect command compaction (`visibility_object_cull.comp`), GPU instance culling (`instance_cull.comp`), and Hierarchical Z-Buffer mip pyramid generation (`hzb_downsample.comp` / `hzb_downsample.frag`) with Two-Phase temporal occlusion history and camera-cut detection (`VisibilityConfig`).
  - Automatically falls back to deterministic CPU frustum/visibility culling and direct/instanced draws on **OpenGL 3.3 Core** and **WebGL 2.0**.
- **Cascaded Shadow Maps (CSM) & Point-Light Cubemap Shadows:**
  - **Directional CSM (`DirectionalShadowConfig`):** Enabled by default (`DirectionalShadowMode::Cascaded`, up to `MAX_SHADOW_CASCADES = 4` cascades in a `2048x2048` `Texture2DArray`), featuring practical logarithmic/uniform split calculation (`SplitLambda = 0.65`), texel-snapped rotation/translation stability, upstream shadow-caster near-plane extension, inter-cascade blending, and configurable PCF (`Off`, `Low`, `Medium`, `High`). `DirectionalShadowMode::SingleMap` remains selectable.
  - **Omnidirectional Point-Light Shadows (`PointShadowConfig`):** Supports up to `MAX_POINT_SHADOW_LIGHTS = 4` simultaneous shadow-casting `PointLight`s (`PointLight::CastShadows = true`) rendered into 6-face `TextureCube` linear radial depth maps with sphere/frustum culling and 3D tangent-disk PCF.
- **HDR Post-Processing Pipeline (`PostProcessPipeline` & `PostProcessingConfig`):**
  - **Disabled by default** (`PostProcessingConfig::Enabled = false` in `<Aion/Renderer/PostProcessConfig.h>`) to preserve baseline forward rendering unless opted into via `Renderer::SetPostProcessingEnabled(true)` or `Renderer::ApplyPostProcessPreset(PostProcessQuality)`.
  - Supports offscreen `RGBA16F` HDR scene rendering with automatic `RGBA8` fallback (`PreferHDR = true`), exposure control and **ACES / Reinhard / None** tone mapping (`OutputColorSpace::SRGB` or `Linear`), thresholded multi-resolution **Bloom** pyramid upsampling/downsampling (`1..8` mips), and view-space **ambient-only SSAO** (`8`/`16`/`32` kernel samples, half- or full-resolution scale, bilateral depth-aware blur).
- **3D Clustered Forward Lighting (`ClusteredLightCuller` & `ClusteredLightingConfig`):**
  - **Enabled by default** (`ClusteredLightingConfig::Enabled = true` in `<Aion/Renderer/ClusteredLightingConfig.h>`), subdividing the view frustum into a 3D tile/logarithmic-depth grid (`64x64` px tiles x `24` depth slices by default) scaling up to **4,096 active local point and spot lights** (`MaxTotalClusteredLights` default `1024`, clamped up to `4096`).
  - Uses **GPU compute culling + SSBOs** (`cluster_light_cull.comp`) on **Vulkan 1.1+** and **Desktop OpenGL 4.3+**, and automatically falls back to **CPU cluster assignment uploaded into an `RGBA32F` cluster data texture** on **OpenGL 3.3 Core** and **WebGL 2.0**.

---

## 5. Asset Pipeline & Resource Streaming

- **KTX2, Basis Universal & GPU-Compressed Textures (`KTX2Loader`, `TextureCapabilities`, `TextureFormat`):**
  - Native support for `.ktx2` 2D and cubemap containers with **Basis Universal** (`ETC1S` and `UASTC`) transcoding and **Zstandard (`Zstd`)** supercompression decompression.
  - Runtime format negotiation (`TextureCapabilities`) selects optimal native GPU block-compressed formats—**BC1–BC7** (`S3TC`/`RGTC`/`BPTC`), **ETC2 / EAC**, or **ASTC LDR (`4x4`–`12x12`)**—with automatic software decompression to `RGBA8` / `SRGBA8` whenever a compressed format is unsupported by the active GPU/driver.
- **Offline Asset Cooker CLI (`aion-cooker`):**
  - Standalone, headless native command-line tool (`tools/aion-cooker`, distributed in SDK `bin/aion-cooker`) requiring zero GPU context or display server.
  - Commands: `aion-cooker cook <input> -o <output> [--force] [--no-streaming] [--non-deterministic]`, `aion-cooker inspect <pkg>`, and `aion-cooker validate <pkg>`.
- **Cooked Package Format `.aionpkg` v1 & Random-Access v2 (`Aion::Cooked`):**
  - Versioned little-endian binary container (`.aionpkg` / `.acooked`). **`FORMAT_VERSION = 2`** adds random-access `StreamingIndex` (Section Type 8) and 16-byte-aligned `StreamingPayloads` (Section Type 9) read via `FileSystem::ReadFileRange`, with independent IEEE 802.3 **CRC32** verification on the package header, body, section payloads, and every individual streamed mip/LOD slice.
  - Full backward compatibility is preserved for **`FORMAT_VERSION = 1`** packages (`MIN_SUPPORTED_FORMAT_VERSION = 1`).
- **Priority Task System & Progressive Resource Streaming (`ResourceStreaming`, `AssetManager`):**
  - `TaskSystem` adds prioritized worker queues (`TaskPriority::Low`, `Normal`, `High`, `Critical`), `Submit`, `RunWithPriority`, and `WaitForAll`.
  - `AssetManager::LoadModelObjectStreamed`, `LoadModelStreamed`, and `LoadTextureStreamed` instantiate assets immediately using compact coarse fallback data (tail mip chain + simplified base LOD mesh) while background workers decode and stream higher-resolution texture mip steps and mesh LOD chunks within `StreamingConfig` budgets (`GlobalMemoryBudgetBytes`, `TextureMemoryBudgetBytes`, `GeometryMemoryBudgetBytes`, `MaxUploadsPerFrame`, `MaxUploadBytesPerFrame`).
  - **Priority-Aware Eviction:** Under memory pressure, off-screen and lower-priority (`Low` -> `Normal` -> `High` -> `Critical`) assets evict atomically back to coarse residency without missing-mesh holes. Assets marked **`StreamingPriority::Pinned`** (`PinTexture` / `PinModel`) immediately target full detail and are **never evicted**.
  - **Vulkan Async Transfer & Memory Budget Integration:** Uses a fence-polled reusable staging buffer pool, submits uploads to a dedicated Vulkan `TransferFamily` queue with explicit queue-family ownership barriers when available, and queries live device-local heap usage/budgets via VMA (`VK_EXT_memory_budget` / `vmaGetHeapBudgets`).

---

## 6. Platform Support

| Capability / Feature | Windows (`x86_64`) | Linux (`x86_64`) | WebAssembly (`wasm32` / WebGL 2.0) |
|---|---|---|---|
| **Compilers & Toolchain** | MSVC 2019 / 2022 (`/std:c++20`), CMake 3.16+ | GCC 10+ / Clang 10+ (`-std=c++20`), CMake 3.16+ | Emscripten `3.1.50`–`3.1.64+` (`-std=c++20`), Ninja, CMake 3.16+ |
| **Requires Emscripten / Ninja?** | **No** (Optional Platform-Toolchain Architecture) | **No** (Optional Platform-Toolchain Architecture) | **Yes** (Web builds only) |
| **OpenGL / GLES Backend** | OpenGL 4.3 Core (auto-fallback to 3.3 Core) | OpenGL 4.3 Core (auto-fallback to 3.3 Core) | WebGL 2.0 / OpenGL ES 3.0 (`#version 300 es`) |
| **Optional Vulkan 1.1 / 1.3 Backend** | Supported (`-DAION_ENABLE_VULKAN=ON`) | Supported (`-DAION_ENABLE_VULKAN=ON`) | **Not Supported** |
| **Compute Shaders & SSBOs** | Yes (Vulkan 1.1+ & OpenGL 4.3+) | Yes (Vulkan 1.1+ & OpenGL 4.3+) | **Not Supported** (CPU / texture fallbacks used) |
| **GPU Indirect Draws (`MDI` / `IndirectCount`)** | Yes (Vulkan & OpenGL 4.3+/4.6) | Yes (Vulkan & OpenGL 4.3+/4.6) | **Not Supported** (direct / instanced draw fallback) |
| **Bindless Textures** | Vulkan Descriptor Indexing / `GL_ARB_bindless_texture` | Vulkan Descriptor Indexing / `GL_ARB_bindless_texture` | **Not Supported** (cached unit binding) |
| **Clustered Forward Lighting** | GPU Compute + SSBO (CPU + `RGBA32F` on GL 3.3) | GPU Compute + SSBO (CPU + `RGBA32F` on GL 3.3) | CPU Cluster Culling + `RGBA32F` Texture |
| **Wireframe Polygon Mode** | Supported (`glPolygonMode` / `fillModeNonSolid`) | Supported (`glPolygonMode` / `fillModeNonSolid`) | **Not Supported** (`glPolygonMode` absent in WebGL 2.0; `DebugRenderer` 3D lines supported) |
| **Concurrency & Streaming** | Multi-threaded `TaskSystem` worker pool | Multi-threaded `TaskSystem` worker pool | **Single-threaded main thread** (no `SharedArrayBuffer` / `pthreads` / COOP-COEP required) |
| **Offline `aion-cooker` CLI** | Native `Windows/bin/aion-cooker.exe` | Native `Linux/bin/aion-cooker` | Host-side tool (Web runtime consumes `.aionpkg`) |

> **Explicit WebGL 2.0 Platform Constraints:** WebAssembly / WebGL 2.0 builds do **not** support Vulkan, compute shaders, shader storage buffer objects (SSBOs), `MultiDraw*Indirect` / `IndirectCount`, bindless textures, `glPolygonMode` wireframe rasterization, or multi-threaded `SharedArrayBuffer` / `pthreads` worker pools. All high-level engine subsystems (`SceneVisibilitySystem`, `ClusteredLightCuller`, `PostProcessPipeline`, `KTX2Loader`, and `ResourceStreaming`) automatically engage verified WebGL 2.0 / main-thread fallbacks without application-side `#ifdef`s.

---

## 7. SDK & Developer Experience

- **Canonical Unified SDK Layout (`AionSDK/`):**
  - `AionSDK/Windows/`, `AionSDK/Linux/`, `AionSDK/Web/`, and `AionSDK/Common/` under a single `CMAKE_PREFIX_PATH` root, preserving the **Optional Platform-Toolchain Architecture** so native Windows and Linux projects never require Emscripten or Ninja.
  - Native platform subdirectories now bundle the standalone offline cooker binary (`bin/aion-cooker` / `bin/aion-cooker.exe`) alongside `include/Aion/...` (including `Aion/Renderer/RHI/{RHIDefinitions.h, RHISynchronization.h}`), static libraries (`AionEngine`, `glad`, `glfw`), and CMake package exports.
- **CMake Integration (`Aion::AionEngine` & Platform Routing):**
  - Root `AionEngineConfig.cmake` (aliased by `AionSDKConfig.cmake`) automatically detects `EMSCRIPTEN`, `WIN32`, or `Linux` and forwards to the matching platform distribution while exposing `AION_SDK_ROOT` and `AION_COMMON_DIR`.
  - `AionEngineConfigVersion.cmake` enforces **`SameMajorVersion`** semantic version matching (`2.x`) and platform/bitness compatibility checks.
  - When the SDK is built with `AION_ENABLE_VULKAN=ON`, `AionEngineConfig.cmake` automatically invokes `find_dependency(Vulkan REQUIRED)` and links `Vulkan::Vulkan` transitively onto `Aion::AionEngine`. When built with `AION_ENABLE_VULKAN=OFF` (default), downstream consumers need zero Vulkan headers or loader libraries.
- **Expanded Runtime Shader Suite (`Common/shaders/`):**
  - Expanded from 2 files in `1.2.0` (`standard.vert`, `standard.frag`) to **20 runtime GLSL shader files** covering standard PBR, directional CSM and point-light cubemap shadows, fullscreen post-processing (SSAO geometry/occlusion/blur, Bloom downsample/upsample, tone mapping), clustered light culling, HZB pyramid downsampling, and GPU cluster/object/instance culling, backed by embedded C++ fallbacks in `BuiltinShaders.h` (and embedded SPIR-V in `VulkanBuiltinShaders.h`).
- **Release Packaging Notes:**
  - `package.sh` and `package.bat` build and stage `AionEngine`, `sandbox`, and `aion-cooker`, generate `vfs_manifest.json`, and run structural, path-cleanliness, and external CMake consumer smoke checks. See [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt) and [`docs/MIGRATION_2.0.0.md`](docs/MIGRATION_2.0.0.md) for final cross-platform `2.0.0` release archive verification notes.

---

## 8. Known Limitations

1. **128-Joint Skeletal Skinning Limit:** Skeletal animation shaders across OpenGL, Vulkan (`SkinUBO` dynamic ring buffer), and WebGL 2.0 support up to **128 joints** per mesh skin. Models exceeding 128 joints log a diagnostic warning and fall back safely to unskinned static rendering.
2. **WebGL 2.0 / WebAssembly Constraints:** Web builds execute single-threaded on the browser main thread (avoiding `SharedArrayBuffer` and `COOP`/`COEP` hosting requirements) and do not support Vulkan, compute shaders, SSBOs, indirect draws, bindless textures, or `glPolygonMode` wireframe rendering. Modern WebGL 2-capable browsers (Chrome, Edge, Firefox, Safari 15+) are required.
3. **Vulkan Sandbox `DebugOverlay` (ImGui UI):** The Sandbox developer overlay (`DebugOverlay`) currently binds `imgui_impl_opengl3` on OpenGL and WebGL 2.0. When running with `--vulkan` (`GraphicsAPI::Vulkan`), 2D ImGui widget rendering is cleanly bypassed while `DebugRenderer` world-space 3D lines, axes, and AABBs render normally through the native Vulkan debug-line pipeline.
