# ☠️ Y2K Fake Virus Screensaver (Portable Edition) 🍌

An interactive, nostalgic "fake virus" screensaver that recreates the most iconic Windows 98 and Windows XP errors, popup window cascades, glitch effects, and the legendary **Bonzi Buddy** in a modern packaging.

This repository contains the **Self-Contained (Portable)** release of the project, which does not require a pre-installed .NET runtime on the host machine.

---

## 🚀 Features

- **Interactive Chaos:** This is not a simple video loop! It is a fully interactive application where you can click buttons, close error messages, and drag popups, with the chaos escalating based on your actions.
- **Classic Windows Aesthetics:** Pixel-perfect Windows 98 Classic and Windows XP Luna window designs.
- **Window Dragging Bug (Ghost Trail):** A replica of the classic Windows 98 window-freezing "ghost trail" effect when dragging popup windows around the screen.
- **Bonzi Buddy Presence:** A fully animated purple gorilla that delivers meta-jokes, retro quotes, and clones itself every 5 clicks.
- **CRT & Glitch Effects:** Subtle CRT monitor scanlines, random screen tearing, and increasingly intense glitch animations as the countdown progresses.
- **Original System Sounds:** Asynchronous, non-blocking playback of Windows Critical Stop, Error, Exclamation, Balloon, and Shutdown sound effects.
- **Epic Climax:** When the 60-second countdown hits zero, a full-screen glitch burst occurs, culminating in a custom Blue Screen of Death (BSOD) featuring `CRITICAL_BANANA_FAILURE` and `IRQL_NOT_BONZI_ENOUGH` stop codes.
- **Multi-monitor Support:** The screensaver automatically detects all connected monitors and runs the simulation independently on each screen.

---

## 🛠️ Technical Architecture

The application uses a hybrid technology stack to achieve high fidelity and optimal performance:

1. **Host Wrapper (C# .NET 10.0 + Windows Forms):**
   - Parses Windows Screensaver protocol command-line arguments (`/s` to run, `/p` for tiny preview, `/c` for configuration).
   - Monitors system-level keyboard events for instant exit on key press.
   - Orchestrates multi-monitor positioning and handles Win32 asynchronous audio playback.
   - Embeds the Microsoft WebView2 (Chromium) control to render HTML5 content natively.

2. **Rendering Layer (HTML5 / CSS3 / ES6 JavaScript):**
   - Fully responsive, GPU-accelerated canvas/layout.
   - Custom drag-and-drop physics engine for moving, dragging, and stacking windows.
   - Recursive, randomized timers handling popup spawns and Bonzi's message rotation.

---

## 📂 Directory Contents

The public release folder contains the following files:

```
5_Public_GitHub/
├── Y2K_Virus.scr       # Core screensaver executable (C# self-contained binary)
├── uninstall.bat       # Cleanup script (removes registry entries and cache)
└── web/                # Web interface and local assets
    ├── index.html      # Main visual simulation page
    └── assets/
        ├── bonzi.png   # Bonzi Buddy animated sprite sheet
        └── skull.png   # Retro 8-bit skull icon
```

> [!IMPORTANT]
> The `Y2K_Virus.scr` executable and the `web/` folder **must always reside in the same directory**. If you copy the screensaver elsewhere, make sure to copy the entire folder structure, otherwise the program won't find the visual assets and will fail to start.

---

## 💾 Installation & Usage

### Installing as a Windows Screensaver
1. Right-click the `Y2K_Virus.scr` file.
2. Select **Install** from the context menu.
3. Windows will automatically open the *Screen Saver Settings* dialog with `Y2K_Virus` selected.
4. Set your desired wait time and click **OK**.

### Immediate Testing / Quick Run
- If you just want to run it instantly, double-click `Y2K_Virus.scr` or select **Test** from the right-click context menu.
- Alternatively, you can preview the visual experience in any web browser by opening `web/index.html` (note: system sounds will not play in a browser as they rely on the C# WebView2 bridge).

### Interaction & Exiting
- Unlike traditional screensavers, this program does not exit on mouse movement to allow you to interact with the popup windows and drag them around.
- To exit the screensaver at any time, press the **ESC** or **Spacebar** key.

---

## 🧹 Uninstallation

To deactivate and completely remove the screensaver from your computer:

1. Double-click the `uninstall.bat` file.
2. The script will automatically perform the following:
   - **Registry Cleanup:** If `Y2K_Virus` was configured as your active screensaver, it clears its values from Windows registry keys (`SCRNSAVE.EXE`, `ScreenSaveActive`, `ScreenSaveTimeout`) to prevent path conflicts.
   - **Cache Cleanup:** Deletes the temporary WebView2 cache folder (`%TEMP%\Y2KScreensaver_WebView2`).
   - **System Update:** Informs the Windows shell to refresh screensaver configurations immediately.
3. Once the script finishes, you can safely **delete the entire folder**.

---

## 📌 System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit).
- **Dependency:** **Microsoft WebView2 Runtime** (pre-installed by default on Windows 10/11; if missing, the application will display a warning and direct you to the official installer).
- **.NET Runtime:** **Not required!** All native runtimes are bundled within the executable (Self-Contained Single-File build).
