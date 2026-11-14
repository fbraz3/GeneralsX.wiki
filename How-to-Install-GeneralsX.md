## Prerequisites

1. You must own a legitimate copy of the game. We build and test against the [Steam version](https://store.steampowered.com/app/2732960/Command__Conquer_Generals_Zero_Hour/). Other retail releases may work, but are not officially supported.

   > **On macOS or Linux?** This title is Windows-only on Steam. On macOS, Steam usually does not show an install option. On Linux, installation may be available via Steam Play/Proton depending on your configuration. See [Getting the Game Files](Getting-the-Game-Files) for all supported ways to obtain game files.

2. Copy the game data from your existing installation (for example, from `C:\Program Files (x86)\Steam\steamapps\common\Command & Conquer Generals - Zero Hour`) to a local folder on your Linux or macOS system. A recommended layout is:
   - `$HOME/GeneralsX/Generals` for Command & Conquer: Generals
   - `$HOME/GeneralsX/GeneralsZH` for Command & Conquer: Generals - Zero Hour

## Linux

1. Install Flatpak for your distribution by following the official setup guide:

   https://flatpak.org/setup/

   Each Linux distribution packages Flatpak differently, so rely on the upstream instructions for installing the Flatpak tool itself.

2. Download the Linux Flatpak release asset (`Linux-GeneralsXZH.flatpak` for Zero Hour, `Linux-GeneralsX.flatpak` for the base game).

3. Install the Flatpak bundle:

   ```bash
   flatpak --user install -y ./Linux-GeneralsXZH.flatpak
   ```

   For the base game, install `./Linux-GeneralsX.flatpak`.

4. Launch the game with Flatpak:

   ```bash
   flatpak run com.fbraz3.GeneralsXZH
   ```

   For the base game:

   ```bash
   flatpak run com.fbraz3.GeneralsX
   ```

5. The Flatpak package auto-detects game data in the following default locations:
   - `$HOME/GeneralsX/GeneralsZH`
   - `$HOME/GeneralsX/Generals`

   If your assets are stored elsewhere, pass the path explicitly when launching:

   ```bash
   flatpak run --env=CNC_GENERALS_INSTALLPATH=/path/to/your/game-data com.fbraz3.GeneralsXZH -win
   ```

   The same `CNC_GENERALS_INSTALLPATH` override works for the base game package.

6. The Flatpak bundle ships the required userspace runtime libraries (DXVK, SDL3, SDL3_image, OpenAL, FFmpeg, and related dependencies). You do not need to install those libraries manually on the host.

> **GPU Driver note**: Vulkan support must be provided by your host GPU driver. For AMD/Intel use Mesa 21+. For NVIDIA GPUs, ensure you are using the official proprietary driver.
>
> [!IMPORTANT]
> **NVIDIA GPU Users (Flatpak)**:
> Flatpak requires a driver extension matching the exact version of your host NVIDIA kernel driver (`org.freedesktop.Platform.GL.nvidia-<driver-version>`).
> When sideloading or installing standalone `.flatpak` bundles, Flatpak may not automatically download this driver extension. If the game crashes or exits immediately upon startup, update Flatpak to pull the matching extension:
> ```bash
> flatpak update
> ```
> If your system is running a bleeding-edge or beta driver (common on rolling distributions like Arch Linux) and Flatpak does not install it automatically, query your driver version and install the extension manually:
> ```bash
> flatpak install org.freedesktop.Platform.GL.nvidia-$(nvidia-smi --query-gpu=driver_version --format=csv,noheader | tr . -)
> ```

## macOS

1. Download the macOS release asset (`macOS-GeneralsXZH.tar.zip` for Zero Hour, `macOS-GeneralsX.tar.zip` for the base game).
2. Extract the archive and copy the app bundle into your `Applications` folder.
3. Make sure your game assets are placed in the following locations:
   - `$HOME/GeneralsX/Generals` for Generals
   - `$HOME/GeneralsX/GeneralsZH` for Zero Hour
4. Because the app is not code-signed, macOS Gatekeeper will initially block it. After the first launch attempt, go to **System Settings -> Privacy & Security** and allow the application to run.

## Windows

1. Download the Windows release asset (`Windows-GeneralsXZH.zip` for Zero Hour, `Windows-GeneralsX.zip` for the base game).
2. Extract the archive contents directly into your existing licensed game installation directory (e.g. Steam or EA App install directory).
3. Keep the original installation's `binkw32.dll` and `mss32.dll`.
4. Launch `GeneralsXZH.exe` or `GeneralsX.exe`.

## Running from a Launcher or Portable Workspace

Custom launchers such as [GenHub](https://github.com/community-outpost/GenHub) prepare isolated workspace directories per profile and launch `GeneralsXZH.exe` from within them. Workspaces typically contain the executable alongside mod files and symlinked retail assets.

### Asset Root Resolution Order

GeneralsX resolves game assets using the following deterministic precedence:

1. **Command-Line Arguments**: `-assetPath <dir>` (and `-generalsAssetPath <dir>` for base Generals data in Zero Hour).
2. **Environment Variables**: `CNC_GENERALS_ZH_PATH` (Zero Hour) and `CNC_GENERALS_PATH` (base Generals).
3. **Options.ini Configuration**: `[Paths]` section in `Options.ini`.
4. **Executable Directory (Complete Workspace)**: If the executable's directory contains primary game archives (e.g., `INIZH.big` for Zero Hour or `INI.big` for Generals), GeneralsX automatically prefers the workspace over the system registry.
5. **System Registry**: `InstallPath` in Windows registry (retail CD, EA App, Origin, Steam).
6. **Platform Fallbacks**: App bundle Resources (`Contents/Resources`), binary directory, and current working directory.

### Configuration Methods for Launchers

#### 1. Automatic Workspace Detection (Out of the Box)
If your launcher populates the workspace with the game's core `.big` archives (`INIZH.big` for Zero Hour, `INI.big` for base Generals), GeneralsX detects the complete installation and prioritizes the workspace automatically without touching the retail registry installation.

#### 2. Command-Line Arguments
Launchers can explicitly pass the workspace paths when invoking the executable:

```cmd
GeneralsXZH.exe -assetPath "C:\Path\To\Workspace" -generalsAssetPath "C:\Path\To\Workspace\ZH_Generals"
```

#### 3. Options.ini Override
You can place an `Options.ini` directly next to `GeneralsXZH.exe` in the workspace root with:

```ini
[Paths]
AssetPath = .\
GeneralsAssetPath = .\ZH_Generals\
```

- Relative paths (`.\` or `.`) resolve against the executable directory, making portable workspaces fully relocatable.
- For base Generals data in Zero Hour, nested `ZH_Generals` folders inside the workspace root are automatically detected.
- To mount specific mod archives or loose directories with highest priority, `-mod "<dir_or_file>"` can also be passed.

## Requirements

GeneralsX has been developed and tested primarily on the following environments:

- Ubuntu 26.04 LTS (x86_64)
- macOS 26 "Tahoe" on Apple Silicon (M1 / ARM64)

Other Linux distributions or macOS versions may work, but you may need to install additional dependencies manually. On some systems, certain libraries might need to be built from source.

## Tested Platforms

Current development and test matrix:

| Platform           | Architecture           | Status  |
|--------------------|------------------------|---------|
| Ubuntu 26.04 LTS   | x86_64                 | Working |
| macOS 26 "Tahoe"   | ARM64 (Apple Silicon)  | Working |

Support for other platforms and configurations is possible but not yet officially tested.

## Multiplayes features

- LAN play - it's broken for now and we have a [issue](https://github.com/fbraz3/GeneralsX/issues/86) to work on that.
- Online features - not implemented and planned for the future.

## Known Issues & Limitations

For documented limitations and known bugs, check the [issues page](https://github.com/fbraz3/GeneralsX/issues).

If you encounter problems while running the game, please [open an issue](https://github.com/fbraz3/GeneralsX/issues/new/choose) and include as much detail as possible, such as:

- Operating system and version
- CPU architecture (x86_64 / ARM64)
- Steps to reproduce the issue
- Logs or terminal output (if available)

This information greatly helps us reproduce and fix issues.

## Contributing

Contributions of all sizes are welcome.

If you are interested in helping with development, bug fixes, testing on additional platforms, or improving compatibility, feel free to open a pull request or start a discussion in the repository.

Even small contributions, such as testing, documentation improvements, or well-documented bug reports, are very valuable.

## Credits

This project exists thanks to the Command & Conquer community and the many tools created around the game over the years.

Special thanks to everyone who has contributed time to testing, debugging, and development.
