<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2f7e38c8-374f-4726-b61a-3e91c3ebae56" />

# 🐧 Arch Linux SwayFX Dotfiles

My personal Arch Linux setup featuring a highly customized, floating Wayland environment. This setup emphasizes sharp edges (zero border radius), dynamic wallpapers via Pywal, and a playful yet minimalist typography using Comic Mono.

![Desktop Setup](https://raw.githubusercontent.com/At417-gif/Dotfiles/main/screenshot.png)
*(Make sure to upload your screenshot to the repo as `screenshot.png` for this to work!)*

## 🖥️ System Specs

- **OS**: Arch Linux (x86_64)
- **Compositor**: SwayFX (Wayland) with `autotiling`
- **Terminal**: Foot
- **Status Bar**: Waybar (Dual Setup: Short left sidebar + Top status bar)
- **Launcher**: Fuzzel
- **Notifications**: Mako
- **Color Theming**: Pywal (pywal16)
- **Font**: Comic Mono
- **File Manager**: Dolphin
- **Browser**: Firefox
- **Screenshots**: Grim & Slurp
- **Lock Screen**: Swaylock-effects (with Pywal integration)

## ✨ Features

- **Spatial Floating Layout**: All windows are set to float by default, with massive `120px` outer gaps to create an "infinite canvas" feel.
- **Dynamic Pywal Theming**: Changing the wallpaper automatically updates the colors of Foot, Waybar, Fuzzel, Mako, and Swaylock via custom Pywal templates.
- **Dual Waybar**: A short, sticky top bar for system stats (CPU, RAM, Net, Audio) and a vertical left sidebar for the clock, battery, and power menu.
- **Sharp Aesthetic**: Zero border radius across all UI elements, paired with the Comic Mono font for a unique look.

## ⌨️ Keybindings (Sway)

| Keybinding | Action |
| :--- | :--- |
| `Super + Q` | Open Foot Terminal |
| `Super + D` | Open Fuzzel Launcher |
| `Super + B` | Open Firefox |
| `Super + E` | Open Dolphin |
| `Alt + Q` | Close focused window |
| `Super + Space` | Toggle floating |
| `Super + F` | Toggle fullscreen |
| `Super + 1-9` | Switch workspaces |
| `Super + Shift + 1-9` | Move window to workspace |
| `Super + Shift + C` | Reload Sway config |
| `Super + Escape` | Lock screen (Swaylock) |

## 📦 Dependencies

To replicate this setup on Arch Linux, you will need to install the following packages (using `pacman` and the AUR):

```bash
# Core Sway environment
sudo pacman -S swayfx swaybg swaylock-effects swayidle waybar foot fuzzel mako

# Theming & Utilities
sudo pacman -S brightnessctl wl-clipboard grim slurp wlogout autotiling dolphin firefox

# Pywal and Fonts (AUR)
yay -S python-pywal16 ttf-comic-mono-git
