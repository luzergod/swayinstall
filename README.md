# Sway Basic Installer

This script is designed to perform a **basic installation of Sway** and a selection of essential utilities on Arch Linux or derivative systems.

> ⚠️ **Note:** This script is meant for **initial setup and testing only**. It is **not a full desktop environment installer**. Please review the packages before running.

## What the script does

1. Updates the system.
2. Installs graphics drivers (Mesa, Intel or Vulkan depending on your setup).
3. Installs Sway and core Wayland dependencies.
4. Installs additional utilities:
   - **Waybar**, **swaybg**, **swayidle**, **swaylock**, **grim**, **slurp**, **foot**, **ly**, **wofi**, **yazi**
   - Terminal tools: `mako`, `jq`, `fzf`, `fd`, `ripgrep`, `bat`, `pulseaudio`, `brightnessctl`, `playerctl`, `nmcli`, `imagemagick`, `mpv`, `eza`, and more.
5. Enables the **ly** display manager.
6. Copies default configuration files to `~/.config` for easy customization.

## How to use

1. Make the script executable:

```bash
chmod +x install_sway_basic.sh
