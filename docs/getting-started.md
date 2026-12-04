# Getting Started with Aion SDK

This guide walks you through building your first 3D application with the **Aion SDK 2.0.1** C++20 framework across native desktop (**Windows** / **Linux** using OpenGL 4.3/3.3 Core or optional Vulkan 1.1/1.3) and **WebAssembly (WebGL 2.0)**.

---

## 1. Core Architecture Overview

Aion 2.0.1 is organized into clean, backend-neutral subsystems:

- **Application & Persistent Storage (`Aion::Application`, `Aion::FileSystem`):** Manages window/canvas creation, RHI graphics backend initialization (`GraphicsAPI::OpenGL`, `GraphicsAPI::Vulkan`, or `GraphicsAPI::WebGL2`), `assets://` and `save://` virtual file I/O (including automatic Emscripten `IDBFS` `/save` persistence), per-frame streaming updates (`AssetManager::Update()`), `Renderer::BeginFrame()` / `FlushOverlayPass()` / `EndFrame()`, and browser main-loop integration (`emscripten_set_main_loop_arg`).
- **Scene & Entities (`Aion::Scene`, `Aion::Object3D`, `Aion::Transform`):** Hierarchical scene graph with quaternion rotations, cached world bounds, and components (`CameraComponent`, `CameraControllerComponent`, `MeshRenderer`, `InstancedMeshComponent`, `ModelComponent`, `AnimationComponent`, `AudioSource`, `AudioListener`).
- **Multi-Backend 3D & 2D Renderer (`Aion::Renderer`, `Aion::Renderer2D`):** Unified RHI-backed renderer featuring Cascaded Shadow Maps (default), Point-Light Cubemap Shadows, 3D Clustered Forward Lighting (default), Two-Phase GPU HZB Occlusion & Spatial Cluster Culling, GPU Instancing, Image-Based Lighting (IBL) with smooth dual-cubemap transitions (`Renderer::SetEnvironmentTransition`), opt-in HDR Post-Processing (`ACES`/`Reinhard`, Bloom, SSAO), and a post-tone-mapping 2D overlay pass (`Renderer2D`).
- **Asset Pipeline & Resource Streaming (`Aion::AssetManager`, `Aion::ResourceStreaming`):** Loads glTF 2.0 / GLB models, KTX2 / Basis Universal (`ETC1S` / `UASTC`) compressed textures, and cooked `.aionpkg` v1/v2 packages with progressive background mip and mesh LOD streaming.

---

## 2. Application Lifecycle & Backend Selection

Subclass `Aion::Application`, configure `Aion::ApplicationSpecification`, and override the lifecycle hooks:

```cpp
#include "Aion/Core/Application.h"
#include "Aion/Core/FileSystem.h"
#include "Aion/Math/Vector2.h"
#include "Aion/Math/Vector3.h"
#include "Aion/Math/Vector4.h"
#include "Aion/Renderer/Renderer2D.h"
#include "Aion/Scene/Scene.h"
#include "Aion/Scene/Object3D.h"
#include <iostream>

class MyGameApp : public Aion::Application
{
public:
    explicit MyGameApp(Aion::GraphicsAPI backend = Aion::GraphicsAPI::OpenGL)
        : Aion::Application(Aion::ApplicationSpecification{
            .Name = "My First Aion 2.0.1 Game",
            .Width = 1280,
            .Height = 720,
            .VSync = true,
            .EnableConsoleLogging = true,
            .Backend = backend // OpenGL (default), Vulkan (when AION_ENABLE_VULKAN=ON), or WebGL2 on Web
        })
    {
    }

    void OnCreate() override
    {
        std::cout << "[MyGameApp] Initializing scene..." << std::endl;

        // Configure per-application persistent save directory (OS user data on desktop, /save on Web)
        Aion::FileSystem::SetSaveDirectory(Aion::FileSystem::GetSaveDirectory("MyFirstAionGame"));

        auto player = std::make_shared<Aion::Object3D>("Player");
        player->Transform.Position = Aion::Vector3(0.0f, 0.0f, -5.0f);
        GetScene()->Add(player);
    }

    void OnUpdate() override
    {
        // Per-frame gameplay logic
    }

    void OnOverlayRender() override
    {
        // Cross-backend 2D HUD / UI pass (renders after HDR tone mapping on Vulkan, OpenGL, & WebGL2)
        Aion::Renderer2D::DrawQuad(
            Aion::Vector2(20.0f, 20.0f),
            Aion::Vector2(220.0f, 36.0f),
            Aion::Vector4(0.10f, 0.14f, 0.22f, 0.85f));
    }

    void OnRender() override
    {
        // Optional custom passes (the active 3D scene & 2D overlay pass render automatically)
    }

    void OnDestroy() override
    {
        std::cout << "[MyGameApp] Shutting down..." << std::endl;
    }
};

int main(int argc, char** argv)
{
    MyGameApp app(Aion::GraphicsAPI::OpenGL);
    app.Run();
    return 0;
}
```

---

## 3. Creating a Camera, PBR Meshes, Lights & Post-Processing

