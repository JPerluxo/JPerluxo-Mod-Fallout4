# JPerluxo Mod

![Version](https://img.shields.io/badge/Version-1.0.0-white.svg)
![Spriggit](https://img.shields.io/badge/Spriggit-0.41-white.svg?labelColor=6c3fc5)

A standalone custom armor set for [Fallout 4](https://store.steampowered.com/app/377160/Fallout_4/).

[![itch.io](https://img.shields.io/badge/Download_On_Itch.io-ff2449?style=for-the-badge&logo=itch.io&logoColor=white)](https://jperluxo.itch.io/jperluxo-mod-fallout4)

**Requirements:**
- Fallout 4
- No DLC required — just the base game.

**Compatibility notes:**
- The Battlecoat reuses vanilla Maxson/BoS meshes from `Armor\Maxson\` and `Armor\KnightUnderArmor\`. Mods that replace or modify these assets are incompatible.
- Mods that alter the `Vault111Cryo` cell may conflict with the Battlecoat's placement.

> [!IMPORTANT]
> This repository is managed with Spriggit. Some records (e.g. the edited Vault 111 cell) intentionally retain ITMs required for correct plugin generation—do not clean them unless you have verified the rebuilt plugin remains valid.

<details>
<summary>Installation</summary>

## Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/JPerluxo/JPerluxo-Mod-Fallout4.git
   cd JPerluxo-Mod-Fallout4
   ```

2. **Edit the files:**
   - Edit plugin records using [Spriggit](https://github.com/Mutagen-Modding/Spriggit/releases) (or open the compiled `.esp` directly in the [Creation Kit](https://store.steampowered.com/app/1946160/Fallout_4_Creation_Kit/)).
   - Edit textures with [GIMP](https://www.gimp.org/downloads/) (or any image editor).

3. **Run the GitHub Actions workflow "Build":**
   - Open the repository on GitHub.
   - Go to the **Actions** tab.
   - Select **Build**.
   - Click **Run workflow**.

4. **Test in-game:**
   - Copy `JPerluxo Mod.esp`, the converted `Textures` and `Materials` folders into your Fallout 4 `Data` folder (or link them through your mod manager), then enable the plugin.

## Release

1. **Download the mod:**
   - Get the latest release from [itch.io](https://jperluxo.itch.io/jperluxo-mod-fallout4) or the [GitHub Releases page](https://github.com/JPerluxo/JPerluxo-Mod-Fallout4/releases).

2. **Install it:**
   - Manually: extract the archive into your Fallout 4 `Data` folder.
   - With a mod manager (Vortex / Mod Organizer 2): install the downloaded archive like any other mod.

3. **Enable the plugin:**
   - Make sure `JPerluxo Mod.esp` is checked in your mod manager, or in the in-game **Data Files** list / `plugins.txt`.

4. **Find the Battlecoat:**
   - Head to Vault 111 and look for the Battlecoat near the Cryolator terminal.
</details>

<details>
<summary>License</summary>
<br>

This project is licensed under the **MIT License** – you are free to use, modify, and distribute it as long as proper credit is given.
For more details, see the [LICENSE](LICENSE) file.
</details>

<details>
<summary>Changelog</summary>

## [1.0.0] - 2027-01-01
### Added
- Initial release.
- Added a custom **Battlecoat** armor, with unique textures, placed in Vault 111 near the Cryolator.

[1.0.0]: https://github.com/JPerluxo/JPerluxo-Mod-Fallout4/releases/tag/1.0.0
</details>
