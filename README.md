<h1 align="center">Red Viper Color for Nintendo 3DS</h1>

<p align="center">
  <a href="https://github.com/EstebanPdN/red-viper-color-3ds/releases"><img src="https://img.shields.io/github/v/release/EstebanPdN/red-viper-color-3ds?include_prereleases&amp;sort=date&amp;display_name=tag&amp;label=release&amp;color=207451" alt="Newest release including prereleases" height="22"></a>
  <a href="#what-you-need"><img src="https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Festebanpdn.github.io%2Fforge-store.html&amp;query=%28%2F%2F%2A%5B%40data-store-repo%3D%27EstebanPdN%2Fred-viper-color-3ds%27%5D%2F%2F%2A%5B%40class%3D%27store-chip+is-console%27%5D%29%5B1%5D&amp;label=platform&amp;color=466982" alt="3DS compatibility in the Forge catalog" height="22"></a>
  <a href="https://github.com/EstebanPdN/red-viper-color-3ds/releases"><img src="https://img.shields.io/github/downloads/EstebanPdN/red-viper-color-3ds/total?label=downloads&amp;color=29698A" alt="Downloads of all GitHub release assets, including checksums and QR codes" height="22"></a>
  <a href="https://github.com/EstebanPdN/red-viper-color-3ds/issues"><img src="https://img.shields.io/github/issues/EstebanPdN/red-viper-color-3ds?color=7559A2&amp;label=issues" alt="Open issues" height="22"></a>
  <a href="https://github.com/EstebanPdN/red-viper-color-3ds"><img src="https://img.shields.io/github/stars/EstebanPdN/red-viper-color-3ds?style=flat&amp;color=a56c19&amp;label=stars" alt="GitHub stars" height="22"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/EstebanPdN/estebanpdn.github.io/743c765cce246d36e50f7a793171717c993bfe01/public/assets/red-viper/menu-wordmark.png" alt="Red Viper Color" width="330">
</p>

<p align="center">
  <strong>I’m adapting Red Viper to play Virtual Boy games in color on the 3DS.</strong><br>
  Full Color combines hand-painted tiles with automatic colors and renders each eye separately.
</p>

<p align="center">
  <a href="https://github.com/EstebanPdN/red-viper-color-3ds/releases">Download</a> ·
  <a href="#what-you-need">Setup</a> ·
  <a href="#roms-and-color-packs">Color packs</a> ·
  <a href="#beta-notes">Beta notes</a> ·
  <a href="#beta-feedback">Feedback</a> ·
  <a href="#credits">Credits</a>
</p>

<p align="center">
  <a href="https://estebanpdn.github.io/"><img src="https://raw.githubusercontent.com/EstebanPdN/CitroGX/1954162cdf331aaa0b5793b4b95fcc43497b8c1d/docs/images/website.svg" alt="Website" width="142" height="46"></a>
  <a href="https://estebanpdn.github.io/discord"><img src="https://raw.githubusercontent.com/EstebanPdN/CitroGX/1954162cdf331aaa0b5793b4b95fcc43497b8c1d/docs/images/discord-official.svg" alt="Join Discord" width="166" height="46"></a>
  <a href="https://www.youtube.com/@EstebansForge"><img src="https://raw.githubusercontent.com/EstebanPdN/CitroGX/1954162cdf331aaa0b5793b4b95fcc43497b8c1d/docs/images/youtube.svg" alt="YouTube" width="142" height="46"></a>
  <a href="https://www.patreon.com/c/EstebanPdN"><img src="https://raw.githubusercontent.com/EstebanPdN/CitroGX/1954162cdf331aaa0b5793b4b95fcc43497b8c1d/docs/images/patreon.svg" alt="Support on Patreon" width="216" height="46"></a>
</p>

## What you need

- A Nintendo 3DS or 2DS family system with Luma3DS. The CIA uses FBI. The 3DSX runs from the Homebrew Launcher. For audio, set up your console’s own DSP firmware.
- Your own Virtual Boy homebrew or a game you have dumped. Put your files in `/vb/` at the root of the SD card.

Copy the 3DSX to `/3ds/red-viper-color/` for the Homebrew Launcher. The beta-01 CIA shares Title ID `000400000FE7CB00` with Red Viper and replaces the original HOME Menu installation.

<p align="center">
  <a href="https://github.com/EstebanPdN/red-viper-color-3ds/releases/tag/beta-01"><strong>beta-01</strong></a> · <a href="https://github.com/EstebanPdN/red-viper-color-3ds/releases">All releases</a>
</p>

