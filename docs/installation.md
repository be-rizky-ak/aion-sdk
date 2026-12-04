# Aion SDK Installation Guide

This guide details how to install, verify, and set up the **Aion SDK 2.0.1** on your development workstation.

---

## 1. Prerequisites

Aion adheres to an **Optional Platform-Toolchain Architecture**: you only install the tools required by the platform and graphics backend you intend to target.

### Windows (`x86_64`) Native Desktop
- **Operating System:** Windows 10 or Windows 11 (64-bit).
- **Compiler:** Microsoft Visual C++ (MSVC) from Visual Studio 2019 or Visual Studio 2022 with C++20 support (`/std:c++20`).
- **Build System:** CMake 3.16 or newer.
- **Graphics Drivers:** OpenGL 4.3+ (or OpenGL 3.3 Core fallback) GPU driver.
- **Optional Vulkan Backend (`AION_ENABLE_VULKAN=ON`):** LunarG Vulkan SDK (`VULKAN_SDK` set) is required **only** when configuring/linking against a Vulkan-enabled SDK build. Default OpenGL SDK builds require no Vulkan SDK.
- *Neither Emscripten nor Ninja is required for native Windows development.*

### Linux (`x86_64`) Native Desktop
- **Operating System:** Linux x86_64 (Ubuntu 20.04+, Debian 11+, Fedora 36+, Arch Linux).
- **Compiler:** GCC 10+ or Clang 10+ with standard C++20 support (`-std=c++20`).
- **Build System:** CMake 3.16 or newer.
- **System Libraries (OpenGL & X11):**
  ```bash
  sudo apt-get install -y build-essential cmake libgl1-mesa-dev libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev libxext-dev
  ```
- **Optional Vulkan Backend (`AION_ENABLE_VULKAN=ON`):** Required only when linking against a Vulkan-enabled SDK build:
  ```bash
  sudo apt-get install -y libvulkan-dev vulkan-tools mesa-vulkan-drivers vulkan-validationlayers
  ```
- *Neither Emscripten nor Ninja is required for native Linux development.*

### WebAssembly (`wasm32` / WebGL 2.0) Target
Required **only** when compiling downstream applications for web browsers:
- **Emscripten SDK (`emsdk`):** Supported versions `3.1.50` through `3.1.64+`.
- **Build System:** Ninja (`ninja-build`) and CMake 3.16+.

---

## 2. Obtaining Release Archives

Official SDK release archives are distributed via GitHub Releases. Version `2.0.1` provides unified multi-platform packages containing native desktop libraries, headers, the `aion-cooker` offline CLI, WebAssembly targets (including `aion_idbfs_pre.js`), and shared runtime shaders:

| Archive Filename | Platform / Target | Configuration | Description |
|---|---|---|---|
| `AionSDK-2.0.1-linux-x86_64-Release.tar.gz` | Linux x86_64 | Release | Unified Linux + Web SDK Tarball |
| `AionSDK-2.0.1-linux-x86_64-Release.zip` | Linux x86_64 | Release | Unified Linux + Web SDK Zip Archive |
| `AionSDK-2.0.1-linux-x86_64-Debug.tar.gz` | Linux x86_64 | Debug | Unified Debug SDK Tarball |
| `AionSDK-2.0.1-linux-x86_64-Debug.zip` | Linux x86_64 | Debug | Unified Debug SDK Zip Archive |
| `AionSDK-2.0.1-windows-x86_64.zip` | Windows x86_64 | Debug & Release | Unified Windows + Web SDK Zip Archive |
| `AionSDK-2.0.1-windows-x86_64.tar.gz` | Windows x86_64 | Debug & Release | Unified Windows + Web SDK Tarball |
| `AionSandbox-2.0.1-linux-x86_64-Release.tar.gz` | Linux x86_64 | Release | Standalone prebuilt native Sandbox runtime |

### Verifying Checksums

Verify the integrity of downloaded release archives against [`checksums/SHA256SUMS.txt`](../checksums/SHA256SUMS.txt) (populated during final `v2.0.1` release archive generation):

On Linux:
```bash
sha256sum -c checksums/SHA256SUMS.txt
```

On Windows (PowerShell):
```powershell
Get-FileHash -Algorithm SHA256 .\AionSDK-2.0.1-windows-x86_64.zip
```

Or using Command Prompt (`certutil`):
```cmd
certutil -hashfile AionSDK-2.0.1-windows-x86_64.zip SHA256
```

---

## 3. Extracting the SDK

Extract the archive into your preferred installation directory, such as `/opt/AionSDK` (Linux) or `C:\AionSDK` (Windows):

### On Linux:
```bash
mkdir -p /opt/AionSDK
tar -xzf AionSDK-2.0.1-linux-x86_64-Release.tar.gz -C /opt/AionSDK
```

### On Windows (PowerShell):
```powershell
Expand-Archive -Path AionSDK-2.0.1-windows-x86_64.zip -DestinationPath C:\AionSDK
```

