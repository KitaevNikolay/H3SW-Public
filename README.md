<p align="center">
  <a href="https://slop-wars.ru/"><img src="media/logo.webp" alt="Heroes III: The Slop Wars" width="160" /></a>
</p>

<p align="center">
  An HD total-conversion modpack in the spirit of Heroes II, built for VCMI 1.7.5.<br />
  <a href="https://slop-wars.ru/">Website</a> ·
  <a href="https://github.com/KitaevNikolay/H3SW-Public/releases/latest">Download</a> ·
  <a href="https://github.com/KitaevNikolay/H3SW-Public/issues/new/choose">Issues</a> ·
  <a href="https://t.me/the_slop_wars">Telegram</a> ·
  <a href="https://vk.ru/the_slop_wars">VK</a> ·
  <a href="https://boosty.to/slop_wars">Boosty</a> ·
  <a href="README.ru.md">Русская версия</a>
</p>

**Heroes III: The Slop Wars (H3SW)** brings the painterly fantasy atmosphere and faction roster of *Heroes of Might and Magic II* to the modern **VCMI 1.7.5** engine. It includes redrawn HD town panoramas, battlefields, sieges, world art, rebalanced factions, an optional client engine patch (animated weather, route planner, smooth battle transitions, online lobby), and a cross-platform launcher for Windows and macOS.

<p align="center">
  <a href="media/h3sw-adventure.webp"><img src="media/h3sw-adventure.webp" alt="Adventure Map" width="49%" /></a>
  <a href="media/h3sw-battle.webp"><img src="media/h3sw-battle.webp" alt="Siege Battle" width="49%" /></a>
  <br />
  <a href="media/h3sw-town-knight.webp"><img src="media/h3sw-town-knight.webp" alt="Knight Town Screen" width="49%" /></a>
  <a href="media/h3sw-town-warlock.webp"><img src="media/h3sw-town-warlock.webp" alt="Warlock Citadel" width="49%" /></a>
</p>

## Localization

Both the launcher and the modpack support two languages, switchable directly in the launcher header.

| | Language | Status |
| --- | --- | --- |
| 🇬🇧 | English | ✅ Supported |
| 🇷🇺 | Russian | ✅ Supported |

## Launcher & Online Lobby

H3SW ships with a dedicated launcher for Windows and macOS featuring one-click installation, delta component updates, integrity verification, save backup & compatibility checks, a built-in map catalog, and online lobby integration with friends and profile sync.

<p align="center">
  <a href="media/h3sw-launcher.webp"><img src="media/h3sw-launcher.webp" alt="H3SW Launcher" width="760" /></a>
</p>

> [!NOTE]
> The optional VCMI client enhancements can be toggled in the launcher's **Components** tab at any time without affecting saved games or vanilla VCMI 1.7.5 compatibility.

## Installation

1. Download **H3SW Launcher** for Windows or macOS from [slop-wars.ru](https://slop-wars.ru/) (or view release notes under [Releases](https://github.com/KitaevNikolay/H3SW-Public/releases/latest)).
2. Launch the installer and point it to your existing copy of **Heroes of Might and Magic III Complete** (`Data` and `Mp3` folders are imported without modifying your original game directory).
3. Click **Install / Play** — the launcher downloads the engine, modpack components, and future updates automatically.

## System requirements

- **Operating system:** Windows 10 or newer (x64), macOS 12 or newer (Apple Silicon or Intel)
- **Processor:** Any 64-bit dual-core CPU
- **Memory:** 4 GB RAM
- **Graphics:** 1 GB VRAM, OpenGL 3.0 or DirectX 10 (integrated graphics work)
- **Original game:** A legal copy of *Heroes of Might and Magic III Complete* (`Data` and `Mp3` folders)

## Save games

Default profile save locations (or `<InstallDir>\profile\Saves` if a custom install folder is chosen in the launcher):

| Platform | Location |
| --- | --- |
| Windows | `%LOCALAPPDATA%\H3SW\profile\Saves` |
| macOS | `~/Library/Application Support/H3SW/profile/Saves` |

## Bug reports & Feedback

This public repository serves as the showcase and official issue tracker for **Heroes III: The Slop Wars**:

- Found a bug in the game, launcher, or online lobby? [Open a Bug Report](https://github.com/KitaevNikolay/H3SW-Public/issues/new?template=bug_report.yml)
- Have a balance, art, or QoL suggestion? [Submit a Feature Request](https://github.com/KitaevNikolay/H3SW-Public/issues/new?template=feature_request.yml)
- Full release notes are tracked in [CHANGELOG.md](CHANGELOG.md).

## Open-source components

The underlying game engine is [VCMI](https://github.com/vcmi/vcmi), licensed under **GPLv2+**. Corresponding source patches for the optional client engine enhancements and the full `GPL-2.0.txt` license text are bundled with distributed release packages.

---

<sub>Heroes III: The Slop Wars is an independent fan project built for VCMI, unaffiliated with Ubisoft, 3DO, or New World Computing. Heroes of Might and Magic is a trademark of its respective owners.</sub>
