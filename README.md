# BeamNGDriveVehicle-Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-d97706?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-dc2626?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-b45309?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-e11d48?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

BeamNGDriveVehicle-Manager is a lightweight, cross‑platform tool designed to streamline the management of vehicle packs, mods, and custom content for BeamNG.drive. Whether you are a hobbyist building a personal library or a content creator looking to maintain a large catalog of vehicles, this repository provides a user‑friendly command‑line interface and a graphical helper that keeps everything organized, up‑to‑date, and ready for play.

> **Why this tool?**
> BeamNG.drive’s mod ecosystem is vast, but the default game interface does not provide a convenient way to sort, version‑track, or batch‑install mods. BeamNGDriveVehicle-Manager fills that gap by offering a single, consistent workflow that works across Windows, macOS, and Linux.

---

## Overview

BeamNGDriveVehicle-Manager is built with a focus on **simplicity, reliability, and extensibility**. The core features include:

- **Automatic discovery** of all vehicle packs in the BeamNG.drive `vehicles` directory.
- **Metadata extraction** (author, version, dependencies) from the `manifest.json` files bundled with each pack.
- **Batch installation/uninstallation** via a clean command‑line syntax.
- **Graphical helper** (Tkinter‑based) that lets you drag‑and‑drop packs for quick installation.
- **Version control**: the tool keeps a local SQLite database of installed packs and their timestamps.
- **Dependency resolution**: it warns you when a pack requires another pack that is not installed.
- **Cross‑platform support**: runs on Windows (Python 3.10+), macOS (Python 3.10+), and Linux (Python 3.10+).

The repository is intentionally kept lightweight, so you can clone it, install the dependencies, and start using it immediately. No external binaries or proprietary packages are required.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Discovery & Catalog** | Scans the BeamNG.drive `vehicles` folder and builds a searchable catalog. |
| **Metadata Parsing** | Reads `manifest.json` to expose author, version, description, and dependency information. |
| **Batch Operations** | Install or uninstall multiple packs in one command. |
| **Graphical Helper** | Drag‑and‑drop interface that shows real‑time status of each pack. |
| **Dependency Management** | Detects missing dependencies and offers to install them automatically. |
| **Version Tracking** | Keeps a record of when each pack was installed, allowing rollback or audit. |
| **Cross‑Platform** | Works on Windows, macOS, and Linux without modification. |
| **Extensible** | Add custom actions or plugins by extending the `actions` module. |
| **Logging** | Detailed logs written to `bmv_manager.log` for troubleshooting. |

---

## Configuration

The tool uses a simple configuration file (`config.yaml`) located in the same directory as the script. If the file does not exist, the tool will create a default one on first run.

```yaml
# config.yaml
beamng_path: "/path/to/BeamNG.drive" # Absolute path to the BeamNG.drive installation
log_level: "INFO" # DEBUG, INFO, WARNING, ERROR, CRITICAL
database_path: "bmv_manager.db" # SQLite database file
gui_theme: "light" # Options: light, dark
```

### Updating Configuration

1. Open `config.yaml` in any text editor.
2. Adjust the `beamng_path` to point to your BeamNG.drive folder.
3. Set `log_level` to `DEBUG` if you need verbose output during development or troubleshooting.
4. Save the file and restart the tool.

The configuration file is automatically re‑loaded whenever the application starts.

---

## Usage

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/BeamNGDriveVehicle-Manager.git
cd BeamNGDriveVehicle-Manager
```

### 2. Install Dependencies

The tool requires Python 3.10 or newer. Install the required packages with pip:

```bash
python -m pip install -r requirements.txt
```

> **Tip:** If you are using a virtual environment, activate it before running the install command.

### 3. Prepare Your BeamNG.drive Directory

Ensure that the `vehicles` folder inside your BeamNG.drive installation is populated with your vehicle packs (ZIP or folder). The tool will automatically read these packs.

### 4. Run the Command‑Line Interface

```bash
python bmv_manager.py list
```

The `list` command displays all discovered vehicle packs along with their metadata.

#### Common Commands

| Command | Description | Example |
|---------|-------------|---------|
| `list` | Show all available packs | `python bmv_manager.py list` |
| `install <pack_name>` | Install a single pack | `python bmv_manager.py install "SuperCar Pack"` |
| `install --all` | Install every discovered pack | `python bmv_manager.py install --all` |
| `uninstall <pack_name>` | Remove a pack | `python bmv_manager.py uninstall "OldTruck"` |
| `uninstall --all` | Remove all packs | `python bmv_manager.py uninstall --all` |
| `status` | Show current installation status | `python bmv_manager.py status` |
| `deps <pack_name>` | Show dependencies for a pack | `python bmv_manager.py deps "Racing Mod"` |
| `upgrade` | Upgrade all packs that have newer versions available | `python bmv_manager.py upgrade` |

### 5. Launch the Graphical Helper

```bash
python bmv_manager.py gui
```

The GUI opens a window where you can drag and drop ZIP files or folders into the designated area. The status panel will update in real time, showing whether the pack was successfully installed, if a dependency was missing, or if a conflict occurred.

#### GUI Workflow

1. **Drag‑and‑Drop**: Drag a ZIP or folder into the drop zone.
2. **Review Status**: The bottom panel shows a green checkmark for success or a red X for errors.
3. **Click Install**: If you want to install multiple packs at once, select them and press the `Install Selected` button.
4. **View Log**: Click `Open Log` to see detailed information about the operation.

---

## Troubleshooting

Below are common issues and how to resolve them.

### 1. Pack Not Detected

**Symptom:** `python bmv_manager.py list` shows no packs, even though the `vehicles` folder contains ZIP files.

**Causes & Fixes:**

| Cause | Fix |
|-------|-----|
| Wrong `beamng_path` | Verify that `config.yaml` points to the correct installation folder. |
| ZIP files not extracted | The tool expects either extracted folders or ZIP files that can be unpacked on install. |
| Permission denied | Ensure the user running the script has read/write access to the `vehicles` directory. |

### 2. Dependency Conflicts

**Symptom:** Installing a pack fails with a message about a missing dependency.

**Fix:** Use `python bmv_manager.py deps <pack_name>` to identify required packs, then install them first. Alternatively, use `python bmv_manager.py install --all` to let the tool resolve order automatically.

### 3. Log File Not Generated

**Symptom:** No `bmv_manager.log` appears.

**Fix:** Set `log_level` to `DEBUG` in `config.yaml` and run a command. The file will be created automatically in the working directory.

### 4. GUI Crashes on macOS

**Symptom:** The Tkinter window does not appear or closes immediately.

**Fix:** Ensure that the system has the `tk` library installed. On macOS, install it via Homebrew:

```bash
brew install python-tk
```

Then re‑run `bmv_manager.py gui`.

### 5. Installation Fails After Update

**Symptom:** After updating BeamNG.drive, the tool reports that packs are incompatible.

**Fix:** Run `python bmv_manager.py upgrade` to fetch the latest versions of the packs from the official sources. If the pack is no longer supported, consider removing it via `uninstall`.

---
