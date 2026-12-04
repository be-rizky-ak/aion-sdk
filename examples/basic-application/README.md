# Aion SDK Basic Application Example

This directory contains a minimal standalone reference application demonstrating how to consume the public **Aion SDK 2.0.1** from an external CMake project.

---

## 1. Prerequisites

- Extracted unified **Aion SDK 2.0.1** distribution directory (`AionSDK/`).
- **Operating Systems & Compilers:**
  - **Linux:** 64-bit Linux (Ubuntu 20.04+, Debian 11+, Fedora 36+, Arch Linux) with GCC 10+ or Clang 10+ (`-std=c++20`).
  - **Windows:** 64-bit Windows 10/11 with MSVC from Visual Studio 2019/2022 (`/std:c++20`).
- **Build System:** CMake 3.16 or newer (*neither Emscripten nor Ninja is required*).
- **Optional Vulkan Runtime:** If linking against an SDK built with `-DAION_ENABLE_VULKAN=ON`, install the Vulkan loader/headers (`libvulkan-dev` on Linux or LunarG Vulkan SDK on Windows).

---

## 2. Building the Example

From this directory:

### On Linux:
```bash
# 1. Configure CMake pointing to the installed unified SDK prefix path
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/AionSDK -DCMAKE_BUILD_TYPE=Release

# 2. Build the executable
cmake --build build

# 3. Run the executable
./build/basic-application
```

### On Windows:
```cmd
:: 1. Configure CMake pointing to the installed unified SDK prefix path
cmake -S . -B build -DCMAKE_PREFIX_PATH=C:/path/to/AionSDK

:: 2. Build in Release configuration (links Windows/lib/Release/)
cmake --build build --config Release

:: Or build in Debug configuration (links Windows/lib/Debug/)
cmake --build build --config Debug

:: 3. Run the executable
.\build\Release\basic-application.exe
```

For example, if you extracted `AionSDK-2.0.1-windows-x86_64.zip` to `C:\AionSDK\AionSDK`:
```cmd
cmake -S . -B build -DCMAKE_PREFIX_PATH=C:/AionSDK/AionSDK
cmake --build build --config Release
```

---

## 3. Running the Example & CLI Options

### Interactive Mode:
- **Linux (OpenGL 4.3 / 3.3 Core default):** `./build/basic-application`
- **Linux (Vulkan 1.1 / 1.3 when SDK built with `AION_ENABLE_VULKAN=ON`):** `./build/basic-application --vulkan`
- **Linux (Force OpenGL 3.3 Core fallback):** `AION_FORCE_GL33=1 ./build/basic-application`
- **Windows:** `.\build\Release\basic-application.exe` (or `--vulkan`)

### Automated Headless Test Mode (`--test`):
To run non-interactively for CI or headless smoke verification:
- **Linux:**
  ```bash
  xvfb-run -a ./build/basic-application --test
  ```
- **Windows:**
  ```cmd
  .\build\Release\basic-application.exe --test
  ```

In test mode (`--test`), the application initializes the selected RHI graphics backend, sets up a perspective camera and PBR primitive cube in the scene, executes two simulation and render frames, and exits cleanly with return code `0`.