<p align="center">
  <a href="https://github.com/EstebanPdN/red-viper-color-3ds/releases/download/beta-01/Red-Viper-Color-beta-01.cia"><img src="https://raw.githubusercontent.com/EstebanPdN/forge.store/7d0fe7bce5b8e6afb5bab1da6c8a1ad6afc90298/docs/images/download-cia.svg" alt="Download CIA (beta-01)" width="210" height="46"></a>
  <a href="https://github.com/EstebanPdN/red-viper-color-3ds/releases/download/beta-01/Red-Viper-Color-beta-01.3dsx"><img src="https://raw.githubusercontent.com/EstebanPdN/forge.store/7d0fe7bce5b8e6afb5bab1da6c8a1ad6afc90298/docs/images/download-3dsx.svg" alt="Homebrew 3DSX (beta-01)" width="210" height="46"></a>
</p>

## ROMs and color packs

Choose **Choose ROM** from the lower screen. On first use, the browser opens `sdmc:/vb/` when that folder exists, then tries `sdmc:/red-viper/`, then the SD root. It returns to the last ROM folder on later launches. The browser lists files and folders without displaying the full path.

For a sidecar palette, give the ROM and the palette the same base name. For example, place `My Game.vb` and `My Game.vbcp` together in `/vb/`. The palette must match the ROM’s size and CRC32. For a ZIP, name the palette after the ZIP and place it beside the archive. In **Settings → Image and Color**, select **Color Mode: Full Color**.

The emulator checks the sidecar first, then `sdmc:/red-viper-color/colorpacks/XXXXXXXX.vbcp` and `sdmc:/red-viper/colorpacks/XXXXXXXX.vbcp`. Here `XXXXXXXX` is the ROM CRC32 in uppercase hex. A missing palette lets the search continue. If no compatible pack loads, Full Color uses automatic colors. Version 3 packs need a matching ROM footer. Battery saves use a `.ram` file beside the selected ROM.

The [beta-01 SD palette ZIP](https://github.com/EstebanPdN/red-viper-color-3ds/releases/download/beta-01/Red-Viper-Color-SD-Palettes.zip) contains 16 hand-painted palettes. Copy its `red-viper-color` folder to the root of your SD card. The palettes come from [VBoyColor by yuk27](https://github.com/yuk27/VBoyColor/tree/9a1cd8f93423b00bdc1aa33c364afc6cfd9c314a/colorpacks). I checked every file against that revision. Each file holds color rules tied to a particular game revision. The [format guide](https://github.com/yuk27/VBoyColor/blob/9a1cd8f93423b00bdc1aa33c364afc6cfd9c314a/docs/COLOR_PACKS.md) explains how the palettes are made and shared. [Palette checksums](palettes/SHA256SUMS.txt) · [Upstream license](palettes/LICENSE.txt)

## Beta notes

I checked Full Color with both download formats in Azahar's New and Old 3DS
modes. I haven’t verified these results on hardware. This beta uses the original
renderer for anaglyph and local multiplayer. Full Color can run slower in complex scenes. Players have reported different colors
in the left and right eyes in [Galactic Pinball](https://github.com/EstebanPdN/red-viper-color-3ds/issues/1)
and [Vertical Force](https://github.com/EstebanPdN/red-viper-color-3ds/issues/2).
If you see this, switch to **Single Color** in **Settings → Image and Color**.

[Source and build instructions](emulator/BUILDING.md) · [Licenses and credits](emulator/LICENSES.md)

## Beta feedback

If you run into a problem, open an issue with your console model or emulator version, launcher, build, game revision or CRC32, color setting, and the steps that reproduced it. For a palette problem, include the name of the palette and the part of the game where the colors change. Keep ROMs, firmware, saves and memory dumps on your own device. [Report an issue](https://github.com/EstebanPdN/red-viper-color-3ds/issues)

## Use of AI

Everyone has explicit permission to let AI tools and agents access, clone and index this repository. You may provide EstebanPdN’s original code and documentation in this repository to any AI system for context, training or fine-tuning. You may also use AI to adapt and reuse those contributions in new projects, including commercial ones, without asking for further permission. Follow the licenses that apply to the code you use and keep all required notices. This permission excludes game data, game images and other third-party materials.

## Credits

My color adaptation builds on [Red Viper 1.3.4 by skyfloogle and contributors](https://github.com/skyfloogle/red-viper/tree/e28d8f53da32c37fac625368a1bae59d902eaf48), r3Ddragon, Reality Boy by David Tucker and Red Dragon. The palette format and painted color packs come from [VBoyColor by yuk27](https://github.com/yuk27/VBoyColor/tree/4567a05845449895e2b3a8ca79e45b49bb1ffbcb).

This project was developed with the help of [OpenAI Codex](https://openai.com/codex/) and [Claude Code](https://claude.com/product/claude-code). Learn more about the development process [here](AI_DEVELOPMENT.md).
