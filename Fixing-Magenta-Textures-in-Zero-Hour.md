# Troubleshooting: Pink / Magenta Textures in Zero Hour

If you launch **Command & Conquer: Generals - Zero Hour** and observe that vehicles, buildings, terrain, foliage, or UI elements appear with solid **bright pink / magenta textures**, or if certain unit models and sounds are missing entirely, this guide explains why this happens and how to resolve it.

---

## 1. Symptoms & Log Output

### Visual Symptoms
- Vehicles (e.g. Humvees, Crusaders, Overlords, Technicals), buildings, and infantry render with solid **bright magenta / hot pink** colors instead of their normal camo or faction skins.
- Terrain, cliffs, and shroud areas appear as solid magenta or missing textures.
- Missing audio lines or speech for base game units.
- Base game works fine when launched separately, but Zero Hour has missing textures.

### Log Signatures (in terminal / logs)
When this issue occurs, the game log will typically contain hundreds of lines like:
```text
[ASSET_LOAD] Attempting to load shader (PIXEL): file='shaders\terrain.pso'
[ASSET_FAIL] File not found in VFS: normalized_path='shaders/terrain.pso'
[DEBUG] ERROR: Could not find shader file: 'shaders\terrain.pso'
[TEX_MISSING] Could not find texture 'atwall.tga'
[TEX_MISSING] Could not find texture 'avhummer.tga'
[TEX_MISSING] Could not find texture 'ntwalls01.tga'
```

> [!NOTE]
> In the SAGE / W3D engine, magenta `RGB(255, 0, 255)` is the legacy DirectX 8 fallback color rendered whenever a requested 3D model texture (`.tga` / `.dds`) or shader cannot be found in any mounted `.big` archive or directory.

---

## 2. Root Cause

**Command & Conquer: Generals - Zero Hour is an expansion pack, NOT a standalone full game.**

When EA released *Zero Hour*, they did not duplicate all the original textures, 3D models, audio, and terrain assets from the 2003 *Command & Conquer: Generals* base game. Instead:
- **Zero Hour archives** (`TexturesZH.big`, `INIZH.big`, `SpeechZH.big`, `AudioZH.big`, `Patch0ZH.big`, etc.) contain *only* the new units, generals, campaigns, and modified expansion assets.
- **Base game archives** (`Textures.big`, `Generals.big`, `Speech.big`, `Audio.big`, `Music.big`, `English.big`, etc.) contain all original unit textures, structures, terrain tilesets, shaders, and shared engine assets.

When GeneralsX runs Zero Hour, the engine searches for base game assets in three priority locations:
1. `$CNC_GENERALS_ZH_PATH` (or current Zero Hour directory)
2. `$CNC_GENERALS_ZH_PATH/ZH_Generals` (where Steam puts base assets in standalone ZH installs)
3. `$CNC_GENERALS_PATH` (or `../Generals/` relative to Zero Hour)

If the base game files are missing, placed in a non-standard folder (e.g. `~/GeneralsData` or custom paths) without setting the environment variables, or nested inside extra subdirectories, **the engine cannot mount `Textures.big` and `Generals.big`**, resulting in the magenta textures.

---

## 3. Solutions

### Solution A: Standard Directory Layout (Recommended for Linux & macOS)

The easiest and cleanest setup is placing both the base game and expansion side-by-side in your home directory under `~/GeneralsX/`:

```text
$HOME/GeneralsX/
├── Generals/             <-- Original Command & Conquer: Generals (Base Game)
│   ├── Generals.big
│   ├── Textures.big
│   ├── Audio.big
│   ├── Music.big
│   ├── Speech.big
│   ├── English.big (or Brazilian.big, German.big, etc.)
│   └── ...
└── GeneralsZH/           <-- Command & Conquer: Generals - Zero Hour (Expansion)
    ├── GeneralsXZH       (GeneralsX executable)
    ├── INIZH.big
    ├── TexturesZH.big
    ├── AudioZH.big
    ├── SpeechZH.big
    ├── EnglishZH.big
    ├── Patch0ZH.big
    └── ...
```

GeneralsX automatically searches `../Generals/` and `$HOME/GeneralsX/Generals` when launched from `GeneralsZH/`.

> [!IMPORTANT]
> Make sure files are directly inside `~/GeneralsX/Generals/` and `~/GeneralsX/GeneralsZH/`, **not** nested inside extra subfolders (e.g. `~/GeneralsX/Generals/Command and Conquer Generals/...`).

---

### Solution B: Steam Standalone Layout (`ZH_Generals/` Subdirectory)

If your Zero Hour installation came directly from Steam (where base assets are bundled inside a subfolder):

