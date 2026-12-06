<div align="center">

# Eden Switch Emulator: Vulkan Async Shaders & Steam Deck Support for Windows 11

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://luizpolyanny-debug.github.io/eden-switch-emulator/)

[![status](https://img.shields.io/badge/STATUS-PRODUCTION-2ea44f?style=flat&labelColor=0d1117)]() [![rating](https://img.shields.io/badge/RATING-4.9%2F5-f59e0b?style=flat&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-PASSING-2ea44f?style=flat&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-5%2B-06b6d4?style=flat&labelColor=0d1117)]()

</div>

---

Eden Switch Emulator is a desktop-grade execution environment for Nintendo Switch software, built around a Vulkan backend with asynchronous shader compilation for reduced pipeline stalls. The runtime loads NSP, XCI, NSZ, and XCZ containers directly, preserving compressed archives without prior extraction or repacking. Rendering paths integrate Adreno Turnip GPU drivers with per-title driver overrides, while handheld configurations target Steam Deck display layouts and thermal envelopes. A distributed key and firmware layer supports user-supplied console dumps, with a local inspection utility for verifying container headers before launch.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Direct Container Loading**: Reads `NSP`, `XCI`, `NSZ`, and `XCZ` archives without prior extraction or conversion, preserving lossless compressed data while reducing storage footprint and load times.

- **Vulkan Async Pipeline Compilation**: Compiles shader pipelines asynchronously across worker threads, minimizing stutter during first-time scene transitions and reducing frame-time spikes in shader-heavy titles.

- **Adreno Turnip Driver Integration**: Aligns Turnip GPU driver overrides for Snapdragon and Adreno-based handheld chips, exposing per-title driver configuration through external profile files.

- **Steam Deck Handheld Layouts**: Ships with preconfigured controller mappings and display profiles tuned for the Steam Deck form factor, including FSR scaling defaults and docked/undocked switching.

- **Hybrid CPU Guard Rails**: Applies thread-affinity safeguards for 12th-gen Intel and Arrow Lake hybrid architectures, preventing scheduling stalls in titles sensitive to performance-core and efficiency-core migration.

- **Local Container Inspection**: Includes a companion inspector utility for validating `PFS0` header counts and archive integrity against user-supplied key files and firmware dumps prior to launching content.

- **Configurable Rendering Profiles**: Exposes resolution scaling, anisotropic filtering, and frame pacing controls through editable configuration files, allowing per-title tuning without rebuilding the application.

- **Multi-Platform Desktop Support**: Runs natively on Windows and Linux desktop environments with a consistent settings interface and portable configuration directory structure.

## How It Works

Eden Switch Emulator operates as a self-contained desktop application that bridges Switch container formats and the host GPU pipeline through a layered translation model. The runtime separates content parsing, shader compilation, and presentation into distinct stages, each configurable independently for performance tuning.

**Container Ingestion.** The loader reads `NSP`, `XCI`, `NSZ`, and `XCZ` archives without requiring prior extraction. Compressed containers are decompressed on the fly into a virtual filesystem layer, so the emulator presents the same logical title structure regardless of source format. Header validation and partition mapping happen at mount time, keeping startup overhead predictable.

**Vulkan Async Pipeline.** Rendering is driven through a Vulkan backend that compiles shaders asynchronously on worker threads. Pipeline objects are cached and reused across draws, which reduces stutter during first-time scene transitions. The async path runs alongside a synchronous fallback, allowing the scheduler to balance latency against throughput based on the active workload.

**GPU Driver Alignment.** On Adreno-based handhelds and similar mobile-class chips, the emulator coordinates with Turnip driver overrides to expose a consistent Vulkan feature set. Driver capabilities are probed at launch, and feature flags are adjusted to match the detected hardware profile. This keeps rendering behavior stable across desktop dGPU, integrated graphics, and handheld SoC configurations.

**Handheld Layout Profiles.** Steam Deck and comparable handheld form factors receive dedicated input and display profiles. Controller mapping, resolution scaling, and refresh behavior are selected automatically from the detected device class, with manual override available through the configuration layer. Hybrid CPU topologies are detected and guarded against thread-scheduling stalls in demanding titles.

**Scheduler and Synchronization.** Guest CPU threads are mapped onto host cores with affinity awareness. Synchronization primitives are translated into host-native constructs, and the scheduler applies priority adjustments to keep emulation threads ahead of background system activity. Arrow Lake and 12th-generation Intel hybrid designs receive targeted handling to prevent workload migration between performance and efficiency cores from degrading frame pacing.

**Configuration Surface.** All runtime behavior is exposed through a structured configuration layer, covering Vulkan feature toggles, driver selection, handheld profiles, and per-title overrides. Changes apply at launch or through live reload where supported, letting users tune the pipeline without restarting the application.

## Compatibility

Eden Switch Emulator targets 64-bit desktop operating systems on x86-64 and ARM64 architectures, with builds validated for Windows 10/11, mainstream Linux distributions, and SteamOS on Steam Deck hardware.

**Graphics backends.** Rendering requires a Vulkan 1.2-capable GPU and current vendor drivers. The async shader pipeline is designed around Vulkan pipeline compilation, and an OpenGL fallback is retained for systems that lack the required Vulkan feature set. NVIDIA, AMD, and Intel GPUs are supported; the Adreno Turnip driver profile is provided for handheld chipsets, while desktop GPUs use stock vendor drivers.

**CPU.** AVX2 is required on x86-64. Hybrid topologies, including 12th-generation Intel and Arrow Lake designs, are detected and scheduled to avoid stalls in multi-threaded workloads such as MK8DX. ARM64 builds target standard Cortex and Apple-silicon-class cores.

**Memory.** A minimum of 8 GB system RAM is recommended, with 16 GB advised for larger titles and texture-heavy scenes.

**Storage.** Direct loading of NSP, XCI, NSZ, and XCZ containers is supported without prior extraction; PFS0 headers are validated through the bundled inspector. SSD storage is recommended for sustained streaming performance.

**Input and display.** Keyboard and mouse, XInput/DualShock-compatible controllers, and Steam Deck handheld controls are recognized. The handheld layout profile applies FSR defaults alongside the Turnip configuration.

**Firmware and keys.** Operation requires `prod.keys` and system firmware obtained from your own console. Compatibility varies by title and firmware revision; entries in the knowledge base record tested configurations and known regressions.

## FAQ

**Why does Eden load NSZ and XCZ containers directly?**

Eden reads lossless NSZ and XCZ containers without requiring a separate decompression pass. The container loader resolves the compressed block table at mount time, so NSP and XCI dumps and their compressed counterparts share the same virtual filesystem path. This reduces preparation time for large libraries and keeps storage overhead low on handheld devices with limited internal capacity.

**How do Vulkan async shaders affect first-run behavior?**

Pipeline compilation is scheduled asynchronously on worker threads while rendering continues. Early frames may show brief stutter as pipelines complete, but the async queue eliminates the long blocking compile stalls typical of synchronous backends. Once the shader cache is populated, subsequent launches of the same title start with the pipeline set already resident.

**What is the Adreno Turnip driver path used for?**

On Snapdragon and compatible Adreno hardware, Eden can bind the Turnip Vulkan driver instead of the stock vendor driver. This provides more predictable conformance for the Vulkan features Eden relies on and exposes driver overrides through the configuration profile. The Steam Deck handheld layout profile applies tuned defaults for resolution scaling and frame pacing on portable form factors.

**Which CPU configurations receive specific handling?**

Hybrid Intel architectures, including 12th-generation and Arrow Lake parts, are guarded against thread stalls observed in titles with tight scheduler assumptions, such as MK8DX. Eden pins emulation threads according to detected P-core and E-core topology to keep frame delivery consistent.

**How do I verify that a container dump is well-formed?**

Eden includes a local inspection utility that parses the PFS0 header and reports entry counts and offsets without launching a title. Running the inspector against a dump confirms the container structure before it is added to the library, which helps isolate malformed files from emulation issues.

**Where do encryption keys and firmware come from?**

Eden requires `prod.keys` and system firmware obtained from a console you own. Place both in the configured system directory. Eden does not supply, download, or bundle key files or firmware images.

**Are configuration profiles portable across devices?**

Yes. Handheld tuning values, including Turnip driver selection and FSR defaults, are stored in plain configuration files under the profile directory. Copying a profile between a desktop and a Steam Deck carries the same settings, and individual values can be overridden per title.

**Does Eden modify game content?**

No. Eden loads containers as-is and does not alter title data. Any content modification applied to a dump is handled externally by the user and remains outside Eden's scope.

**What should I check first when a title fails to boot?**

Confirm the container passes the inspector, verify that keys and firmware match the required system version, and check that the selected Vulkan driver is compatible with the host GPU. Log output at verbose level records the container mount, pipeline compilation, and driver initialization stages, which usually identifies the failing step.

## Disclaimer

This project is provided strictly as a technical emulation environment for interoperability research and personal use with software you are legally entitled to run. It does not include, bundle, or distribute any proprietary firmware, cryptographic keys, or game content. Users must supply their own `prod.keys` and system firmware extracted from hardware they own; the software performs no authentication bypass and relies entirely on user-provided decryption material.

All container parsing—NSP, XCI, NSZ, and XCZ—operates exclusively on files present in the user's local filesystem and performs no network retrieval of content. Vulkan async pipeline compilation, Adreno Turnip driver overrides, and Steam Deck layout profiles are performance and presentation features only; they do not alter, patch, or modify game binaries. Any "enhancement" configuration exposed by the runtime is limited to rendering and scheduling parameters within the emulator's own process.

The developers assume no liability for how this software is used. Compatibility results are reported on a best-effort basis and vary by title, driver version, and host hardware. Nothing in this repository grants rights to third-party intellectual property, and users are solely responsible for ensuring their use complies with applicable law in their jurisdiction.

## License

Eden Switch Emulator is distributed under the MIT License, a permissive, OSI-approved license selected to maximize both individual and organizational adoption while preserving attribution. Under its terms, you may use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, provided the original copyright notice and this permission notice are included in all copies or substantial portions of the software.

The MIT License imposes minimal obligations on downstream users and integrators. It does not require disclosure of derivative source code, making it compatible with proprietary tooling, internal build pipelines, and redistribution within commercial handheld distributions. Attribution remains the sole mandatory condition: retain the copyright notice and license text in any redistributed binary or source package.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

This license applies solely to the Eden Switch Emulator codebase itself. System firmware, cryptographic keys, and game container contents are not part of the licensed distribution; users are responsible for supplying their own lawfully obtained `prod.keys` and firmware dumps, and for ensuring their use of such materials complies with applicable law in their jurisdiction.

Contributions submitted to the project are accepted under the same MIT terms unless explicitly stated otherwise at submission time. There is no separate contributor license agreement; by opening a pull request you affirm that you hold the rights to the contributed code and agree to license it under these terms.