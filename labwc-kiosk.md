Turn a Raspberry Pi into a dedicated PiKaraoke machine that boots straight to the splash screen on your TV. This is an alternative to the [FullPageOS kiosk](FullPageOS-kiosk) guide that runs on a normal, trusted 64-bit Raspberry Pi OS instead of the 32-bit FullPageOS image. It uses labwc, the Wayland compositor that current Raspberry Pi OS ships by default, to show the splash fullscreen.

You will type a handful of commands over SSH. You can copy and paste each block as-is. The commands assume the default user `pi`; if you chose a different username, use yours wherever you see `pi`.

Steps 1 to 6 give you a working machine. Everything after that is optional.

## What you need

- A Raspberry Pi 4 or newer. (The Pi 5 has no headphone jack, so use HDMI or a USB sound adapter for audio.)
- A microSD card, or a USB SSD if your song library is very large.
- The Pi connected to a TV by HDMI, and to your network by Wi-Fi or Ethernet.

You should be able to flash an SD card, find the Pi's address on your network, and connect to it with SSH.

## 1. Install Raspberry Pi OS

Open **Raspberry Pi Imager** on your computer.

1. For the operating system, choose `Raspberry Pi OS (other)` > **`Raspberry Pi OS Lite (64-bit)`**.
1. Click the gear / **Edit Settings** and set a hostname, turn on SSH, create the `pi` user with a password, and enter your Wi-Fi details.
1. Write the card, put it in the Pi, and power it on.

Find the Pi's address in your router's list of connected devices, then connect to it:

```
ssh pi@<the Pi's address>
```

## 2. Install the kiosk compositor and browser

Paste this in. It updates the Pi, installs the kiosk software, and reboots:

```
sudo apt-get update && sudo apt-get full-upgrade -y
sudo apt-get install -y labwc xwayland wtype
sudo apt-get install -y chromium-browser || sudo apt-get install -y chromium
sudo usermod -aG input,tty pi
sudo reboot
```

- `labwc` is the Wayland compositor that fills the TV with a single app. It is the same one current Raspberry Pi OS uses for its desktop, so it is well supported on the Pi.
- `xwayland` lets Chromium draw reliably on the Pi (explained in step 5).
- `wtype` is a tiny tool used in step 5 to hide the mouse pointer.
- Chromium is the browser. Its package is named `chromium-browser` on some Raspberry Pi OS versions and just `chromium` on others, so that line installs whichever one your Pi has. (Nothing to choose; it sorts itself out.)

Wait a minute for the reboot, then SSH back in.

## 3. Install PiKaraoke

```
sudo apt-get install -y ffmpeg nodejs
curl -fsSL https://astral.sh/uv/install.sh | sh
~/.local/bin/uv tool install pikaraoke
```

To update PiKaraoke in the future: `uv tool upgrade pikaraoke`, then `sudo systemctl restart pikaraoke`.

## 4. Make PiKaraoke start on boot

Create its service file:

```
sudo nano /etc/systemd/system/pikaraoke.service
```

Paste this in, then save with `Ctrl+O`, `Enter`, and exit with `Ctrl+X`:

```
[Unit]
Description=pikaraoke
After=network-online.target sound.target
Wants=network-online.target

[Service]
Type=simple
User=pi
Group=pi
WorkingDirectory=/home/pi
Environment="HOME=/home/pi"
Environment="PATH=/home/pi/.deno/bin:/home/pi/.local/bin:/usr/local/bin:/usr/bin:/bin"
ExecStart=/home/pi/.local/bin/pikaraoke --headless
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

`--headless` tells PiKaraoke not to open its own browser, because the kiosk opens one for it. Turn the service on:

```
sudo systemctl enable pikaraoke.service
```

## 5. Make the splash screen appear on the TV

This has three small parts: a script that opens the splash, two labwc config files that launch that script and hide the mouse pointer, and the autologin that starts labwc on boot.

### 5a. The launch script

```
nano /home/pi/kiosk.sh
```

Paste this in, then save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`):

```
#!/bin/bash
# Wait until PiKaraoke is ready, then open it fullscreen on the TV.
until curl -sf http://127.0.0.1:5555/ >/dev/null; do
    sleep 2
done

# Use whichever Chromium this Pi has (the package name varies).
CHROMIUM=$(command -v chromium-browser || command -v chromium)

exec "$CHROMIUM" \
    --kiosk \
    --ozone-platform=x11 \
    --autoplay-policy=no-user-gesture-required \
    --disable-session-crashed-bubble \
    --disable-infobars \
    --disable-dev-shm-usage \
    --app=http://127.0.0.1:5555/splash
```

Make it runnable:

```
chmod +x /home/pi/kiosk.sh
```

`--ozone-platform=x11` is deliberate. On current Raspberry Pi OS, Chromium's newer native-Wayland mode mis-sizes the page on the Pi: the splash shows up tiny in the top-left corner with the rest of the screen black. Running Chromium in X11 mode, through the `xwayland` you installed in step 2, fills the screen correctly. labwc is still the Wayland compositor; only the browser inside it uses X11.

