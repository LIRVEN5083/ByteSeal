# ByteSeal

**ByteSeal** is a custom real-time rendering engine built from scratch in C++ using the **Vulkan API**. It features a modern physically based rendering pipeline, bindless resource management, Buffer Device Address (BDA) geometry/transform access, runtime shader recompilation, and an integrated editor UI.

<p align="center">
  <strong>Graphics & Lighting</strong><br>
  <img src="https://github.com/user-attachments/assets/c69ab610-9dc9-40d4-b4c7-4cb58e9b04b8" alt="Screenshot_1" width="100%" />
</p>

<p align="center">
  <strong>PBR & Environment Reflections</strong><br>
  <img src="https://github.com/user-attachments/assets/a4b77227-a3f1-492a-a7ab-25283627ce49" alt="Engine_test_image" width="100%" />
</p>

<p align="center">
  <strong>Editor Interface</strong><br>
  <img width="1915" height="1031" alt="ByteSeal_interface" src="https://github.com/user-attachments/assets/15acb823-ee49-4c46-a68c-11b9dfeb83c7" />
</p>

<p align="center">
  <em>Screenshots from the engine currently under active development</em>
</p>

---

## Graphics & Shader Stack

* **Lighting & Shading:** Physically Based Rendering (**PBR**), Image-Based Lighting (**IBL**), **BRDF LUT**, Cascaded Shadow Maps (**CSM**).
* **Geometry & Visibility:** Bindless rendering, **Buffer Device Address (BDA)** for mesh buffers and transformation matrices, **CPU Frustum Culling**, Opaque meshes, Alpha-tested meshes, Transparent meshes, Infinite procedural grid.
* **Environment:** Procedural Skybox & HDR Panoramic Skybox loading.
* **Post-Processing:** Temporal Anti-Aliasing (**TAA**), Fast Approximate Anti-Aliasing (**FXAA**), Contrast Adaptive Sharpening (**CAS**), Tone Mapping, and Color Correction.

---

## Engine Architecture & Core Features

* **Bindless & Buffer Device Address (BDA):** Modern descriptor indexing paired with direct GPU pointer access (`VK_KHR_buffer_device_address`) for both mesh vertex/index buffers and per-instance transformation matrices, minimizing descriptor binding overhead.
* **CPU Culling Pipeline:** Host-side visibility culling before command recording to skip off-screen geometry early.
* **Strict Dual-Tier GPU Memory Architecture:** All video memory allocations across the engine are strictly divided into two strategies managed via **VMA**:
  * **Dynamic Allocation:** Exact-size allocations tailored per individual resource.
  * **Static Allocation:** Arena-based allocator for persistent engine resources.
* **Decoupled Lifecycle & Modular Design:** Initialization logic and the main runtime loop are separated into independent systems (the runtime class operates via handles to initialized engine resources), unified under a single central engine orchestrator class.
* **Multi-Pipeline Execution:** Rendering workloads are split across three distinct execution pipelines: **Graphics**, **Async Compute**, and **Procedural Compute**.
* **Frame Synchronization:** Strictly double-buffered frame pacing (`MAX_FRAMES_IN_FLIGHT = 2`).
* **Asset Pipeline:** `.glTF` and `.glb` model parsing via `fastgltf` and HDR environment map loading using native OS file explorer dialogs.
* **Runtime Shader Recompilation:** Full hot-reload recompilation of all engine shaders directly from the editor at runtime.
* **Hardware Diagnostics & Crash Debugging:** Automatic GPU feature/compatibility validation on startup and **NVIDIA Aftermath** GPU crash dump integration (automatically enabled on NVIDIA hardware).
* **Structured Logging:** Comprehensive event logging (asset loading, entity spawning/deletion, shader recompilation, memory operations) powered by `fmt`.

---

## Editor Interface

* **Scene & Resource Panel (Right):**
  * Displays all loaded models with a live memory-loaded asset counter.
  * Context menu (`Right-Click`) actions to **Load** models via file explorer or **Delete** them from memory.
  * Quick-action buttons: **Recompile Shaders**, **Destroy DM** (Destroy Dynamic Models), and **Destroy AM** (Destroy All Models).
* **Entity Inspector (Bottom Right):**
  * **Transform Tab:** Interactive mouse-driven manipulation for entity `Translation`, `Rotation`, and `Scale`.
  * **Materials Tab:** Real-time tweaking of `Roughness`, `Metallic`, and `Opacity` parameters with a **Reset to Default** option.
* **Top Toolbar & Viewport:**
  * **Tools -> SkyBox:** Switch between `Panorama HDR` and `Panorama Proc` modes; adjust light intensity, sun/light position via sliders, and light/diffuse colors (including an RGB color picker).
  * **Tools -> Pass:** Runtime toggle checkboxes to enable or disable individual render passes on the fly.
  * **Viewport Overlay:** Real-time **FPS counter** and an interactive **Viewport Gizmo** in the top-right corner (`File` and `Settings` menus are currently placeholders).

---

## Controls

| Key | Action |
| :--- | :--- |
| `W` `A` `S` `D` | Move camera horizontally |
| `Space` | Move camera up |
| `Shift` | Move camera down |
| `E` *(Hold)* | Increase camera flight speed |
| `Q` *(Hold)* | Decrease camera flight speed |
| `F` | Cycle Gizmo manipulation modes (Translate / Rotate / Scale) |
| `G` | Toggle Editor UI visibility |
| `ESC` | Toggle cursor capture |

---

## Dependencies & Third-Party Libraries

* **Graphics & Math:** Vulkan API, `vk-bootstrap`, Vulkan Memory Allocator (`VMA`), `glm`
* **UI & Gizmos:** Dear ImGui, `ImGuizmo`
* **Asset Loading & Utilities:** `fastgltf`, `fmt`
* **Debugging:** NVIDIA Aftermath SDK

---

## Building the Project

### Prerequisites
* **CMake** (3.20+)
* **Clang + LLVM**
* **Ninja**
* **Vulkan SDK**
* *(Recommended IDE: **CLion**)*

### Clone & Build

```bash
git clone https://github.com/LIRVEN5083/ByteSeal && cd ByteSeal && git submodule update --init --recursive --depth=1 --progress
```

```bash
cmake -B build -G Ninja
cmake --build build
```

---

## License

This project is licensed under the **Apache-2.0 License** — see the [LICENSE](LICENSE) file for details.
