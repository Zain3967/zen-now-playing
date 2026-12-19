# Zen Now Playing

![AI-generated](https://img.shields.io/badge/AI--generated-Claude-d97757)
![Zen](https://img.shields.io/badge/Zen_Browser-1.26b-blue)
![License](https://img.shields.io/badge/license-MIT-green)

A macOS Now Playing style sidebar media player for [Zen Browser](https://zen-browser.app), as a [Sine](https://github.com/CosmoCreeper/Sine) mod.

> **AI disclaimer:** this mod was ported and written by an AI assistant ([Claude](https://claude.ai), made by Anthropic), working from the open-source [Zia](https://github.com/z1n-k/zia) mod. It was tested by hand on Zen 1.26b on Windows, but it has not had a human code review. It patches parts of Zen's own media player code, so a Zen update can break it. Use it at your own risk.

## What it does

- Artwork with a progress ring, or a favicon tile when a page gives no artwork
- Card and ring glow in the artwork's colors
- Pill-shaped seekbar that thickens on hover, with no thumb
- Previous, play/pause, next, picture-in-picture and close buttons appear when you hover the card
- Stays visible while a video is in picture-in-picture
- Removes emoji from titles and shows a LIVE label for streams that report no position
- Colors follow your Zen theme (`--zen-sidebar-notification-bg`, `--zen-primary-color`, `--zen-colors-secondary`), so color mods such as Catppuccin apply to it

## Install

1. Open Sine mods page in Zen's Settings.
2. Copy this repository's URL and paste it into the box directly under the marketplace.
3. Play something and switch to another tab to see the card.

## Customize

The look is set by CSS variables at the top of `chrome.css`, under `#zen-media-controls-toolbar`: card height (collapsed and expanded), corner radius, artwork and ring size, and the spring animation. Change them there.

## Not included

These parts of Zia were left out on purpose:

- Tab sound bars and the selected-tab glow
- Kick and YouTube channel pictures, and YouTube LIVE detection (they need extra browser actor files)
- Light-mode, Ultra and glass-off styling

## Credits and license

The player's design and code come from [Zia](https://github.com/z1n-k/zia) by z1n-k, used under the MIT license. See `LICENSE`.