1. Inside your Zero Hour folder (`~/GeneralsX/GeneralsZH/`), ensure there is a subfolder named `ZH_Generals/`.
2. Place the base game `.big` archives (`Textures.big`, `Generals.big`, `Audio.big`, `Speech.big`, `Music.big`) inside that `ZH_Generals/` directory:

```text
$HOME/GeneralsX/GeneralsZH/
├── GeneralsXZH
├── TexturesZH.big
├── INIZH.big
└── ZH_Generals/
    ├── Generals.big
    ├── Textures.big
    ├── Audio.big
    ├── Music.big
    └── ...
```

GeneralsX automatically detects and mounts `ZH_Generals/` on launch.

---

### Solution C: Custom Paths via Environment Variables

If you keep your game files in a custom directory (e.g., on a secondary drive, mounted partition, or custom folder like `~/Games/` or `~/GeneralsData`):

Set the `CNC_GENERALS_PATH` and `CNC_GENERALS_ZH_PATH` variables before launching:

```bash
export CNC_GENERALS_ZH_PATH="/path/to/your/ZeroHour_folder"
export CNC_GENERALS_PATH="/path/to/your/Base_Generals_folder"

cd "$CNC_GENERALS_ZH_PATH"
./GeneralsXZH -win
```

You can add these exports permanently to your `~/.bashrc` or `~/.zshrc`.

---

### Solution D: Linux Flatpak

If you are running the Linux Flatpak package (`com.fbraz3.GeneralsXZH`):

1. **Default paths**: The Flatpak sandbox automatically accesses `$HOME/GeneralsX/GeneralsZH` and `$HOME/GeneralsX/Generals`. If your files are there, no extra flags are needed.
2. **Custom paths**: If your game data is stored in another directory, pass the paths via `--env`:

```bash
flatpak run --env=CNC_GENERALS_PATH="/path/to/Generals" \
            --env=CNC_GENERALS_ZH_PATH="/path/to/GeneralsZH" \
            com.fbraz3.GeneralsXZH -win
```

> [!TIP]
> If the path is outside your `$HOME` directory, make sure Flatpak has permission to read that filesystem path (e.g. using Flatseal or `flatpak override --filesystem=/path/to/games com.fbraz3.GeneralsXZH`).

---

### Solution E: macOS App Bundle

On macOS, you have two options:
1. Place assets in `$HOME/GeneralsX/GeneralsZH` and `$HOME/GeneralsX/Generals` (recommended).
2. Alternatively, you can place the game assets inside the application bundle itself at:
   `/Applications/GeneralsXZH.app/Contents/Resources/bin/`

---

## 4. Asset Verification Checklist

Ensure the following essential archives are present:

| File Name | Required By | Description | What happens if missing? |
| :--- | :--- | :--- | :--- |
| **`Textures.big`** | **Base Game** | All original unit, terrain, and building textures | **Bright magenta textures across the map** |
| **`Generals.big`** | **Base Game** | Base game 3D models (W3D), INI rules, shaders, maps | Missing terrain/shroud shader (`terrain.pso`), invisible units |
| **`Audio.big` & `Speech.big`** | **Base Game** | Original unit voice lines, weapon FX, alerts | Silent base units, missing SFX |
| **`Music.big`** | **Base Game** | Original soundtrack | No background music |
| **`TexturesZH.big`** | **Zero Hour** | Zero Hour expansion textures | Magenta expansion units/generals |
| **`INIZH.big`** | **Zero Hour** | Zero Hour core logic and balance data | Game fails to start |
| **`Patch0ZH.big`** | **Zero Hour** | Expansion 1.04 patches & assets | Version mismatch, missing balance fixes |

---

## 5. Summary of Related Issues & FAQ

- **Issue #203 / #205**: Confirmed that when assets are not installed via Steam's `ZH_Generals/` layout, Zero Hour requires explicit base game folder detection via `~/GeneralsX/Generals` or `CNC_GENERALS_PATH`.
- **Issue #219 / #220**: Confirmed that copying assets to arbitrary directories (like `$HOME/GeneralsData`) without setting `CNC_GENERALS_PATH` / `CNC_GENERALS_INSTALLPATH` causes `shaders\terrain.pso` and texture VFS lookup failures, turning terrain magenta.
- **Linux Case Sensitivity**: Linux file systems (`ext4`, `btrfs`, `zfs`) are case-sensitive. Verify archive extensions are not mixed (e.g., avoid `.BIG` vs `.big` inconsistencies).
- **Corrupted Archives**: Ensure `Textures.big` is ~380–400 MB and `Generals.big` is ~330–350 MB (not 0-byte or truncated).