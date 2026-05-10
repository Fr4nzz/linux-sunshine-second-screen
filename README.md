# Headless Sunshine VNC Desktop

A lightweight Linux streaming desktop that runs separately from your normal KDE session.

This setup creates an invisible wlroots/Sway desktop, exposes it locally through WayVNC for control/debugging, and streams it to Moonlight clients through Sunshine. It is useful when you want a TV-friendly desktop without adding a physical monitor, dummy plug, or KDE virtual monitor.

## What It Gives You

- A separate 1920x1080 headless desktop.
- Local control with TigerVNC at `127.0.0.1:5901`.
- TV streaming with Moonlight through Sunshine.
- A small top bar with shortcuts for apps, movies, Haruna, browser, Stremio, and close/exit commands.
- A dedicated browser profile for the streamed desktop so your normal KDE browser session stays separate.

## Why Sunshine Instead Of Apollo Here?

Apollo can work well for normal desktop streaming, and this setup can be adapted to Apollo. In this specific headless Sway experiment, Apollo `0.4.8` crashed whenever the LG TV Moonlight client started the stream. The crash happened after `CLIENT CONNECTED` and `Encoding Frame threshold`, and reproduced with HEVC VAAPI, H.264 VAAPI, and software H.264.

Sunshine worked with the same headless Sway + WayVNC architecture, so this repo uses Sunshine for the headless streaming desktop. You can still use Apollo separately for a normal KDE streaming setup.

## Packages

On Arch/CachyOS:

```bash
sudo pacman -S --needed sway swaybg waybar wofi foot wayvnc sunshine haruna dolphin jq
```

Optional apps:

```bash
sudo pacman -S --needed chromium
```

For Brave Origin Nightly on Arch, use an AUR helper:

```bash
paru -S brave-origin-nightly-bin
```

Stremio is commonly installed as a Flatpak:

```bash
flatpak install flathub com.stremio.Stremio
```

## Browser Profile Isolation

Do not launch your main browser profile directly inside the streamed desktop if the same browser is already open in KDE. Chromium-based browsers usually attach to the already-running profile process, which can make windows appear in the wrong session.

Use a dedicated streaming profile:

```bash
brave-origin-nightly --user-data-dir="$HOME/.config/brave-origin-headless-stream"
```

Generic pattern:

```bash
$BROWSER --user-data-dir="$HOME/.config/headless-stream-browser"
```

Examples:

```bash
brave-browser --user-data-dir="$HOME/.config/brave-headless-stream"
chromium --user-data-dir="$HOME/.config/chromium-headless-stream"
vivaldi-stable --user-data-dir="$HOME/.config/vivaldi-headless-stream"
```

## uinput Permissions

Sunshine needs `/dev/uinput` for virtual keyboard, mouse, and controller input:

```bash
sudo modprobe uinput
echo uinput | sudo tee /etc/modules-load.d/uinput.conf
echo 'KERNEL=="uinput", GROUP="input", MODE="0660", OPTIONS+="static_node=uinput"' | sudo tee /etc/udev/rules.d/85-sunshine-uinput.rules
sudo usermod -aG input "$USER"
sudo udevadm control --reload-rules
sudo udevadm trigger --name-match=uinput
```

Log out and back in, or reboot, so the group membership applies.

## Local Layout

The local setup uses:

```text
~/.config/sway-apollo/config
~/.config/waybar-apollo/config
~/.config/waybar-apollo/style.css
~/.config/sunshine-headless/sunshine.conf
~/.local/bin/start-apollo-sway-vnc
~/.local/bin/stop-apollo-sway-vnc
~/.local/bin/stream-desktop-control
~/.local/bin/stream-browser
~/.local/bin/stream-stremio
```

The names still include `apollo` in a few places because this setup started as an Apollo experiment. The working streaming backend is Sunshine.

## Controls

Inside the streamed desktop:

```text
Super+Space       app launcher
Super+D           movies folder
Super+H           Haruna
Super+B           browser with isolated stream profile
Super+S           Stremio
Super+Return      terminal
Super+Shift+Q     close focused window
Super+F           fullscreen focused window
Super+Shift+Space toggle floating
Super+Shift+E     exit the headless Sway session
```

From KDE, use the desktop shortcut or run:

```bash
stream-desktop-control
```

## Notes

- Sway is intentionally minimal and light. It does not provide a full KDE-style taskbar or classic window buttons.
- Use `Super+Shift+Q` to close the focused window.
- Use `Super+Space` for the app launcher.
- If you want a traditional window manager with titlebar buttons, use a headless `labwc`, Openbox, or LXQt session instead of Sway.

## Troubleshooting

Check processes:

```bash
pgrep -af 'sunshine|sway-apollo|wayvnc'
```

Check listening ports:

```bash
ss -ltnup | grep -E ':(47984|47989|47990|48010|5901)\b'
```

Check logs:

```bash
tail -n 200 "$HOME/.config/sunshine-headless/sunshine.log"
tail -n 200 "$HOME/apollo-sway.log"
```

If Moonlight says `network error`, first check whether Sunshine crashed. A client-side network message can be caused by a host-side streaming process crash.
