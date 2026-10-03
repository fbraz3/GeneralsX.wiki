# How to Install & Play the Shockwave Mod

**Shockwave** is one of the most popular and polished mods for *Command & Conquer: Generals – Zero Hour*. It enhances the game with new units, upgraded visuals, and three brand-new playable factions:
- **USA Armor General** (General Alexis Alexander / Ironside)
- **GLA Salvage General** (General Mohmar Deathstrike)
- **China Special Weapons General** (General Leang)

This guide explains how to extract, install, and run Shockwave 1.201 with **GeneralsX** on Linux and macOS.

---

## 1. Downloading and Extracting Shockwave 1.201

The official release from ModDB comes as a Windows installer executable: `ShockWaveV1201.exe`.

> [!NOTE]
> The installer is packaged using **Clickteam Install Creator**. You do not need a Windows machine or a full Wine prefix to extract it.

### Extracting on macOS & Linux

You can extract the contents using [cicdec](https://github.com/Bioruebe/cicdec) (a cross-platform open-source Clickteam unpacker that runs on `.NET`):

```bash
# 1. Clone cicdec
git clone https://github.com/Bioruebe/cicdec.git /tmp/cicdec-src

# 2. Build with dotnet
dotnet build /tmp/cicdec-src/cicdec/cicdec.csproj

# 3. Extract the Shockwave installer into a folder
dotnet /tmp/cicdec-src/cicdec/bin/Debug/net*/cicdec.dll path/to/ShockWaveV1201.exe ./ShockwaveExtracted/
```

Alternatively, on Linux, you can run the installer through Wine to unpack it into a temporary prefix directory.

Inside the extracted folder, you will find:
- Several `!Shw_*.gib` archive files (such as `!Shw_ini.gib`, `!Shw_scripts.gib`, `!Shw_maps.gib`)
- `Data/Movies/`
- `Install_Final_shw.bmp`

---

## 2. Understanding the File Structure & Activation

Shockwave uses `.gib` extensions so its Windows launcher can toggle the mod on and off by renaming files:
1. All `!Shw_*.gib` files are renamed to `!Shw_*.big`.
2. `Install_Final_shw.bmp` becomes `Install_Final.bmp`.
3. In stock Zero Hour, `Data/Scripts/SkirmishScripts.scb` is a loose file that ships with the base game. Shockwave bundles its own updated `SkirmishScripts.scb` (with AI scripts for the new generals) inside `!Shw_scripts.big`.

> [!TIP]
> **GeneralsX Engine Update:** GeneralsX automatically gives precedence to mod archives (`!*.big`) over stock loose files in `Data/Scripts/`, so the new generals' Skirmish AI works out of the box! On older builds, if the new AI sits idle, rename `Data/Scripts/SkirmishScripts.scb` to `SkirmishScripts.bcs` in your game data directory.

---

## 3. Installation Guide

### macOS

1. Navigate to your Zero Hour game data folder (typically `~/GeneralsX/GeneralsMD` or `~/Library/Application Support/GeneralsX/GeneralsZH/`).
2. Copy the extracted files into this directory.
3. Rename all `!Shw_*.gib` files to `!Shw_*.big`:
   ```bash
   for f in !Shw*.gib; do mv "$f" "${f%.gib}.big"; done
   ```
4. Launch Zero Hour normally via GeneralsX!

#### Automated Toggle Script (macOS)
Community member **[@homezxc](https://github.com/homezxc)** shared a handy launch script in [Discussion #207](https://github.com/fbraz3/GeneralsX/discussions/207) that activates Shockwave when launched and automatically restores the vanilla Zero Hour files upon exiting:

```bash
#!/bin/bash
# Launch ShockWave using the standard GeneralsX Zero Hour app.
# Contributed by @homezxc (https://github.com/fbraz3/GeneralsX/discussions/207)

set -u

GAME_DIR="$(cd "$(dirname "$0")" && pwd)"
APP_LAUNCHER="${SHOCKWAVE_APP_LAUNCHER:-/Applications/GeneralsXZH.app/Contents/MacOS/run.sh}"
LOCK_DIR="${GAME_DIR}/.generalsx-mod.lock"
activated=0

SHOCKWAVE_ARCHIVES=(
  "!0Shwpatch"
  "!Shw_Challenge"
  "!Shw_ini"
  "!Shw_maps"
  "!Shw_scripts"
  "!Shw_wnd"
  "!Shw2DArt"
  "!ShwAudio"
  "!ShwTextures"
  "!ShwVoice"
  "!ShwW3D"
)

STOCK_SCRIPTS=(
  "Data/Scripts/MultiplayerScripts.scb"
  "Data/Scripts/Scripts.ini"
  "Data/Scripts/SkirmishScripts.scb"
)

fail() {
  echo "ShockWave launcher: $*" >&2
  exit 1
}

restore() {
  local archive script

  if [[ "$activated" -eq 1 ]]; then
    if [[ -e "Install_Final.bmp" && ! -e "Install_Final_shw.bmp" ]]; then
      mv "Install_Final.bmp" "Install_Final_shw.bmp"
    fi
    if [[ -e "Install_Final.pmb" && ! -e "Install_Final.bmp" ]]; then
      mv "Install_Final.pmb" "Install_Final.bmp"
    fi

    for script in "${STOCK_SCRIPTS[@]}"; do
      if [[ -e "${script}.bcs" && ! -e "$script" ]]; then
        mv "${script}.bcs" "$script"
      fi
    done

    for archive in "${SHOCKWAVE_ARCHIVES[@]}"; do
      if [[ -e "${archive}.big" && ! -e "${archive}.gib" ]]; then
        mv "${archive}.big" "${archive}.gib"
      fi
    done
  fi

  rmdir "$LOCK_DIR" 2>/dev/null || true
}

trap restore EXIT HUP INT TERM

[[ -x "$APP_LAUNCHER" ]] || fail "GeneralsX app was not found at $APP_LAUNCHER"
cd "$GAME_DIR" || fail "could not enter the game folder"

if ! mkdir "$LOCK_DIR" 2>/dev/null; then
  fail "another mod launch is active, or a previous launch did not finish."
fi

# Activate Shockwave
activated=1
for archive in "${SHOCKWAVE_ARCHIVES[@]}"; do
  [[ -e "${archive}.gib" ]] && mv "${archive}.gib" "${archive}.big"
done

for script in "${STOCK_SCRIPTS[@]}"; do
  [[ -e "$script" ]] && mv "$script" "${script}.bcs"
done

[[ -e "Install_Final.bmp" ]] && mv "Install_Final.bmp" "Install_Final.pmb"
[[ -e "Install_Final_shw.bmp" ]] && mv "Install_Final_shw.bmp" "Install_Final.bmp"

echo "Starting ShockWave. Zero Hour files will be restored when the game exits."
"$APP_LAUNCHER"
exit_code=$?
exit "$exit_code"
```

Save this script as `Launch ShockWave.command` inside your Zero Hour game folder and make it executable:
```bash
chmod +x "Launch ShockWave.command"
```

---

### Linux (Flatpak & Native)

As discussed by **[@msmirnoff](https://github.com/msmirnoff)** and **[@mbmartinuzzo86](https://github.com/mbmartinuzzo86)** in [Discussion #306](https://github.com/fbraz3/GeneralsX/discussions/306):

1. Locate your Flatpak user data directory:
   ```bash
   cd ~/.var/app/org.generalsx.GeneralsZH/data/
   # or ~/.local/share/GeneralsX/GeneralsZH/
   ```
2. Copy the extracted Shockwave files into this folder.
3. Rename `.gib` files to `.big`:
   ```bash
   for f in !Shw*.gib; do mv "$f" "${f%.gib}.big"; done
   ```
4. If you have custom movie cutscenes from Shockwave, ensure they are placed in `Data/Movies/`.
5. Launch GeneralsX Zero Hour via Flatpak:
   ```bash
   flatpak run org.generalsx.GeneralsZH
   ```

---

## 4. Troubleshooting & Notes

- **Skirmish AI Not Building / Inactive**:
  Ensure you are using a GeneralsX build containing PR #352. If using an older release, check that `Data/Scripts/SkirmishScripts.scb` in your game data directory is renamed to `.bcs` so the mod's script file in `!Shw_scripts.big` is loaded.
- **Returning to Vanilla Zero Hour**:
  Rename all `!Shw_*.big` files back to `.gib` (or use the toggle script above).
