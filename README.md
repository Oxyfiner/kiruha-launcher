# Kiruha Launcher

A lightweight, transparent desktop launcher for **Minecraft: Java Edition** built from scratch in **C# (.NET 8 / WPF)**.

The project follows a clean, modular architecture built on standard .NET libraries (`HttpClient`, `System.Text.Json`) with minimal third-party dependencies so that authentication, asset verification, and game launch logic remain fully transparent and auditable.

## Features

- **Microsoft OAuth 2.0 Authentication (PKCE):** Full official sign-in chain (`Microsoft OAuth -> Xbox Live -> XSTS -> Minecraft Services`) via the system browser using a local loopback callback (`http://localhost:5000/callback`).
- **License Verification & Secure Session Storage:** Verifies official Minecraft: Java Edition ownership and stores session tokens locally encrypted via Windows DPAPI (`DataProtectionScope.CurrentUser`) with automatic `refresh_token` renewal.
- **Profile, Skin & Cape Management:** View active skins and capes, upload custom PNG skins (Classic and Slim variants), and switch unlocked capes using the official `api.minecraftservices.com` endpoints.
- **Official Version Downloader:** Fetches official releases and snapshots from `piston-meta.mojang.com`, downloads client JARs, libraries, and game assets concurrently with SHA-1 integrity checks, and extracts platform-specific native libraries.
- **Java Detection & Launch Diagnostics:** Automatically locates installed Java runtimes, allows custom RAM allocation, builds JVM/game arguments from version metadata, and provides a real-time game log window for debugging.

## Tech Stack

- **Language & Runtime:** C# / .NET 8
- **Desktop UI:** WPF
- **Core Libraries:** `HttpClient`, `System.Text.Json`, `System.Security.Cryptography.ProtectedData` (Windows DPAPI)

## Architecture

```text
src/
├── McLauncher.Core/   # Auth, Profile API, Downloader, Java & Launch Engine
└── McLauncher.Wpf/    # WPF Desktop User Interface
```

## Requirements

- Windows 10 / 11 (x64)
- .NET 8 SDK (to build from source)
- A valid Microsoft account with an official **Minecraft: Java Edition** license

## Project Status

In active development (core authentication module implemented; downloader, skin management, and launch modules in progress).

## Disclaimer

*NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.*

This launcher requires a legitimate, paid copy of Minecraft: Java Edition and connects exclusively to official Microsoft, Xbox Live, and Mojang services.
