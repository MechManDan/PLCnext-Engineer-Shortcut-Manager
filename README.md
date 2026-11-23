# PLCnext Engineer Shortcut Manager

A standalone Windows desktop utility for viewing, editing, validating, backing up, and printing keyboard shortcuts across **PLCnext Engineer**.

---

## Features

* **Automatic Multi-Config Discovery & Dynamic Tabs**:
  * Scans a PLCnext Engineer directory for configuration files and organizes commands into priority-ordered tabs (**Global**, **LD**, **SFC**, **FBD**, **Safety**, **EtherCAT**, **Simulink**, followed alphabetically by remaining modules).
  * Automatically consolidates shared/cross-module commands under the **Global** tab and displays which modules define them.
* **Mode-Isolated Sections**:
  * Groups commands within each tab into collapsible **Shared (Online & Offline)**, **Offline Only**, and **Online Only** sections, with **Expand All** and **Collapse All** controls.
* **Dual-Mode Shortcut Input (Manual Typing + One-Shot Keystroke Capture)**:
  * Edit shortcut strings directly in each row's text box, or click the compact **`⌨`** capture button beside a row to record the next key combination pressed (including `Ctrl`, `Alt`, `Shift`, function keys, top-row digits, and Windows Numpad keys).
  * Press `Backspace` or `Delete` while recording to clear a shortcut, or `Esc` to cancel recording.
* **Cross-Tab Live Search**:
  * Typing in **Search All Tabs** filters commands across every module and dynamically opens a **`Search`** tab displaying all matching entries in one place.
* **Real-Time Collision & Notice Detection**:
  * Normalizes keybindings (e.g., `Ctrl+Shift+B` vs. `Shift+Ctrl+B`) and flags collisions in real time within each runtime context (Offline + Shared vs. Online + Shared) across both **Global** and individual module tabs.
  * Provides non-blocking soft notices when assigning OS-reserved shortcuts (for non-standard command intents) or sharing a keybinding between separate Offline-only and Online-only commands.
* **Comment- & Format-Preserving XML Patching**:
  * Locates exact byte offsets of active elements, updating `DefaultShortcut` attributes in place while preserving 100% of original XML comments, indentation, attributes, and line endings.
* **Automatic Backups & Built-In Backup Manager**:
  * Creates timestamped `.bak` backups (`<filename>.YYYYMMDD_HHMMSS.bak`) before writing changes to disk.
  * Includes a **Backup Manager** dialog to inspect, delete, or restore individual `.bak` files—or batch-restore all backups from the same save timestamp.
* **Unsaved Draft Persistence & UAC Administrator Elevation**:
  * Automatically caches unsaved edits so pending work is restored if you close the app or relaunch with Windows Administrator privileges to write to protected directories.
* **Merged Cache Verification & Admin Launch**:
  * Compares saved or restored shortcuts against merge file and prompts to launch PLCnext Engineer as Administrator so PLCnext Engineer can regenerate its merged cache.
* **Portable JSON Presets**:
  * Export all command shortcut mappings to a portable `.json` preset file and import them into another installation or PLCnext Engineer version.
* **Print-Ready HTML Reports**:
  * Generates styled, print-optimized HTML listings (for the **Entire Configuration** or the **Active Tab** only) in three modes: **All Commands & Shortcuts**, **Mapped Commands Only**, and **Unmapped Commands Only**.
* **Switchable UI Themes**:
  * Includes **Default**, **Dark**, and **Colorblind** themes with automatic preference persistence.

---

## How to Use

### 1. Launch the Application
* Run the standalone executable (`PLCnextShortcutManager.exe`) 

* *(Optional)* Pass a configuration directory path on startup:

  ```bash
  python plcnext_shortcut_manager.py "C:\Program Files\PHOENIX CONTACT\PLCnext Engineer <Version>"
  ```

### 2. Open a PLCnext Engineer Directory
1. Click **Open Directory...** in the top-right toolbar.
2. Browse to your PLCnext Engineer installation or configuration folder containing installed files (for example, `C:\Program Files\PHOENIX CONTACT\PLCnext Engineer <Version>\`).
3. The app will parse all module configurations and populate the **Global** and module tabs.

### 3. Find and Edit Shortcuts
* **Browse or Search**: Select a module tab along the top strip, or type a command name, `SystemName`, module name, or keybinding into **Search All Tabs** to view all matches in the **Search** tab.
* **Type Directly**: Click into any row's shortcut input box and type or edit the shortcut text (e.g., `Ctrl+Shift+B`, `Alt+F5`, `Ctrl+NumPad1`).
* **Record Keystrokes**: Click the **`⌨`** button next to a row (it turns into **`⏺`**), then press your desired key combination. Recording disarms automatically once captured.
* **Review Warnings**: Watch the status banner above the tabs—red text indicates a shortcut collision within the same mode/module scope, while informational notices highlight OS-reserved keys or shared Offline/Online bindings.

### 4. Save Changes & Administrator Permissions
1. Open **💾 Save/Discard ▾** and select **Save Changes**.
2. Confirm any collision or soft-notice prompts if present.
3. If the configuration files reside in a protected directory (such as `Program Files`) and the app is not running elevated, click **Yes** when prompted to restart as **Administrator**—your unsaved edits will be restored automatically after UAC elevation so you can complete the save.
4. If a the Merge file is present and differs from your newly saved shortcuts, click **Yes** on the prompt to automatically launch PLCnext Engineer as Administrator and rebuild its cache.

### 5. Manage Backups, Presets, Printouts & Themes
* **Restore or Clean Up Backups**: Open **💾 Save/Discard ▾ → Manage Backups (.bak)...** to view timestamped backups, restore a single file or an entire save batch, or delete old `.bak` files.
* **Share Configurations**: Use **⇄ Presets ▾ → Export Presets...** or **Import Presets...** to save or load `.json` shortcut profiles.
* **Print Reference Sheets**: Use **🖨 Printouts ▾** to open a formatted listing (All, Mapped, or Unmapped—across all tabs or just the active tab) in your browser for printing or saving as PDF.
* **Switch Themes**: Click **🎨 Default ▾** on the right side of the search bar to switch between **Default**, **Dark**, and **Colorblind** modes.
