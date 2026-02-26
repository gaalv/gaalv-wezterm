# gaalv-wezterm

A dark WezTerm color scheme with violet accents. Built from the same palette as [gaalv.cloud](https://gaalv.cloud).

## Install

**1. Copy the color scheme file:**

```bash
mkdir -p ~/.config/wezterm/colors
curl -o ~/.config/wezterm/colors/gaalv.toml \
  https://raw.githubusercontent.com/gaalv/gaalv-wezterm/main/gaalv.toml
```

**2. Apply it in your `~/.config/wezterm/wezterm.lua`:**

```lua
local wezterm = require("wezterm")
local config  = wezterm.config_builder()

config.color_scheme = "gaalv"
config.color_scheme_dirs = { wezterm.home_dir .. "/.config/wezterm/colors" }

return config
```

## Palette

| Role            | Hex       |
|-----------------|-----------|
| Background      | `#080a10` |
| Surface         | `#0e1020` |
| Foreground      | `#e0deff` |
| Cursor          | `#8b5cf6` |
| Selection       | `#8b5cf630` |
| Violet (5)      | `#8b5cf6` |
| Cyan (6)        | `#22d3ee` |
| Green (2)       | `#34d399` |
| Amber (3)       | `#fbbf24` |
| Red (1)         | `#f87171` |
| Comment         | `#6b6d8a` |

## Related

- [gaalv-theme](https://github.com/gaalv/gaalv-theme) — VSCode
- [gaalv.nvim](https://github.com/gaalv/gaalv.nvim) — Neovim

## License

MIT
