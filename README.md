# FlareVault

A fast, native Minecraft: Java Edition launcher and mod manager for Windows, macOS and Linux.
Built in Rust with a native UI (no web view), so it starts quickly and stays out of the game's way.

> Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.

![Home](screenshots/home.png)

## What it does

- **Play in one click.** FlareVault installs the right Minecraft version, mod loader (Fabric, Forge, NeoForge, Quilt) and Java for each profile.
- **Mods and modpacks.** Browse Modrinth and CurseForge, install with dependencies, update, enable or disable, import and export `.mrpack` modpacks.
- **Self-healing.** Pre-launch checks, crash diagnosis with suggested fixes, and "find the broken mod" to track down a crash.
- **Profiles, backups and servers.** Separate setups per version, profile backups and restore, server list with ping and quick join.
- **Skins and capes.** Change them from inside the launcher.

![Discover](screenshots/discover.png)

![Discover list view](screenshots/discover-list.png)

![Search](screenshots/search.png)

## Sign-in and game ownership

FlareVault uses the official Microsoft account sign-in only:

- Microsoft OAuth 2.0 with PKCE in the system browser (device code as a fallback). FlareVault never sees or stores passwords.
- Xbox Live and Minecraft Services are used only to verify that the player owns Minecraft: Java Edition, read their profile, and get the token needed to launch the official game.
- Tokens are kept in the operating system's keychain, never in plain files.
- There is no offline, cracked or "skip sign-in" mode. Ownership and authentication checks are never bypassed.

## Status

In active development. Downloads will be published here.

## Contact

GitHub: [@SolarFlareCodes](https://github.com/SolarFlareCodes)