After extraction, the canonical SDK base directory is `/opt/AionSDK/AionSDK` or `C:\AionSDK\AionSDK`.

---

## 4. Canonical Unified SDK Directory Layout (`AionSDK/`)

Aion 2.0.1 maintains a clean, platform-routed unified SDK layout matching `be-rizky-ak/aion`:

```text
AionSDK/
├── Windows/                          # Native Windows distribution (when built on Windows)
│   ├── bin/
│   │   └── aion-cooker.exe           # Standalone headless offline asset cooker CLI
│   ├── include/                      # Public C++20 headers (zero raw GL/Vulkan leaks in Aion/)
│   │   ├── Aion/                     # Core, Scene, Renderer, Assets, Audio, Cooker, Math
│   │   │   └── Renderer/RHI/         # Only RHIDefinitions.h & RHISynchronization.h
│   │   ├── GLFW/, glad/, glm/        # Third-party interface headers
│   │   └── tiny_gltf.h, stb/, nlohmann/
│   ├── lib/                          # Static libraries (Debug/ and Release/: AionEngine.lib, glad.lib, glfw3.lib)
│   ├── lib/cmake/AionEngine/         # Platform CMake target exports
│   └── share/Aion/                   # Shaders, web shell, and vfs_manifest.json
├── Linux/                            # Native Linux distribution (when built on Linux)
│   ├── bin/
│   │   └── aion-cooker               # Standalone headless offline asset cooker CLI
│   ├── include/                      # Public C++20 headers
│   ├── lib/                          # Static libraries (libAionEngine.a, libglad.a, libglfw3.a)
│   ├── lib/cmake/AionEngine/         # Platform CMake target exports
│   └── share/Aion/                   # Shaders, web shell, and vfs_manifest.json
├── Web/                              # WebAssembly / WebGL 2.0 distribution
│   ├── include/                      # Public C++20 headers
│   ├── lib/                          # Static WebAssembly library (libAionEngine.a)
│   └── lib/cmake/AionEngine/         # Web target CMake exports, Web.cmake, and aion_idbfs_pre.js
├── Common/                           # Shared cross-platform assets & templates
│   ├── shaders/                      # All 22 runtime GLSL shaders (standard, shadows, postfx, overlay2d, culling)
│   ├── web/shell.html                # Emscripten HTML5 shell template
│   └── Examples/                     # Mirror of standalone developer demonstrations
├── Examples/                         # Standalone developer demonstrations
│   └── Sandbox/
│       ├── Source/                   # C++ demo source code & bundled ImGui
│       ├── Assets/                   # Demonstration textures and shaders
│       ├── CMakeLists.txt            # Standalone consumer CMakeLists.txt
│       └── Web/                      # Prebuilt WebGL 2.0 demo (index.html, sandbox.{js,wasm,data})
├── README.md                         # SDK documentation
├── LICENSE                           # MIT License for Aion Engine SDK
├── THIRD-PARTY-NOTICES.txt           # Third-party notices (GLFW, GLAD, GLM, BasisU, Zstd, VMA, etc.)
├── AionEngineConfig.cmake            # Canonical platform-routing CMake entrypoint
├── AionEngineConfigVersion.cmake     # SameMajorVersion (2.x) + platform compatibility check
├── AionSDKConfig.cmake               # Alias entrypoint for find_package(AionSDK)
└── AionSDKConfigVersion.cmake
```

### Key Architectural Highlights
- **Single Canonical Root:** Point `CMAKE_PREFIX_PATH` once to `AionSDK/`. The root `AionEngineConfig.cmake` automatically detects `Windows`, `Linux`, or `Emscripten` (`Web`) and loads the matching targets while setting `AION_SDK_ROOT` and `AION_COMMON_DIR`.
- **Bundled `aion-cooker` Tooling:** Native distributions include `bin/aion-cooker` (`aion-cooker cook`, `inspect`, `validate`) for offline `.glb`/`.gltf` conversion into streamable `.aionpkg` v2 packages without needing a GPU or display server.
- **22 Runtime Shaders + Embedded Fallbacks:** `Common/shaders/` ships all 22 GLSL shaders for forward PBR, CSM/point shadows, HDR/Bloom/SSAO post-processing, post-tone-mapping 2D overlays (`overlay2d.vert` / `overlay2d.frag`), clustered lighting, and HZB/GPU visibility culling.
- **Automatic Web `IDBFS` Pre-Initialization:** `Web/lib/cmake/AionEngine/aion_idbfs_pre.js` is wired automatically by `AionEngineConfig.cmake` and `Web.cmake` so Emscripten builds hydrate `/save` persistent storage from IndexedDB before `main()`.

---

## 5. Next Steps

- Proceed to the [CMake Integration Guide](cmake-integration.md) to configure your native or Web CMake project.
- Review [Release Notes 2.0.1](../RELEASE_NOTES_2.0.1.md) for what's new in `2.0.1`, or read the [2.0.0 Migration Guide](MIGRATION_2.0.0.md) if upgrading from `1.2.0`.