```cpp
#include "Aion/Assets/MeshFactory.h"
#include "Aion/Math/Math.h"
#include "Aion/Math/Quaternion.h"
#include "Aion/Renderer/Light.h"
#include "Aion/Renderer/Material.h"
#include "Aion/Renderer/PostProcessConfig.h"
#include "Aion/Renderer/Renderer.h"
#include "Aion/Scene/CameraComponent.h"
#include "Aion/Scene/CameraControllerComponent.h"
#include "Aion/Scene/MeshRenderer.h"
#include "Aion/Scene/PerspectiveCamera.h"

void SetupScene(Aion::Scene* scene, Aion::Renderer* renderer)
{
    // 1. Camera
    auto cameraObj = std::make_shared<Aion::Object3D>("MainCamera");
    cameraObj->AddComponent<Aion::CameraComponent>(
        std::make_unique<Aion::PerspectiveCamera>(45.0f, 1280.0f / 720.0f, 0.1f, 150.0f));
    cameraObj->AddComponent<Aion::CameraControllerComponent>();
    cameraObj->Transform.Position = Aion::Vector3(0.0f, 2.0f, 5.0f);
    cameraObj->Transform.Rotation = Aion::Quaternion::FromEuler(Aion::Math::Radians(-20.0f), 0.0f, 0.0f);
    scene->Add(cameraObj);

    // 2. Primitive Mesh + PBR Material
    auto cubeObj = std::make_shared<Aion::Object3D>("HeroCube");
    auto mesh = std::shared_ptr<Aion::Mesh>(Aion::MeshFactory::CreateCube());
    auto material = std::make_shared<Aion::Material>();
    material->BaseColor = Aion::Vector4(0.2f, 0.6f, 1.0f, 1.0f);
    material->MetallicFactor = 0.2f;
    material->RoughnessFactor = 0.5f;

    auto* meshRenderer = cubeObj->AddComponent<Aion::MeshRenderer>(mesh, material);
    meshRenderer->SetCastShadows(true);
    meshRenderer->SetReceiveShadows(true);
    scene->Add(cubeObj);

    // 3. Point Light (Clustered Forward Lighting is enabled by default)
    Aion::PointLight keyLight{};
    keyLight.Position = Aion::Vector3(2.5f, 3.0f, 2.0f);
    keyLight.Color = Aion::Vector3(1.0f, 0.9f, 0.75f);
    keyLight.Intensity = 4.0f;
    keyLight.Range = 15.0f;
    keyLight.CastShadows = true; // Uses up to 4 omnidirectional cubemap shadow slots
    renderer->AddPointLight(keyLight);

    // 4. Optional: Enable HDR + ACES Tone Mapping + Bloom + SSAO (disabled by default)
    renderer->ApplyPostProcessPreset(Aion::PostProcessQuality::Medium);
}
```

---

## 4. Cooking & Streaming `.aionpkg` v2 Assets

For production scenes, preprocess `.glb` / `.gltf` assets offline with `aion-cooker` (`bin/aion-cooker`):

```bash
# Generate a random-access v2 .aionpkg with mip slices and mesh LOD chunks
/path/to/AionSDK/Linux/bin/aion-cooker cook assets/models/environment.glb -o assets/models/environment.aionpkg --force

# Verify header, section, and per-slice CRC32 checksums
/path/to/AionSDK/Linux/bin/aion-cooker validate assets/models/environment.aionpkg
```

Then stream assets progressively at runtime within explicit VRAM budgets:

```cpp
#include "Aion/Assets/AssetManager.h"

Aion::StreamingConfig streamCfg{};
streamCfg.GlobalMemoryBudgetBytes = 512ULL * 1024ULL * 1024ULL;
streamCfg.MaxUploadsPerFrame = 4;
Aion::AssetManager::SetStreamingConfig(streamCfg);

// Immediately returns a renderable coarse-resident Object3D and streams finer mips/LODs in background
auto envRoot = Aion::AssetManager::LoadModelObjectStreamed(
    "assets://models/environment.aionpkg",
    Aion::StreamingPriority::High);
GetScene()->Add(envRoot);

// Stream KTX2 (ETC1S/UASTC) or standard textures
auto albedo = Aion::AssetManager::LoadTextureStreamed(
    "assets://textures/brick_albedo.ktx2",
    /*sRGB=*/true,
    Aion::StreamingPriority::Normal);
```

---

## 5. Building and Running

### Native Desktop (Windows / Linux)
```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/AionSDK -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
./build/MyGameApp
```

### WebAssembly (WebGL 2.0)
```bash
emcmake cmake -S . -B build_web -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=BOTH -DCMAKE_PREFIX_PATH=/path/to/AionSDK
cmake --build build_web
python3 -m http.server 8080 -d build_web
# Open http://localhost:8080/MyGameApp.html in your browser
```

---

## 6. Next Steps

- Explore the **[Public C++20 API Reference](API_REFERENCE.md)** for complete class/function signatures, ownership/concurrency rules, and subsystem examples.
- Review [Release Notes 2.0.1](../RELEASE_NOTES_2.0.1.md) and [Release Notes 2.0.0](../RELEASE_NOTES_2.0.0.md) for full details on persistent storage, `Renderer2D`, environment transitions, multi-backend rendering, and GPU optimizations.
- Read the [2.0.0 Migration Guide](MIGRATION_2.0.0.md) if upgrading from `1.2.0`.
- Follow the [Installation Guide](installation.md), [CMake Integration Guide](cmake-integration.md), and [Troubleshooting Guide](troubleshooting.md).
