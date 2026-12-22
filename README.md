# Auger Client - Releases

Portable Windows and Linux companion app for **7 Days to Die** players. Syncs mods for Auger-hosted servers and manages multiple 7 Days to Die game versions side by side.

> Hosting a dedicated server instead? Download **Auger Server Manager** from [RBND/Auger-Releases](https://github.com/RBND/Auger-Releases/releases/latest) or [Nexus Mods](https://www.nexusmods.com/7daystodie/mods/11982).

## Downloads

Grab the zip for your OS from the [Latest Release](https://github.com/RBND/Auger-Client-Releases/releases/latest) (`v2.17.10`) or [Nexus Mods](https://www.nexusmods.com/7daystodie/mods/14184):

- **Windows**: `AugerClient-vX.Y.Z-Win.zip` (unzip and run `Auger-Client.exe`)
- **Linux**: `AugerClient-vX.Y.Z-Linux.zip` (unzip, `chmod +x Auger-Client`, and run `./Auger-Client`)

## Features

- **1-click server mod sync**: Paste a server's mod sync address (like `https://7.rbnd.cc`), download only the required mods, and launch 7D2D with the right Anti-Cheat setting.
- **Multi-version game manager**: Install older or experimental 7D2D builds side by side via DepotDownloader with isolated UserData folders so your main `%APPDATA%\7DaysToDie` stays untouched. Also supports adding existing game folders.
- **Steam login**: Sign in with the Steam Mobile App QR code, username/password + Steam Guard, or a saved session.
- **Server version matching**: Spots when a server runs a different game version and offers to install, switch, or launch anyway.
- **Play without a server**: Launch any installed version directly with an optional EAC toggle and Direct Connect (`IP:Port`).
- **My mods & version picker**: Your personal mods stay separate. Groups multiple builds under one row with a version picker, automatic per-game-version loadouts, and an old-version cleanup tool.
- **Duplicate built-in mod detector**: Flags stale official built-ins (like an outdated `0_TFP_Harmony` in UserData) with a 1-click **Remove from UserData** button (never touches the game folder).
- **Safe and up to date**: SHA-256 verified self-updates, executable integrity checks for partial downloads, and **11 languages**.

## Quick Start

1. Open **Auger Client**.
2. Paste your server's mod sync address and click **Sync mods**.
3. Click **Play**.

## Requirements

- **Windows**: Windows 10 or 11 (x64).
- **Linux**: `glibc 2.28+` (x64).
