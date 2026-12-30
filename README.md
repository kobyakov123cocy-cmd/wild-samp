# Wild SAMP

**Project Goal** — to create a full-featured, free, and publicly accessible mobile SAMP client (with PC support) delivering stable performance, high FPS, and stutter-free gameplay based on the open-source **reVC** (RenderWare) engine.

---

## What Has Been Done

* **Engine Core Porting:** Adapted and built the `reVC` codebase for both Android (ARM64) and Windows.
* **Migration to Native Mobile Cache (`astc.bpc` + `.btx`):**
  * Built a dedicated converter to transform standard PC game assets into a compressed ASTC format.
  * Textures are uploaded directly to GPU memory without CPU decompression, eliminating stutters, long loading times, and high RAM usage.
  * Implemented a software fallback (ASTC -> `RGBA8888` decompression) for PC GPUs and emulators lacking hardware `GL_KHR_texture_compression_astc_ldr` support.
* **GTA San Andreas 3D World Loading & Streaming:**
  * Implemented **RenderWare 3.6** geometry and material parsing (`RpGeometry`, prelight, dual UV channels).
  * Expanded engine pool limits to handle the full San Andreas map (`6000x6000`).
  * Added full support for **`COL2` / `COL3`** collision formats.
  * Fixed path normalization and filesystem handling on Android — the 3D world, textures, and collisions load stably without crashes.

---

## Project Structure

```text
Wild-SAMP/
├── src/                # Engine source code (Core, Renderer, Streaming, Collision, Audio)
│   ├── animation/      # Animation and skeleton system (IFP)
│   ├── collision/      # Collision loader and physics (COL1 / COL2 / COL3)
│   ├── core/           # Game loop, memory pools, filesystem (CFileMgr)
│   ├── entities/       # World entities, vehicles, peds, player
│   ├── renderer/       # World rendering, HUD, radar, CFont, CMessages
│   └── skel/           # Platform abstraction layer (SDL2, Android JNI, Win32)
├── vendor/             # Third-party libraries (librw, RakNet, stb_truetype, ImGui)
├── tools/              # Utilities for converting PC assets to astc.bpc and .btx
├── android/            # Gradle project and APK wrapper for Android Studio
└── CMakeLists.txt      # Unified CMake build configuration
```

---

## Game Cache Setup (Copyright Compliance)

> **Important:** The **Wild SAMP** repository does **not** store or distribute any original files, models, textures, or audio from Grand Theft Auto: San Andreas. To use this client, you must own a **legitimate licensed copy of GTA San Andreas** (for PC or Android).

### Converting the Cache to `astc.bpc` + `.btx`
1. Ensure you own a licensed copy of the game: the required game assets are sourced from an installed **PC version of GTA San Andreas** and converted into our optimized format.
2. Run the conversion tool located in the `tools/` directory, pointing it to your root PC GTA San Andreas installation folder.
3. Wait for the tool to pack the geometry into `astc.bpc` and compress the textures into `.btx`.
4. **For Android:** Copy the generated cache folder to your device at `/sdcard/WildSAMP/` (or `Android/data/<package_name>/files/`).
5. **For Windows:** Place the generated cache folder next to the `WildSAMP.exe` executable.

---

## Building from Source

### Requirements
* A compiler with **C++17** support (Clang / MSVC / GCC)
* **CMake** `3.18` or higher
* **Android NDK r25+** and Android SDK (for Android builds)
* **OpenGL / OpenGL ES 3.0+** and **SDL2**

### Building for Windows (PC)
```bash
git clone https://github.com<your-username>/Wild-SAMP.git
cd Wild-SAMP
mkdir build && cd build
cmake .. -G "Visual Studio 17 2022" -A x64
cmake --build . --config Release
```

### Building for Android (APK)
1. Open the `android/` directory in **Android Studio** (or build via Gradle in the terminal).
2. Ensure `local.properties` points to your valid `sdk.dir` and `ndk.dir` paths.
3. Build the release APK:
```bash
cd android
./gradlew assembleRelease
```
The compiled `.apk` will be located in `android/app/build/outputs/apk/release/`.

---

## Disclaimer

**Wild SAMP** is strictly a software engine and toolset created for educational and research purposes. This project is not affiliated with Rockstar Games or Take-Two Interactive and does not include any copyrighted game assets.
