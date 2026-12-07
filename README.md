# kitty-mist-raven

# Kitty Mist Raven

A personalized [Kitty](https://sw.kovidgoyal.net/kitty/) terminal configuration inspired by the Mist Raven aesthetic.

A dark cyberpunk atmosphere with Japanese influences, purple tones, custom shortcuts, tabs, split layouts, and mouse support — designed for Linux, productivity, and cybersecurity workflows.

## Preview

<!-- Add a screenshot of your terminal here -->

## Features

- Custom Mist Raven color scheme
- JetBrains Mono typography
- Personalized tab bar
- Multiple terminal tabs
- Split terminal layouts
- Custom keyboard shortcuts
- Mouse support and scroll navigation
- Scrollback configuration
- Kitty remote control support
- Integration with Mist Tmux

## Requirements

- Linux
- [Kitty Terminal](https://sw.kovidgoyal.net/kitty/)
- JetBrains Mono Nerd Font (recommended)

## Installation

Back up your existing configuration:

```bash
cp ~/.config/kitty/kitty.conf ~/.config/kitty/kitty.conf.backup
```

Open the Kitty configuration file:

```bash
nano ~/.config/kitty/kitty.conf
```

Copy the configuration provided in this repository into the file and save it.

Reload Kitty:

```bash
kitty @ load-config
```

Or use the configured reload shortcut.

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Shift + T` | New tab |
| `Ctrl + Shift + W` | Close tab |
| `Ctrl + Tab` | Next tab |
| `Ctrl + Shift + Tab` | Previous tab |
| `Ctrl + Shift + 1-5` | Switch to tab |
| `Ctrl + Shift + C` | Copy |
| `Ctrl + Shift + V` | Paste |
| `Ctrl + Shift + U` | Reload configuration |

Check `MANUAL.md` and your `kitty.conf` for the complete shortcut reference.

## Remote Control

The configuration supports Kitty remote control for integration with Mist Tmux.

Example configuration:

```ini
allow_remote_control yes
listen_on unix:/tmp/kitty-mist
```

## Project Structure

```text
kitty-mist-raven/
├── README.md
├── MANUAL.md
└── LICENSE.md
```

## Related Project

**Mist Tmux** — a terminal management workflow designed to work alongside Kitty.

## Philosophy

> Through the mist, the raven sees.
>
> Code, Shadows, Silence.

---

**Mist Raven**  
*Per aspera ad astra.*
