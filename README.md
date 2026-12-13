# FE: Fortune’s Weave Recomp — local preparation tools

<a href="https://recomplauncher.com/game/fefw-recomp-2"><picture><source media="(prefers-color-scheme: dark)" srcset="https://recomplauncher.com/assets/press/launcher/badge-light.svg"><img alt="Get it on RecompLauncher" src="https://recomplauncher.com/assets/press/launcher/badge-dark.svg" height="48"></picture></a>

An experimental static recompilation project for Windows x64, using nxrecomp from [pokopia-recomp](https://github.com/drakolordx7/pokopia-recomp/tree/2c29515b23a6d78d967775fd7e9f24f50402cca7) and the complete runtime and shader tools from [Goldoire/fefw-recomp v0.1.5](https://github.com/Goldoire/fefw-recomp/tree/a538375a80070e8a6bf5476b03b3dd877a13ea9d). These tools translate and compile code and shaders locally from a folder supplied by the user.

**Credits:** [Goldoire](https://github.com/Goldoire/fefw-recomp) provides the current Fire Emblem runtime and graphics/shader implementation; [drakolordx7](https://github.com/drakolordx7/pokopia-recomp) provides the nxrecomp/Pokopia foundation, with additional Pokopia lineage from [featureJosh](https://github.com/featureJosh/pokopia-recomp). [Kompas9](https://github.com/Kompas9/Switch-Game-Patches) provides the referenced 60 FPS patch. [GregorioRuiz98](https://github.com/GregorioRuiz98/fefw-recomp) maintains this integration, its Win32 configurator and public packages. See the detailed credits below.

**This distribution includes tools, source code and patches. It does not include the game.** You need a lawfully obtained copy and the rights required for the copying, extraction, transformation and use you perform. Owning the game does not guarantee that every such activity is permitted in your jurisdiction. See [LEGAL.md](LEGAL.md).

This project is not affiliated with, sponsored by or approved by Nintendo, Intelligent Systems or any other rights holder. Fire Emblem and Nintendo are named to identify compatibility; their trademarks and other rights belong to their respective holders.

The game and setup tool use the project's original **Woven Shield** application icon. It contains no game artwork; its provenance and complete Windows resource source are included in the package.

**Android development:** the separate [Android diagnostics app](https://github.com/GregorioRuiz98/fefw-recomp/tree/codex/public-release/android) now integrates application services, Android focus events, clocks, coherent shared memory and read-only RomFS storage. **33 memory tests and 253 core tests pass**. A private six-module run completes SDK startup and reaches the game's actual `nnMain`, then stops at filesystem mounting. **The APK does not run the playable game yet**: selected-folder integration, saves, audio and game rendering remain pending. No game code or files are included; the Windows download below is separate.

## Mejoras recientes — preview.15 y preview.16

- **Lanzador ligero:** descarga de unos **5,15 MB** para Windows x64. La preparación del juego y sus dependencias ocupa espacio adicional; los requisitos siguen indicados abajo.
- **Selector de archivos del juego:** NSP, XCI, NSZ, XCZ, NUP, NX, ZIP o carpetas extraídas, con comprobación de la versión compatible. Los formatos cifrados necesitan tus propias claves.
- **Partidas de otra build:** importa una copia completa de cuentas, metadatos, autoguardados y capítulos. También localiza guardados en una ruta personalizada del `fefw.ini` anterior.
- **Respaldo antes de cambiar de partida:** conserva los guardados y el INI actuales, verifica la copia y activa la nueva ubicación al terminar. La instalación de origen sigue guardando por separado.
- **Rutas largas y Unicode:** correcciones para copiar partidas y respaldos en carpetas con rutas largas o caracteres como tildes.
- **Correcciones del motor incluidas en preview.15:** cola de preparación de texturas y acceso concurrente a la caché de shaders, con pruebas de regresión. La actualización de herramientas conserva el ejecutable local, los ajustes, las partidas y las cachés.

Preview.16 añade el selector de partidas sobre el runtime de preview.15; ese cambio no exige regenerar el juego ni sus shaders ya preparados. Sigue siendo una **preview**: no hay una medición que acredite una mejora de FPS, falta la prueba de estrés en la ciudad principal y la importación completa de contenedores cifrados reales continúa sin validar.

## How to play

1. **Your copy of the game:** title `04007EF01F8AE000` with update 131072. A `.nup` holding both (made with the [NUP tool](https://github.com/a55uka/nup)) needs no keys; NSP, XCI, NSZ and XCZ need your own `prod.keys` (and `title.keys` if they lack their tickets).
2. **The build tools, installed beforehand.** Setup installs nothing for you and needs no administrator rights; it stops at once and names the missing one:
   - [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with "Desktop development with C++" (MSVC x64 and a Windows SDK)
   - [LLVM](https://github.com/llvm/llvm-project/releases) (clang-cl)
   - [Python 3.12 or later](https://www.python.org/downloads/windows/), [Git](https://git-scm.com/download/win), [CMake](https://cmake.org/download/) and [Ninja](https://github.com/ninja-build/ninja/releases)
   - A GPU and driver with Vulkan 1.3, and a controller
3. **Set up once:** with [RecompLauncher](https://recomplauncher.com), pick your file and press Set Up; or use `fefw_setup.exe` below. The first preparation downloads its build dependencies into the `work` folder and takes 30–40 minutes or more.

## Download and open the setup tool

**[Download FEFW Recomp for Windows x64 — v0.1.0-preview.16](https://github.com/GregorioRuiz98/fefw-recomp/releases/download/v0.1.0-preview.16/FEFW-Recomp-Windows-x64-v0.1.0-preview.16.exe)** · [Release notes and downloads](https://github.com/GregorioRuiz98/fefw-recomp/releases/tag/v0.1.0-preview.16)

Download and run **FEFW-Recomp-Windows-x64-v0.1.0-preview.16.exe** from the release assets. This small launcher installs the reviewed setup, importer and sources in `%LOCALAPPDATA%/FEFW-Recomp`. It contains no game or commercial shaders. The ZIP remains available for a portable installation: extract the complete ZIP and open `fefw_setup.exe`.

1. Open **Browse → Import game file(s)** and select the base game together with its update, or choose **Browse → Choose extracted folder**.
2. Inputs: **NSP, XCI, NSZ, XCZ, NUP, NX and ZIP**, plus extracted folders containing `exefs` and `romfs`. ZIP archives must contain an extracted folder or supported container files. Only the supported title/build listed below is accepted; a file extension alone does not prove compatibility.
3. NSP/XCI/NSZ/XCZ require your own `prod.keys`; setup detects `%USERPROFILE%/.switch/prod.keys` or asks you to select it. An optional `title.keys` is read from the same folder. NUP/NX and extracted folders do not require keys. No keys are supplied or downloaded. Encrypted game-container end-to-end compatibility has not been validated with a real input in this release; missing-key handling is tested.
4. Import runs locally into a separate work folder, then setup verifies the title and supported build before preparing code and shaders. Imported files continue automatically to preparation and play. For an extracted folder, press **Save and play**.
5. Later starts reuse the generated executable and caches. Settings and saves remain in the installation; there is no first-run recompilation every time.

**A lightweight download is not a complete precompiled game.** The first preparation still requires Windows x64, Vulkan 1.3, the development tools listed below, disk space and an internet connection. It can take around 30–40 minutes or more depending on the PC and caches. The launcher prepares the shared .NET SDK locally when required; it does not silently install Visual C++ Build Tools or the Windows SDK. If a prerequisite is absent, Open log explains what must be installed.

The importer is an integration of [NxExtractor](https://github.com/siriusgoldsmith/NxExtractor/tree/9cd476ee21fcb5b9bc4f91c869a7363c52187238), using LibHac, ZstdSharp and NXFormat. Firmware patching and the converter GUI are not included. ZIP/NUP/NX import roundtrips use synthetic fixtures; original encrypted game containers are not represented as tested.

Preview.15 also fixes the update package allowlist so its stability document and importer files can be installed. When upgrading from preview.13 or earlier, download this release manually: the older updater cannot accept the new package layout. For an existing portable installation, extract the complete ZIP into the same folder after closing the game and setup; retain your existing saves, configuration and work folder. The single EXE uses its own stable AppData installation by default. The current public ZIP is tested through the actual standalone launcher, including preservation of game builds, saves and settings during installation and reinstallation. This does not certify compatibility with every future game/runtime version.

## Jugar si vienes de otra build

Este recorrido conserva la instalación anterior e importa una copia de su partida. Los pasos se refieren a **preview.16**. Los nombres entre paréntesis corresponden a la interfaz en inglés.

1. **Cierra el juego en ambas builds.** Conserva la carpeta anterior y una copia de sus guardados mientras compruebas la migración.
2. **Abre la versión nueva en su propia carpeta.** Descarga el ZIP desde [la release de preview.16](https://github.com/GregorioRuiz98/fefw-recomp/releases/tag/v0.1.0-preview.16), extráelo en una carpeta nueva y ejecuta `fefw_setup.exe`. Así mantienes la build anterior separada. El EXE ligero utiliza `%LOCALAPPDATA%/FEFW-Recomp`: si tu build anterior ya está instalada allí, abrir el EXE actualizará esa misma instalación. Puedes poner el configurador en español desde **Herramientas → Idioma del configurador** (*Tools → Interface language*).
3. **Importa primero tu partida.** En **Archivos del juego → Partidas guardadas → Importar partida de otra build** (*Game files → Saved games → Import save from another build*), selecciona la carpeta de la build anterior y confirma. El configurador consulta su `fefw.ini` para localizar `save_dir`. También puedes seleccionar directamente la carpeta completa de guardados, normalmente `save`. Incluye la carpeta `account`, los archivos de metadatos `.meta`, `Global` y los autoguardados/capítulos: seleccionar solo un archivo `Auto` no basta.
4. **Selecciona tu copia del juego.** En **Examinar** (*Browse*), elige la carpeta original extraída con `exefs` y `romfs`, o importa los archivos base y actualización compatibles. Si no recuerdas la carpeta original, consulta `[launcher] source_dir` en el `fefw.ini` de la build anterior. El ejecutable de esa build y su guardado no sustituyen los archivos originales del juego. Los contenedores cifrados requieren tus propias claves; no se proporcionan ni descargan.
5. **Prepara y juega.** Elige el idioma del juego y los ajustes, y pulsa **Guardar y jugar** (*Save and play*). Si acabas de importar contenedores del juego, la preparación y el arranque continúan automáticamente. En una instalación nueva se necesitan las herramientas de desarrollo de [Requirements](#requirements) y la primera preparación puede tardar 30–40 minutos o más. **Ver registro** (*Open log*) muestra el trabajo realizado. Después continúa desde el guardado importado en el menú del juego.
6. **Comprueba tu progreso.** Usa **Abrir carpeta de la partida activa** (*Open active saved-game folder*) para localizar la copia que está utilizando esta instalación. Los avances nuevos se guardarán en esa copia. La partida de la build anterior conserva su propio progreso; ambas builds no se sincronizan automáticamente.

La importación guarda la copia activa bajo `save-imports` y el respaldo de los datos anteriores de destino bajo `save-backups`. La ubicación activa se registra en `[fs] save_dir` del INI de la instalación nueva. Se han comprobado copias completas, metadatos, respaldos, fallos de escritura y conservación de originales; esto no garantiza compatibilidad con cualquier versión futura del juego o del runtime.

### Actualizar una build que ya usas en la misma carpeta

Si quieres actualizar esa instalación, cierra el juego y el configurador y extrae el **ZIP completo** en su misma carpeta. Conserva `work`, las carpetas de partidas y cachés, `fefw.ini` y `controls.ini`. La actualización de herramientas mantiene esos datos: no necesitas volver a importar una partida que ya está activa allí. Las versiones **preview.13 y anteriores** requieren esta actualización manual porque su actualizador rechaza la estructura nueva del paquete.

Desde preview.15, el selector de preview.16 reutiliza el runtime y la caché existentes. Si vienes de un runtime anterior, puede ser necesaria una preparación local al cambiar de motor. Una instalación en una carpeta nueva también necesita preparar sus recursos; importar la partida solo traslada los guardados.

### Dudas al migrar

| Lo que ocurre | Qué hacer |
| --- | --- |
| El configurador indica que la partida está incompleta. | Selecciona la carpeta de la build anterior o el conjunto completo de guardados, incluidos los metadatos de cuenta y `Global`. Un `Auto` suelto no contiene todo lo necesario. |
| El INI anterior apunta a una carpeta que has movido. | Selecciona directamente la carpeta completa de guardados en su ubicación actual. |
| Quieres recuperar la partida que tenía la instalación de destino antes de importar. | Usa el mismo selector para importar `save-backups/<respaldo>/save`. Esa carpeta existe si había una carpeta de guardados anterior; el respaldo también conserva su INI. |
| Al abrir el lanzador aparecen otros ajustes o una partida distinta. | Abre el `fefw_setup.exe` de la carpeta que quieres usar. El EXE ligero abre su instalación de AppData; una instalación ZIP tiene su propia carpeta. Comprueba la ubicación con **Abrir carpeta de la partida activa**. |
| La copia está importada, pero el juego no muestra el progreso esperado. | Comprueba la carpeta activa y el guardado elegido dentro del juego. Conserva la build anterior y el respaldo para comparar; las pruebas de copia no acreditan compatibilidad con todos los cambios futuros del juego. |

## Graphics runtime replacement

### Windows stability follow-up (preview.14 source)

The startup check now rejects missing, empty, very short or unreadable required startup resources before entering the game, including when setup is skipped. An incomplete RomFS copy could previously close the process with an access violation instead of explaining which file was missing. This is a limited startup check, not a complete integrity scan of the game.

Fresh preparation can also recover when the original Goldoire repository is unavailable. It tries [metrist38's mirror](https://github.com/metrist38/fefw-recomp) and [may22es's mirror](https://github.com/may22es/fefw-recomp), requires the same original commit `a538375a80070e8a6bf5476b03b3dd877a13ea9d`, and installs the checkout only after verification. Existing checkouts are preserved. The mirrors do not change the runtime's authorship or attribution.

These fixes do not establish full-game stability or resolve every crash report. For an unexpected closure, preserve `fefw.log` and `fefw_crash.txt` before launching again, and report the tools version, GPU/driver, selected options and exact scene. Review logs for personal paths before sharing them. See [PC stability notes](project/PC-STABILITY.md).

Preview.10 uses Goldoire’s complete v0.1.5 graphics and memory implementation, matching ASTC/BC7 converter, shader extractor and shader translator. The standalone configurator, controller-only gameplay, reconnection support and local settings workflow remain ours. This replaces the earlier collection of individual graphics patches.

**Preview.11 fixes the crash before the opening battle cinematic when starting a new game.** The host AV1 decoder now receives CPU-backed frames, and the player allocates all four buffers before registering them. Existing installations rebuild the local executable once; the shader cache and saves are reused.

Switching from the earlier graphics runtime to the Goldoire v0.1.5 runtime requires a local rebuild and a new shader cache. Preparation writes it to `shader_cache/goldoire-v015`; the older cache is preserved. The first run can still pause while textures and driver pipelines are prepared. Full-game rendering compatibility has not been established by this project. See [integration details](project/UPSTREAM-INTEGRATION.md).

## Package contents

- A standalone Win32 setup tool and its corresponding source code.
- Title configuration, preparation scripts and a patch for a pinned revision of the open-source engine.
- Original synthetic tests, publication checks and license notices.

The package does not distribute ROMs, keys, firmware, proprietary SDKs, game updates, audiovisual assets, commercial shaders, generated game C++ or the recompiled game executable. It provides no game download links or instructions for circumventing technical protection measures. The tools import supported user-supplied files or accept an extracted folder, and download only the declared development dependencies.

## Status

Preview.11 retains the complete Goldoire v0.1.5 runtime and matching shader tools introduced in preview.10, and adds its required movie-player hooks. The private local build has loaded an existing save and reached the prologue scene with readable dialogue. Automated checks also verify movie-player buffer selection/count and hook generation for fresh and resumed local builds, alongside the existing configuration, controller, audio, memory and filesystem checks.

CUDA reconstruction kernels found in the dump are handled by the runtime’s native reconstruction path. They are not required Vulkan shader programs. The cache preparation verifies all 11,977 NVN shaders separately and records its upstream source revision before allowing setup to finish.

**Reported save-reset issue:** deleting data through title screen → Extras → Delete save data may leave **Continue** visible; selecting it has been reported to close the game. The examined local crash log stopped in texture untiling during scene loading; preview.9 included a local unreadable-source upload guard; preview.10 replaces that renderer with the upstream implementation. The title-menu state is still being investigated. If the stale option appears after deletion, close and reopen the game before proceeding. Do not use this release as evidence that the menu issue is fixed.

These checks do not establish complete playability or equivalence with the console. Combat, saving/loading, extended stability and physical controller reconnection during gameplay remain outstanding. A USB DualShock 4 has been detected and its live axes read by the standalone configurator; automated virtual-device tests cover button input and reconnection. REV16 audio is experimental. Low internal resolution, reported text errors and flicker in other gameplay sequences remain under investigation. The memory and reconstruction changes are not a claim that all rendering issues are resolved.

## Requirements

- Windows x64 and a GPU/driver supporting Vulkan 1.3.
- Python 3.12 or later, Git, CMake, Ninja and LLVM with clang-cl.
- Visual C++ Build Tools and the Windows SDK installed beforehand.
- A connection for preparing dependencies and space for generated code, objects and caches.
- A controller recognized by Windows and SDL.
- A supported user-supplied game container, or a compatible extracted folder containing `exefs` and `romfs`. Encrypted containers require user-supplied keys.

If .NET SDK 10 is unavailable, version 10.0.403 is prepared locally and its SHA-512 is verified. No services are installed and the permanent PATH is not changed. Initial preparation can take a considerable amount of time.

The supported Title ID is `04007EF01F8AE000`, with main Build ID `DB93B0125F4850601D61C3EDDE012F8EB2ECFE77`. Fingerprints are recorded in `project/supported-build.json`; a folder name alone does not establish compatibility. An update-only folder may require base-game resources, which these tools do not download.

## Using the setup ZIP

1. Extract the release into a local folder.
2. Open `fefw_setup.exe` and select the folder containing `exefs` and `romfs`, or its parent folder containing supported updates.
3. Choose the game language, display mode, frame-rate target, game output, internal scale and 3D reconstruction. Only languages found in your copy are offered.
4. Allow preparation to finish, then use **Save and play**. You can cancel and resume; **Open log** opens `preparation.log` for details.

If preview.3 stopped while building `libvpx` in a folder containing spaces, close setup and extract the current release into the same package folder. Keep the existing `work` folder, reopen setup and retry **Save and play**. The corrected dependency build uses relative source paths; the original game folder can stay where it is. Preparation resumes, but a first installation still needs to compile the game and shaders.

**Skip setup on startup** allows subsequent launches through `fefw.exe`. The setup tool remains available and opens again if required resources are missing. Existing controller mappings and local saves in `save` are preserved.

Setup uses a dark sidebar inspired by Goldoire's launcher, with **Game files**, **Picture**, **Performance**, **Window**, **Controllers**, **Audio**, **Startup**, **Updates** and **Tools** sections. The window can be resized; smaller windows scroll the settings while keeping Save and Save and play visible. Use **Ctrl+Tab** or **Ctrl+Shift+Tab** to switch sections. Hover over the game-folder field to read its full path. **Use recommended graphics** selects windowed 1280 × 720, TAAU, vertical synchronization and the original frame limit; these choices take effect only when saved. Stopping an active preparation asks for confirmation and keeps completed build work for the next attempt.

**Window resolution** controls presentation size. **Game output (WxH)** changes the engine's output independently; enter even dimensions from 640x360 to 3840x2160, or keep **Original game output**. **Internal scale per dimension** controls the 3D resolution before TAAU: 50% of 1920x1080 is 960x540. Above 1440p output, the runtime caps internal rendering to half the output per dimension to stay within the title's existing render-target pool. Larger settings require more GPU memory. These options need a restart.

**Borderless** uses the desktop; **Fullscreen (exclusive)** requests the runtime's SDL fullscreen mode and may fall back to borderless if unavailable. The initial configuration enables vertical synchronization. See the [controller guide](project/CONTROLES-MANDO.md).

**3D reconstruction → Temporal anti-aliasing (TAAU)** combines successive 3D frames using the game's motion and depth data, before the UI is composed. **Bilinear** provides a comparison with temporal history disabled. Save and restart the game after changing it. This is a built-in host upscaler, not NVIDIA DLSS. It does not increase the game's original rendering resolution or promise higher FPS.

The runtime searches for controllers at startup and checks again every second. To recover a DualShock 4 or another device, use **F1 → Settings → Controls → Gamepad → Rescan controllers**. Gameplay requires a controller. Keyboard and mouse are used only for the setup tool, host settings and shortcuts; they do not send game actions, even with old bindings in `controls.ini`. Close F1 to return controller input to the game.

**Preview.12: PlayStation button symbols.** With **F1 → Settings → Controls → Button prompts → Auto**, DualShock 4 and DualSense use Cross/Circle/Square/Triangle, L1/R1 and L2/R2 in the game's font-based prompts. Symbols follow **Gamepad → Buttons by label / Buttons by position** and custom remaps. You can explicitly choose PlayStation, Xbox or the original Switch glyphs. The game fonts are read and patched locally in memory; they are not distributed or modified on disk.

The footer shows whether there are **Unsaved changes**. **Revert** restores the form without changing saved settings. Picture shows the resulting 3D input and output dimensions for a custom resolution; Performance explains the selected target. Pending changes survive section switches. Closing with unsaved changes asks whether to discard them.

## Controller testing, audio and portable preferences

Open **Controllers** to select a connected device, rescan and see raw stick, trigger and button readings. Detection refreshes every second while setup is open. Both stick deadzones can be adjusted independently from 0% to 50%. **Save controller profile** stores the two values for the selected SDL hardware GUID; **Load controller profile** recalls them as pending changes. Press **Save** to use them in the game. Identical controller models can share a GUID and therefore a profile. Profiles do not automatically change the active controller or bindings during gameplay.

**Audio** provides master volume from 0% to 100% and **Mute when the game loses focus**. Save and restart the game to apply these choices. The existing audio device, bindings and unrelated runtime options are preserved.

**Picture → Graphics preset** offers Performance (1280x720 output, 50% internal scale), Balanced (1920x1080, 66.67%) and Quality (2560x1440, 100%). All three use TAAU, VSync and original frame timing. The nearby summary shows the resulting internal resolution. These are starting points; Quality can cost substantially more GPU time and memory. They are not benchmarked FPS guarantees.

In **Tools**, choose **English** or **Español** for setup independently of the game language. **Export settings** writes a versioned INI profile with graphics, audio, deadzones and launcher preferences. **Import settings** validates it and leaves changes pending for review. Neither operation includes game-folder locations, game language, saves or controller bindings. **Reset section** resets the current section only; **Revert** restores the whole unsaved form.

**Export diagnostics** creates a small INI report containing tool version, readiness flags, graphics choices, RAM size, controller count and a display hardware ID when available. It does not collect logs, screenshots, game files, saves, personal paths or controller serial numbers. Review the report before sharing it. Nothing is uploaded automatically.

**Game files → Preparation stages** distinguishes completed or reused stages, the current stage and remaining stages. The indicator describes work stages, not elapsed-time percentage. An interrupted attempt reuses completed work after validation; first preparation can still take around 30–40 minutes.

## Frame-rate targets

In **Performance → Frame-rate target**, choose **Original (30 / 60 FPS)**, **60 FPS** or **120 FPS**, then save and restart. Original is the default. Higher targets are experimental; they do not guarantee sustained performance or correct behavior throughout the game.

The 60 FPS option retains both checked changes from [Kompas9's patch](https://github.com/Kompas9/Switch-Game-Patches/tree/9e553571c986fbd45ef55202cb8ec0e1179a3db9/games/Fire-Emblem-Fortunes-Weave). The 120 FPS option adapts Goldoire's native hooks: gameplay target 120, display interval accounting at 120 Hz, menus retaining their target of 60, and correction of accumulated timing error when actual frame times vary. Movies retain their encoded frame rate. Hook instructions and the supported Build ID are checked before enabling the feature.

The host limiter respects both the selected ceiling and the game's current presentation interval. `fps60` and `fps120` in `[mods]` are mutually exclusive. The options affect the private mapped image and native hooks, preserving the original game folder. An INI change alone cannot add these features to an older executable.

## Project updates

Open **Updates → Check now** to read the changes in a newer compatible package. **Install update and restart setup** closes setup, downloads only from this repository's release assets, checks GitHub's SHA256 digest and the package's file manifest, and applies the tools update with rollback. Save pending settings and close the game first. **Check for updates when setup opens** is optional and off by default; it checks without installing automatically.

Updates preserve the local game executable, game files, INIs, saves, shader caches and build workspace. Backups remain under `work/updates/`. A new runtime can require a local rebuild: the reopened setup detects that and resumes preparation when you save. Interrupted setup reuses completed translation/build work. Network or verification failures leave the existing installation available.

For older packages without the updater, close the game, extract the entire new ZIP into the same folder and open `fefw_setup.exe`. No commercial game data is included in either update method.

When RecompLauncher starts setup (`RECOMPLAUNCHER=1`), the update check and installer are off: the launcher installs each release itself.

## Building the setup tool from source

Building the standalone setup tool does not require game files. From the repository root, in PowerShell:

```powershell
. .\project\tools\Initialize-BuildEnv.ps1
cmake -S project -B work/setup -G Ninja -DCMAKE_C_COMPILER=clang-cl -DCMAKE_CXX_COMPILER=clang-cl -DCMAKE_BUILD_TYPE=Release -DFEFW_BUILD_GAME=OFF
cmake --build work/setup --target fefw_setup fefw_config_tests fefw_mods_tests --parallel 1
ctest --test-dir work/setup --output-on-failure
Copy-Item work/setup/fefw_setup.exe ./fefw_setup.exe
.\fefw_setup.exe
```

Continue to the next step only after the previous one succeeds. Sources and resources are in `project/src/`, and the build is defined in `project/CMakeLists.txt`. The standalone setup tool links the same pinned SDL controller library as the game, built from verified sources. It does not link the game runtime or translated game code. An internet connection or the cached SDL archive is needed for the first build.

The game executable and its caches are generated later on your own machine. Do not attach them to issues, repositories, releases or CI artifacts.

## Licenses, credits and contributions

### Main contributors and upstream projects

| Contributor / project | Contribution used here |
| --- | --- |
| [Goldoire / fefw-recomp](https://github.com/Goldoire/fefw-recomp/tree/a538375a80070e8a6bf5476b03b3dd877a13ea9d) | The complete v0.1.5 runtime, Vulkan renderer, memory-pool implementation, texture converter and shader extraction/translation tools. Also the built-in temporal reconstruction, movie-player and FPS-hook work, font-based controller symbols, and launcher design that informed this configurator. Original code and notices are retained. |
| [drakolordx7 / nxrecomp](https://github.com/drakolordx7/nxrecomp) and [pokopia-recomp](https://github.com/drakolordx7/pokopia-recomp/tree/2c29515b23a6d78d967775fd7e9f24f50402cca7) | The static recompiler, original runtime/tooling foundation and pinned base used for local translation. |
| [featureJosh / pokopia-recomp](https://github.com/featureJosh/pokopia-recomp) | Additional Pokopia runtime, tools and launcher lineage acknowledged by Goldoire's upstream project. |
| [Kompas9 / Switch-Game-Patches](https://github.com/Kompas9/Switch-Game-Patches/tree/9e553571c986fbd45ef55202cb8ec0e1179a3db9/games/Fire-Emblem-Fortunes-Weave) | The checked 60 FPS patch locations and findings used by this integration. The upstream runtime also acknowledges Kompas9's ultrawide patch. |
| [GregorioRuiz98 / this repository](https://github.com/GregorioRuiz98/fefw-recomp) | Title/build validation, local preparation and packaging, the standalone Win32 configurator, controller-only policy and discovery adaptations, settings/update workflow, integration fixes and verification. |

### Dependencies and inherited work

The recompiler and runtime also incorporate or acknowledge work from **BelmanteGu / SuperMarioWonderRecomp**, **smo-recomp**, **ScarletNX**, **ssbu-recomp**, **seedds / nxnative**, **Ryujinx / Ryubing**, **Mesa NAK**, **yuzu / Eden**, **libnx** and **LLVM libc++abi**. Their original attribution and license scope remain in the upstream notices.

Thanks to the maintainers of **SDL**, **Vulkan-Headers**, **volk**, **VulkanMemoryAllocator**, **Dear ImGui**, **Zstandard**, **dav1d**, **libvpx**, **ARM astc-encoder**, **bc7enc_rdo**, **ISPC** and **DejaVu fonts**. The current graphics runtime also carries notices for the AMD and NVIDIA open-source headers or components it uses. This list describes the build's dependency lineage; the standalone setup executable links only its declared subset.

Full component notices, license texts and pinned source references are in [THIRD_PARTY_NOTICES.md](https://github.com/GregorioRuiz98/fefw-recomp/blob/codex/public-release/THIRD_PARTY_NOTICES.md), [NOTICE.md](https://github.com/GregorioRuiz98/fefw-recomp/blob/codex/public-release/NOTICE.md) and [project/licenses](https://github.com/GregorioRuiz98/fefw-recomp/tree/codex/public-release/project/licenses). Current runtime notices are preserved separately from the earlier Pokopia notices.

### Development assistance and original icon

OpenAI Codex assisted with implementation, investigation, documentation and verification in this integration. The **Woven Shield** application icon was generated with OpenAI's image generation tool without game files or reference artwork. Its complete exported source and provenance are in [fefw_icon.json](https://github.com/GregorioRuiz98/fefw-recomp/blob/codex/public-release/project/src/fefw_icon.json) and [APP-ICON.md](https://github.com/GregorioRuiz98/fefw-recomp/blob/codex/public-release/project/src/APP-ICON.md).

The base project’s [GNU GPL v3](LICENSE) and each file’s license notices are retained, including the later-version option where applicable. Third-party components retain their licenses: see [provenance](NOTICE.md) and [attributions](THIRD_PARTY_NOTICES.md). These licenses cover the identified software and do not grant rights to the game.

When reporting an issue, describe the behavior, system, GPU and revision without attaching game material. Remove personal paths, identifiers and credentials from shared messages. See [CONTRIBUTING.md](CONTRIBUTING.md).

The repository contains source files only, with a manifest and an auditor for files and Git history. The release ZIP adds the standalone setup binary alongside its corresponding source. See [publication instructions](GITHUB-PUBLISH.md). These checks reduce the risk of accidental disclosure; they do not certify the legality of every use or replace legal advice.
