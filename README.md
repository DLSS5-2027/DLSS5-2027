<div align="center">

<!-- Логотип (замени ссылку на свой баннер или иконку) -->
<img src="https://placeholder.com" alt="DLSS 5 Swapper Logo" width="140" />

# 🚀 DLSS 5 Swapper

**A lightweight, open-source utility to easily download, manage, and swap NVIDIA DLSS 5, DLSS Frame Generation, and Ray Reconstruction DLLs across your PC games without waiting for official game updates.**

[![Platform](https://shields.io)](https://github.com)
[![License](https://shields.io)](LICENSE)
[![Release](https://shields.io)](https://share.google/pQo7M07NSFfIcGWr6)
[![Downloads](https://shields.io)](https://share.google/pQo7M07NSFfIcGWr6)

[📥 **Download Latest Release**](https://share.google/pQo7M07NSFfIcGWr6) • [✨ **Features**](#-features) • [📖 **How to Use**](#-how-to-use) • [❓ **FAQ**](#-faq)

</div>

---

## 📋 Overview

**DLSS 5 Swapper** automatically scans your installed game libraries, detects existing NVIDIA DLSS libraries (`nvngx_dlss.dll`, `nvngx_dlssg.dll`, `nvngx_dlssd.dll`), and lets you upgrade or downgrade them in a single click. 

> [!IMPORTANT]
> **Anti-Cheat Warning:** Do **not** swap DLSS `.dll` files in multiplayer games protected by kernel-level anti-cheat systems (e.g., *Easy Anti-Cheat, BattlEye, Vanguard, Ricochet*). Modifying game binaries in online titles may trigger false-positive bans. Always use this tool for single-player games only.

---

## ✨ Features

- 🔍 **Auto-Detection:** Automatically finds games from **Steam, Epic Games Store, GOG, Xbox App, Ubisoft Connect, and EA App**.
- ⚡ **One-Click Swapping:** Instantly update or roll back DLSS versions without manually hunting for `.dll` files.
- 🔄 **Backup & Restore:** Automatically creates a backup of the original game `.dll` so you can revert changes at any time.
- 📦 **Built-in DLL Repository:** Download verified, digitally signed NVIDIA DLSS 5.x and legacy 3.x/4.x DLLs directly inside the app.
- 📁 **Custom Game Folders:** Manually add standalone or non-launcher games via drag-and-drop.
- 🎨 **Clean Modern UI:** Native Windows 11 design with Dark/Light mode support and minimal RAM footprint.

---

## 📊 Supported Libraries

| File Name | Technology | Description |
| :--- | :--- | :--- |
| `nvngx_dlss.dll` | **DLSS Super Resolution** | Core AI upscaling library for higher frame rates and sharp image quality. |
| `nvngx_dlssg.dll` | **DLSS Frame Generation** | AI-powered frame interpolation for supported NVIDIA RTX GPUs. |
| `nvngx_dlssd.dll` | **DLSS Ray Reconstruction** | AI denoiser replacing hand-tuned denoisers for ray-traced titles. |

---

## 💻 System Requirements

* **OS:** Windows 10 (64-bit, build 1909+) or Windows 11
* **GPU:** NVIDIA GeForce RTX 20 / 30 / 40 / 50 Series
* **Drivers:** Up-to-date NVIDIA Game Ready / Studio Drivers recommended
* **Runtime:** .NET 8.0 Desktop Runtime *(included in the standalone release)*

---

## 📖 How to Use

1. **Download** the latest archive from the [Official Download Page](https://share.google/pQo7M07NSFfIcGWr6).
2. **Extract** the `.zip` archive to any folder on your PC (e.g., `C:\Tools\DLSS5Swapper`).
3. **Run** `Release.msi` *(Administrator privileges may be required if games are installed in `Program Files`)*.
4. **Select a Game** from your detected library list.
5. **Choose a DLL Version** from the dropdown menu and click **Swap**.
6. Launch your game and enjoy improved image stability and performance!

> [!TIP]
> If a game stops launching or shows graphical artifacts after swapping, simply open **DLSS 5 Swapper**, select the game, and click **Restore Original DLL**.

---

## 🖼️ Screenshots

<div align="center">

| Game Library View | DLL Version Manager |
| :---: | :---: |
| ![Library Screenshot](https://placeholder.com) | ![Swapper Screenshot](https://placeholder.com) |

</div>

---

## ❓ FAQ

<details>
<summary><b>Is DLSS 5 Swapper safe to use?</b></summary>
<br>
Yes. The tool only downloads official, digitally signed NVIDIA <code>.dll</code> files and backs up your original files before making any changes.
</details>

<details>
<summary><b>Why doesn't my game show up automatically?</b></summary>
<br>
If your game is installed in a custom directory or outside standard launchers, click the <b>+ Add Game</b> button and select the folder containing the game's <code>.exe</code> file.
</details>

<details>
<summary><b>Will game updates overwrite my swapped DLSS file?</b></summary>
<br>
Yes. When Steam or another launcher verifies or updates a game, it usually restores the default <code>.dll</code>. You can re-apply your preferred version in one click after the update finishes.
</details>

---

## 🛠️ Building from Source

If you want to compile the project yourself:

```bash
# Clone the repository
git clone https://github.com/DLSS5-2027/DLSS5-2027

# Navigate to the project directory
cd dlss5-swapper

# Build the release binary
dotnet publish -c Release -r win-x64 --self-contained true
```

---

## 📄 Disclaimer & License

This project is an independent community utility and is **not affiliated with, endorsed, or sponsored by NVIDIA Corporation**. *"NVIDIA"*, *"GeForce RTX"*, and *"DLSS"* are trademarks of NVIDIA Corporation.

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.
