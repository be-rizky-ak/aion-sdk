# Aion SDK 2.0.1 — Public C++20 API Reference

This document provides the developer-facing **C++20 Public API Reference** for **Aion Engine SDK 2.0.1**. Every header path, namespace, class, struct, enum, method signature, default argument, and ownership rule documented here is verified directly against the installed public SDK headers under `include/Aion/` (`<Aion/...>`).

> **Public Header Isolation Guarantee:** Installed headers under `include/Aion/` contain **zero** transitive `<glad/glad.h>`, `<GLES3/gl3.h>`, `<GLFW/glfw3.h>`, or `<vulkan/vulkan.h>` includes. Internal Render Hardware Interface implementations (`IRHIDevice`, `OpenGLDevice`, `VulkanDevice`, `VulkanSwapchain`, etc.) are strictly private to `AionEngine`; only backend-neutral descriptors in `<Aion/Renderer/RHI/RHIDefinitions.h>` and `<Aion/Renderer/RHI/RHISynchronization.h>` are part of the public SDK surface. Note that there is no `<Aion/Aion.h>` umbrella header—include the specific subsystem headers your translation unit uses.

---

## Table of Contents

- [1. System Overview & Frame Lifecycle](#1-system-overview--frame-lifecycle)
- [2. Engine Initialization, Shutdown, Application & Core Services](#2-engine-initialization-shutdown-application--core-services)
  - [2.1 `Application` & `ApplicationSpecification`](#21-application--applicationspecification)
  - [2.2 `GraphicsAPI` & Public RHI Definitions](#22-graphicsapi--public-rhi-definitions)
  - [2.3 `Log`](#23-log)
  - [2.4 `Time`](#24-time)
  - [2.5 `TaskSystem` & `TaskPriority`](#25-tasksystem--taskpriority)
  - [2.6 `FileSystem`, `AssetPath` & `UUID`](#26-filesystem-assetpath--uuid)
  - [2.7 Math Types (`Aion/Math/*`)](#27-math-types-aionmath)
- [3. Window, Input & Events](#3-window-input--events)
  - [3.1 `Window`](#31-window)
  - [3.2 `Input`, `KeyCodes` & `MouseCodes`](#32-input-keycodes--mousecodes)
  - [3.3 `Event`, `EventDispatcher` & Concrete Event Classes](#33-event-eventdispatcher--concrete-event-classes)
- [4. Scene Graph, Transforms, Components & Cameras](#4-scene-graph-transforms-components--cameras)
  - [4.1 `Scene`](#41-scene)
  - [4.2 `Object3D` & `Transform`](#42-object3d--transform)
  - [4.3 `Component` Base Class](#43-component-base-class)
  - [4.4 `Camera`, `PerspectiveCamera`, `OrthographicCamera`, `CameraComponent` & `CameraControllerComponent`](#44-camera-perspectivecamera-orthographiccamera-cameracomponent--cameracontrollercomponent)
  - [4.5 `MeshRenderer`, `ModelObject`, `ModelComponent` & `RotatorComponent`](#45-meshrenderer-modelobject-modelcomponent--rotatorcomponent)
- [5. Renderer, Configuration, Capabilities & Backend Controls](#5-renderer-configuration-capabilities--backend-controls)
  - [5.1 `Renderer` & `RenderStats`](#51-renderer--renderstats)
  - [5.2 `RenderCommand`, `VertexArray`, `RenderQueue` & `DrawCommand`](#52-rendercommand-vertexarray-renderqueue--drawcommand)
  - [5.3 `RenderState` & `RenderStateGuard`](#53-renderstate--renderstateguard)
  - [5.4 `GpuCapabilities`, `GpuCaps` & `BackendCapabilities`](#54-gpucapabilities-gpucaps--backendcapabilities)
  - [5.5 `BackendOptimizationConfig` & `BackendOptimizationStats`](#55-backendoptimizationconfig--backendoptimizationstats)
  - [5.6 `DebugRenderer`](#56-debugrenderer)
  - [5.7 `Renderer2D` & `Overlay2DStats`](#57-renderer2d--overlay2dstats)
- [6. Lighting, PBR Materials, Shaders & IBL](#6-lighting-pbr-materials-shaders--ibl)
  - [6.1 Directional, Point & Spot Lights (`Light.h` & `Renderer`)](#61-directional-point--spot-lights-lighth--renderer)
  - [6.2 `Material`, `MaterialInstance`, `MaterialTextureSlot` & `AlphaMode`](#62-material-materialinstance-materialtextureslot--alphamode)
  - [6.3 `Texture`, `TextureFormat.h` & `TextureLibrary`](#63-texture-textureformath--texturelibrary)
  - [6.4 `Shader`, `ShaderLibrary`, `BuiltinShaders` & `IBLShaders`](#64-shader-shaderlibrary-builtinshaders--iblshaders)
  - [6.5 `EnvironmentMap`](#65-environmentmap)
- [7. Shadows, Clustered Lighting, GPU Instancing & GPU-Driven Visibility](#7-shadows-clustered-lighting-gpu-instancing--gpu-driven-visibility)
  - [7.1 `DirectionalShadowConfig` & `PointShadowConfig`](#71-directionalshadowconfig--pointshadowconfig)
  - [7.2 `InstancedMeshComponent`, `InstancedMesh` & `HierarchicalInstanceBatcher`](#72-instancedmeshcomponent-instancedmesh--hierarchicalinstancebatcher)
  - [7.3 `ClusteredLightingConfig` & `ClusteredLightCuller`](#73-clusteredlightingconfig--clusteredlightculler)
  - [7.4 `VisibilityConfig`, `SceneVisibilitySystem`, `HZBPyramid`, `GPUCullingPipeline` & `IndirectDrawBuffer`](#74-visibilityconfig-scenevisibilitysystem-hzbpyramid-gpucullingpipeline--indirectdrawbuffer)
- [8. HDR Post-Processing](#8-hdr-post-processing)
  - [8.1 `PostProcessingConfig`, `ToneMappingConfig`, `BloomConfig` & `SSAOConfig`](#81-postprocessingconfig-tonemappingconfig-bloomconfig--ssaoconfig)
  - [8.2 `PostProcessPipeline` & `PostProcessFrameStats`](#82-postprocesspipeline--postprocessframestats)
- [9. Asset Pipeline, Async Loading, Cooker & `.aionpkg` Packages](#9-asset-pipeline-async-loading-cooker--aionpkg-packages)
  - [9.1 `AssetManager`, `AssetState` & `AssetLoadingMode`](#91-assetmanager-assetstate--assetloadingmode)
  - [9.2 `Model`, `ModelImporter`, `Mesh`, `MeshFactory`, `Vertex`, `VertexBuffer` & `IndexBuffer`](#92-model-modelimporter-mesh-meshfactory-vertex-vertexbuffer--indexbuffer)
  - [9.3 `Image`, `SVGImporter`, `KTX2Loader` & `TextureCapabilities`](#93-image-svgimporter-ktx2loader--texturecapabilities)
  - [9.4 `Aion::Cooked` (`PackageFormat`, `PackageReader`, `PackageWriter`) & `aion-cooker`](#94-aioncooked-packageformat-packagereader-packagewriter--aion-cooker)
- [10. Resource Streaming & Residency](#10-resource-streaming--residency)
  - [10.1 `StreamingConfig`, `StreamingStats`, `StreamingPriority` & `StreamingResidencyState`](#101-streamingconfig-streamingstats-streamingpriority--streamingresidencystate)
  - [10.2 `ResourceStreaming` & `AssetManager` Streaming APIs](#102-resourcestreaming--assetmanager-streaming-apis)
- [11. Animation & Spatial Audio](#11-animation--spatial-audio)
  - [11.1 `AnimationComponent` & `AnimationClip`](#111-animationcomponent--animationclip)
  - [11.2 `AudioSystem`, `AudioClip`, `AudioSource`, `AudioListener` & `AudioCategory`](#112-audiosystem-audioclip-audiosource-audiolistener--audiocategory)
- [12. Practical, Compilable C++20 Examples](#12-practical-compilable-c20-examples)
  - [12.1 Engine Initialization, Backend Selection, Main Loop & Shutdown](#121-engine-initialization-backend-selection-main-loop--shutdown)
  - [12.2 Window, Keyboard/Mouse Input & Event Dispatching](#122-window-keyboardmouse-input--event-dispatching)
  - [12.3 Perspective & Orthographic Cameras with Controller](#123-perspective--orthographic-cameras-with-controller)
  - [12.4 Synchronous & Asynchronous Model Loading](#124-synchronous--asynchronous-model-loading)
  - [12.5 Procedural Geometry (`MeshFactory`) & PBR `Material` / `MaterialInstance` / `Texture`](#125-procedural-geometry-meshfactory--pbr-material--materialinstance--texture)
  - [12.6 Directional, Point & Spot Lights with Cascaded & Point Shadows](#126-directional-point--spot-lights-with-cascaded--point-shadows)
  - [12.7 GPU Instanced Meshes (`InstancedMeshComponent`)](#127-gpu-instanced-meshes-instancedmeshcomponent)
  - [12.8 Clustered Lighting, GPU Visibility, Backend Optimizations & HDR Post-Processing](#128-clustered-lighting-gpu-visibility-backend-optimizations--hdr-post-processing)
  - [12.9 Cooked `.aionpkg` Packages, `ResourceStreaming`, Animation & Spatial Audio](#129-cooked-aionpkg-packages-resourcestreaming-animation--spatial-audio)
  - [12.10 `Renderer2D` HUD Overlays, Environment Transitions & Persistent Save Storage](#1210-renderer2d-hud-overlays-environment-transitions--persistent-save-storage)
- [13. Ownership, Concurrency & Resource Lifetime Guidelines](#13-ownership-concurrency--resource-lifetime-guidelines)
- [14. Backend & Platform Compatibility Notes](#14-backend--platform-compatibility-notes)
- [15. Related Documentation](#15-related-documentation)

---

## 1. System Overview & Frame Lifecycle

Aion is structured around a single top-level `Aion::Application` host that owns the active `Window`, `Renderer`, and `Scene`, while coordinating static engine subsystems (`Log`, `FileSystem`, `Time`, `Input`, `TaskSystem`, `AssetManager`, `ResourceStreaming`, and `AudioSystem`):

```text
Aion::Application
 ├── Owns: Aion::Window      (OS window + OpenGL 4.3/3.3 Core, Vulkan surface, or WebGL2 canvas)
 ├── Owns: Aion::Renderer    (Internal RHI device, CSM/Point shadows, ClusteredLightCuller,
 │                            SceneVisibilitySystem, HZBPyramid, PostProcessPipeline, Renderer2D)
 ├── Owns: Aion::Scene       (Active CameraComponent + root std::shared_ptr<Object3D> graph)
 │          └── Aion::Object3D
 │               ├── Aion::Transform (Local TRS; composes hierarchical world Matrix4)
 │               ├── Children: std::vector<std::unique_ptr<Object3D>>
 │               └── Components: std::vector<std::unique_ptr<Component>>
 │                    (CameraComponent, CameraControllerComponent, MeshRenderer,
 │                     InstancedMeshComponent, ModelComponent, AnimationComponent,
 │                     RotatorComponent, AudioSource, AudioListener, custom Components)
 └── Coordinates Static Subsystems:
      ├── Aion::Log & Aion::FileSystem   (Console sink control, assets:// & save:// I/O, IDBFS persistence)
      ├── Aion::Time & Aion::Input       (Frame delta/FPS history & keyboard/mouse polling)
      ├── Aion::TaskSystem               (Priority worker pool + main-thread callback queue)
      ├── Aion::AssetManager             (Texture/Shader/Model caches + incremental GPU upload)
      ├── Aion::ResourceStreaming        (Progressive .aionpkg v2 / KTX2 mip & LOD residency)
      ├── Aion::Renderer2D               (RHI-backed post-tone-mapping 2D HUD / UI overlay pass)
      └── Aion::AudioSystem              (Master/Music/SFX submixes, clip cache, 3D spatial audio)
```

### Exact Initialization, Frame Loop & Shutdown Order

1. **`Application(const ApplicationSpecification& spec)` Constructor:**
   1. `Log::Init()` and `Log::SetConsoleLoggingEnabled(spec.EnableConsoleLogging)`
   2. `FileSystem::Init()` (configures `assets://` and `save://` roots; on WebAssembly, `/save` is pre-mounted and hydrated from IndexedDB via `aion_idbfs_pre.js` before `main()`)
   3. Backend resolution (`GraphicsAPI::WebGL2` forced on `__EMSCRIPTEN__`; `GraphicsAPI::Vulkan` falls back to `GraphicsAPI::OpenGL` if built without `AION_ENABLE_VULKAN=1`)
   4. `new Window(spec.Width, spec.Height, spec.Name, spec.Backend)` and `SetVSync(spec.VSync)`
   5. `Input::Initialize(m_window->GetNativeWindow())` and window event callback binding (`OnEvent`)
   6. `new Renderer()`, `m_renderer->Init(spec.Backend, m_window)` (also initializes `Renderer2D`), `m_renderer->OnResize(spec.Width, spec.Height)`
   7. `new Scene()`
   8. `TaskSystem::Init()`, `AssetManager::Init()` (which initializes `TextureLibrary` and `ResourceStreaming`), and `AudioSystem::Init()`
2. **`Application::Run()`:**
   1. Invokes `OnCreate()` (virtual hook for scene, asset, light, and renderer setup)
   2. Invokes `m_scene->Start()` (`Component::OnStart()` on initial components)
   3. Runs `RunFrame()` each frame (`while` loop on desktop; `emscripten_set_main_loop_arg` on WebAssembly):
      - `Time::Update()` -> `Input::Update()` -> `TaskSystem::ExecuteMainThreadQueue()` -> `AssetManager::Update()` (drains async model GPU creation + `ResourceStreaming::Update()`) -> `Shader::CheckForReloads()` -> `AudioSystem::Update(dt)` -> `m_scene->Update(dt)` -> `OnUpdate()`
      - `m_renderer->BeginFrame()` -> `m_renderer->Render(m_scene)` -> `OnOverlayRender()` -> `m_renderer->FlushOverlayPass()` -> `OnRender()` -> `m_renderer->EndFrame()`
      - `m_window->SwapBuffers()` -> `m_window->PollEvents()`
   4. Invokes `OnDestroy()` and `FileSystem::FlushPersistentStorage()` when the loop exits (`Application::Close()` and `WindowClose` events also trigger `FileSystem::FlushPersistentStorage()`).
3. **`~Application()` Destructor:**
   1. Deletes `m_scene` (destroying `Object3D` hierarchies and `Component` instances while the GPU context is still alive)
   2. `AudioSystem::Shutdown()` -> `TaskSystem::Shutdown()` -> `AssetManager::Shutdown()` (`Clear()`, `ResourceStreaming::Shutdown()`, `TextureLibrary::Shutdown()`)
   3. `m_renderer->Shutdown()` (including `Renderer2D::Shutdown()`) and deletes `m_renderer`
   4. `FileSystem::Shutdown()` (flushes any remaining persistent save data), deletes `m_window` (destroying the graphics context last), and calls `Log::Shutdown()`.

---

## 2. Engine Initialization, Shutdown, Application & Core Services

### 2.1 `Application` & `ApplicationSpecification`
- **Header:** `#include <Aion/Core/Application.h>`
- **Namespace:** `Aion`
- **Purpose:** Base class for all Aion applications. Initializes core subsystems, creates the window and graphics device, drives the main loop, routes window/input events to the active `Scene`, and tears down GPU/audio/worker resources safely.
- **Important Structs & Methods:**
  - `struct ApplicationSpecification`:
    - `std::string Name = "Aion"`
    - `uint32_t Width = 1280`
    - `uint32_t Height = 720`
    - `bool VSync = true`
    - `bool EnableConsoleLogging = (AION_ENABLE_CONSOLE_LOG != 0)`
    - `GraphicsAPI Backend = GraphicsAPI::OpenGL`
  - `Application()` / `Application(const ApplicationSpecification& spec)` / `virtual ~Application()`
  - `void Run()` — Executes `OnCreate()`, `Scene::Start()`, the main frame loop, `OnDestroy()`, and `FileSystem::FlushPersistentStorage()`.
  - `void RunFrame()` — Executes one complete update + 3D render + 2D overlay pass + swap/poll iteration.
  - `void Close()` — Marks the application stopped (`m_running = false`), signals `Window::SetShouldClose(true)`, and invokes `FileSystem::FlushPersistentStorage()`.
  - `bool IsRunning() const` — Returns `true` if window and graphics context initialization succeeded and the app has not closed.
  - Lifecycle virtuals: `virtual void OnCreate()`, `virtual void OnUpdate()`, `virtual void OnOverlayRender()`, `virtual void OnRender()`, `virtual void OnEvent(Event& event)`, `virtual void OnDestroy()`.
  - Accessors (non-owning raw pointers owned by `Application`): `Scene* GetScene() const`, `Renderer* GetRenderer() const`, `Window* GetWindow() const`, `const ApplicationSpecification& GetSpecification() const`.
  - Timing metrics: `float GetAppUpdateLoopTimeMs() const`, `float GetSceneAndAnimUpdateTimeMs() const`.
- **Usage Notes:**
  - Always check `if (!app.IsRunning())` before calling `app.Run()` in headless or CI environments where display creation can fail.
  - Override `OnOverlayRender()` (paired with `Aion::Renderer2D`) for cross-backend 2D HUD, UI, sprite, outline, and scissor-clipped overlays—it executes deterministically after HDR post-processing and tone mapping across Vulkan, OpenGL, and WebGL 2.0. `OnRender()` remains available and backward-compatible for OpenGL/WebGL 2.0 developer overlays (such as Dear ImGui).
  - If you override `OnEvent(Event& event)`, call `Application::OnEvent(event)` so built-in `WindowClose`, `WindowResize` (renderer + camera aspect updates), and `Scene::OnEvent` propagation remain active.

### 2.2 `GraphicsAPI` & Public RHI Definitions
- **Headers:** `#include <Aion/Renderer/RHI/RHIDefinitions.h>`, `#include <Aion/Renderer/RHI/RHISynchronization.h>`
- **Namespaces:** `Aion` (mirrored as type aliases in `Aion::RHI`)
- **Purpose:** Provides backend-neutral enums, capability structs, and state snapshots without exposing native OpenGL or Vulkan headers.
- **Important Enums & Structs:**
  - `enum class GraphicsAPI { None = 0, OpenGL, WebGL2, Vulkan }`
  - `enum class PrimitiveTopology { Triangles = 0, TriangleStrip, Lines, LineStrip, Points }`
  - `enum class PolygonMode { Fill = 0, Line, Point }`
  - `enum class ClearFlags : uint32_t { None = 0, Color = 1 << 0, Depth = 1 << 1, Stencil = 1 << 2, All = Color | Depth | Stencil }`
  - `struct Viewport { int32_t X = 0, Y = 0; uint32_t Width = 0, Height = 0; float MinDepth = 0.0f, MaxDepth = 1.0f; bool FlipViewportY = false; }`
  - `struct RenderStateSnapshot` — Backend-neutral snapshot of depth, blend, cull, polygon mode, and viewport state.
  - `struct BackendCapabilities` — Comprehensive hardware capability flags, device limits, and `DisabledFeatureReasons` (`std::vector<std::pair<std::string, std::string>>`, queried via `std::string GetDisabledReason(const std::string& feature) const`).
  - `struct RHIMemoryBudgetInfo { uint64_t DeviceLocalBudgetBytes; uint64_t DeviceLocalUsageBytes; uint64_t TotalDeviceLocalHeapBytes; bool SupportsAccurateDeviceBudget; }`
- **Usage Notes:** Forward-declared `IRHI*` classes (`IRHIDevice`, `IRHIBuffer`, `IRHITexture`, `IRHICommandList`, etc.) are opaque internal RHI handles managed by `AionEngine` and are not directly callable from consumer code.

### 2.3 `Log`
- **Header:** `#include <Aion/Core/Log.h>`
- **Namespace:** `Aion`
- **Purpose:** Controls engine console output (`stdout` / `stderr` sinks) at build time (`AION_ENABLE_CONSOLE_LOG`) and runtime.
- **Important Functions:**
  - `static void Init()` / `static void Shutdown()`
  - `static void SetConsoleLoggingEnabled(bool enabled)`
  - `static bool IsConsoleLoggingEnabled()`
- **Usage Notes:** In `Release` builds, `AION_ENABLE_CONSOLE_LOG` defaults to `0`. Pass `.EnableConsoleLogging = true` in `ApplicationSpecification` or call `Log::SetConsoleLoggingEnabled(true)` to enable console output in Release builds.

### 2.4 `Time`
- **Header:** `#include <Aion/Core/Time.h>`
- **Namespace:** `Aion`
- **Purpose:** Tracks elapsed engine time, frame delta time, FPS, total frame count, and a rolling 120-frame frame-time history.
- **Important Functions:**
  - `static void Update()` — Called automatically once per frame at the start of `Application::RunFrame()`.
  - `static float GetTime()` — Seconds elapsed since initialization.
  - `static float GetDeltaTime()` — Last frame duration in seconds.
  - `static float GetFPS()` — Current frames per second.
  - `static uint64_t GetFrameCount()` — Total frames elapsed.
  - `static float GetAverageFrameTimeMs()`, `static float GetMinFrameTimeMs()`, `static float GetMaxFrameTimeMs()` — Rolling 120-frame statistics in milliseconds.

### 2.5 `TaskSystem` & `TaskPriority`
- **Header:** `#include <Aion/Core/TaskSystem.h>`
- **Namespace:** `Aion`
- **Purpose:** Priority-scheduled background CPU thread pool plus a thread-safe main-thread callback queue for marshaling results back to the render/main thread.
- **Important Enums & Functions:**
  - `enum class TaskPriority : uint8_t { Low = 0, Normal = 1, High = 2, Critical = 3 }`
  - `static void Init(uint32_t threadCount = 0)` — `0` auto-selects `clamp(hardware_concurrency - 1, 1, 4)` on desktop; runs in deterministic single-threaded mode on WebAssembly.
  - `static void Shutdown()` / `static bool IsInitialized()`
  - `static void Submit(std::function<void()> task, TaskPriority priority = TaskPriority::Normal)` — Fire-and-forget prioritized background task.
  - `template <typename F, typename... Args> static auto Run(F&& f, Args&&... args) -> std::future<std::invoke_result_t<F, Args...>>` — Submits at `TaskPriority::Normal` and returns a `std::future`.
  - `template <typename F, typename... Args> static auto RunWithPriority(TaskPriority priority, F&& f, Args&&... args) -> std::future<std::invoke_result_t<F, Args...>>`
  - `static void PostToMainThread(std::function<void()> fn)` — Enqueues `fn` to execute safely on the main thread during `ExecuteMainThreadQueue()`.
  - `static uint32_t ExecuteMainThreadQueue(uint32_t maxTasks = 0)` — Executes queued main-thread callbacks (`0` drains all currently queued tasks) and returns the number executed.
  - Diagnostics & sync: `GetPendingTaskCount()`, `GetMainThreadPendingCount()`, `GetActiveWorkerCount()`, `GetWorkerThreadCount()`, `WaitForAll()`.
- **Usage Notes:** Never create or mutate `Texture`, `Mesh`, `Shader`, or `Renderer` GPU objects inside a background `TaskSystem` lambda; perform CPU work on the worker thread and marshal GPU creation via `TaskSystem::PostToMainThread(...)`.

### 2.6 `FileSystem`, `AssetPath` & `UUID`
- **Headers:** `#include <Aion/Core/FileSystem.h>`, `#include <Aion/Assets/AssetPath.h>`, `#include <Aion/Core/UUID.h>`
- **Namespace:** `Aion`
- **Purpose:** Virtual path resolution (`assets://...` for read-only assets and `save://...` for mutable user saves), cross-platform & WebAssembly (`IDBFS` + `localStorage`) persistent save storage, physical file inspection, whole-file and byte-range random-access reads (used by `.aionpkg` v2 streaming), and 64-bit unique identifiers.
- **Important Functions & Classes:**
  - `FileSystem`:
    - `static void Init()`, `static void Shutdown()`
    - `static void SetBaseDirectory(const std::string& path)` / `static std::string GetBaseDirectory()`
    - `static void SetAssetDirectory(const std::string& path)` / `static std::string GetAssetDirectory()`
    - Persistent save directory management:
      - `static void SetSaveDirectory(const std::string& path)` / `static std::string GetSaveDirectory()` — Configures and queries the active root directory backing `save://` (defaults to `"/save"` on WebAssembly and `GetUserSaveDirectory("Aion")` on desktop).
      - `static std::string GetSaveDirectory(const std::string& appName)` — Resolves **and creates** a sanitized per-application persistent save directory (`/save/<sanitizedAppName>` or `/save` on WebAssembly; `%APPDATA%/<sanitizedAppName>` on Windows with `%LOCALAPPDATA%`/`%USERPROFILE%` fallbacks; `$XDG_DATA_HOME/<sanitizedAppName>` or `~/.local/share/<sanitizedAppName>` on Linux; `~/Library/Application Support/<sanitizedAppName>` on macOS) without overwriting any custom root set via `SetSaveDirectory(path)`.
      - `static std::string GetUserSaveDirectory(const std::string& appName = "Aion")` — Resolves the sanitized platform-specific user save path without creating directories on disk.
      - `static bool RemoveFile(const std::string& path)` — Deletes a regular file (rejects directories) and records Web deletion tombstones so removed saves do not resurrect on browser reload.
      - `static bool FlushPersistentStorage()` — Explicitly flushes pending save writes without blocking the main thread (returns `true` immediately on desktop; on WebAssembly, cancels any pending ~250 ms debounce timer, updates the synchronous `localStorage` mirror for files `<= 512 KB`, and initiates a serialized non-blocking `FS.syncfs(false, ...)` commit to IndexedDB).
    - Path normalization & URI resolution: `static std::string NormalizePath(const std::string& path)`, `static std::string ResolvePath(const std::string& path)` (resolves `assets://` and `save://`, clamping `..` segments inside `save://` so paths cannot escape `GetSaveDirectory()`).
    - Queries: `Exists(path)`, `IsFile(path)`, `IsDirectory(path)`, `GetFileSize(path)`, `GetExtension(path)`, `GetFileName(path)`, `GetFileNameWithoutExtension(path)`, `GetParentPath(path)`, `CreateDirectories(path)`
    - I/O: `ReadFileToString(path)`, `ReadFileToBytes(path)`, `bool ReadFileRange(path, uint64_t offset, size_t size, std::vector<uint8_t>& outBytes)`, `std::vector<uint8_t> ReadFileRange(path, uint64_t offset, size_t size)`, `WriteFileFromString(path, content)`, `WriteFileFromBytes(path, bytes)`
  - `AssetPath`:
    - Wraps physical or `assets://` virtual paths (`AssetPath(path)`, `IsVirtual()`, `GetVirtualPath()`, `GetPhysicalPath()`, `GetExtension()`, `GetFileName()`, `AssetPath::Resolve(path)`, `AssetPath::ToVirtual(path)`).
  - `UUID`:
    - Randomly generated or explicit 64-bit identifier (`UUID()`, `UUID(uint64_t)`, `operator uint64_t() const`, `std::hash<Aion::UUID>`).
- **WebAssembly Persistence Notes:** `Web.cmake` and `AionEngineConfig.cmake` automatically link `-lidbfs.js` and `--pre-js aion_idbfs_pre.js`, mounting `IDBFS` at `/save` and hydrating IndexedDB + `localStorage` records via `addRunDependency('aion_idbfs_save_init')` (3,000 ms timeout fallback) *before* `main()` starts. Closing writable files under `/save` (including raw `std::ofstream` / `FILE*` streams) automatically mirrors files `<= 512 KB` to `localStorage` and schedules a ~250 ms debounced `FS.syncfs(false, ...)` flush; call `FileSystem::FlushPersistentStorage()` explicitly after critical checkpoints or large (`> 512 KB`) saves.

### 2.7 Math Types (`Aion/Math/*`)
- **Headers:** `<Aion/Math/Math.h>`, `<Aion/Math/Vector2.h>`, `<Aion/Math/Vector3.h>`, `<Aion/Math/Vector4.h>`, `<Aion/Math/Quaternion.h>`, `<Aion/Math/Matrix4.h>`, `<Aion/Math/AABB.h>`, `<Aion/Math/Ray.h>`, `<Aion/Math/Frustum.h>`
- **Namespaces:** `Aion` and `Aion::Math`
- **Summary of Types & Utilities:**
  - `Aion::Math`: `Pi()`, `HalfPi()`, `TwoPi()`, `Sin(rad)`, `Cos(rad)`, `Radians(degrees)`, `Degrees(radians)`, `Clamp(value, min, max)`.
  - `Vector2` (`Vec2`), `Vector3` (`Vec3`), `Vector4` (`Vec4`): Standard arithmetic operators, `Length()`, `LengthSquared()` (`Vector3`), `Normalized()`, free functions `Normalize`, `Cross`, `Dot`, `Lerp` (`Vector3.h`), and seamless implicit conversion to/from `glm::vec2` / `glm::vec3` / `glm::vec4`.
  - `Quaternion`: `(x, y, z, w)` with `Identity()`, `FromEuler(float pitchRadians, float yawRadians, float rollRadians)`, `FromEuler(const Vector3& eulerRadians)`, `Normalized()`, `Dot(a, b)`, `Slerp(a, b, t)`, `operator*(Quaternion)`, and `operator*(Vector3)`. **Note:** `FromEuler` expects **radians**.
  - `Matrix4` (`Mat4`): Column-major 4x4 matrix (`Columns[4]`, `ValuePtr()`, `Identity()`, `Translate`, `Rotate(angleRadians, axis)`, `Rotate(Quaternion)`, `Scale`, `Perspective(fovRadians, aspect, zNear, zFar)`, `Ortho(...)`, `Inverse()`, `Transpose()`, and `glm::mat4` conversion).
  - `AABB`: `Min`, `Max`, `IsValid()`, `GetCenter()`, `GetExtents()`, `GetSize()`, `Expand(pointOrAABB)`, `Contains(point)`, `Intersects(other)`, `FromCenterExtents(center, extents)`, `Transform(matrix)`.
  - `Ray`: `Origin`, `Direction` (normalized on construction), `GetPoint(t)`, `bool Intersects(const AABB& aabb, float& tMin) const`.
  - `Frustum` & `Plane`: `Frustum::FromMatrix(viewProj, zeroToOneClipZ = false)`, `IsPointVisible`, `IsSphereVisible`, `IsBoxVisible`, `ProjectWorldAABBToScreen(...)`, `ComputeHZBMipLevel(...)`.

---

## 3. Window, Input & Events

### 3.1 `Window`
- **Header:** `#include <Aion/Core/Window.h>`
- **Namespace:** `Aion`
- **Purpose:** Manages the native GLFW window (or Emscripten canvas) and graphics surface/context for OpenGL, Vulkan, or WebGL 2.0.
- **Important Functions:**
  - `Window(int width, int height, const std::string& title, GraphicsAPI api = GraphicsAPI::OpenGL)`
  - `bool ShouldClose() const` / `void SetShouldClose(bool close)`
  - `void SwapBuffers()` / `void PollEvents()`
  - `void SetFullscreen(bool fullscreen)` / `bool IsFullscreen() const`
  - `bool IsValid() const`
  - `int GetWidth() const` / `int GetHeight() const`
  - `void SetTitle(const std::string& title)`
  - `void SetVSync(bool enabled)` / `bool IsVSync() const`
  - `GraphicsAPI GetGraphicsAPI() const`
  - `void SetEventCallback(const EventCallbackFn& callback)`
  - `GLFWwindow* GetNativeWindow() const`
- **Usage Notes:** Normally owned and driven by `Application` (`GetWindow()`). On desktop OpenGL, `Window` requests **OpenGL 4.3 Core Profile** first and falls back automatically to **OpenGL 3.3 Core Profile** (or immediately uses 3.3 Core when `AION_FORCE_GL33=1` is set).

### 3.2 `Input`, `KeyCodes` & `MouseCodes`
- **Headers:** `#include <Aion/Core/Input.h>`, `#include <Aion/Core/KeyCodes.h>`, `#include <Aion/Core/MouseCodes.h>`
- **Namespaces:** `KeyCode` and `MouseCode` are global `uint16_t` aliases; key constants live in `Aion::Key`, mouse constants in `Aion::Mouse`, and `Input` in `Aion`.
- **Important Functions & Constants:**
  - `Aion::Input`:
    - `static bool GetKey(KeyCode key)` — `true` while held down.
    - `static bool GetMouseButton(MouseCode button)` — `true` while held down.
    - `static float GetMouseX()`, `static float GetMouseY()` — Current cursor coordinates in window pixels.
    - `static float GetMouseDeltaX()`, `static float GetMouseDeltaY()` — Frame-to-frame cursor movement.
    - `static float GetMouseScrollX()`, `static float GetMouseScrollY()` — Scroll offsets for the current frame.
  - `Aion::Key`: `Space`, `Apostrophe`, `Comma`, `Minus`, `Period`, `Slash`, `D0`–`D9`, `A`–`Z`, `Grave`, `Escape`, `Enter`, `Tab`, `Backspace`, `Insert`, `Delete`, `Right`, `Left`, `Down`, `Up`, `F1`, `F3`, `F11`.
  - `Aion::Mouse`: `Button0`–`Button5`, `ButtonLeft` (`Button0`), `ButtonRight` (`Button1`), `ButtonMiddle` (`Button2`).

### 3.3 `Event`, `EventDispatcher` & Concrete Event Classes
- **Headers:**
  - `#include <Aion/Core/Event.h>`
  - `#include <Aion/Core/EventDispatcher.h>`
  - `#include <Aion/Core/WindowEvent.h>`
  - `#include <Aion/Core/KeyEvent.h>`
  - `#include <Aion/Core/MouseEvent.h>`
- **Namespace:** `Aion`
- **Purpose:** Strongly-typed synchronous event hierarchy dispatched from `Window` -> `Application::OnEvent` -> `Scene::OnEvent` -> `Object3D::OnEvent` -> `Component::OnEvent`.
- **Important Types & Methods:**
  - `enum class EventType { None = 0, WindowClose, WindowResize, KeyPressed, KeyReleased, MouseMoved, MouseScrolled, MouseButtonPressed, MouseButtonReleased }`
  - `class Event`: `virtual EventType GetType() const = 0`, `bool Handled = false`.
  - `EventDispatcher::Dispatch<T>(Event& event, F&& callback)`: Invokes `bool callback(T&)` when `event.GetType() == T().GetType()`, assigning the return value to `event.Handled` and returning `true` if matched. **Important:** Because `EventDispatcher::Dispatch<T>` constructs `T()` to query `GetType()`, `T` must be default-constructible (for example, `WindowCloseEvent` or custom default-constructible `Event` subclasses). For built-in parameterized events (`KeyPressedEvent`, `MouseScrolledEvent`, `WindowResizeEvent`, etc.), switch on `event.GetType()` and `static_cast` to the concrete event class.
  - `WindowCloseEvent` (`EventType::WindowClose`)
  - `WindowResizeEvent` (`int GetWidth() const`, `int GetHeight() const`)
  - `KeyPressedEvent` (`KeyCode Key`), `KeyReleasedEvent` (`KeyCode Key`)
  - `MouseMovedEvent` (`float X`, `float Y`)
  - `MouseScrolledEvent` (`float GetXOffset() const`, `float GetYOffset() const`, fields `XOffset`, `YOffset`)
  - `MouseButtonPressedEvent` (`MouseCode Button`), `MouseButtonReleasedEvent` (`MouseCode Button`)

---

## 4. Scene Graph, Transforms, Components & Cameras

### 4.1 `Scene`
- **Header:** `#include <Aion/Scene/Scene.h>`
- **Namespace:** `Aion`
- **Purpose:** Container for root `Object3D` entities, UUID lookup table, active camera tracking, and scene-wide lifecycle/event propagation.
- **Important Functions:**
  - `void Add(std::shared_ptr<Object3D> object)` / `void AddRoot(std::shared_ptr<Object3D> object)` — Adds a root `Object3D` to the scene (and auto-assigns the active camera if the object has a `CameraComponent` and none is set).
  - `void RemoveRoot(const std::shared_ptr<Object3D>& object)` — Removes a root object from the scene.
  - `std::shared_ptr<InstancedMesh> CreateInstancedMesh(std::shared_ptr<Mesh> mesh, std::shared_ptr<Material> material, size_t initialCapacity = 64)` — Creates, adds, and returns an `InstancedMesh` scene object.
  - `std::shared_ptr<Object3D> GetObjectByUUID(UUID uuid)` / `std::shared_ptr<Object3D> GetObjectByName(const std::string& name) const`
  - `template <typename Func> void Traverse(Func&& visitor)` (and `const` overload) — Visits every `Object3D` (`void(Object3D&)`) safely across snapshots.
  - `void SetActiveCamera(CameraComponent* camera)` / `CameraComponent* GetActiveCamera() const` / `CameraComponent* FindActiveCamera()`
  - `const std::vector<std::shared_ptr<Object3D>>& GetObjects() const`
- **Usage Notes:** Root objects are shared-owned (`std::shared_ptr<Object3D>`) by `Scene`, whereas child objects attached to an `Object3D` via `AddChild` are uniquely owned (`std::unique_ptr<Object3D>`) by their parent `Object3D`.

### 4.2 `Object3D` & `Transform`
- **Headers:** `#include <Aion/Scene/Object3D.h>`, `#include <Aion/Scene/Transform.h>`
- **Namespace:** `Aion`
- **Purpose:** Node in the 3D scene hierarchy owning a local `Transform`, child `Object3D` nodes, and modular `Component` attachments.
- **Important Members & Functions:**
  - `Transform`:
    - Public fields: `Vector3 Position{0.0f}`, `Quaternion Rotation = Quaternion::Identity()`, `Vector3 Scale{1.0f}`
    - Methods: `Matrix4 GetMatrix() const`, `Vector3 GetForward() const`, `Vector3 GetRight() const`, `Vector3 GetUp() const`
  - `Object3D`:
    - Constructors: `Object3D()`, `explicit Object3D(const std::string& name)`
    - Public member: `Aion::Transform Transform;`
    - Identity & visibility: `UUID GetUUID() const`, `SetName(name)` / `GetName()`, `SetVisible(bool)` / `IsVisible()`
    - Hierarchy:
      - `Object3D* AddChild(std::unique_ptr<Object3D> child)` — Transfers ownership to this `Object3D` and returns a non-owning `Object3D*`.
      - `std::unique_ptr<Object3D> RemoveChild(Object3D* child)` — Detaches and returns ownership to the caller.
      - `Object3D* GetParent() const`, `const std::vector<std::unique_ptr<Object3D>>& GetChildren() const`
      - `Object3D* FindChildByName(const std::string& name) const`, `Object3D* FindChildByUUID(UUID uuid) const`
      - `Traverse(visitor)`
    - World-space transforms & bounds: `Matrix4 GetWorldMatrix() const`, `Vector3 GetWorldPosition() const`, `Quaternion GetWorldRotation() const`, `Vector3 GetWorldScale() const`, `TransformPoint`, `InverseTransformPoint`, `TransformDirection`, `InverseTransformDirection`, `AABB GetWorldBounds() const`.
    - Component management:
      - `template <typename T, typename... Args> T* AddComponent(Args&&... args)` — Constructs `T`, sets `m_owner`, invokes `OnCreate()`, stores `std::unique_ptr<Component>`, and returns non-owning `T*`.
      - `template <typename T> T* GetComponent() const`
      - `template <typename T> T* GetComponentInParent() const`
      - `template <typename T> T* GetComponentInChildren() const`
      - `template <typename T> void GetComponentsInChildren(std::vector<T*>& outComponents) const`

### 4.3 `Component` Base Class
- **Header:** `#include <Aion/Scene/Component.h>`
- **Namespace:** `Aion`
- **Purpose:** Base class for modular behaviors attached to an `Object3D`.
- **Important Virtual Hooks & Methods:**
  - `virtual void OnCreate()` — Called immediately inside `Object3D::AddComponent<T>(...)`.
  - `virtual void OnStart()` — Called once before the component's first `OnUpdate` when the scene is running.
  - `virtual void OnUpdate(float deltaTime)` — Called every frame while enabled.
  - `virtual void OnEvent(Event& event)` — Receives scene events while enabled.
  - `virtual void OnDestroy()` — Cleanup hook.
  - `Object3D* GetOwner() const`, `Transform& GetTransform() const`, `bool IsEnabled() const`, `void SetEnabled(bool enabled)`.

### 4.4 `Camera`, `PerspectiveCamera`, `OrthographicCamera`, `CameraComponent` & `CameraControllerComponent`
- **Headers:**
  - `#include <Aion/Scene/Camera.h>`
  - `#include <Aion/Scene/PerspectiveCamera.h>`
  - `#include <Aion/Scene/OrthographicCamera.h>`
  - `#include <Aion/Scene/CameraComponent.h>`
  - `#include <Aion/Scene/CameraControllerComponent.h>`
- **Namespace:** `Aion`
- **Important Classes & Signatures:**
  - `PerspectiveCamera(float fov, float aspect, float nearPlane, float farPlane)`:
    - **Note:** `fov` is vertical field-of-view in **degrees** (e.g., `45.0f` or `60.0f`), clamped safely to `(0.1, 179.0]`.
    - `SetAspect(float)`, `SetFOV(float)`, `SetNear(float)`, `SetFar(float)`, `GetFOV()`, `GetAspect()`, `GetNear()`, `GetFar()`, `GetProjectionMatrix()`.
  - `OrthographicCamera(float left, float right, float bottom, float top, float nearPlane, float farPlane)`:
    - `GetLeft()`, `GetRight()`, `GetBottom()`, `GetTop()`, `GetNear()`, `GetFar()`, `IsOrthographic()` (`true`).
  - `CameraComponent(std::unique_ptr<Camera> camera)`:
    - Owns the projection `Camera` (`Camera* GetCamera() const`, `void SetCamera(std::unique_ptr<Camera>)`) and computes `GetViewMatrix()`, `GetProjectionMatrix()`, `GetPosition()`, `GetNearPlane()`, `GetFarPlane()`, and `GetFrustumSliceCornersWorldSpace(nearPlane, farPlane)` from the owner `Object3D`'s world transform.
    - **Multi-Camera Lifecycle Note:** Prefer swapping projections on a single `CameraComponent` via `SetCamera(...)`, or if multiple root `Object3D`s with `CameraComponent`s are added to the same `Scene`, detach secondary camera roots with `scene->RemoveRoot(...)` inside `Application::OnDestroy()` before `Scene` teardown.
  - `CameraControllerComponent()`:
    - Built-in WASD + mouse-look fly camera controller (`SetMoveSpeed(float)` / `GetMoveSpeed()`, `SetYaw(float)` / `GetYaw()`, `SetPitch(float)` / `GetPitch()`).

### 4.5 `MeshRenderer`, `ModelObject`, `ModelComponent` & `RotatorComponent`
- **Headers:**
  - `#include <Aion/Scene/MeshRenderer.h>`
  - `#include <Aion/Scene/ModelObject.h>`
  - `#include <Aion/Scene/ModelComponent.h>`
  - `#include <Aion/Scene/RotatorComponent.h>`
- **Namespace:** `Aion`
- **Important Classes & Signatures:**
  - `MeshRenderer(std::shared_ptr<Mesh> mesh = nullptr, std::shared_ptr<Material> material = nullptr)`:
    - `SetMesh` / `GetMesh`, `SetMaterial` / `GetMaterial`, `SetJointMatrices` / `GetJointMatrices`
    - `GetLocalBounds()`, `GetWorldBounds()`, `InvalidateBoundsCache()`
    - Shadow flags: `SetCastShadows(bool)` / `GetCastShadows()` (`bool CastShadows = true`), `SetReceiveShadows(bool)` / `GetReceiveShadows()` (`bool ReceiveShadows = true`).
  - `ModelObject(std::shared_ptr<Model> model)` — `Object3D` subclass instantiating a `Model`'s node hierarchy (`GetModel()`).
  - `ModelComponent(std::shared_ptr<Model> model)` — Component retaining a reference to the source `Model` on an instantiated root `Object3D` (`GetModel()`).
  - `RotatorComponent` — Continuously rotates its owner `Object3D` using `Vector3 Speed = {0.0f, 90.0f, 0.0f}` (**radians per second** passed to `Quaternion::FromEuler(Speed * deltaTime)`).

---

## 5. Renderer, Configuration, Capabilities & Backend Controls

### 5.1 `Renderer` & `RenderStats`
- **Header:** `#include <Aion/Renderer/Renderer.h>`
- **Namespace:** `Aion`
- **Purpose:** High-level multi-backend 3D renderer orchestrating directional/point shadow passes, 3D clustered light culling, Two-Phase GPU HZB occlusion & spatial cluster culling, forward PBR + skybox + single/dual-cubemap IBL shading, HDR post-processing, the post-tone-mapping 2D overlay pass (`Renderer2D`), and frame capture.
- **Important Functions:**
  - Lifecycle & Overlay Hooks:
    - `Init(GraphicsAPI api = GraphicsAPI::OpenGL, Window* window = nullptr)`, `BeginFrame()`, `Render(Scene* scene)`, `FlushOverlayPass()`, `EndFrame()`, `Shutdown()`, `OnResize(uint32_t width, uint32_t height)`.
    - `void SetOverlayRenderCallback(std::function<void()> callback)` — Optional callback invoked prior to overlay flushing (useful in standalone `Renderer` loops without `Application::OnOverlayRender()`).
  - Capabilities & Telemetry:
    - `static const BackendCapabilities& GetCapabilities()`
    - `GraphicsAPI GetBackendAPI() const`
    - `const RenderStats& GetStats() const` — Per-frame draw calls, instanced/indirect counts, shadow passes, post-process counts, 2D overlay counts (`OverlayDrawCalls`, `OverlayQuadCount`), clustered light counts, visibility/HZB stats, `RenderStats::Optimization` (`BackendOptimizationStats`), and `RenderStats::Streaming` (`StreamingStats`).
  - Lighting, Environment & Smooth Environment Transitions:
    - `SetLightDirection(const Vector3&)`, `SetLightColor(const Vector3&)`, `SetAmbientColor(const Vector3&)` (and `Get*` counterparts)
    - `AddPointLight(const PointLight&)`, `ClearPointLights()`, `GetPointLights()`, `GetPointLightsMutable()`
    - `AddSpotLight(const SpotLight&)`, `ClearSpotLights()`, `GetSpotLights()`, `GetSpotLightsMutable()`
    - `SetEnvironmentMap(const std::shared_ptr<EnvironmentMap>&)`, `GetEnvironmentMap()`, `SetIBLEnabled(bool)` / `IsIBLEnabled()`, `SetShowSkybox(bool)` / `IsShowSkybox()` (`SetEnvironmentMap` cancels any active dual-environment transition, clearing the secondary map and resetting `blend = 0.0f`).
    - `void SetEnvironmentTransition(const std::shared_ptr<EnvironmentMap>& envA, const std::shared_ptr<EnvironmentMap>& envB, float blend)` — Smoothly interpolates skybox, diffuse irradiance, and roughness-LOD specular prefilter cubemaps between `envA` (`0.0f`) and `envB` (`1.0f`), clamping `blend` to `[0.0f, 1.0f]` (`NaN` sanitized to `0.0f`) without regenerating GPU cubemaps. Null/invalid/identical maps fall back deterministically to single-map rendering.
    - `std::shared_ptr<EnvironmentMap> GetSecondaryEnvironmentMap() const`, `float GetEnvironmentBlend() const`, `bool IsEnvironmentTransitionActive() const`.
  - Visibility, Shadows, PostFX, Clustered Lighting & Backend Optimization Controls:
    - `SetFrustumCullingEnabled(bool)`, `SetGPUDrivenRenderingEnabled(bool)`, `SetIndirectDrawingEnabled(bool)`, `SetHierarchicalBatchingEnabled(bool)`
    - `SetVisibilityConfig(const VisibilityConfig&)` / `GetVisibilityConfig()`, `GetHZBPyramid()`, `GetSceneVisibilitySystem()`
    - `SetShadowsEnabled(bool)`, `SetDirectionalShadowConfig(const DirectionalShadowConfig&)`, `SetDirectionalShadowMode(DirectionalShadowMode)`, `SetPointShadowConfig(const PointShadowConfig&)`, `SetShadowBias(maxBias, minBias)`, `SetShadowMapResolution(w, h)`
    - `SetPostProcessingConfig(const PostProcessingConfig&)`, `ApplyPostProcessPreset(PostProcessQuality)`, `SetPostProcessingEnabled(bool)`, `SetExposure(float)`, `SetToneMappingOperator(ToneMappingOperator)`, `SetOutputColorSpace(OutputColorSpace)`, `SetBloomEnabled(bool)`, `SetSSAOEnabled(bool)`, `IsHDRRenderTargetActive()`
    - `SetClusteredLightingConfig(const ClusteredLightingConfig&)` / `GetClusteredLightingConfig()`, `GetLastClusteredFrameData()`
    - `SetBackendOptimizationConfig(const BackendOptimizationConfig&)` / `GetBackendOptimizationConfig()`, `GetBackendOptimizationStats()`
    - `SetWireframe(bool)` / `IsWireframe()` (desktop OpenGL & Vulkan `fillModeNonSolid`; no-op on WebGL 2.0)
    - `void RequestScreenshot(const std::string& filepath)` — Flushes pending 2D overlays and captures the combined 3D + 2D rendered frame to disk in a backend-neutral manner.

### 5.2 `RenderCommand`, `VertexArray`, `RenderQueue` & `DrawCommand`
- **Headers:** `#include <Aion/Renderer/RenderCommand.h>`, `#include <Aion/Renderer/VertexArray.h>`, `#include <Aion/Renderer/RenderQueue.h>`
- **Namespace:** `Aion`
- **Purpose:** Low-level OpenGL/WebGL2 state application, viewport/readback helpers, dynamic vertex array submission, and sorted opaque/transparent/shadow draw queues.
- **Important Functions & Structs:**
  - `enum class PrimitiveType { Triangles, Lines, Points }`
  - `RenderCommand`: `Init()`, `ApplyState(const RenderState&)`, `GetCurrentState()`, `SetViewport(x, y, width, height)`, `GetViewport(int viewport[4])`, `ReadPixels(x, y, width, height, outData, rgba = true)`, `Clear(color = true, depth = true)`, `Flush()`, `Finish()`.
  - `VertexArray`: Move-only dynamic vertex helper (`SetLayout(componentCounts)`, `SetDynamicVertexBuffer(data, sizeBytes)`, `DrawArrays(vertexCount, mode = PrimitiveType::Triangles)`).
  - `DrawCommand` & `RenderQueue`: `Clear()`, `Submit(...)`, `SubmitInstanced(...)`, `SubmitIndirect(...)`, `SubmitCommand(DrawCommand)`, `SubmitShadowCaster(DrawCommand)`, `Sort(bool enableOpaqueStateSorting = true)`, `GetOpaqueQueue()`, `GetTransparentQueue()`, `GetShadowCasterQueue()`.
- **Cross-Backend Note:** `RenderCommand` and `VertexArray` (along with manual `Shader::Use()`) issue OpenGL/WebGL2 calls directly and do not record into Vulkan render passes. Use `Aion::Renderer2D` ([Section 5.7](#57-renderer2d--overlay2dstats)) for portable 2D UI/HUD rendering across Vulkan, OpenGL, and WebGL 2.0.

### 5.3 `RenderState` & `RenderStateGuard`
- **Headers:** `#include <Aion/Renderer/RenderState.h>`, `#include <Aion/Renderer/RenderStateGuard.h>`
- **Namespace:** `Aion`
- **Purpose:** Encapsulates depth, face-culling, and blending pipeline parameters (`RenderState`) and provides RAII state save/restore (`RenderStateGuard`).
- **Important Types:**
  - `enum class DepthFunc { Never, Less, Equal, LEqual, Greater, NotEqual, GEqual, Always }`
  - `enum class CullMode { None, Front, Back, FrontAndBack }`
  - `enum class BlendFactor { Zero, One, SrcColor, OneMinusSrcColor, SrcAlpha, OneMinusSrcAlpha, DstAlpha, OneMinusDstAlpha }`
  - `struct RenderState`: `DepthTest = true`, `DepthWrite = true`, `DepthFunction = DepthFunc::LEqual`, `CullingMode = CullMode::Back`, `BlendEnable = false`, `SrcBlend = BlendFactor::SrcAlpha`, `DstBlend = BlendFactor::OneMinusSrcAlpha`.
  - `class RenderStateGuard`: Move-only RAII scope guard (`RenderStateGuard guard;`) backed by an internal RHI `RenderStateSnapshot` pImpl—safe across OpenGL, Vulkan, and WebGL 2.0 with zero raw GL header dependencies.

### 5.4 `GpuCapabilities`, `GpuCaps` & `BackendCapabilities`
- **Headers:** `#include <Aion/Renderer/GpuCapabilities.h>`, `#include <Aion/Renderer/RHI/RHIDefinitions.h>`
- **Namespace:** `Aion`
- **Purpose:** Queries verified runtime GPU features and hardware limits synchronized with the active RHI device.
- **Important Methods & Fields:**
  - `GpuCapabilities::Get()` -> `const GpuCaps&` (synchronized automatically with `Renderer::GetCapabilities()`).
  - Convenience static queries on `GpuCapabilities`: `SupportsComputeShaders()`, `SupportsShaderStorageBuffers()`, `SupportsStorageBuffers()`, `SupportsIndirectDrawing()`, `SupportsMultiDrawIndirect()`, `SupportsIndirectCount()`, `SupportsBindlessTextures()`, `SupportsDescriptorIndexing()`, `SupportsDynamicRendering()`, `SupportsImageLoadStore()`, `LogCapabilities()`.
  - `BackendCapabilities::GetDisabledReason(feature)` — Explains why any optional capability (e.g., `"DynamicRendering"`, `"BindlessTextures"`, `"ComputeShaders"`) is inactive on the current device or configuration.

### 5.5 `BackendOptimizationConfig` & `BackendOptimizationStats`
- **Header:** `#include <Aion/Renderer/BackendOptimizationConfig.h>`
- **Namespace:** `Aion`
- **Purpose:** Runtime policy toggles and per-frame telemetry for capability-driven Vulkan and OpenGL GPU optimizations.
- **Important Fields:**
  - `BackendOptimizationConfig`:
    - `bool EnableBindlessTextures = true` (Vulkan `Set 1` descriptor indexing / OpenGL `GL_ARB_bindless_texture`)
    - `bool EnableDescriptorIndexing = true`
    - `bool EnableVulkanRenderPassOptimizations = true` (`DontCare` load/store ops + folded `finalLayout` transitions)
    - `bool EnableDynamicRendering = false` (optional `VK_KHR_dynamic_rendering` path)
    - `bool EnableStateCaching = true`
    - `bool EnableOpaqueStateSorting = true`
    - `bool EnableCommandSubmissionOptimizations = true` (`MultiDraw*IndirectCount` + empty Phase-2 skip)
    - `bool PreferConventionalBinding = false` (forces conventional descriptor sets / texture units even when bindless is supported)
    - `bool DebugCapabilityReporting = false`
    - `bool CollectOptimizationDiagnostics = true`
  - `BackendOptimizationStats`: Reports active path booleans (`BindlessPathActive`, `DynamicRenderingActive`, `StateCachingActive`, `IndirectCountActive`), bindless slot counts, descriptor/pipeline/state cache hit rates, `PassUniformUploadsAvoided`, `ExplicitBarriersAvoided`, and `MultiDrawIndirectCountCalls`.

### 5.6 `DebugRenderer`
- **Header:** `#include <Aion/Renderer/DebugRenderer.h>`
- **Namespace:** `Aion`
- **Purpose:** Immediate-mode 3D world-space debug line renderer (works across OpenGL, Vulkan, and WebGL 2.0).
- **Important Functions:**
  - `static void Init()` / `static void Shutdown()`
  - `static void DrawLine(const Vector3& start, const Vector3& end, const Vector4& color = Vector4(1.0f))`
  - `static void DrawAABB(const AABB& aabb, const Vector4& color = Vector4(0.0f, 1.0f, 0.0f, 1.0f))`
  - `static void DrawAxes(const Matrix4& transform, float size = 1.0f)`
  - `static void DrawRay(const Ray& ray, float length = 1.0f, const Vector4& color = Vector4(1.0f, 1.0f, 0.0f, 1.0f))`
  - `static void Flush(const Matrix4& viewProjMatrix)` / `static void Clear()`
- **Usage Notes:** Queue debug primitives during `OnUpdate()` or `OnRender()`; `Renderer` flushes queued debug lines automatically during scene rendering, or call `Flush(viewProj)` in custom passes.

### 5.7 `Renderer2D` & `Overlay2DStats`
- **Header:** `#include <Aion/Renderer/Renderer2D.h>`
- **Namespace:** `Aion`
- **Purpose:** Backend-independent, RHI-backed 2D overlay rendering subsystem executing deterministically **after** 3D scene rendering, HDR exposure, Bloom, SSAO, and tone mapping (`PostProcessPipeline`) and **before** swapchain presentation across Vulkan 1.1/1.3, Desktop OpenGL 4.x / 3.3 Core, and WebGL 2.0.
- **Important Structs & Static Methods:**
  - `struct Overlay2DStats`:
    - `uint32_t DrawCalls = 0`
    - `uint32_t QuadCount = 0`
    - `uint32_t VertexCount = 0`
    - `uint32_t BatchCount = 0`
  - Lifecycle (managed automatically by `Renderer::Init` / `Renderer::Shutdown`):
    - `static void Init()`, `static void Shutdown()`, `static bool IsInitialized()`
  - Projection state (captured per submitted primitive; top-left pixel coordinates `(0, 0) -> (viewportWidth, viewportHeight)` by default):
    - `static void SetCustomProjection(const Matrix4& projection)`
    - `static void UseScreenSpaceProjection()`
    - `static bool IsUsingCustomProjection()`
    - `static Matrix4 BuildScreenSpaceProjection(uint32_t viewportWidth, uint32_t viewportHeight)`
  - Screen-space scissor clipping stack (top-left pixel coordinates; nested pushes compute rectangle intersections automatically):
    - `static void PushScissor(int32_t x, int32_t y, uint32_t width, uint32_t height)`
    - `static void PopScissor()`
    - `static void ClearScissors()`
  - 2D drawing primitives (`position` is top-left corner in screen-space mode; lower `layer` values render first, and equal `layer` preserves exact submission order):
    - `static void DrawQuad(const Vector2& position, const Vector2& size, const Vector4& color, int32_t layer = 0)`
    - `static void DrawQuad(const Vector2& position, const Vector2& size, const std::shared_ptr<Texture>& texture, const Vector4& tintColor = Vector4(1.0f, 1.0f, 1.0f, 1.0f), const Vector4& uvRect = Vector4(0.0f, 0.0f, 1.0f, 1.0f), int32_t layer = 0)`
    - `static void DrawRotatedQuad(const Vector2& position, const Vector2& size, float rotationRadians, const Vector4& color, int32_t layer = 0)`
    - `static void DrawRotatedQuad(const Vector2& position, const Vector2& size, float rotationRadians, const std::shared_ptr<Texture>& texture, const Vector4& tintColor = Vector4(1.0f, 1.0f, 1.0f, 1.0f), const Vector4& uvRect = Vector4(0.0f, 0.0f, 1.0f, 1.0f), int32_t layer = 0)`
    - `static void DrawRectOutline(const Vector2& position, const Vector2& size, const Vector4& color, float thickness = 1.0f, int32_t layer = 0)`
    - `static void DrawLine(const Vector2& start, const Vector2& end, const Vector4& color, float thickness = 1.0f, int32_t layer = 0)`
  - Queue, stats & flush helpers (driven automatically by `Renderer::BeginFrame`, `FlushOverlayPass`, and `EndFrame`):
    - `static void BeginFrame()`, `static bool HasPendingCommands()`, `static uint32_t GetPendingQuadCount()`, `static void DiscardPendingCommands()`
    - `static void ResetStats()`, `static Overlay2DStats GetStats()`
    - `static void Flush(uint32_t viewportWidth, uint32_t viewportHeight, bool clearTargetIfFirstPass = false, const Vector4& clearColor = Vector4(0.1f, 0.1f, 0.2f, 1.0f))`
- **Usage Notes:** Submit HUD/UI overlays inside `Application::OnOverlayRender()` (or via `Renderer::SetOverlayRenderCallback(...)` in custom loops). Colors are authored in perceptual sRGB `[0, 1]` and remain unaffected by 3D HDR exposure, Bloom, SSAO, or ACES/Reinhard tone mapping, and pure-2D scenes without an active `CameraComponent` clear and render cleanly on all backends.

---

## 6. Lighting, PBR Materials, Shaders & IBL

### 6.1 Directional, Point & Spot Lights (`Light.h` & `Renderer`)
- **Headers:** `#include <Aion/Renderer/Light.h>`, `#include <Aion/Renderer/Renderer.h>`
- **Namespace:** `Aion`
- **Purpose:** Defines local `PointLight` and `SpotLight` structs (`Light.h`), while the primary directional sun/key light and ambient term are configured directly on `Renderer`.
- **Important Structs, Constants & Methods:**
  - **Directional & Ambient Light (on `Aion::Renderer` — there is no `DirectionalLight` struct in `Light.h`):**
    - `renderer->SetLightDirection(const Vector3& dir)` / `GetLightDirection()`
    - `renderer->SetLightColor(const Vector3& color)` / `GetLightColor()`
    - `renderer->SetAmbientColor(const Vector3& color)` / `GetAmbientColor()`
  - **`struct PointLight` (`<Aion/Renderer/Light.h>`):**
    - `Vector3 Position{0.0f, 0.0f, 0.0f}`
    - `Vector3 Color{1.0f, 1.0f, 1.0f}`
    - `float Intensity = 1.0f`
    - `float Range = 10.0f`
    - `bool CastShadows = false` (up to `MAX_POINT_SHADOW_LIGHTS = 4` active cubemap shadow casters)
    - `float ShadowNearPlane = 0.1f`, `float ShadowBias = 0.015f`, `float ShadowNormalBias = 0.02f`
    - `void Validate()`
  - **`struct SpotLight` (`<Aion/Renderer/Light.h>`):**
    - `Vector3 Position{0.0f, 0.0f, 0.0f}`
    - `Vector3 Direction{0.0f, -1.0f, 0.0f}` (normalized by `Validate()`)
    - `Vector3 Color{1.0f, 1.0f, 1.0f}`
    - `float Intensity = 1.0f`, `float Range = 10.0f`
    - `float InnerCutOff = 0.965925826f` (**cosine** of inner cone angle, default `cos(15 deg)`)
    - `float OuterCutOff = 0.906307787f` (**cosine** of outer cone angle, default `cos(25 deg)`)
    - `void Validate()`
  - Legacy uniform-loop constants: `MAX_POINT_LIGHTS = 8`, `MAX_SPOT_LIGHTS = 8` (used only when `ClusteredLightingConfig::Enabled == false`; when clustered lighting is enabled, up to `4,096` local lights are supported).

### 6.2 `Material`, `MaterialInstance`, `MaterialTextureSlot` & `AlphaMode`
- **Headers:** `#include <Aion/Renderer/Material.h>`, `#include <Aion/Renderer/MaterialInstance.h>`
- **Namespace:** `Aion`
- **Purpose:** Metallic-roughness PBR surface definition (`Material`) and lightweight parameter/texture override instances (`MaterialInstance`).
- **Important Enums, Fields & Methods:**
  - `enum class MaterialTextureSlot : uint32_t { Albedo = 0, Normal = 1, MetallicRoughness = 2, Emissive = 3, AO = 4, CustomStart = 5 }`
  - `enum class AlphaMode { Opaque, Mask, Blend }`
  - `Material`:
    - Public fields:
      - `RenderState State{}`
      - `Vector4 BaseColor{1.0f, 1.0f, 1.0f, 1.0f}`
      - `float MetallicFactor = 1.0f` (**Note:** defaults to `1.0f` per glTF 2.0 spec! Set `MetallicFactor = 0.0f`–`0.2f` for dielectric/non-metal surfaces, especially if IBL is disabled.)
      - `float RoughnessFactor = 1.0f`
      - `Vector3 EmissiveFactor{0.0f, 0.0f, 0.0f}`
      - `AlphaMode AlphaModeType = AlphaMode::Opaque`
      - `float AlphaCutoff = 0.5f`
      - `bool DoubleSided = false`
    - PBR texture setters/getters: `SetBaseColorTexture`, `SetNormalTexture`, `SetMetallicRoughnessTexture`, `SetEmissiveTexture`, `SetAOTexture` (and `Get*` counterparts), plus generic `SetTexture(slot, texture)` / `SetTexture(uniformName, slot, texture)`.
    - State helpers: `SetDoubleSided(bool)` (toggles `CullMode::None` vs `CullMode::Back`), `SetTransparent(bool)` (configures `AlphaMode::Blend`, `BlendEnable = true`, `DepthWrite = false`).
    - Custom uniforms: `SetInt`, `SetFloat`, `SetVector2`, `SetVector3`, `SetVector4`, `SetMatrix4`, `SetShader` / `GetShader`.
  - `MaterialInstance(const std::shared_ptr<Material>& parentMaterial)`:
    - Inherits shader, textures, and un-overridden factors from `parentMaterial` (`GetParent()`, `SetParent(...)`).
    - Overrides: `SetBaseColor(const Vector4&)`, `SetMetallic(float)`, `SetRoughness(float)`, `SetEmissive(const Vector3&)`, plus `ClearBaseColorOverride()`, `ClearMetallicOverride()`, `ClearRoughnessOverride()`, `ClearEmissiveOverride()`, and texture slot overrides via `SetBaseColorTexture(...)` / `SetTexture(...)`.

### 6.3 `Texture`, `TextureFormat.h` & `TextureLibrary`
- **Headers:** `#include <Aion/Renderer/Texture.h>`, `#include <Aion/Renderer/TextureFormat.h>`, `#include <Aion/Renderer/TextureLibrary.h>`
- **Namespace:** `Aion`
- **Purpose:** GPU 2D and cubemap textures supporting uncompressed LDR/HDR formats, KTX2/BasisU block-compressed mip chains, and progressive mip streaming.
- **Important Types & Methods:**
  - `TextureFormat.h`:
    - `enum class TextureFormat`: `None`, `R8`, `RGB8`, `RGBA8`, `SRGB8`, `SRGBA8`, `Depth24Stencil8`, `R16F`–`RGBA16F`, `R32F`–`RGBA32F`, `Depth16`, `Depth32F`, `ETC2_*` / `EAC_*`, `BC1_*`–`BC7_*`, `ASTC_4x4_*`–`ASTC_12x12_*`.
    - `enum class TextureType { Texture2D, TextureCubeMap }`
    - `enum class TextureFilter { Linear, Nearest, MipmapLinear }`
    - `enum class TextureWrap { Repeat, ClampToEdge, MirroredRepeat }`
    - `struct TextureSpecification`: `Width = 1`, `Height = 1`, `Format = TextureFormat::RGBA8`, `MinFilter = TextureFilter::MipmapLinear`, `MagFilter = TextureFilter::Linear`, `WrapS/T/R = TextureWrap::Repeat`, `GenerateMipmaps = true`, `Type = TextureType::Texture2D`, `MipLevels = 1`, `IsCompressed = false`.
    - Helpers: `IsCompressedTextureFormat`, `IsSRGBTextureFormat`, `IsHDRTextureFormat`, `IsDepthTextureFormat`, `GetCompressedBlockSize`, `GetCompressedBlockDimensions`, `CalculateCompressedMipSize`, `TextureFormatToString`.
  - `Texture`:
    - Constructors (move-only; usually held via `std::shared_ptr<Texture>`):
      - `explicit Texture(const std::string& path, bool sRGB = false)` (supports PNG/JPG/TGA/BMP/HDR and `.ktx2`)
      - `Texture(const unsigned char* pixels, int width, int height, int channels)`
      - `Texture(const uint8_t* memoryBuffer, size_t length, bool sRGB = false)`
      - `Texture(const TextureSpecification& spec, const void* data = nullptr)`
      - `Texture(const TextureSpecification& spec, const std::vector<TextureMipData>& mipLevels)`
    - Methods: `Bind(slot = 0)`, `SetData(pixels)`, `Resize(width, height, pixels = nullptr)`, `IsLoaded()`, `GetWidth()`, `GetHeight()`, `GetFormat()`, `IsCubemap()`, `IsCompressed()`, `GetMipLevels()`, `GetSpecification()`.
    - Streaming queries: `GetFullWidth()`, `GetFullHeight()`, `GetTotalMipLevels()`, `GetResidentTopMip()`, `GetCoarseTopMip()`, `IsStreamable()`, `GetEstimatedVRAMBytes()`, `Texture::EstimateTextureVRAMBytes(...)`.
  - `TextureLibrary`:
    - Built-in fallback 1x1 textures and named cache: `Load(path, sRGB = false)`, `LoadFromMemory(...)`, `LoadSVG(path, targetWidth = 0, targetHeight = 0)`, `LoadFromImage(...)`, `Get(name)`, `Exists(name)`, `GetWhiteTexture()`, `GetBlackTexture()`, `GetFlatNormalTexture()`, `GetErrorTexture()`.

### 6.4 `Shader`, `ShaderLibrary`, `BuiltinShaders` & `IBLShaders`
- **Headers:** `#include <Aion/Renderer/Shader.h>`, `#include <Aion/Renderer/ShaderLibrary.h>`, `#include <Aion/Renderer/BuiltinShaders.h>`, `#include <Aion/Renderer/IBLShaders.h>`
- **Namespaces:** `Aion` and `Aion::Shaders`
- **Purpose:** Shader compilation, hot-reload checking (`Shader::CheckForReloads()`), uniform setting, named caching (`ShaderLibrary`), and embedded GLSL/ESSL shader source strings (`Aion::Shaders::*`).
- **Important Classes & Symbols:**
  - `Shader`:
    - `Shader(const char* vertexSrc, const char* fragmentSrc)`
    - `Shader(const char* vertexSrc, const char* fragmentSrc, const std::string& extraFragmentDefines)`
    - `Shader(const std::string& vertexPath, const std::string& fragmentPath, const std::string& name = "")`
    - `Use()`, `SetInt`, `SetInt4`, `SetFloat`, `SetVec2`, `SetVec3`, `SetVec4`, `SetMat4`, `SetMat3`, `SetMat4Array`, `CheckAndReload()`, `Reload()`, `static void CheckForReloads()`.
  - `ShaderLibrary`: `Init()`, `Shutdown()`, `Add(name, shader)`, `Exists(name)`, `Get(name)`, `GetDefault()`.
  - `BuiltinShaders.h` (`Aion::Shaders`): Embedded fallback sources (`StandardVertex`, `StandardFragment`, `ShadowVertex`, `ShadowFragment`, `PointShadowVertex`, `PointShadowFragment`, `PostFXFullscreenVertex`, `SSAOGeometryVertex`, `SSAOGeometryFragment`, `SSAOFragment`, `SSAOBlurFragment`, `BloomDownsampleFragment`, `BloomUpsampleFragment`, `ToneMapFragment`, `ClusterLightCullCompute`, `HZBDownsampleCompute`, `HZBDownsampleFragment`, `InstanceCullCompute`, `VisibilityClusterCullCompute`, `VisibilityObjectCullCompute`, `Overlay2DVertex`, `Overlay2DFragment`). Oversized shaders (`StandardFragment` and `VisibilityObjectCullCompute`) are exposed as `extern const char* const` pointers assembled at compile time in `.rodata` (`BuiltinShaders.cpp`) to avoid MSVC `C2026` literal limits. Automatically adapts `#version 300 es` on Emscripten vs `#version 330 core` / `#version 430 core` on desktop.
  - `IBLShaders.h` (`Aion::Shaders`): Embedded cubemap/IBL convolution shaders (`EquirectToCubemapVertex/Fragment`, `IrradianceVertex/Fragment`, `SpecularPrefilterVertex/Fragment`, `BRDFLUTVertex/Fragment`, `SkyboxVertex/Fragment`).

### 6.5 `EnvironmentMap`
- **Header:** `#include <Aion/Renderer/EnvironmentMap.h>`
- **Namespace:** `Aion`
- **Purpose:** Generates and owns skybox environment cubemaps, diffuse irradiance cubemaps, GGX specular prefiltered mipmapped cubemaps, and split-sum BRDF LUT textures across OpenGL, Vulkan, and WebGL 2.0.
- **Important Factory & Binding Functions:**
  - `static std::shared_ptr<EnvironmentMap> CreateFromEquirectangular(const std::string& filepath)` — Loads an `.hdr` / equirectangular image and bakes IBL maps.
  - `static std::shared_ptr<EnvironmentMap> CreateFromImage(const std::shared_ptr<Image>& image)`
  - `static std::shared_ptr<EnvironmentMap> CreateFromCubemap(const std::shared_ptr<Texture>& cubemap)`
  - `static std::shared_ptr<EnvironmentMap> CreateProcedural()` — Generates a procedural HDR sky and bakes full IBL maps without external files.
  - Binding helpers: `Bind(irradianceSlot = 6, prefilterSlot = 7, brdfLutSlot = 8)`, `Unbind(irradianceSlot = 6, prefilterSlot = 7, brdfLutSlot = 8)`, `BindIBLCubemaps(uint32_t irradianceSlot, uint32_t prefilterSlot)`, `UnbindIBLCubemaps(uint32_t irradianceSlot, uint32_t prefilterSlot)`, `BindEnvironmentCubemap(slot = 0)`, `UnbindEnvironmentCubemap(slot = 0)`.
  - `bool IsValid() const`, `static void ClearCache()`, `static void CleanupStaticResources()`.
- **Usage & Lifetime Notes:** Pass `std::shared_ptr<EnvironmentMap>` instances to `renderer->SetEnvironmentMap(envMap)` or `renderer->SetEnvironmentTransition(envA, envB, blend)` on the main thread after `Renderer::Init` (e.g., inside `Application::OnCreate()`). Callers switching back and forth between environments (such as day/night or indoor/outdoor zones) should retain their `std::shared_ptr<EnvironmentMap>` handles while the graphics context is active so transitions reuse pre-convolved GPU cubemaps without stalls, and reset app-held handles in `Application::OnDestroy()`.

---

## 7. Shadows, Clustered Lighting, GPU Instancing & GPU-Driven Visibility

### 7.1 `DirectionalShadowConfig` & `PointShadowConfig`
- **Header:** `#include <Aion/Renderer/Renderer.h>`
- **Namespace:** `Aion`
- **Purpose:** Configures Cascaded Shadow Maps (CSM) for directional light and omnidirectional depth cubemaps for local `PointLight`s.
- **Important Enums, Constants & Structs:**
  - Constants: `MAX_SHADOW_CASCADES = 4`, `MAX_POINT_SHADOW_LIGHTS = 4`.
  - `enum class DirectionalShadowMode : uint8_t { SingleMap = 0, Cascaded = 1 }`
  - `enum class ShadowFilterQuality : uint8_t { Off = 0, Low = 1, Medium = 2, High = 3 }`
  - `struct DirectionalShadowConfig`:
    - `DirectionalShadowMode Mode = DirectionalShadowMode::Cascaded` (**2.0.0 default**)
    - `uint32_t CascadeCount = 4` (`1`..`4`)
    - `uint32_t CascadeResolution = 2048`
    - `float MaxShadowDistance = 80.0f`
    - `float SplitLambda = 0.65f` (practical logarithmic/uniform split blend)
    - `float CascadeBlendFraction = 0.1f`
    - `float DepthBiasMax = 0.005f`, `float DepthBiasMin = 0.0005f`, `float NormalBias = 0.02f`
    - `ShadowFilterQuality FilterQuality = ShadowFilterQuality::Medium`
  - `struct PointShadowConfig`:
    - `bool Enabled = true`
    - `uint32_t MaxShadowCastingLights = 4` (`0`..`4`)
    - `uint32_t CubemapResolution = 512`
    - `ShadowFilterQuality FilterQuality = ShadowFilterQuality::Medium`
  - Applied via `renderer->SetDirectionalShadowConfig(cfg)` and `renderer->SetPointShadowConfig(ptCfg)`. Individual `PointLight`s opt in via `light.CastShadows = true`.

### 7.2 `InstancedMeshComponent`, `InstancedMesh` & `HierarchicalInstanceBatcher`
- **Headers:** `#include <Aion/Scene/InstancedMesh.h>`, `#include <Aion/Scene/HierarchicalInstanceBatcher.h>`
- **Namespace:** `Aion`
- **Purpose:** Renders thousands of instances sharing a `Mesh` and `Material` with handle-based dynamic updates, octree spatial culling, and GPU compute/indirect culling.
- **Important Types & Methods:**
  - `using InstanceHandle = uint32_t;`
  - `enum class InstancingRenderMode { Auto = 0, CPUDirect = 1, GPUCulledDirect = 2, GPUIndirect = 3 }`
  - `struct InstanceData`:
    - `Vector3 position{0.0f, 0.0f, 0.0f}` (note lowercase field names on `InstanceData`)
    - `Quaternion rotation = Quaternion::Identity()`
    - `Vector3 scale{1.0f, 1.0f, 1.0f}`
    - `Vector4 color{1.0f, 1.0f, 1.0f, 1.0f}`
    - `Vector4 customData{0.0f, 0.0f, 0.0f, 0.0f}`
  - `InstancedMeshComponent(std::shared_ptr<Mesh> mesh = nullptr, std::shared_ptr<Material> material = nullptr, size_t initialCapacity = 64)`:
    - Instance CRUD: `InstanceHandle AddInstance(const InstanceData& data)`, `bool RemoveInstance(InstanceHandle)`, `void ClearInstances()`, `void SetInstances(const std::vector<InstanceData>&)`, `void SetCapacity(size_t)`.
    - Per-instance updates: `bool SetInstanceTransform(InstanceHandle, const Matrix4&)`, `bool SetInstanceTransform(InstanceHandle, const Vector3& pos, const Quaternion& rot, const Vector3& scale)`, `bool SetInstanceColor(InstanceHandle, const Vector4&)`, `bool SetInstanceCustomData(InstanceHandle, const Vector4&)`, `bool GetInstanceData(InstanceHandle, InstanceData& outData) const`.
    - Modes & culling: `SetRenderMode(InstancingRenderMode)`, `GetActiveRenderMode()`, `SetGPUCullingEnabled(bool)`, `SetHierarchicalBatchingEnabled(bool)`, `GetVisibleInstanceCount()`, `SetCastShadows(bool)`, `SetReceiveShadows(bool)`.
  - `InstancedMesh`: Convenience `Object3D` subclass wrapping an `InstancedMeshComponent` (`scene->CreateInstancedMesh(mesh, material, initialCapacity)`).
  - `HierarchicalInstanceBatcher` & `HierarchicalBatchConfig` (`MaxInstancesPerLeaf = 64`, `MaxTreeDepth = 5`, `SpatialCullingEnabled = true`): Octree accelerator (`Build`, `AddInstance`, `RemoveInstance`, `UpdateInstance`, `Cull`) owned by `InstancedMeshComponent` (`GetHierarchicalBatcher()`).
- **Usage Notes:** Only create and destroy `InstancedMeshComponent` / `InstancedMesh` while a valid `Application` / `Renderer` graphics device is active.

### 7.3 `ClusteredLightingConfig` & `ClusteredLightCuller`
- **Headers:** `#include <Aion/Renderer/ClusteredLightingConfig.h>`, `#include <Aion/Renderer/ClusteredLightCuller.h>`
- **Namespace:** `Aion`
- **Purpose:** Subdivides the camera frustum into a 3D tile x logarithmic-depth cluster grid (`ClusteredLightCuller`) so forward PBR shaders evaluate up to 4,096 local point and spot lights efficiently.
- **Important Types & Fields:**
  - `enum class ClusterDebugMode : uint8_t { None = 0, ClusterOccupancyHeatmap = 1, DepthSliceBands = 2, ClusterOverflowHighlight = 3 }`
  - `struct ClusteredLightingConfig`:
    - `bool Enabled = true` (**2.0.0 default**)
    - `uint32_t TileSizeX = 64`, `uint32_t TileSizeY = 64` (clamped `[16, 256]`)
    - `uint32_t DepthSlices = 24` (clamped `[1, 64]`)
    - `uint32_t MaxLightsPerCluster = 64` (clamped `[8, 256]`)
    - `uint32_t MaxTotalClusteredLights = 1024` (clamped `[1, 4096]`)
    - `uint32_t LightIndexCapacity = 0` (`0` = auto-sized)
    - `bool PreferComputeAssignment = true` (uses GPU compute + SSBOs on Vulkan 1.1+ / OpenGL 4.3+; falls back automatically to CPU culling + `RGBA32F` texture on OpenGL 3.3 / WebGL 2.0)
    - `ClusterDebugMode DebugMode = ClusterDebugMode::None`
    - `void Validate()`
  - `ClusteredFrameData` (`renderer->GetLastClusteredFrameData()`): Reports `ClusterMode`, `ClusteredActive`, `GpuComputeActive`, `ActiveLocalLights`, `TotalClusters`, `ActiveClusters`, `AvgLightsPerCluster`, `MaxLightsInSingleCluster`, `ClusterOverflowCount`, and `CullCpuTimeMs`.

### 7.4 `VisibilityConfig`, `SceneVisibilitySystem`, `HZBPyramid`, `GPUCullingPipeline` & `IndirectDrawBuffer`
- **Headers:**
  - `#include <Aion/Renderer/VisibilityConfig.h>`
  - `#include <Aion/Renderer/SceneVisibilitySystem.h>`
  - `#include <Aion/Renderer/HZBPyramid.h>`
  - `#include <Aion/Renderer/GPUCullingPipeline.h>`
  - `#include <Aion/Renderer/IndirectDrawBuffer.h>`
- **Namespace:** `Aion`
- **Purpose:** Two-Phase GPU Hierarchical Z-Buffer (HZB) occlusion culling, spatial cluster culling, shadow-caster frustum culling, and `MultiDraw*Indirect` / `IndirectCount` command compaction with automatic CPU fallback on OpenGL 3.3 Core and WebGL 2.0.
- **Important Types & Fields:**
  - `enum class VisibilityExecutionMode : uint8_t { Auto = 0, AutoGPU = Auto, GPUDriven = 1, ForceGPU = GPUDriven, CPUFallback = 2, ForceCPU = CPUFallback }`
  - `enum class HZBReductionMode : uint8_t { MaxForwardZ = 0, MinReverseZ = 1 }`
  - `enum class VisibilityDebugMode : uint8_t { None = 0, FrustumBounds = 1, VisibleClusters = 2, OccludedBounds = 3, HZBMipPreview = 4 }`
  - `struct VisibilityConfig`:
    - `VisibilityExecutionMode ExecutionMode = VisibilityExecutionMode::Auto`
    - Toggles (all `true` by default): `EnableFrustumCulling`, `EnableOcclusionCulling`, `EnableShadowCulling`, `EnableClusterCulling`, `EnableIndirectDrawCompaction`, `EnableShadowVisibilityCulling`, `EnableInstanceOcclusionCulling`
    - HZB & camera-cut parameters: `ReductionMode = HZBReductionMode::MaxForwardZ`, `MaxHZBMipLevels = 12`, `OcclusionDepthBias = 0.0005f`, `CameraCutPositionThreshold = 5.0f`, `CameraCutDirectionCosThreshold = 0.70f`
    - Spatial cluster & indirect parameters: `SpatialClusterCellSize = 16.0f`, `MaxObjectsPerCluster = 64`, `InitialIndirectCommandCapacity = 256`, `MaxVisibleRenderables = 0`, `MaxIndirectCommands = 0`
    - Debugging: `DebugMode = VisibilityDebugMode::None`, `DebugHZBMipLevel = 0`, `FreezeVisibility = false`
    - `void Validate()`
  - `SceneVisibilitySystem` (`renderer->GetSceneVisibilitySystem()`):
    - `const VisibilityStats& GetStats() const`, `bool IsGPUVisibilityActive() const`, `bool IsTwoPhaseOcclusionActive() const`, `void InvalidateHistory()` (call after teleporting the camera if desired, though camera-cut thresholds also auto-detect teleports).
  - `HZBPyramid` (`renderer->GetHZBPyramid()`): Mipmapped depth pyramid (`GetBaseWidth()`, `GetBaseHeight()`, `GetMipCount()`, `GetAllocatedMemoryBytes()`).
  - `GPUCullingPipeline` & `IndirectDrawBuffer` (`IndirectDrawCommand` 20-byte indexed struct, `IndirectDrawArraysCommand` 16-byte arrays struct): Managed automatically by `Renderer`, `SceneVisibilitySystem`, and `InstancedMeshComponent`.

---

## 8. HDR Post-Processing

### 8.1 `PostProcessingConfig`, `ToneMappingConfig`, `BloomConfig` & `SSAOConfig`
- **Header:** `#include <Aion/Renderer/PostProcessConfig.h>`
- **Namespace:** `Aion`
- **Purpose:** Configures the offscreen HDR post-processing chain (ambient-only SSAO, multi-resolution Bloom, exposure, and tone mapping).
- **Important Enums & Structs:**
  - `enum class PostProcessQuality : uint8_t { Low = 0, Medium = 1, High = 2 }`
  - `enum class ToneMappingOperator : uint8_t { None = 0, Reinhard = 1, ACES = 2 }`
  - `enum class OutputColorSpace : uint8_t { SRGB = 0, Linear = 1 }`
  - `enum class SSAOBlurQuality : uint8_t { Off = 0, Low = 1, High = 2, Bilateral = High }`
  - `struct ToneMappingConfig`:
    - `bool Enabled = true`
    - `ToneMappingOperator Operator = ToneMappingOperator::ACES`
    - `float Exposure = 1.0f` (clamped `[0.001, 64.0]`)
    - `OutputColorSpace ColorSpace = OutputColorSpace::SRGB`
  - `struct BloomConfig`:
    - `bool Enabled = true`
    - `float Threshold = 1.0f`, `float SoftKnee = 0.5f`, `float Intensity = 0.06f`, `float FilterRadius = 0.85f`
    - `uint32_t MaxMipLevels = 5` (clamped `[1, 8]`)
  - `struct SSAOConfig`:
    - `bool Enabled = true`
    - `float Radius = 0.55f`, `float Bias = 0.025f`, `float Intensity = 1.15f`, `float Power = 1.25f`
    - `uint32_t KernelSamples = 16` (quantized to `8`, `16`, or `32`)
    - `float ResolutionScale = 0.5f` (`0.5` half-res..`1.0` full-res)
    - `SSAOBlurQuality Blur = SSAOBlurQuality::Bilateral`
  - `struct PostProcessingConfig`:
    - `bool Enabled = false` (**Disabled by default** to preserve forward baseline; opt in via `Enabled = true` or `Renderer::ApplyPostProcessPreset(...)`)
    - `bool PreferHDR = true` (`RGBA16F` scene target with automatic `RGBA8` fallback)
    - `ToneMappingConfig ToneMapping{}`
    - `BloomConfig Bloom{}`
    - `SSAOConfig SSAO{}`
    - `static PostProcessingConfig CreatePreset(PostProcessQuality quality, bool enabled = true)`
    - `void Validate()`

### 8.2 `PostProcessPipeline` & `PostProcessFrameStats`
- **Header:** `#include <Aion/Renderer/PostProcessPipeline.h>`
- **Namespace:** `Aion`
- **Purpose:** Internal-RHI-backed execution pipeline owned by `Renderer`, with telemetry surfaced via `PostProcessFrameStats` and `RenderStats` (`PostProcessPassCount`, `BloomMipCount`, `PostProcessTargetMemoryBytes`, `HDRActive`, `BloomActive`, `SSAOActive`).

---

## 9. Asset Pipeline, Async Loading, Cooker & `.aionpkg` Packages

### 9.1 `AssetManager`, `AssetState` & `AssetLoadingMode`
- **Header:** `#include <Aion/Assets/AssetManager.h>`
- **Namespace:** `Aion`
- **Purpose:** Central thread-aware asset cache and lifecycle manager for `Texture`, `Shader`, `Model`, `Object3D` hierarchies, and `AudioClip`s, supporting synchronous, incremental-GPU asynchronous, and progressive streamed loading.
- **Important Enums & Functions:**
  - `enum class AssetState { Unloaded = 0, Loading, Ready, Failed }`
  - `enum class AssetLoadingMode { Development = 0, Production = 1 }`
  - Lifecycle & Mode:
    - `static void Init()`, `static void Shutdown()`, `static void Update()` (called automatically every frame by `Application::RunFrame()`)
    - `static void SetAssetLoadingMode(AssetLoadingMode mode)` / `static AssetLoadingMode GetAssetLoadingMode()` — When set to `AssetLoadingMode::Production`, `ResolveModelPath("assets://models/hero.glb")` automatically redirects to `hero.aionpkg` (or `.acooked`) if present on disk.
    - `static std::string ResolveModelPath(const std::string& path)`
  - Textures: `LoadTexture(path, bool sRGB = false)`, `LoadTextureFromMemory(name, buffer, length, sRGB = false)`, `GetTexture(pathOrName)`, `GetTexture(pathOrName, sRGB)`, `RegisterTexture(pathOrName, texture, sRGB = false)`, `HasTexture(...)`, `UnloadTexture(pathOrName)`.
  - Shaders: `LoadShader(name, vertexPath, fragmentPath)`, `LoadShaderFromSource(name, vertexSrc, fragmentSrc)`, `GetShader(name)`, `HasShader(name)`, `UnloadShader(name)`, `CheckShaderChanges()`.
  - Models (Sync & Async):
    - `static std::shared_ptr<Model> LoadModel(const std::string& path)` — Synchronous load + cache.
    - `static std::shared_ptr<Object3D> LoadModelObject(const std::string& path)` — Loads cached `Model` and returns a new instantiated `Object3D` hierarchy.
    - `static void LoadModelAsync(const std::string& path, std::function<void(std::shared_ptr<Model>)> callback = nullptr)` — Parses glTF/GLB or `.aionpkg` on a `TaskSystem` worker thread and slices GPU texture/mesh creation across frames on the main thread (`~8 ms` frame budget) before invoking `callback` on the main thread.
    - `static void LoadModelObjectAsync(const std::string& path, std::function<void(std::shared_ptr<Object3D>)> callback = nullptr)` — Async load + automatic `Object3D` instantiation on completion.
    - `static AssetState GetModelStatus(const std::string& path, std::string* outError = nullptr)`
    - `static bool IsLoadingPending()`
    - `GetModel(path)`, `HasModel(path)`, `UnloadModel(path)`
  - Cache Cleanup:
    - `static void UnloadUnused()` — Releases cached assets whose `std::shared_ptr::use_count() == 1`.
    - `static void Clear()` — Unregisters streaming state and clears all caches.
  - Generic Templates (`T` in `{Texture, Model, Shader, AudioClip}`): `Load<T>(path)` (`Texture`, `Model`, `AudioClip`), `Get<T>(path)`, `Has<T>(path)`, `Unload<T>(path)`.

### 9.2 `Model`, `ModelImporter`, `Mesh`, `MeshFactory`, `Vertex`, `VertexBuffer` & `IndexBuffer`
- **Headers:**
  - `#include <Aion/Assets/Model.h>`
  - `#include <Aion/Importers/ModelImporter.h>`
  - `#include <Aion/Assets/Mesh.h>`
  - `#include <Aion/Assets/MeshFactory.h>`
  - `#include <Aion/Assets/VertexBuffer.h>`
  - `#include <Aion/Assets/IndexBuffer.h>`
- **Namespace:** `Aion`
- **Important Types & Signatures:**
  - `struct Vertex` (`<Aion/Assets/Mesh.h>`): `Vector3 Position`, `Vector3 Normal`, `Vector2 UV`, `Vector4 Tangent{1,0,0,1}`, `Vector4 Joints{0}`, `Vector4 Weights{0}`.
  - `class Mesh`:
    - `Mesh(const std::vector<Vertex>& vertices, const std::vector<uint32_t>& indices)`
    - `Mesh(const std::vector<Vertex>& vertices, const std::vector<uint32_t>& indices, const AABB& explicitBounds)`
    - `GetVertexCount()`, `GetIndexCount()`, `GetVertices()`, `GetIndices()`, `GetBoundingBox()`, `GetResidentLODIndex()`, `GetTotalLODCount()`, `IsStreamable()`, `GetEstimatedVRAMBytes()`, `static void GenerateTangents(vertices, indices)`.
  - `class MeshFactory`:
    - `static Mesh* CreateCube()`
    - `static Mesh* CreatePlane(float size = 1.0f)`
    - `static Mesh* CreateSphere(float radius = 0.5f, uint32_t rings = 16, uint32_t sectors = 32)`
    - `static Mesh* CreateCapsule(float radius = 0.5f, float height = 1.0f, uint32_t rings = 8, uint32_t sectors = 16)`
    - **Ownership & Winding Note:** `MeshFactory::Create*` returns a **caller-owned raw `Mesh*`**—wrap it immediately in `std::shared_ptr<Aion::Mesh>(Aion::MeshFactory::CreateCube())`! Also note that `CreateSphere` and `CreateCapsule` generate CW outward winding, so set `material->SetDoubleSided(true)` (or `CullMode::Front`) when rendering spheres/capsules from outside.
  - `class Model`:
    - Holds shared GPU `GetTextures()`, `GetMaterials()`, `GetRootNodes()` (`ModelNode`), `GetJoints()` (`Joint`, up to `MAX_JOINTS = 128`), and `GetAnimations()` (`AnimationClip`).
    - `static CPUModelData ParseGLTF(const std::string& path)` — Pure CPU parser safe on worker threads.
  - `class ModelImporter`:
    - `static std::shared_ptr<Object3D> Load(const std::string& path)`
    - `static void LoadAsync(const std::string& path, std::function<void(std::shared_ptr<Object3D>)> callback)`
    - `static std::shared_ptr<Object3D> CreateModelObject(const std::shared_ptr<Model>& model)` — Instantiates an `Object3D` tree (attaching `ModelComponent`, `MeshRenderer`s, and `AnimationComponent` when animations exist) sharing the `Model`'s GPU `Mesh`/`Material` resources.
  - `VertexBuffer` & `IndexBuffer`: RHI-backed GPU geometry buffers owned internally by `Mesh`.

### 9.3 `Image`, `SVGImporter`, `KTX2Loader` & `TextureCapabilities`
- **Headers:**
  - `#include <Aion/Assets/Image.h>`
  - `#include <Aion/Assets/SVGImporter.h>`
  - `#include <Aion/Renderer/KTX2Loader.h>`
  - `#include <Aion/Renderer/TextureCapabilities.h>`
- **Namespace:** `Aion`
- **Important Functions:**
  - `Image`: CPU pixel buffer (`Image::Load(path, forceLDR = false, flipVertically = false)`, `Image::LoadFromMemory(...)`, `IsValid()`, `GetWidth()`, `GetHeight()`, `GetChannels()`, `IsHDR()`, `GetData8()`, `GetDataFloat()`).
  - `SVGImporter`: Vector SVG rasterizer (`SVGImporter::RasterizeToImage(path, targetWidth = 0, targetHeight = 0)`, `SVGImporter::LoadTexture(path, targetWidth = 0, targetHeight = 0)`, `SVGImporter::ClearCache()`). **Shutdown Note:** If your application caches textures via `SVGImporter::LoadTexture`, call `SVGImporter::ClearCache()` in `Application::OnDestroy()` while the graphics context is still active.
  - `KTX2Loader`: KTX2 2D & cubemap container loader supporting Basis Universal (`ETC1S` / `UASTC`) transcoding + Zstandard decompression (`IsKTX2`, `IsKTX2File`, `ProbeHeader`, `ProbeFileHeader`, `Parse`, `ParseFile`, `ParseMipRange`, `ParseFileMipRange`, `LoadFromMemory`, `LoadFromFile`).
  - `TextureCapabilities`: Hardware compressed texture query (`TextureCapabilities::Get()` -> `const TextureCaps&`, `TextureCapabilities::IsFormatSupported(TextureFormat)`, `SupportsBC1_3`, `SupportsBC4_5`, `SupportsBC6H_7`, `SupportsETC2`, `SupportsEAC`, `SupportsASTC`).

### 9.4 `Aion::Cooked` (`PackageFormat`, `PackageReader`, `PackageWriter`) & `aion-cooker`
- **Headers:**
  - `#include <Aion/Cooker/PackageFormat.h>`
  - `#include <Aion/Cooker/PackageReader.h>`
  - `#include <Aion/Cooker/PackageWriter.h>`
- **Namespace:** `Aion::Cooked`
- **Purpose:** Offline cooking and runtime random-access reading of `.aionpkg` (`.acooked`) binary asset packages (`FORMAT_VERSION = 2`, backward-compatible down to `MIN_SUPPORTED_FORMAT_VERSION = 1`).
- **Important Types & Functions:**
  - **Architecture Note:** `.aionpkg` files are self-contained cooked asset packages read directly by `AssetManager`, `ResourceStreaming` (via `FileSystem::ReadFileRange`), and `Cooked::PackageReader`—there is no archive mount step (`FileSystem` resolves `.aionpkg` paths directly, and `AssetLoadingMode::Production` automatically maps `.glb`/`.gltf` requests to `.aionpkg`).
  - `PackageFormat.h`: `CANONICAL_EXTENSION` (`".aionpkg"`), `FORMAT_VERSION` (`2`), `FLAG_STREAMING`, `SectionType` (`Metadata`, `SceneHierarchy`, `Geometry`, `Materials`, `Textures`, `SkinsAndAnimations`, `BoundingVolumes`, `StreamingIndex`, `StreamingPayloads`), `CalculateCRC32(...)`, `StreamedTextureEntry`, `StreamedMeshEntry`.
  - `PackageReader`:
    - Validation & Inspection: `ValidateFile(filePath, outError = nullptr)`, `ValidatePackage(data, size, outError = nullptr)`, `ReadPackageInfo(data, size, outInfo, outError = nullptr)`, `InspectFile(filePath, std::ostream& out, outError = nullptr)`.
    - Full Load: `CPUModelData LoadModelFromFile(filePath, outError = nullptr)`, `CPUModelData LoadModel(data, size, debugPath = "", outError = nullptr)`.
    - Streaming Slice Readers: `ReadStreamingManifestFromFile(filePath, outManifest, outError = nullptr)`, `ReadMeshChunkFromFile(...)`, `ReadTextureMipFromFile(...)`, `ReadTextureHeaderSliceFromFile(...)`.
  - `PackageWriter`:
    - `CookOptions`: `Deterministic = true`, `Overwrite = false`, `EnableStreaming = true`, `GenerateTextureMipPyramids = true`, `MinStreamableMeshIndices = 96`.
    - `static bool CookGLTF(inputPath, outputPath, const CookOptions& options = {}, CookDiagnostics* outDiag = nullptr, std::string* outError = nullptr)`
    - `static bool WritePackage(...)`, `static std::vector<uint8_t> SerializePackage(...)`.
  - **CLI Tool (`bin/aion-cooker`):**
    - `aion-cooker cook <input.glb|dir> -o <output.aionpkg|dir> [--force] [--no-streaming] [--non-deterministic]`
    - `aion-cooker inspect <package.aionpkg>`
    - `aion-cooker validate <package.aionpkg>`

---

## 10. Resource Streaming & Residency

### 10.1 `StreamingConfig`, `StreamingStats`, `StreamingPriority` & `StreamingResidencyState`
- **Header:** `#include <Aion/Assets/ResourceStreaming.h>`
- **Namespace:** `Aion`
- **Purpose:** Governs progressive background texture mip and mesh LOD streaming, per-frame upload throttling, camera screen-space / distance LOD selection, and priority-aware VRAM budget eviction.
- **Important Enums & Structs:**
  - `enum class StreamingPriority : uint8_t { Low = 0, Normal = 1, High = 2, Critical = 3, Pinned = 4 }`
  - `enum class StreamingResidencyState : uint8_t { Unregistered = 0, CoarseResident = 1, StreamingIn = 2, FullyResident = 3, EvictedToCoarse = 4, Failed = 5 }`
  - `struct StreamingConfig`:
    - `bool Enabled = true`, `bool EnableTextureStreaming = true`, `bool EnableGeometryStreaming = true`, `bool UseAsyncGPUUploads = true`
    - Budgets: `GlobalMemoryBudgetBytes = 512 MiB`, `TextureMemoryBudgetBytes = 384 MiB`, `GeometryMemoryBudgetBytes = 128 MiB`
    - Throttling: `MaxUploadsPerFrame = 4`, `MaxUploadBytesPerFrame = 8 MiB`, `MaxBackgroundRequestsInFlight = 8`
    - Mip & LOD tuning: `CoarseTailMipCount = 4`, `MaxMipLevelsPerStep = 2`, `MipBias = 0.0f`, `MipHysteresis = 0.35f`, `ProgressiveMeshLODSteps = true`, `MeshLODNearDistance = 15.0f`, `MeshLODFarDistance = 45.0f`, `DistanceHysteresisRatio = 0.15f`
    - Anti-thrashing: `RequestCooldownFrames = 2`, `MinFramesBeforeEviction = 8`
  - `struct StreamingStats`: Tracks `RegisteredTextures/Meshes`, `StreamableTextures/Meshes`, `CoarseResidentResources`, `FullyResidentResources`, `PendingRequests`, `InFlightWorkerTasks`, `UploadsCompletedThisFrame`, `ResidentTextureBytes`, `ResidentGeometryBytes`, `TotalResidentBytes`, `DeviceLocalBudgetBytes` / `DeviceLocalUsageBytes` / `HasAccurateDeviceBudget` (populated via VMA `VK_EXT_memory_budget` on Vulkan), and `OverGlobalBudget` / `OverTextureBudget` / `OverGeometryBudget`.

### 10.2 `ResourceStreaming` & `AssetManager` Streaming APIs
- **Headers:** `#include <Aion/Assets/AssetManager.h>`, `#include <Aion/Assets/ResourceStreaming.h>`
- **Namespace:** `Aion`
- **Important Functions (on `AssetManager` & `ResourceStreaming`):**
  - Configuration & Telemetry:
    - `AssetManager::SetStreamingConfig(const StreamingConfig& config)` / `GetStreamingConfig()`
    - `AssetManager::GetStreamingStats()` -> `StreamingStats`
  - Streamed Loading (returns a renderable coarse-resident resource **immediately** with zero missing-mesh holes while streaming finer mips/LODs in background):
    - `AssetManager::LoadTextureStreamed(const std::string& path, bool sRGB = false, StreamingPriority priority = StreamingPriority::Normal)` -> `std::shared_ptr<Texture>`
    - `AssetManager::LoadModelStreamed(const std::string& path, StreamingPriority priority = StreamingPriority::Normal)` -> `std::shared_ptr<Model>`
    - `AssetManager::LoadModelObjectStreamed(const std::string& path, StreamingPriority priority = StreamingPriority::Normal)` -> `std::shared_ptr<Object3D>`
  - Priority, Pinning & Budget Eviction:
    - `AssetManager::SetTextureStreamingPriority(texture, priority)`
    - `AssetManager::SetModelStreamingPriority(model, priority)`
    - `AssetManager::PinTexture(texture, bool requestFullDetail = true)` — Marks `StreamingPriority::Pinned` (never evicted under budget pressure) and optionally requests mip `0`.
    - `AssetManager::UnpinTexture(texture, StreamingPriority fallbackPriority = StreamingPriority::Normal)`
    - `AssetManager::PinModel(model, bool requestFullDetail = true)`
    - `AssetManager::UnpinModel(model, StreamingPriority fallbackPriority = StreamingPriority::Normal)`
    - `uint64_t AssetManager::EvictStreamingToBudget(bool ignoreMinResidencyAge = false)` — Evicts lowest-priority non-pinned resources back to coarse mips/LODs until memory usage fits configured budgets, returning bytes reclaimed.
  - Advanced Fine-Grained Controls on `ResourceStreaming`:
    - `GetTextureResidencyState(texture)`, `GetMeshResidencyState(mesh)`
    - `RequestTextureTargetMip(texture, desiredTopMip)`, `RequestMeshTargetLOD(mesh, desiredLOD)`, `RequestModelTargetDetail(model, desiredLOD, desiredTopMip)`, `ClearExplicitTarget(textureOrMesh)`
    - `SetTextureResidencyCallback(...)`, `SetMeshResidencyCallback(...)` (invoked on the main thread).

---

## 11. Animation & Spatial Audio

### 11.1 `AnimationComponent` & `AnimationClip`
- **Headers:** `#include <Aion/Scene/AnimationComponent.h>`, `#include <Aion/Assets/Model.h>`
- **Namespace:** `Aion`
- **Purpose:** Evaluates skeletal keyframe animations (`AnimationClip`, `AnimationChannel`, `AnimationKeyframe`, `Joint`), cross-fade clip blending, and skinning matrices (up to `MAX_JOINTS = 128` joints per skin).
- **Important Functions:**
  - `explicit AnimationComponent(std::shared_ptr<Model> model)` (attached automatically to the root `Object3D` by `ModelImporter::CreateModelObject` when `model->GetAnimations()` is non-empty).
  - `void PlayClip(size_t clipIndex)` — Immediately plays the specified animation clip from `t = 0`.
  - `bool TransitionTo(size_t targetClipIndex, float transitionDuration, bool startFromBeginning = true)` — Smoothly cross-fades to `targetClipIndex` over `transitionDuration` seconds (returns `false` if incompatible).
  - `void SetPlaybackSpeed(float speed)` / `float GetPlaybackSpeed() const`
  - `void SetLooping(bool looping)` / `bool IsLooping() const`
  - `void SetActiveClipTime(float time)` / `float GetActiveClipTime() const`
  - `void Reset()` / `void StopTransition(bool snapToTarget = false)`
  - Queries: `GetAnimations()`, `GetActiveClip()`, `GetTargetClip()`, `IsTransitioning()`, `GetTransitionProgress()`, `IsClipCompatible(targetClipIndex, outDiagnostic = nullptr)`, `GetJointMatrices()`.

### 11.2 `AudioSystem`, `AudioClip`, `AudioSource`, `AudioListener` & `AudioCategory`
- **Headers:**
  - `#include <Aion/Audio/AudioCategory.h>`
  - `#include <Aion/Audio/AudioClip.h>`
  - `#include <Aion/Audio/AudioSystem.h>`
  - `#include <Aion/Audio/AudioSource.h>`
  - `#include <Aion/Audio/AudioListener.h>`
- **Namespace:** `Aion`
- **Purpose:** Cross-platform audio engine (WAV, MP3, FLAC, OGG Vorbis via miniaudio) providing Master/Music/SFX submix routing, clip caching, fire-and-forget one-shots, and 3D spatialized `Object3D` components.
- **Important Types & Functions:**
  - `enum class AudioCategory : uint8_t { Master = 0, Music, SFX }`
  - `AudioSystem`:
    - Lifecycle: `Init()`, `Shutdown()`, `IsInitialized()`, `Update(deltaTime)` (called automatically by `Application`).
    - Submix Volumes (`0.0f`..`1.0f+`): `SetMasterVolume` / `GetMasterVolume`, `SetMusicVolume` / `GetMusicVolume`, `SetSFXVolume` / `GetSFXVolume`, `SetCategoryVolume(category, volume)` / `GetCategoryVolume(category)`.
    - Clip Cache: `std::shared_ptr<AudioClip> LoadClip(const std::string& path, AudioCategory defaultCategory = AudioCategory::SFX, bool stream = false)`, `GetClip(path)`, `HasClip(path)`, `UnloadClip(path)`, `ClearCache()`.
    - One-Shots: `PlayOneShot(const std::shared_ptr<AudioClip>& clip, float volume = 1.0f)`, `PlayOneShot(const std::string& path, AudioCategory category = AudioCategory::SFX, float volume = 1.0f)`.
    - Global Listener: `SetListenerPosition(const Vector3&)`, `SetListenerDirection(const Vector3& forward, const Vector3& up)`, `SetListenerVelocity(const Vector3&)`.
  - `AudioClip`: `IsValid()`, `GetDuration()`, `GetSampleRate()`, `GetChannels()`, `IsStreamed()`, `GetCategory()`, `GetName()`, `GetFilePath()`.
  - `AudioSource` (`Component`):
    - `AudioSource()` / `explicit AudioSource(std::shared_ptr<AudioClip> clip)`
    - `bool SetClip(std::shared_ptr<AudioClip> clip)` / `GetClip()`
    - Playback: `Play()`, `Pause()`, `Resume()`, `Stop()`, `IsPlaying()`, `IsPaused()`, `IsStopped()`
    - Parameters: `SetVolume(float)` / `GetVolume()`, `SetPitch(float)` / `GetPitch()`, `SetLooping(bool)` / `IsLooping()`, `SetCategory(AudioCategory)` / `GetCategory()`
    - 3D Spatialization: `SetSpatial(bool)` / `IsSpatial()`, `SetPosition(const Vector3&)` / `GetPosition()` (automatically synced from owner `Object3D`'s `Transform.Position` during `OnUpdate` when `IsSpatial()` is `true`), `SetAttenuationModel(int model, float minDistance = 1.0f, float maxDistance = 100.0f, float rolloff = 1.0f)` where `model` is `0` (Inverse), `1` (Linear), `2` (Exponential), or `3` (None). **Note:** Call `SetAttenuationModel` after `Play()` has initialized the sound instance.
  - `AudioListener` (`Component`): Attach to the active camera or player `Object3D` to synchronize the 3D listener pose automatically each frame (`SetPosition`, `SetDirection`, `SetVelocity`).

---

## 12. Practical, Compilable C++20 Examples

All examples below use verified Aion SDK 2.0.1 headers, types, and method signatures and compile cleanly under `-std=c++20`.

### 12.1 Engine Initialization, Backend Selection, Main Loop & Shutdown

```cpp
#include <Aion/Core/Application.h>
#include <Aion/Core/Log.h>
#include <Aion/Core/Time.h>
#include <Aion/Core/Window.h>
#include <Aion/Renderer/GpuCapabilities.h>
#include <Aion/Renderer/RHI/RHIDefinitions.h>
#include <Aion/Renderer/Renderer.h>

#include <cstring>
#include <iostream>

class MinimalEngineApp : public Aion::Application
{
public:
    explicit MinimalEngineApp(Aion::GraphicsAPI backend)
        : Aion::Application(Aion::ApplicationSpecification{
              .Name = "Aion 2.0 Engine Init Example",
              .Width = 1280,
              .Height = 720,
              .VSync = true,
              .EnableConsoleLogging = true,
              .Backend = backend,
          })
    {
    }

    void OnCreate() override
    {
        const Aion::BackendCapabilities& caps = Aion::Renderer::GetCapabilities();
        std::cout << "[Init] Active Backend: " << caps.BackendName
                  << " | Compute: " << caps.SupportsComputeShaders
                  << " | Bindless: " << caps.SupportsBindlessTextures << "\n";
    }

    void OnUpdate() override
    {
        // Close automatically after 3 frames when demonstrating lifecycle
        if (Aion::Time::GetFrameCount() >= 3 && GetWindow())
        {
            GetWindow()->SetShouldClose(true);
        }
    }

    void OnDestroy() override
    {
        // Release any app-held GPU shared_ptrs here while the graphics device is still active
        std::cout << "[Shutdown] Avg frame time: " << Aion::Time::GetAverageFrameTimeMs() << " ms\n";
    }
};

int RunEngineExample(int argc, char** argv)
{
    Aion::GraphicsAPI backend = Aion::GraphicsAPI::OpenGL;
    for (int i = 1; i < argc; ++i)
    {
        if (std::strcmp(argv[i], "--vulkan") == 0)
        {
            backend = Aion::GraphicsAPI::Vulkan;
        }
    }

    MinimalEngineApp app(backend);
    if (!app.IsRunning())
    {
        return 1;
    }

    app.Run();
    return 0;
}
```

### 12.2 Window, Keyboard/Mouse Input & Event Dispatching

```cpp
#include <Aion/Core/Application.h>
#include <Aion/Core/EventDispatcher.h>
#include <Aion/Core/Input.h>
#include <Aion/Core/KeyCodes.h>
#include <Aion/Core/KeyEvent.h>
#include <Aion/Core/MouseCodes.h>
#include <Aion/Core/MouseEvent.h>
#include <Aion/Core/Time.h>
#include <Aion/Core/Window.h>
#include <Aion/Core/WindowEvent.h>
#include <Aion/Scene/Object3D.h>

class InputAndEventsApp : public Aion::Application
{
public:
    using Aion::Application::Application;

    void OnUpdate() override
    {
        const float dt = Aion::Time::GetDeltaTime();

        // Continuous polling via Aion::Input
        if (Aion::Input::GetKey(Aion::Key::W))
        {
            m_MoveZ -= 5.0f * dt;
        }
        if (Aion::Input::GetMouseButton(Aion::Mouse::ButtonRight))
        {
            m_Yaw += Aion::Input::GetMouseDeltaX() * 0.15f;
        }
    }

    void OnEvent(Aion::Event& event) override
    {
        // Always forward to base Application::OnEvent so resize/close & Scene events work
        Aion::Application::OnEvent(event);

        // EventDispatcher::Dispatch<T> works with default-constructible events such as WindowCloseEvent
        Aion::EventDispatcher::Dispatch<Aion::WindowCloseEvent>(event, [](Aion::WindowCloseEvent&) {
            return false; // Allow Application::OnEvent to finish closing cleanly
        });

        if (event.Handled)
        {
            return;
        }

        // Parameterized built-in events are dispatched via switch (event.GetType())
        switch (event.GetType())
        {
        case Aion::EventType::KeyPressed:
        {
            auto& e = static_cast<Aion::KeyPressedEvent&>(event);
            if (e.Key == Aion::Key::Escape && GetWindow())
            {
                GetWindow()->SetShouldClose(true);
                event.Handled = true;
            }
            else if (e.Key == Aion::Key::F11 && GetWindow())
            {
                GetWindow()->SetFullscreen(!GetWindow()->IsFullscreen());
                event.Handled = true;
            }
            break;
        }
        case Aion::EventType::MouseScrolled:
        {
            auto& e = static_cast<Aion::MouseScrolledEvent&>(event);
            m_Zoom -= e.GetYOffset() * 0.5f;
            break;
        }
        case Aion::EventType::WindowResize:
        {
            auto& e = static_cast<Aion::WindowResizeEvent&>(event);
            (void)e.GetWidth();
            (void)e.GetHeight();
            break;
        }
        default:
            break;
        }
    }

private:
    float m_MoveZ = 0.0f;
    float m_Yaw = 0.0f;
    float m_Zoom = 5.0f;
};
```

### 12.3 Perspective & Orthographic Cameras with Controller

```cpp
#include <Aion/Math/Math.h>
#include <Aion/Math/Quaternion.h>
#include <Aion/Math/Vector3.h>
#include <Aion/Scene/CameraComponent.h>
#include <Aion/Scene/CameraControllerComponent.h>
#include <Aion/Scene/Object3D.h>
#include <Aion/Scene/OrthographicCamera.h>
#include <Aion/Scene/PerspectiveCamera.h>
#include <Aion/Scene/Scene.h>

#include <memory>

inline Aion::CameraComponent* SetupCamerasExample(
    Aion::Scene* scene,
    float viewportWidth,
    float viewportHeight,
    bool useOrthographic = false)
{
    const float aspect = viewportWidth / viewportHeight;

    auto mainCamObj = std::make_shared<Aion::Object3D>("MainCamera");

    std::unique_ptr<Aion::Camera> projection;
    if (useOrthographic)
    {
        // Orthographic isometric / top-down projection
        const float orthoHalfHeight = 10.0f;
        const float orthoHalfWidth = orthoHalfHeight * aspect;
        projection = std::make_unique<Aion::OrthographicCamera>(
            -orthoHalfWidth, orthoHalfWidth,
            -orthoHalfHeight, orthoHalfHeight,
            0.1f, 200.0f);
    }
    else
    {
        // 3D Perspective projection (FOV is in degrees)
        projection = std::make_unique<Aion::PerspectiveCamera>(60.0f, aspect, 0.1f, 500.0f);
    }

    auto* mainCam = mainCamObj->AddComponent<Aion::CameraComponent>(std::move(projection));

    auto* controller = mainCamObj->AddComponent<Aion::CameraControllerComponent>();
    controller->SetMoveSpeed(8.0f);

    mainCamObj->Transform.Position = Aion::Vector3(0.0f, 3.0f, 8.0f);
    mainCamObj->Transform.Rotation = Aion::Quaternion::FromEuler(
        Aion::Math::Radians(-15.0f), 0.0f, 0.0f);
    scene->Add(mainCamObj);
    scene->SetActiveCamera(mainCam);

    return mainCam;
}

inline void ToggleOrthographicProjection(
    Aion::CameraComponent* cameraComp,
    float viewportWidth,
    float viewportHeight,
    bool orthographic)
{
    if (!cameraComp)
    {
        return;
    }
    const float aspect = viewportWidth / viewportHeight;
    if (orthographic)
    {
        const float h = 10.0f;
        cameraComp->SetCamera(std::make_unique<Aion::OrthographicCamera>(
            -h * aspect, h * aspect, -h, h, 0.1f, 200.0f));
    }
    else
    {
        cameraComp->SetCamera(std::make_unique<Aion::PerspectiveCamera>(
            60.0f, aspect, 0.1f, 500.0f));
    }
}
```

### 12.4 Synchronous & Asynchronous Model Loading

```cpp
#include <Aion/Assets/AssetManager.h>
#include <Aion/Importers/ModelImporter.h>
#include <Aion/Math/Vector3.h>
#include <Aion/Scene/Object3D.h>
#include <Aion/Scene/Scene.h>

#include <iostream>
#include <string>

inline void LoadModelsSyncAndAsyncExample(Aion::Scene* scene)
{
    // 1. Synchronous load of a shared Model + instantiating multiple Object3D instances
    std::shared_ptr<Aion::Model> crateModel = Aion::AssetManager::LoadModel("assets://models/crate.glb");
    if (crateModel)
    {
        auto crateA = Aion::ModelImporter::CreateModelObject(crateModel);
        crateA->Transform.Position = Aion::Vector3(-2.0f, 0.0f, 0.0f);
        scene->Add(crateA);

        auto crateB = Aion::ModelImporter::CreateModelObject(crateModel);
        crateB->Transform.Position = Aion::Vector3(2.0f, 0.0f, 0.0f);
        scene->Add(crateB);
    }

    // 2. Asynchronous non-blocking model load + automatic main-thread GPU slicing
    const std::string asyncPath = "assets://models/spaceship.glb";
    Aion::AssetManager::LoadModelObjectAsync(
        asyncPath,
        [scene](std::shared_ptr<Aion::Object3D> rootObject) {
            // Invoked safely on the main thread once incremental GPU creation finishes
            if (rootObject)
            {
                rootObject->Transform.Position = Aion::Vector3(0.0f, 1.5f, -4.0f);
                scene->Add(rootObject);
            }
        });

    // 3. Polling status and error diagnostics at any time
    std::string loadError;
    Aion::AssetState status = Aion::AssetManager::GetModelStatus(asyncPath, &loadError);
    if (status == Aion::AssetState::Failed)
    {
        std::cerr << "[Assets] Async model load failed: " << loadError << "\n";
    }
}
```

### 12.5 Procedural Geometry (`MeshFactory`) & PBR `Material` / `MaterialInstance` / `Texture`

```cpp
#include <Aion/Assets/AssetManager.h>
#include <Aion/Assets/MeshFactory.h>
#include <Aion/Math/Vector3.h>
#include <Aion/Math/Vector4.h>
#include <Aion/Renderer/Material.h>
#include <Aion/Renderer/MaterialInstance.h>
#include <Aion/Renderer/Texture.h>
#include <Aion/Scene/MeshRenderer.h>
#include <Aion/Scene/Object3D.h>
#include <Aion/Scene/Scene.h>

#include <memory>

inline void SetupProceduralPBRSceneExample(Aion::Scene* scene)
{
    // Wrap MeshFactory raw pointers immediately in std::shared_ptr<Aion::Mesh>
    auto floorMesh = std::shared_ptr<Aion::Mesh>(Aion::MeshFactory::CreatePlane(20.0f));
    auto sphereMesh = std::shared_ptr<Aion::Mesh>(Aion::MeshFactory::CreateSphere(0.6f, 24, 48));

    // Load sRGB Albedo + Linear Normal/MetallicRoughness/AO textures
    auto albedoTex = Aion::AssetManager::LoadTexture("assets://textures/metal_albedo.ktx2", /*sRGB=*/true);
    auto normalTex = Aion::AssetManager::LoadTexture("assets://textures/metal_normal.ktx2", /*sRGB=*/false);
    auto mrTex = Aion::AssetManager::LoadTexture("assets://textures/metal_mr.ktx2", /*sRGB=*/false);
    auto aoTex = Aion::AssetManager::LoadTexture("assets://textures/metal_ao.ktx2", /*sRGB=*/false);

    // Master PBR Material
    auto baseMaterial = std::make_shared<Aion::Material>();
    baseMaterial->BaseColor = Aion::Vector4(1.0f, 1.0f, 1.0f, 1.0f);
    baseMaterial->MetallicFactor = 0.85f;
    baseMaterial->RoughnessFactor = 0.35f;
    baseMaterial->SetBaseColorTexture(albedoTex);
    baseMaterial->SetNormalTexture(normalTex);
    baseMaterial->SetMetallicRoughnessTexture(mrTex);
    baseMaterial->SetAOTexture(aoTex);
    // MeshFactory::CreateSphere uses CW outward winding; enable double-sided rendering
    baseMaterial->SetDoubleSided(true);

    // Floor object
    auto floorObj = std::make_shared<Aion::Object3D>("Floor");
    auto floorMat = std::make_shared<Aion::Material>();
    floorMat->BaseColor = Aion::Vector4(0.25f, 0.27f, 0.30f, 1.0f);
    floorMat->MetallicFactor = 0.05f; // Non-metallic dielectric
    floorMat->RoughnessFactor = 0.8f;
    floorObj->AddComponent<Aion::MeshRenderer>(floorMesh, floorMat);
    scene->Add(floorObj);

    // Per-object MaterialInstances overriding tint and roughness while sharing textures
    for (int i = 0; i < 3; ++i)
    {
        auto instMat = std::make_shared<Aion::MaterialInstance>(baseMaterial);
        instMat->SetBaseColor(Aion::Vector4(0.3f * static_cast<float>(i + 1), 0.7f, 1.0f, 1.0f));
        instMat->SetRoughness(0.15f + 0.30f * static_cast<float>(i));

        auto sphereObj = std::make_shared<Aion::Object3D>("PBRSphere_" + std::to_string(i));
        sphereObj->Transform.Position = Aion::Vector3(-2.0f + 2.0f * static_cast<float>(i), 0.6f, 0.0f);
        sphereObj->AddComponent<Aion::MeshRenderer>(sphereMesh, instMat);
        scene->Add(sphereObj);
    }
}
```

### 12.6 Directional, Point & Spot Lights with Cascaded & Point Shadows

```cpp
#include <Aion/Math/Math.h>
#include <Aion/Math/Vector3.h>
#include <Aion/Renderer/EnvironmentMap.h>
#include <Aion/Renderer/Light.h>
#include <Aion/Renderer/Renderer.h>

#include <cmath>

inline void ConfigureLightsAndShadowsExample(Aion::Renderer* renderer)
{
    // 1. Directional Sun Light & Procedural HDR IBL
    renderer->SetLightDirection(Aion::Normalize(Aion::Vector3(0.4f, 1.0f, 0.6f)));
    renderer->SetLightColor(Aion::Vector3(1.0f, 0.96f, 0.90f));
    renderer->SetAmbientColor(Aion::Vector3(0.05f, 0.06f, 0.08f));
    renderer->SetEnvironmentMap(Aion::EnvironmentMap::CreateProcedural());
    renderer->SetIBLEnabled(true);

    // 2. Cascaded Shadow Maps (4 cascades, 2048x2048 array, Medium PCF)
    Aion::DirectionalShadowConfig csmCfg{};
    csmCfg.Mode = Aion::DirectionalShadowMode::Cascaded;
    csmCfg.CascadeCount = 4;
    csmCfg.CascadeResolution = 2048;
    csmCfg.MaxShadowDistance = 100.0f;
    csmCfg.SplitLambda = 0.65f;
    csmCfg.FilterQuality = Aion::ShadowFilterQuality::Medium;
    renderer->SetShadowsEnabled(true);
    renderer->SetDirectionalShadowConfig(csmCfg);

    // 3. Omnidirectional Point-Light Shadows (up to 4 cubemap shadow casters)
    Aion::PointShadowConfig pointShadowCfg{};
    pointShadowCfg.Enabled = true;
    pointShadowCfg.MaxShadowCastingLights = 4;
    pointShadowCfg.CubemapResolution = 512;
    pointShadowCfg.FilterQuality = Aion::ShadowFilterQuality::Medium;
    renderer->SetPointShadowConfig(pointShadowCfg);

    renderer->ClearPointLights();
    Aion::PointLight torch{};
    torch.Position = Aion::Vector3(0.0f, 2.5f, 1.5f);
    torch.Color = Aion::Vector3(1.0f, 0.75f, 0.45f);
    torch.Intensity = 5.0f;
    torch.Range = 16.0f;
    torch.CastShadows = true;
    renderer->AddPointLight(torch);

    // 4. SpotLight (InnerCutOff and OuterCutOff are cosines of half-angles)
    renderer->ClearSpotLights();
    Aion::SpotLight flashlight{};
    flashlight.Position = Aion::Vector3(0.0f, 4.0f, 4.0f);
    flashlight.Direction = Aion::Normalize(Aion::Vector3(0.0f, -1.0f, -1.0f));
    flashlight.Color = Aion::Vector3(0.85f, 0.95f, 1.0f);
    flashlight.Intensity = 8.0f;
    flashlight.Range = 25.0f;
    flashlight.InnerCutOff = std::cos(Aion::Math::Radians(12.5f));
    flashlight.OuterCutOff = std::cos(Aion::Math::Radians(22.5f));
    renderer->AddSpotLight(flashlight);
}
```

### 12.7 GPU Instanced Meshes (`InstancedMeshComponent`)

```cpp
#include <Aion/Assets/MeshFactory.h>
#include <Aion/Math/Quaternion.h>
#include <Aion/Math/Vector3.h>
#include <Aion/Math/Vector4.h>
#include <Aion/Renderer/Material.h>
#include <Aion/Scene/InstancedMesh.h>
#include <Aion/Scene/Object3D.h>
#include <Aion/Scene/Scene.h>

#include <memory>
#include <vector>

inline Aion::InstancedMeshComponent* CreateAndUpdateInstancedGridExample(
    Aion::Scene* scene,
    std::vector<Aion::InstanceHandle>& outHandles)
{
    auto cubeMesh = std::shared_ptr<Aion::Mesh>(Aion::MeshFactory::CreateCube());
    auto cubeMat = std::make_shared<Aion::Material>();
    cubeMat->MetallicFactor = 0.15f;
    cubeMat->RoughnessFactor = 0.55f;

    auto gridRoot = std::make_shared<Aion::Object3D>("InstancedCubeGrid");
    auto* instanced = gridRoot->AddComponent<Aion::InstancedMeshComponent>(
        cubeMesh, cubeMat, /*initialCapacity=*/1024);

    instanced->SetRenderMode(Aion::InstancingRenderMode::Auto);
    instanced->SetGPUCullingEnabled(true);
    instanced->SetHierarchicalBatchingEnabled(true);
    instanced->SetCastShadows(true);

    outHandles.clear();
    outHandles.reserve(25 * 25);

    for (int z = 0; z < 25; ++z)
    {
        for (int x = 0; x < 25; ++x)
        {
            Aion::InstanceData data{};
            data.position = Aion::Vector3(
                (static_cast<float>(x) - 12.0f) * 1.8f,
                0.5f,
                (static_cast<float>(z) - 12.0f) * 1.8f);
            data.rotation = Aion::Quaternion::Identity();
            data.scale = Aion::Vector3(0.8f);
            data.color = Aion::Vector4(
                static_cast<float>(x) / 24.0f,
                0.6f,
                static_cast<float>(z) / 24.0f,
                1.0f);

            outHandles.push_back(instanced->AddInstance(data));
        }
    }

    // Dynamically mutate an individual instance by handle
    if (!outHandles.empty())
    {
        instanced->SetInstanceTransform(
            outHandles[0],
            Aion::Vector3(-21.6f, 1.5f, -21.6f),
            Aion::Quaternion::Identity(),
            Aion::Vector3(1.25f));
        instanced->SetInstanceColor(outHandles[0], Aion::Vector4(1.0f, 0.9f, 0.2f, 1.0f));
    }

    scene->Add(gridRoot);
    return instanced;
}
```

### 12.8 Clustered Lighting, GPU Visibility, Backend Optimizations & HDR Post-Processing

```cpp
#include <Aion/Renderer/BackendOptimizationConfig.h>
#include <Aion/Renderer/ClusteredLightingConfig.h>
#include <Aion/Renderer/PostProcessConfig.h>
#include <Aion/Renderer/Renderer.h>
#include <Aion/Renderer/SceneVisibilitySystem.h>
#include <Aion/Renderer/VisibilityConfig.h>

inline void ConfigureModernRenderPipelineExample(Aion::Renderer* renderer)
{
    // 1. 3D Clustered Forward Lighting (scale up to 2,048 local lights)
    Aion::ClusteredLightingConfig clusterCfg = renderer->GetClusteredLightingConfig();
    clusterCfg.Enabled = true;
    clusterCfg.TileSizeX = 64;
    clusterCfg.TileSizeY = 64;
    clusterCfg.DepthSlices = 24;
    clusterCfg.MaxLightsPerCluster = 96;
    clusterCfg.MaxTotalClusteredLights = 2048;
    clusterCfg.PreferComputeAssignment = true;
    renderer->SetClusteredLightingConfig(clusterCfg);

    // 2. Two-Phase GPU HZB Occlusion & Spatial Cluster Visibility
    Aion::VisibilityConfig visCfg = renderer->GetVisibilityConfig();
    visCfg.ExecutionMode = Aion::VisibilityExecutionMode::Auto;
    visCfg.EnableFrustumCulling = true;
    visCfg.EnableOcclusionCulling = true;
    visCfg.EnableClusterCulling = true;
    visCfg.EnableIndirectDrawCompaction = true;
    visCfg.SpatialClusterCellSize = 16.0f;
    renderer->SetVisibilityConfig(visCfg);

    if (Aion::SceneVisibilitySystem* visSys = renderer->GetSceneVisibilitySystem())
    {
        // Call InvalidateHistory() if teleporting the camera across the world manually
        visSys->InvalidateHistory();
    }

    // 3. Backend-Specific GPU Optimizations
    Aion::BackendOptimizationConfig optCfg = renderer->GetBackendOptimizationConfig();
    optCfg.EnableBindlessTextures = true;
    optCfg.EnableVulkanRenderPassOptimizations = true;
    optCfg.EnableStateCaching = true;
    optCfg.EnableOpaqueStateSorting = true;
    optCfg.EnableCommandSubmissionOptimizations = true;
    renderer->SetBackendOptimizationConfig(optCfg);

    // 4. Opt-in HDR Post-Processing (ACES Tone Mapping + Bloom + Bilateral SSAO)
    Aion::PostProcessingConfig postCfg =
        Aion::PostProcessingConfig::CreatePreset(Aion::PostProcessQuality::High, /*enabled=*/true);
    postCfg.ToneMapping.Operator = Aion::ToneMappingOperator::ACES;
    postCfg.ToneMapping.Exposure = 1.1f;
    postCfg.Bloom.Threshold = 1.0f;
    postCfg.Bloom.Intensity = 0.06f;
    postCfg.SSAO.Radius = 0.55f;
    renderer->SetPostProcessingConfig(postCfg);
}
```

### 12.9 Cooked `.aionpkg` Packages, `ResourceStreaming`, Animation & Spatial Audio

```cpp
#include <Aion/Assets/AssetManager.h>
#include <Aion/Assets/ResourceStreaming.h>
#include <Aion/Audio/AudioCategory.h>
#include <Aion/Audio/AudioListener.h>
#include <Aion/Audio/AudioSource.h>
#include <Aion/Audio/AudioSystem.h>
#include <Aion/Cooker/PackageReader.h>
#include <Aion/Core/FileSystem.h>
#include <Aion/Scene/AnimationComponent.h>
#include <Aion/Scene/ModelComponent.h>
#include <Aion/Scene/Object3D.h>
#include <Aion/Scene/Scene.h>

#include <iostream>
#include <string>

inline void SetupStreamingCookedAssetsAndAudioExample(
    Aion::Scene* scene,
    const std::shared_ptr<Aion::Object3D>& cameraObject)
{
    // 1. Automatically redirect .glb/.gltf requests to cooked .aionpkg files when present
    Aion::AssetManager::SetAssetLoadingMode(Aion::AssetLoadingMode::Production);

    // Optional: Validate and inspect a cooked .aionpkg v2 streaming manifest directly
    const std::string pkgPath = Aion::FileSystem::ResolvePath("assets://models/hero_character.aionpkg");
    std::string pkgError;
    if (Aion::FileSystem::Exists(pkgPath) &&
        Aion::Cooked::PackageReader::ValidateFile(pkgPath, &pkgError))
    {
        Aion::Cooked::PackageStreamingManifest manifest{};
        if (Aion::Cooked::PackageReader::ReadStreamingManifestFromFile(pkgPath, manifest, &pkgError))
        {
            std::cout << "[Cooked] Package v" << manifest.FormatVersion
                      << " | Streamable meshes: " << manifest.Meshes.size()
                      << " | Streamable textures: " << manifest.Textures.size() << "\n";
        }
    }

    // 2. Configure progressive VRAM streaming budgets
    Aion::StreamingConfig streamCfg{};
    streamCfg.Enabled = true;
    streamCfg.GlobalMemoryBudgetBytes = 512ULL * 1024ULL * 1024ULL;
    streamCfg.TextureMemoryBudgetBytes = 384ULL * 1024ULL * 1024ULL;
    streamCfg.GeometryMemoryBudgetBytes = 128ULL * 1024ULL * 1024ULL;
    streamCfg.MaxUploadsPerFrame = 4;
    Aion::AssetManager::SetStreamingConfig(streamCfg);

    // 3. Stream a cooked model & KTX2 UI texture; pin critical assets so they never evict
    auto uiIcon = Aion::AssetManager::LoadTextureStreamed(
        "assets://textures/hud_reticle.ktx2",
        /*sRGB=*/true,
        Aion::StreamingPriority::Critical);
    if (uiIcon)
    {
        Aion::AssetManager::PinTexture(uiIcon, /*requestFullDetail=*/true);
    }

    auto heroObj = Aion::AssetManager::LoadModelObjectStreamed(
        "assets://models/hero_character.aionpkg",
        Aion::StreamingPriority::High);
    if (heroObj)
    {
        if (auto* modelComp = heroObj->GetComponent<Aion::ModelComponent>())
        {
            Aion::AssetManager::PinModel(modelComp->GetModel(), /*requestFullDetail=*/true);
        }

        // Cross-fade skeletal animation clips if rigged animations are present
        if (auto* anim = heroObj->GetComponent<Aion::AnimationComponent>())
        {
            if (!anim->GetAnimations().empty())
            {
                anim->SetLooping(true);
                anim->PlayClip(0);
                if (anim->GetAnimations().size() > 1)
                {
                    anim->TransitionTo(/*targetClipIndex=*/1, /*transitionDuration=*/0.25f);
                }
            }
        }

        // Attach a 3D spatialized AudioSource to the hero Object3D
        auto footstepClip = Aion::AudioSystem::LoadClip(
            "assets://audio/footstep.wav", Aion::AudioCategory::SFX, /*stream=*/false);
        auto* audioSrc = heroObj->AddComponent<Aion::AudioSource>(footstepClip);
        audioSrc->SetSpatial(true);
        audioSrc->SetLooping(true);
        audioSrc->SetVolume(0.8f);
        audioSrc->Play();
        audioSrc->SetAttenuationModel(/*Inverse=*/0, /*minDist=*/1.0f, /*maxDist=*/35.0f, /*rolloff=*/1.0f);

        scene->Add(heroObj);
    }

    // Attach 3D AudioListener to the active camera object
    if (cameraObject && !cameraObject->GetComponent<Aion::AudioListener>())
    {
        cameraObject->AddComponent<Aion::AudioListener>();
    }

    // Enforce VRAM budgets explicitly after level transitions if desired
    Aion::AssetManager::EvictStreamingToBudget(/*ignoreMinResidencyAge=*/false);
}
```

### 12.10 `Renderer2D` HUD Overlays, Environment Transitions & Persistent Save Storage

```cpp
#include <Aion/Core/Application.h>
#include <Aion/Core/FileSystem.h>
#include <Aion/Core/Time.h>
#include <Aion/Math/Math.h>
#include <Aion/Math/Vector2.h>
#include <Aion/Math/Vector4.h>
#include <Aion/Renderer/EnvironmentMap.h>
#include <Aion/Renderer/PostProcessConfig.h>
#include <Aion/Renderer/Renderer.h>
#include <Aion/Renderer/Renderer2D.h>
#include <Aion/Renderer/TextureLibrary.h>

#include <memory>
#include <string>

class OverlayTransitionAndSaveApp : public Aion::Application
{
public:
    using Aion::Application::Application;

    void OnCreate() override
    {
        // 1. Configure per-application persistent save directory & load saved progress
        const std::string saveDir = Aion::FileSystem::GetSaveDirectory("MyAionGame");
        Aion::FileSystem::SetSaveDirectory(saveDir);
        if (Aion::FileSystem::Exists("save://progress.txt"))
        {
            m_LastCheckpoint = Aion::FileSystem::ReadFileToString("save://progress.txt");
        }

        // 2. Precompute two EnvironmentMaps for zero-stall runtime transitions
        m_DayEnv = Aion::EnvironmentMap::CreateProcedural();
        m_DuskEnv = Aion::EnvironmentMap::CreateProcedural();
        GetRenderer()->SetEnvironmentTransition(m_DayEnv, m_DuskEnv, 0.0f);
        GetRenderer()->ApplyPostProcessPreset(Aion::PostProcessQuality::Medium);
    }

    void OnUpdate() override
    {
        // Smoothly oscillate skybox + diffuse/specular IBL blend in [0.0, 1.0]
        const float blend = 0.5f + 0.5f * Aion::Math::Sin(Aion::Time::GetTime() * 0.5f);
        GetRenderer()->SetEnvironmentTransition(m_DayEnv, m_DuskEnv, blend);

        if (Aion::Time::GetFrameCount() == 120)
        {
            Aion::FileSystem::WriteFileFromString("save://progress.txt", "checkpoint=1");
            Aion::FileSystem::FlushPersistentStorage();
            Close();
        }
    }

    void OnOverlayRender() override
    {
        // Renders after HDR exposure, Bloom, SSAO, and ACES tone mapping on Vulkan, OpenGL, & WebGL2
        const float blend = GetRenderer()->GetEnvironmentBlend();
        Aion::Renderer2D::DrawQuad(
            Aion::Vector2(24.0f, 24.0f),
            Aion::Vector2(280.0f, 76.0f),
            Aion::Vector4(0.08f, 0.10f, 0.16f, 0.85f),
            0);
        Aion::Renderer2D::DrawRectOutline(
            Aion::Vector2(24.0f, 24.0f),
            Aion::Vector2(280.0f, 76.0f),
            Aion::Vector4(0.25f, 0.78f, 0.96f, 1.0f),
            2.0f,
            1);

        // Progress bar + sprite UV sub-rect + scissor-clipped accent line
        Aion::Renderer2D::DrawQuad(
            Aion::Vector2(40.0f, 44.0f),
            Aion::Vector2(200.0f * blend, 18.0f),
            Aion::Vector4(0.20f, 0.86f, 0.48f, 1.0f),
            1);
        Aion::Renderer2D::DrawRotatedQuad(
            Aion::Vector2(262.0f, 41.0f),
            Aion::Vector2(24.0f, 24.0f),
            blend * Aion::Math::TwoPi(),
            Aion::TextureLibrary::GetWhiteTexture(),
            Aion::Vector4(0.98f, 0.82f, 0.24f, 1.0f),
            Aion::Vector4(0.0f, 0.0f, 1.0f, 1.0f),
            2);

        Aion::Renderer2D::PushScissor(24, 24, 280, 76);
        Aion::Renderer2D::DrawLine(
            Aion::Vector2(40.0f, 78.0f),
            Aion::Vector2(288.0f, 78.0f),
            Aion::Vector4(0.40f, 0.75f, 1.0f, 0.90f),
            2.0f,
            2);
        Aion::Renderer2D::PopScissor();
    }

    void OnDestroy() override
    {
        // Release app-held GPU EnvironmentMaps while the graphics device is still active
        m_DayEnv.reset();
        m_DuskEnv.reset();
    }

private:
    std::shared_ptr<Aion::EnvironmentMap> m_DayEnv;
    std::shared_ptr<Aion::EnvironmentMap> m_DuskEnv;
    std::string m_LastCheckpoint;
};
```

---

## 13. Ownership, Concurrency & Resource Lifetime Guidelines

### Pointer & Ownership Semantics

| Resource / Object | Ownership Type | Lifetime & Deletion Rules |
|---|---|---|
| `Window*`, `Renderer*`, `Scene*` (`Application::Get*`) | Owned by `Aion::Application` | Returned as **non-owning raw pointers**. Never `delete` them manually. Valid from `OnCreate()` through `OnDestroy()`. |
| Root `Object3D` in `Scene` | `std::shared_ptr<Object3D>` | Shared between `Scene` (`Scene::Add`) and any caller holding a `std::shared_ptr`. Removed via `Scene::RemoveRoot`. |
| Child `Object3D` under `Object3D` | `std::unique_ptr<Object3D>` | Exclusively owned by parent `Object3D` (`AddChild(std::unique_ptr<Object3D>)`). `AddChild` and `FindChildByName` return **non-owning `Object3D*`**. Use `RemoveChild(ptr)` to reclaim ownership; never `delete` a child pointer directly. |
| `Component` on `Object3D` | `std::unique_ptr<Component>` | Exclusively owned by its `Object3D`. `AddComponent<T>` and `GetComponent<T>` return **non-owning `T*`** valid for the lifetime of the owner `Object3D`. |
| `Camera` inside `CameraComponent` | `std::unique_ptr<Camera>` | Exclusively owned by `CameraComponent` (`GetCamera()` returns non-owning `Camera*`; swap projections via `SetCamera(...)`). If multiple root `Object3D`s with `CameraComponent`s are added to `Scene`, remove secondary camera roots via `Scene::RemoveRoot(...)` in `Application::OnDestroy()` before `Scene` teardown. |
| `Mesh` from `MeshFactory::Create*` | Caller-owned `Mesh*` | Wrap immediately in `std::shared_ptr<Aion::Mesh>(Aion::MeshFactory::CreateCube())` so `MeshRenderer` / `InstancedMeshComponent` manage its lifetime safely. |
| `EnvironmentMap` (`Create*`) | `std::shared_ptr<EnvironmentMap>` | Shared between application code and `Renderer` (`SetEnvironmentMap` / `SetEnvironmentTransition`). Keep `std::shared_ptr` handles alive across zone transitions to avoid reconvolving GPU cubemaps, and reset app-held handles in `OnDestroy()`. |
| `Texture`, `Shader`, `Model`, `AudioClip` (`AssetManager`) | `std::shared_ptr<T>` | Cached internally by `AssetManager` (and `AudioSystem` / `TextureLibrary`). Call `AssetManager::UnloadUnused()` to release assets with `use_count() == 1`, or `Unload*` / `Clear()` to drop cache references. |

### Concurrency & Main-Thread / Render-Thread Rules

1. **All GPU & RHI Operations Are Main-Thread Only:**
   - Creating, resizing, binding, or destroying `Texture`, `Mesh`, `VertexBuffer`, `IndexBuffer`, `Shader`, `EnvironmentMap`, `InstancedMeshComponent`, or calling `Renderer` methods **must** happen on the main/render thread while `Application` (and its graphics device) is active.
2. **Safe Background Worker Usage (`TaskSystem` & `AssetManager`):**
   - `TaskSystem::Submit` / `Run` / `RunWithPriority` execute on background CPU worker threads on Windows and Linux. Perform pure CPU tasks there (e.g., `Model::ParseGLTF`, `KTX2Loader::Parse`, `Image::Load`, gameplay pathfinding, procedural vertex generation) and marshal final GPU object creation back to the main thread with `TaskSystem::PostToMainThread(...)`.
   - `AssetManager::LoadModelAsync` and `LoadModelObjectAsync` automatically parse on worker threads and perform time-sliced GPU upload on the main thread inside `AssetManager::Update()`, invoking completion callbacks on the main thread.
   - `ResourceStreaming` decodes `.aionpkg` v2 and `.ktx2` mip/LOD slices on prioritized `TaskSystem` workers and commits bounded GPU uploads (`MaxUploadsPerFrame` / `MaxUploadBytesPerFrame`) during `AssetManager::Update()` (using Vulkan's dedicated `TransferFamily` queue when available).
3. **WebAssembly (`__EMSCRIPTEN__`) Single-Threaded Execution:**
   - On WebGL 2.0 builds, `TaskSystem` executes tasks synchronously on the browser main thread so applications run on any standard static HTTP host **without** requiring `SharedArrayBuffer` or `COOP`/`COEP` headers.

### Safe Shutdown Order & GPU Destruction Timing

- **Release Custom Application `std::shared_ptr`s in `OnDestroy()`:** Any GPU-backed `std::shared_ptr<Texture>`, `std::shared_ptr<Mesh>`, `std::shared_ptr<Shader>`, `std::shared_ptr<Model>`, or `std::shared_ptr<EnvironmentMap>` stored as a member of your `Application` subclass (or in static/global variables) **must** be reset inside `OnDestroy()` before `~Application()` tears down `Renderer` and `Window`. Destroying a `Texture`, `Mesh`, or `Shader` after the OpenGL context or `VkDevice` has been destroyed will cause driver crashes.
- **`SVGImporter` Cache Cleanup:** If you call `SVGImporter::LoadTexture(...)`, call `Aion::SVGImporter::ClearCache()` inside `OnDestroy()` before window teardown.
- **Standalone Subsystem Teardown (Custom Loops Without `Application`):** If driving subsystems manually in tests, always shut down in reverse initialization order **before** destroying `Window`: destroy `Scene` -> `AudioSystem::Shutdown()` -> `TaskSystem::Shutdown()` -> `AssetManager::Shutdown()` -> `Renderer::Shutdown()` -> destroy `Window`.

---

## 14. Backend & Platform Compatibility Notes

| Feature / Behavior | Desktop OpenGL 4.3 Core (Default) | Desktop OpenGL 3.3 Core Fallback (`AION_FORCE_GL33=1`) | Desktop Vulkan 1.1 / 1.3 (`AION_ENABLE_VULKAN=ON`) | WebAssembly / WebGL 2.0 (`__EMSCRIPTEN__`) |
|---|---|---|---|---|
| **Runtime Selection** | Default (`GraphicsAPI::OpenGL`) | Automatic fallback if GL 4.3 unavailable, or forced via env `AION_FORCE_GL33=1` | `ApplicationSpecification::Backend = GraphicsAPI::Vulkan` | Automatic (`GraphicsAPI::WebGL2`) |
| **Compute Shaders & SSBOs** | Supported | Not available (automatic CPU fallbacks) | Supported (SPIR-V compute) | **Not supported** (automatic CPU fallbacks) |
| **3D Clustered Lighting** | GPU Compute + SSBOs | CPU Culling + `RGBA32F` Texture (Unit 15) | GPU Compute + SSBOs | CPU Culling + `RGBA32F` Texture (Unit 15) |
| **Scene & Instance Visibility** | Two-Phase GPU HZB + `MultiDrawElementsIndirect(Count)` | Deterministic CPU Frustum/Cluster Culling + Direct/Instanced Draws | Two-Phase GPU HZB + `vkCmdDrawIndexedIndirect(Count)` | Deterministic CPU Frustum/Cluster Culling + Direct/Instanced Draws |
| **Bindless Textures** | Optional (`GL_ARB_bindless_texture` compile-probed) | Conventional cached texture units | Global `Set 1` Descriptor Indexing (fallback to cached per-material `VkDescriptorSet`) | Conventional cached texture units |
| **Cascaded & Point Shadows** | Supported (`Texture2DArray` + `TextureCube`) | Supported (`Texture2DArray` + `TextureCube`) | Supported (`VkImageViewType` 2DArray + Cube) | Supported (`sampler2DArrayShadow` + `samplerCube`) |
| **HDR Post-Processing** | Opt-in (`RGBA16F` -> `RGBA8` fallback) | Opt-in (`RGBA16F` -> `RGBA8` fallback) | Opt-in (`RGBA16F` + `DontCare` / folded transitions / optional `VK_KHR_dynamic_rendering`) | Opt-in (`EXT_color_buffer_float` probed; automatic `RGBA8` fallback) |
| **2D Overlay Pass (`Renderer2D`)** | Supported (post-tone-mapping RHI pass) | Supported (post-tone-mapping RHI pass) | Supported (post-tone-mapping swapchain RHI pass) | Supported (post-tone-mapping WebGL 2.0 RHI pass) |
| **Dual-Environment Transitions** | Full dual-cubemap Skybox + IBL (`Units 6..7` & `16..17`) | Full dual-cubemap Skybox + IBL (`Units 6..7` & `16..17`) | Full dual-cubemap Skybox + IBL (`Set 0, Bindings 2..3` & `14..15`) | Full dual Skybox + IBL on `>= 18` sampler GPUs; auto `AION_SINGLE_IBL_ONLY` fallback on strict 16-sampler GPUs |
| **Persistent Save Storage (`save://`)** | OS user data dir (`%APPDATA%` / `$XDG_DATA_HOME`) | OS user data dir (`%APPDATA%` / `$XDG_DATA_HOME`) | OS user data dir (`%APPDATA%` / `$XDG_DATA_HOME`) | Emscripten `IDBFS` `/save` (pre-`main()` hydration + `<= 512 KB` `localStorage` mirror) |
| **KTX2 / BasisU Compression** | `BC1`–`BC7` / `ETC2` / `ASTC` (`RGBA8` fallback) | `BC1`–`BC7` (`RGBA8` fallback) | `BC1`–`BC7` / `ETC2` / `ASTC` (`RGBA8` fallback) | Browser `WEBGL_compressed_texture_*` (`ETC2` / `BC` / `ASTC` / `RGBA8` fallback) |
| **Wireframe (`SetWireframe`)** | Supported (`glPolygonMode`) | Supported (`glPolygonMode`) | Supported (`fillModeNonSolid`) | **Not supported** (`DebugRenderer` 3D lines work) |

### Public Controls vs Internal RHI Optimizations
- **User-Configurable Public Controls:** Application code tunes rendering and memory trade-offs via `BackendOptimizationConfig`, `ClusteredLightingConfig`, `VisibilityConfig`, `DirectionalShadowConfig`, `PointShadowConfig`, `PostProcessingConfig`, and `StreamingConfig`, and inspects live behavior via `Renderer::GetCapabilities()` (`DisabledFeatureReasons`), `Renderer::GetStats()`, `Renderer::GetBackendOptimizationStats()`, and `AssetManager::GetStreamingStats()`.
- **Automatic Internal RHI Management:** Descriptor pool chaining, VMA suballocation, SPIR-V module selection, negative-height viewport Y-flipping, `[0, 1]` vs `[-1, 1]` clip-Z projection handling, render-pass layout folding, and fence-polled Vulkan transfer-queue staging buffers are handled automatically inside `AionEngine` with zero backend-specific `#ifdef`s required in game code.

---

## 15. Related Documentation

- **[SDK Overview (`README.md`)](../README.md)** — Quick-start summary, supported platforms, and release overview.
- **[Release Notes 2.0.1 (`RELEASE_NOTES_2.0.1.md`)](../RELEASE_NOTES_2.0.1.md)** — 2.0.1 patch release highlights covering `FileSystem` persistent storage, `Renderer2D`, dual-cubemap environment transitions, and WebGL 2.0 / MSVC fixes.
- **[Release Notes 2.0.0 (`RELEASE_NOTES_2.0.0.md`)](../RELEASE_NOTES_2.0.0.md)** — Detailed 2.0.0 architecture, Vulkan parity metrics, and verified optimization benchmarks.
- **[Migration Guide (`docs/MIGRATION_2.0.0.md`)](MIGRATION_2.0.0.md)** — Step-by-step checklist for upgrading `1.2.0` projects to `2.0.x`.
- **[Installation Guide (`docs/installation.md`)](installation.md)** — Platform prerequisites, unified `AionSDK/` directory layout, and `aion-cooker` setup.
- **[CMake Integration Guide (`docs/cmake-integration.md`)](cmake-integration.md)** — `Aion::AionEngine` targets, Vulkan dependencies, runtime shader copying, and WebAssembly builds.
- **[Getting Started Guide (`docs/getting-started.md`)](getting-started.md)** — Walkthrough for creating and running your first Aion 2.0.1 application.
- **[Troubleshooting Guide (`docs/troubleshooting.md`)](troubleshooting.md)** — Solutions for CMake discovery, `AION_FORCE_GL33=1`, Vulkan setup, streaming budgets, and WebGL 2.0 hosting.
- **[Basic Application Example (`examples/basic-application/`)](../examples/basic-application/)** — Minimal standalone CMake consumer project.
