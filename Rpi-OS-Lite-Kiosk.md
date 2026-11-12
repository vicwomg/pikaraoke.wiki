# RPi OS Lite Installation

> Tutorial originally by @lvmasterrj from [discussion #430](https://github.com/vicwomg/pikaraoke/discussions/430). Updated March 2026.

This guide runs PiKaraoke in kiosk mode using **Raspberry Pi OS Bookworm Lite** (no desktop environment), reducing resource consumption on lower-end Pi hardware (3B+ and up).

## Prerequisites

- Raspberry Pi with Bookworm Lite OS installed via [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- Python 3.10 or newer (included in Bookworm)
- Wi-Fi configured (use `nmtui` after first boot)

> **Note:** During imaging, Raspberry Pi Imager lets you choose a custom username. This guide uses `pi` as the username throughout -- replace it with your own if you chose something different.

## Step 1: Update Repositories

```bash
sudo apt update
sudo apt upgrade -y
```

## Step 2: Install Kiosk Dependencies

These packages provide a minimal X11 session and a browser for the PiKaraoke UI. They are not installed by the PiKaraoke installer, so you need them manually.

```bash
sudo apt-get install --no-install-recommends xserver-xorg xinit openbox chromium unclutter-xfixes -y
```

> **Note:** On older Bookworm images, the package may be called `chromium-browser` instead of `chromium`. If the above fails, try `chromium-browser`.

## Step 3: Install PiKaraoke

The easiest method is the one-line installer, which handles ffmpeg, uv, and PiKaraoke:

```bash
curl -fsSL https://raw.githubusercontent.com/vicwomg/pikaraoke/master/build_scripts/install/install.sh | bash
```

After installation, restart your terminal or run:

```bash
source ~/.bashrc
```

Verify it works:

```bash
pikaraoke --help
```

<details>
<summary>Alternative: manual install with uv</summary>

```bash
# Install ffmpeg
sudo apt-get install ffmpeg -y

# Install uv
curl -fsSL https://astral.sh/uv/install.sh | sh
source ~/.bashrc

# Install pikaraoke
uv tool install pikaraoke
```

</details>

## Step 4: Configure Kiosk Mode

Create `~/.xinitrc`:

```bash
cat << 'EOF' > ~/.xinitrc
#!/bin/sh
xset -dpms
xset s off
xset s noblank

export PATH="$HOME/.local/bin:$PATH"

# Start Openbox window manager
openbox-session &

# Start PiKaraoke server in the background (headless = no auto-browser)
pikaraoke --headless &

# Wait for the server to start
until curl -sf http://localhost:5555/ >/dev/null; do sleep 1; done

# Launch Chromium in kiosk mode pointing at PiKaraoke splash screen
unclutter --timeout 1 --start-hidden & chromium --kiosk --noerrdialogs --disable-infobars --no-first-run \
    --disable-session-crashed-bubble --disable-features=TranslateUI \
    --autoplay-policy=no-user-gesture-required \
    --disable-gpu-compositing --disable-dev-shm-usage \
    http://localhost:5555/splash
EOF

chmod +x ~/.xinitrc
```

This disables screen blanking/power saving, starts PiKaraoke as a headless server, then launches Chromium in full-screen kiosk mode pointing at the PiKaraoke splash screen. The `--autoplay-policy` flag allows video autoplay without user interaction, and `--disable-gpu-compositing` prevents Chromium from crashing on Lite OS (which has no desktop compositor).

## Step 5: Auto-Start on Boot

Create a systemd service to start X automatically. Replace `pi` with your username if different.

```bash
sudo tee /etc/systemd/system/startx.service > /dev/null << EOF
[Unit]
Description=Start X at boot
After=network.target

[Service]
User=pi
Group=pi
Type=simple
Environment=DISPLAY=:0
Environment=XAUTHORITY=/home/pi/.Xauthority
ExecStart=/usr/bin/startx
WorkingDirectory=/home/pi
StandardInput=tty
StandardOutput=journal
StandardError=journal
TTYPath=/dev/tty1

[Install]
WantedBy=multi-user.target
EOF
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable startx.service
```

Reboot to test:

```bash
sudo reboot
```

## Audio Configuration

List available audio devices:

```bash
aplay -l
```

Note the card number for your output device (e.g., card 0, card 1).

Create or edit `~/.asoundrc` to set the default output. Replace the card number as needed:

```bash
cat << EOF > ~/.asoundrc
pcm.!default {
    type hw
    card 0
}

ctl.!default {
    type hw
    card 0
}
EOF
```

## Troubleshooting

- **`pikaraoke` command not found after install:** Make sure `~/.local/bin` is in your PATH. Add `export PATH="$HOME/.local/bin:$PATH"` to your `~/.bashrc`.
- **Chromium package not found:** Try `chromium-browser` instead of `chromium`, or check with `apt-cache search chromium`.
- **Black screen on boot:** Check the service logs with `journalctl -u startx.service` and verify your `.xinitrc` is executable.
- **No audio:** Run `aplay -l` to verify your audio device is detected, and check the card number in `~/.asoundrc`.