### 5b. Tell labwc what to run

Create labwc's config folder and its two files:

```
mkdir -p /home/pi/.config/labwc
```

First, `autostart`, which labwc runs when it starts:

```
nano /home/pi/.config/labwc/autostart
```

```
/home/pi/kiosk.sh &
sleep 1 && wtype -M logo -k h -m logo &
```

Then `rc.xml`, which defines a key combination that hides the pointer:

```
nano /home/pi/.config/labwc/rc.xml
```

```
<?xml version="1.0"?>
<labwc_config>
  <keyboard>
    <keybind key="W-h">
      <action name="HideCursor"/>
    </keybind>
  </keyboard>
</labwc_config>
```

labwc has no "hide the cursor" setting you can switch on directly, but it does have a `HideCursor` action you can bind to a key. The `rc.xml` binds it to Super+H, and the second `autostart` line presses that combination for you a second after labwc starts (that is all `wtype` does). The phantom pointer that the TV's HDMI connection creates then disappears.

### 5c. Start labwc automatically on boot

```
sudo raspi-config
```

Go to `System Options` > `Boot / Auto Login` > **`Console Autologin`**, then choose `Finish` (say no to rebooting for now).

Open your login file:

```
nano /home/pi/.bash_profile
```

Add these lines at the bottom, then save and exit:

```
if [ "$(tty)" = "/dev/tty1" ] && [ -z "$WAYLAND_DISPLAY" ]; then
    exec labwc
fi
```

This logs in on the TV and starts labwc, which runs the `autostart` file you just wrote. If you SSH in later, you still get a normal command prompt.

A note on splash size: if the overlays (logo, QR code, up-next box) look too big or too small for your TV, you can scale them without changing the video size. Add `?scale=1.5` to the end of the `--app=` URL in `kiosk.sh` (try numbers between `1` and `2`), or set it later in PiKaraoke's Settings.

## 6. First boot

```
sudo reboot
```

The very first start is slow, because PiKaraoke is cataloguing your songs. On a big library this can take a few minutes; after that, boots are quick.

When the splash screen appears on the TV, pick up your phone, open the web address shown on screen, and go to **Settings** to:

- Set an **admin password** (without one, anyone on your network can shut the Pi down).
- Turn on **Keep awake** and set the **volume**.

Then search for a song and play it. Audio plays through HDMI by default.

## Troubleshooting

- **Splash appears tiny in the top-left corner, rest of the screen black.** Chromium is running in native-Wayland mode. Check that the launch line in `kiosk.sh` says `--ozone-platform=x11` (not `wayland`), and that XWayland is installed: `sudo apt-get install -y xwayland`.
- **The mouse pointer is still visible.** Make sure `wtype` is installed and that `~/.config/labwc/rc.xml` contains the Super+H keybind. If it still shows, the keypress may be firing before the screen is ready: edit `~/.config/labwc/autostart` and change `sleep 1` to `sleep 3`.
- **Black screen, no splash.** To see Chromium's own errors, add `> /home/pi/kiosk.log 2>&1` to the end of the `--app=` line in `kiosk.sh`, reboot, then SSH in and run `cat /home/pi/kiosk.log`. If the log mentions permissions, run `groups pi` and make sure `video`, `render`, `input` and `tty` are listed.
- **"Unable to connect" on the TV.** PiKaraoke has not started. Check it with `sudo systemctl status pikaraoke`.
- **Search works but songs will not download.** Run `sudo systemctl daemon-reload`, then `sudo systemctl restart pikaraoke`.
- **The first song shows a Confirm button nobody can press.** The `--autoplay-policy=no-user-gesture-required` line in `kiosk.sh` is missing or mistyped.

For anything else, see the general [Troubleshooting](Troubleshooting) page.

## Optional: Shutdown and Reboot buttons

PiKaraoke's on-screen Shutdown and Reboot buttons need permission to power the Pi. Check whether you already have it:

```
sudo -n true
```

If that prints nothing, you are done. If it asks for a password, run these three lines to grant it (the middle line checks the file is valid before installing it):

```
cat <<'EOF' > /tmp/pikaraoke
pi ALL=(root) NOPASSWD: /usr/bin/systemctl --no-ask-password poweroff, /usr/bin/systemctl --no-ask-password reboot
EOF
sudo visudo -cf /tmp/pikaraoke
sudo install -m 0440 -o root -g root /tmp/pikaraoke /etc/sudoers.d/pikaraoke
```

Only run the last line if the middle line printed `parsed OK`.

## Optional: audio through the headphone jack

This works the same as on any Raspberry Pi, so follow the audio section of the [FullPageOS kiosk](FullPageOS-kiosk) guide. Start the volume around 70%, since 100% can distort small speakers.

## Optional: copy songs over the network

To add songs from another computer, install Samba and share the `pikaraoke-songs` folder. The Samba section of the [FullPageOS kiosk](FullPageOS-kiosk) guide has the steps.
