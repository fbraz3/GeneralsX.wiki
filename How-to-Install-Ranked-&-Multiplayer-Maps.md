# How to Install Ranked & Multiplayer Maps

In GeneralsX, online multiplayer through **GeneralsOnline (NGMP)** and **QuickMatch** primarily uses community-standard competitive and ranked maps rather than unpatched vanilla maps.

This guide explains how QuickMatch map pools work, where to download the ranked map packs, and where to install them on macOS, Linux, and Windows.

---

## 🎯 How QuickMatch Map Selection Works

* **Server-Driven Playlists**: The map pool for each matchmaking queue (e.g. *1v1 Random Armies*, *6-8P FFA*) is defined dynamically by the game server.
* **Automatic Detection**: When you open the QuickMatch menu, the client cross-references the server's playlist with your local map folder. Any playlist map that you have installed will appear in the **Allowed Maps** (*Mapas Permitidos*) listbox.
* **Missing Maps**: If you do not have a specific map installed, it simply won't appear in your list. You can still queue with the remaining maps, but installing the full map pack ensures maximum match finding compatibility.

---

## 📥 Where to Download the Maps

### 1. GeneralsX QuickMatch Official Map Pack (Recommended)
Pre-packaged lightweight archive containing **all 22 currently active QuickMatch maps** (16 1v1 maps and 6 FFA maps):

* **QuickMatch Map Pack (All-in-One)**:
  * 🔗 [QuickMatch_Maps_ZH.zip (5 MB)](https://mega.nz/file/ZR5TkATQ#9OlYi9O5ut_6oc7IXroPl_9pJPOMfCVpSHQxP5wO_2w) *(Hosted on Mega)*

### 2. GenTool Ranked Map Pack (Full Collection)
GenTool hosts the comprehensive, official ranked map collection containing over 290 community-balanced tournament maps (including almost all `[RANK]` maps):

* **All Ranked Maps (All-in-One)**:
  * 🔗 [Maps_All_Ranked_ZH.zip (56 MB)](https://www.gentool.net/download/Maps_All_Ranked_ZH.zip)
* **Specific Categories & Subsets**:
  * 🔗 [GenTool Download Directory](https://www.gentool.net/download/)
    * [Maps_1v1_ZH.zip](https://www.gentool.net/download/Maps_1v1_ZH.zip) (1v1 subset)
    * [Maps_2v2_ZH.zip](https://www.gentool.net/download/Maps_2v2_ZH.zip) (2v2 subset)
    * [Maps_3v3_ZH.zip](https://www.gentool.net/download/Maps_3v3_ZH.zip) (3v3 subset)
  * 🔗 [GenTool 2024 Maps Directory](https://www.gentool.net/download/maps/) (2024 World Series tournament map packs)

### 3. GameReplays / Community Tournaments
Certain tournament maps created for recent World Series (WS) events (such as `Forest of Camelot ZH v4`, `Mirmulnir v4`, `Terraform v2`, `Beijing Uprise v4`) are also individually available on:
* 🔗 [GameReplays.org Zero Hour Maps Portal](https://www.gamereplays.org/cnczerohour/portals.php?show=page&name=zero-hour-maps)

---

## 📂 Where to Place the Map Files

Extract the downloaded ZIP archives into your user data `Maps` folder.

### Directory Locations

| OS / Platform | Game | Target Path |
|---|---|---|
| **macOS** | **Zero Hour** | `~/Library/Application Support/GeneralsX/GeneralsZH/Maps/` |
| **macOS** | **Generals** | `~/Library/Application Support/GeneralsX/Generals/Maps/` |
| **Linux (Flatpak)** | **Zero Hour** | `~/.var/app/io.github.generalsx.GeneralsMD/data/GeneralsZH/Maps/` |
| **Linux (Flatpak)** | **Generals** | `~/.var/app/io.github.generalsx.Generals/data/Generals/Maps/` |
| **Linux (Native)** | **Zero Hour** | `~/.local/share/GeneralsX/GeneralsZH/Maps/` |
| **Linux (Native)** | **Generals** | `~/.local/share/GeneralsX/Generals/Maps/` |
| **Windows** | **Zero Hour** | `%USERPROFILE%\Documents\Command and Conquer Generals Zero Hour Data\Maps\` |
| **Windows** | **Generals** | `%USERPROFILE%\Documents\Command and Conquer Generals Data\Maps\` |

> [!TIP]
> If the `Maps` directory does not exist yet inside your user data directory, simply create it.

---

## 🗂️ Folder Structure Requirement

Command & Conquer engines require that each map is located in a **subfolder whose name matches the `.map` file exactly**:

```text
Maps/
├── [RANK] TD NoBugsCars ZH v1/
│   ├── [RANK] TD NoBugsCars ZH v1.map
│   └── [RANK] TD NoBugsCars ZH v1.tga
├── [RANK] Natural Threats ZH v4/
│   ├── [RANK] Natural Threats ZH v4.map
│   └── [RANK] Natural Threats ZH v4.tga
└── Koujou Okawa v3/
    ├── Koujou Okawa v3.map
    └── Koujou Okawa v3.tga
```

> [!NOTE]
> The GenTool map archives already have this folder structure preserved inside the ZIP. You can extract the contents directly into your `Maps/` folder.

---

## 📋 Active QuickMatch Playlists Reference

Here are the primary maps currently configured on the matchmaking server:

### 1v1 (Random Armies)
| Map Name | Type | Origin |
|---|---|---|
| `[RANK] Natural Threats ZH v4` | Custom Ranked | GenTool Ranked Pack |
| `[RANK] Vendetta ZH v1` | Custom Ranked | GenTool Ranked Pack |
| `[RANK] TD NoBugsCars ZH v1` | Custom Ranked | GenTool Ranked Pack |
| `[RANK] Mountain Mayhem v2` | Custom Ranked | GenTool Ranked Pack |
| `[RANK] Canyon of the Dead ZH v2` | Custom Ranked | GenTool Ranked Pack |
| `[RANK] AKAs Magic ZH v1` | Custom Ranked | GenTool Ranked Pack |
| `[RANK] Arctic Arena ZH v1` | Custom Ranked | GenTool Ranked Pack |
| `[RANK] Drallim Desert ZH v2` | Custom Ranked | GenTool Ranked Pack |
| `Koujou Okawa v3` | Tournament | Community WS |
| `Oxygen 1` | Tournament | Community WS |
| `Arabia v2` | Tournament | Community WS |
| `Tremble v2` | Tournament | Community WS |
| `Forest of Camelot ZH v4` | Tournament | Community WS |
| `Mirmulnir v4` | Tournament | Community WS |
| `Terraform v2` | Tournament | Community WS |
| `Toxic Lake v5` | Tournament | Community WS |

### 6-8P FFA (Random Armies)
| Map Name | Type | Origin |
|---|---|---|
| `Defcon6` | Official Built-in | Included with base game |
| `Beijing Uprise v4` | Tournament | Community WS |
| `Taiga Terror` | Tournament | Community WS |
| `Swamp Assault v3 [WBC2021]` | Tournament | Community WS |
| `[RANK] Muddy Madness ZH v1` | Custom Ranked | GenTool Ranked Pack |
| `[RANK] Wastelands Dust ZH v1` | Custom Ranked | GenTool Ranked Pack |
