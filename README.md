# Minecraft 1.8.9 Forge & Modding Guide

Step-by-step instructions for installing Forge 1.8.9 and setting up the mods and configs from this repo on Windows.

## Table of Contents
1. [Requirements](#1-requirements)
2. [Install Minecraft Forge 1.8.9](#2-install-minecraft-forge-189)
3. [Install the Mods](#3-install-the-mods)
4. [Configs & Tips](#4-configs--tips)

---

## 1. Requirements

* **Minecraft 1.8.9 (vanilla) launched at least once:** Open the Minecraft Launcher, create/select a **1.8.9** installation, launch it to the title screen, then close it. Forge needs those vanilla files before installing.
* **Java 8 (64-bit):** Minecraft 1.8.9 and Forge 1.8.9 **only work on Java 8** (Java 17 / Java 21 will not work).
  * The official Minecraft Launcher bundles Java 8 for playing 1.8.9, **but you still need Java 8 (64-bit) installed on Windows** to run the Forge `.jar` installer (and if you use a third-party launcher like Prism or MultiMC).
  * Recommended download: [Eclipse Temurin 8 (64-bit Windows MSI)](https://adoptium.net/temurin/releases/?version=8&os=windows&arch=x64). If you use [java.com](https://www.java.com/download/), make sure to pick the **Windows Offline (64-bit)** installer instead of the default 32-bit download.

---

## 2. Install Minecraft Forge 1.8.9

1. **Download Forge:** Open the [Minecraft Forge 1.8.9 download page](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.8.9.html).
2. **Pick Recommended:** Under **Download Recommended** (`11.15.1.2318`), click **Installer**. On the ad page, wait 5 seconds and click **Skip** in the top-right corner to download the `.jar` file.
3. **Run the Installer:** Double-click the downloaded `forge-1.8.9-...-installer.jar` file.
   * *If it won't open (or opens in WinRAR/7-Zip):* Run `java -jar <installer-file>.jar` in Command Prompt/PowerShell, or run [Jarfix](https://johann.loefflmann.net/en/software/jarfix/index.html) to re-associate `.jar` files with Java 8.
4. **Install Client:** Make sure **Install client** is selected and the path points to your default `.minecraft` folder, then click **OK**.

### Verify the Installation
1. Open the **Minecraft Launcher** and go to the **Installations** tab.
2. Confirm a **1.8.9-forge** profile exists. If not, click **New installation** and select `release 1.8.9-forge...` from the **Version** dropdown.
3. Launch it once so Forge creates the `mods` folder, then close the game.

---

## 3. Install the Mods

1. **Download the mods from this repo:**
   * Grab the `.jar` files from the [`Mods/`](./Mods) folder (click **Code → Download ZIP** at the top of the repo and extract it, or download individual files).
2. **Open your `.minecraft` folder:**
   * Press `Win + R`, type `%appdata%\.minecraft`, and press `Enter`.
   * Open the `mods` folder (create one named `mods` if it does not exist).
3. **Copy the mods in:**
   * Move the downloaded `.jar` files directly into `%appdata%\.minecraft\mods`.
4. **Launch** the Forge 1.8.9 profile from the Minecraft Launcher.

---

## 4. Configs & Tips

* **Included configs & settings guide:** Pre-made configs for Myau, Raven BS, and MeowTils are in [`Configs/`](./Configs). See [`Configs/README.md`](./Configs/README.md) for Myau/Raven settings and ban tips.
* **Rebinding GUIs:** Press `RShift` to open the mod GUIs and rebind each one so every mod has its own key. If two GUIs overlap on `RShift`, press `RShift` then `Esc` to reach Raven.
* **Raven BS configs & scripts:**
  * Press `Win + R`, type `%appdata%\.minecraft\keystrokes`, and press `Enter`.
  * Public configs are available on the [Raven BS V2 Discord server](https://discord.gg/VvjdSCgyEb).
* **AutoGG:**
  * Press `Win + R`, type `%appdata%\.minecraft\config`, and press `Enter`.
  * Open the Utils config file and change `AutoGG=GG` to `AutoGG= ` (a trailing space). Test with `1st - Lava `.
* **ViaForge:** Patched (do not use).

