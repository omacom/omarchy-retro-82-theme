# Retro 82 for Omarchy

A dark theme in teal and amber: deep navy surfaces, an orange accent, and warm cream text. Retro 82 shipped with Omarchy until it was replaced by Afterglow, which has the same palette and a new set of paintings. It lives on here with all of its original backgrounds.

![Retro 82 theme preview](preview.png)

## Install

```sh
omarchy theme install https://github.com/omacom/omarchy-retro-82-theme
```

## Backgrounds

Nine wallpapers are included, along with the Omarchy wordmark background. Cycle through them with `omarchy theme bg next`. The Forgotten Boat and In the Groove play an intro when the theme is switched to, and The Forgotten Boat also has a loop.

### The Forgotten Boat

![The Forgotten Boat](backgrounds/0-the-forgotten-boat.webp)

### In the Groove

![In the Groove](backgrounds/1-in-the-groove.webp)

### Dusk Guardian

![Dusk Guardian](backgrounds/2-dusk-guardian.webp)

### Glassy Lines

![Glassy Lines](backgrounds/3-glassy-lines.webp)

### Gateway

![Gateway](backgrounds/4-gateway.webp)

### Zen Boat

![Zen Boat](backgrounds/5-zen-boat.webp)

### Abstract Pyramids

![Abstract Pyramids](backgrounds/6-abstract-pyramids.webp)

### The Journey

![The Journey](backgrounds/7-the-journey.webp)

### Glitter Glass

![Glitter Glass](backgrounds/8-glitter-glass.webp)

## Palette

| Role | Color |
| --- | --- |
| Background | `#05182e` |
| Foreground | `#f6dcac` |
| Amber accent | `#faa968` |
| Selection | `#134e5a` |

Omarchy generates application themes from `colors.toml`. `neovim.lua` and `vscode.json` name the [Neovim](https://github.com/OldJobobo/retro-82.nvim) and [VS Code](https://github.com/OldJobobo/retro-82-theme.vscode) themes that the bundled version used. Omarchy doesn't load those files from an installed theme, so there the editors get generated colors too.

Retro 82 was created by [OldJobobo](https://github.com/OldJobobo), whose original lives at [OldJobobo/omarchy-retro-82-theme](https://github.com/OldJobobo/omarchy-retro-82-theme), with more wallpapers and app themes. The Forgotten Boat, its intro and its loop are by [yamz8](https://github.com/yamz8). This is the version Omarchy shipped.

## License

MIT
