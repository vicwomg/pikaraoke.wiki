Based on a how-to by @romeo1984. Original discussion post is [[here](https://github.com/vicwomg/pikaraoke/discussions/406)](https://github.com/vicwomg/pikaraoke/discussions/406)

*Updated October 2026 for PiKaraoke 1.23.0. Notes marked "after 1.23.0" describe changes already on `master` that arrive in the next release.*

***

FullPageOS is a Raspberry Pi image that boots straight into a full-screen Chromium session with no desktop. That makes it a good fit for a dedicated karaoke machine: the Pi powers on, PiKaraoke starts as a service, and the TV shows the splash screen with nothing else around it. Guests connect from their phones over your network.

Steps 1 to 8 produce a working machine. Everything after that is optional.

## What you need

- A Raspberry Pi 4 or better
- A microSD card, or a USB SSD (with a case or HAT) if your library runs to tens or hundreds of gigabytes
- An HDMI connection to a TV or monitor
- A wired or wireless network connection
- Optional: an [[Argon case](https://claude.ai/chat/0e4e3bea-b021-4ad6-bbfc-cf9c60c60863#optional-argon-case-remote-and-fan)](#optional-argon-case-remote-and-fan) for a remote and fan control, or an amplifier on the [[3.5mm jack](https://claude.ai/chat/0e4e3bea-b021-4ad6-bbfc-cf9c60c60863#optional-audio-through-the-headphone-jack)](#optional-audio-through-the-headphone-jack) (the Pi 5 has no jack; use HDMI or a USB audio adapter)

The guide assumes you can flash a Pi image, use SSH and edit files with `nano` or `vi`.

**Tested on:** Raspberry Pi 4 Model B Rev 1.4, FullPageOS 0.14.0 (bookworm), Chromium 122, ffmpeg 5.1.6, last verified on hardware October 2024. The instructions target PiKaraoke 1.23.0 with yt-dlp 2026.07.04 or newer.

**Upgrading from an older version of this guide?** Read the [[notes for people upgrading](https://claude.ai/chat/0e4e3bea-b021-4ad6-bbfc-cf9c60c60863#notes-for-people-upgrading-from-an-older-version-of-this-guide)](#notes-for-people-upgrading-from-an-older-version-of-this-guide) first.

## Core setup

### 1. Install the OS

If you are booting from a USB SSD, switch the Pi's boot source from SD to USB first.

Write the latest **stable** FullPageOS image to your drive, either:

- **with Raspberry Pi Imager** (easiest): choose `FullPageOS (RC) 64-bit` from the `Other Specific-purpose OS --> Digital Signage and Kiosks` list. Imager also lets you set the username, Wi-Fi and SSH before first boot.
- **by hand**: download the release marked **Latest** on the [[FullPageOS releases page](https://github.com/guysoft/FullPageOS/releases/latest)](https://github.com/guysoft/FullPageOS/releases/latest), which links the image and its checksum.

Avoid the `nightly/` builds (untested or pre-release) and the `no-acceleration` variant (it makes video choppy on a Pi 4 or 5).

Find the Pi's IP address in your router's client list and connect over SSH.

### 2. Update the OS then reboot

```
sudo apt-get update && sudo apt-get upgrade -y
sudo reboot
```

### 3. Install PiKaraoke

Run the project's install script. It installs ffmpeg, a JavaScript runtime and PiKaraoke:

```
curl -fsSL https://raw.githubusercontent.com/vicwomg/pikaraoke/master/build_scripts/install/install.sh | bash
```

Answer **n** when it offers desktop shortcuts; FullPageOS has no desktop.

yt-dlp needs the JavaScript runtime to solve YouTube's player challenges; without it searches work but some downloads silently fail. The script installs Deno into `~/.deno/bin` unless Node.js is already present. PiKaraoke ends up at `~/.local/bin/pikaraoke`. Re-running the command later upgrades it.

**To install by hand instead:**

```
sudo apt-get install ffmpeg nodejs -y
curl -fsSL https://astral.sh/uv/install.sh | sh
~/.local/bin/uv tool install pikaraoke
```

### 4. Create the systemd service

```
sudo nano /etc/systemd/system/pikaraoke.service
```

Replace `pi` with your username throughout if you chose a different one:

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

About that file:

- **It runs as `pi`, not root.** PiKaraoke keeps its config, song database and cookie secret in `~/.pikaraoke`, and your songs stay owned by you. See [[Shutdown and Reboot buttons](https://claude.ai/chat/0e4e3bea-b021-4ad6-bbfc-cf9c60c60863#optional-shutdown-and-reboot-buttons)](#optional-shutdown-and-reboot-buttons) for what this means for those two buttons.
- **`HOME`** makes `~/.pikaraoke` resolve; systemd does not always set it.
- **`PATH`** lets yt-dlp find Deno. A service does not read `~/.bashrc`, so without this line downloads fail from the service even though they work when you run `pikaraoke` by hand.
- **`--headless`** stops PiKaraoke opening its own browser, since FullPageOS provides one. It is deliberately the only option: volume, video quality, keep-awake and almost everything else are stored preferences you set on the Settings page, where they persist and can be changed from a phone mid-party.
- **No `--download-path`.** Songs go to `/home/pi/pikaraoke-songs`. Add `--download-path /mnt/songs` (or similar) only if your library lives elsewhere, such as a mounted SSD.

A flag left in this file is re-applied on every boot and overwrites what you set in the UI. Removing an on/off flag later does *not* turn it off; only the Settings page can.

Enable the service:

```
sudo systemctl enable pikaraoke.service
```

After any later change to the file, run `sudo systemctl daemon-reload` before restarting.

### 5. Point the kiosk at the splash page

```
sudo nano /boot/firmware/fullpageos.txt
```

Replace the default page with:

```
http://localhost:5555/splash?scale=2
```

It takes effect at the reboot in step 8.

`?scale=` sizes the overlays (logo, QR code, up-next box, score screen) without shrinking the video. On a large TV start around `1.5` to `2`; decimals work.

**After 1.23.0:** the splash size is a setting under Settings > Splash screen settings and applies live as you change it, so you can use plain `http://localhost:5555/splash` and adjust it from your phone. A `?scale=` in the URL still works and overrides that setting.

### 6. Chromium flags

```
sudo nano ~/scripts/start_chromium_browser
```

(`~/scripts` is a symlink to `/opt/custompios/scripts/`. If you changed the username, edit `/opt/custompios/scripts/start_chromium_browser` directly.)

Add to the `flags=()` section:

```
--autoplay-policy=no-user-gesture-required
--disable-session-crashed-bubble
--disable-infobars
--disable-dev-shm-usage
```

These match what PiKaraoke uses when it opens its own browser:

- **`--autoplay-policy=no-user-gesture-required`** is the important one. Without it the first video is blocked and the TV shows a Confirm button nobody can click.
- **`--disable-session-crashed-bubble`** stops the "Restore pages?" prompt after the Pi is switched off at the wall.
- **`--disable-infobars`** hides notification strips across the top of the page.
- **`--disable-dev-shm-usage`** avoids Chromium crashes caused by the Pi's small `/dev/shm`.

Duplicates of flags FullPageOS already sets are harmless.

### 7. Set an admin password and keep-awake

With no admin password, everyone on your network can use host-only controls, including shutdown. Open the web UI, go to Settings and set one; it persists across restarts. Don't use `--admin-password` in the service file: it logs every phone out on each boot and leaves the password readable in plain text.

On the same page, turn on **Keep awake** so a long queue isn't interrupted by the machine idling, and set the volume.

The splash screen on the TV needs no sign-in.

### 8. First boot

```
sudo reboot
```

**The first start takes a while.** PiKaraoke scans your library into a database before the interface is ready, which can take minutes on a large library. Later boots are quick.

Then search for a song and play it. If search works but downloads fail, the service can't find the JavaScript runtime: check the `PATH` line from step 4, run `sudo systemctl daemon-reload` and restart the service. After 1.23.0 the Info page names the runtime yt-dlp is using, or says none is installed.

If the loading screen hangs, check the service:

```
sudo service pikaraoke status
journalctl -u pikaraoke.service
```

For anything else, see [[Troubleshooting](https://github.com/vicwomg/pikaraoke/wiki/Troubleshooting#raspberry-pi)](https://github.com/vicwomg/pikaraoke/wiki/Troubleshooting#raspberry-pi).

Audio comes out of the TV over HDMI. If that is what you want, you are done.

## Optional: Shutdown and Reboot buttons

**On 1.23.0** these buttons need PiKaraoke to run as root. As `pi` they announce the shutdown but the Pi stays up. Use the physical power button, or set `User=root` and `Group=root` in the service file (your database then lives in `/root/.pikaraoke`).

**After 1.23.0** they work as `pi`, with nothing to set up, as long as that user has passwordless sudo, which `pi` does on stock Raspberry Pi OS. Check:

```
sudo -n true
```

If that prints nothing, you are done. If it asks for a password, allow just these commands (replace `pi` with your username in the first line):

```
echo 'pi ALL=(root) NOPASSWD: /usr/bin/systemctl --no-ask-password poweroff, /usr/bin/systemctl --no-ask-password reboot, /usr/bin/raspi-config --expand-rootfs' > /tmp/pikaraoke
sudo visudo -cf /tmp/pikaraoke
sudo install -m 0440 /tmp/pikaraoke /etc/sudoers.d/pikaraoke
```

Only run the last line if the second prints `parsed OK`. A broken file in `/etc/sudoers.d/` stops `sudo` working entirely.

If a button is refused, the TV shows "Shutdown failed" (or "Reboot failed"), the song keeps playing, and the service log shows the exact sudoers line needed.

## Optional: audio through the headphone jack

For an amplifier, mixer or stereo on a Pi 4 or earlier. Chromium plays the audio, so what matters is where Chromium's sound goes. Check whether PulseAudio is running:

```
pactl info
```

Whichever route you take, start the volume around 70%. At 100%, turning PiKaraoke up overdrives your speakers rather than getting louder.

**If it prints a `Server Name` line (PulseAudio is running),** run these as your normal user, without `sudo`:

```
pactl list short sinks
pactl set-default-sink <the-headphones-or-analog-sink>
pactl set-sink-volume @DEFAULT_SINK@ 70%
```

PulseAudio remembers both. Reboot once to confirm.

**Otherwise,** run `sudo raspi-config`, go to `System Options` -> `Audio`, pick the headphone entry and reboot. Then:

```
amixer set Master 70%
sudo alsactl store
```

If the output doesn't stay on the jack, find the `bcm2835 Headphones` card number with `aplay -l` (it varies between models), then pin it in `/etc/asound.conf`, not `/usr/share/alsa/alsa.conf`, which package updates overwrite:

```
defaults.ctl.card 2
defaults.pcm.card 2
defaults.pcm.device 0
```

**Microphone passthrough** (`--enable-mic-passthrough`, experimental, must stay in the service file) needs PulseAudio running. If `pactl info` showed it isn't, install it with `sudo apt install pulseaudio -y`.

## Optional: sharing your library over the network

To copy an existing collection across, or add files from another computer later. For separate format folders, create them and turn on **Folder browsing** in Settings:

```
mkdir -p /home/pi/pikaraoke-songs/CDG /home/pi/pikaraoke-songs/YT
```

Install Samba and edit its config:

```
sudo apt-get install samba samba-common-bin
sudo nano /etc/samba/smb.conf
```

Add (with `force user` set to your username):

```
[karaoke]
comment = Karaoke library
path = /home/pi/pikaraoke-songs
browseable = yes
writeable = yes
guest ok = yes
force user = pi
create mask = 0664
directory mask = 0775
```

`guest ok = yes` means no password; fine at home, wrong on a network you don't control. Drop it to require an account created with `sudo smbpasswd -a pi`.

```
sudo service smbd restart
sudo service nmbd restart
```

Browse to `\\<ip>\karaoke` from another computer. PiKaraoke picks up new files in the background. For a one-off transfer, `sudo systemctl disable smbd nmbd` turns Samba off afterwards.

## Optional: a custom loading screen

FullPageOS shows a background image while Chromium starts. Copy a PNG to `/home/pi/loading.png`, then edit:

```
sudo nano /opt/custompios/scripts/run_onepageos
```

Comment out the existing `feh` line and add yours above it:

```
feh --bg-scale /home/pi/loading.png
#feh --bg-center /opt/custompios/background.png
```

An example, contributed by @romeo1984:

![loading](https://github.com/user-attachments/assets/94713da7-2afd-4750-8a3c-9241667b08af)

![363741102-f77131ab-808d-481d-9d33-e375cf452075](https://github.com/user-attachments/assets/4a7d4714-f759-4405-b713-93f01605cdf6)

## Optional: Argon case remote and fan

All Argon cases have fan control; only some include the infrared remote, and the Pi 5 needs its own version of the case. If the script below doesn't match your model, follow Argon's instructions.

```
wget https://download.argon40.com/argon1.sh
sudo chmod 700 argon1.sh
sudo ./argon1.sh
sudo argon-config
```

## Optional: hide the boot messages

```
sudo nano /boot/firmware/cmdline.txt
```

Append to the end of the existing line, separated by a space:

```
quiet loglevel=3 logo.nologo vt.global_cursor_default=0
```

These hide the kernel messages, the raspberry logos and the blinking cursor. **The file must stay a single line**; a stray newline stops the Pi booting.

## Optional: disable unused services

Errors for services your image doesn't have are harmless:

```
sudo systemctl disable lighttpd.service bluetooth.service triggerhappy.service printing.service splashscreen.service
```

(`lighttpd` only serves FullPageOS's default page, which step 5 replaced.)

FullPageOS also runs a VNC server. Unless you use it, turn it off, since it is another way into the machine:

```
sudo systemctl disable x11vnc.service
```

If the Pi then stops at a login prompt instead of starting the kiosk, restore automatic login:

```
sudo mkdir -p /var/lib/userconf-pi
sudo touch /var/lib/userconf-pi/autologin
sudo systemctl set-default graphical.target
```

## Notes for people upgrading from an older version of this guide

**Upgrade PiKaraoke** with:

```
uv tool upgrade pikaraoke
sudo systemctl restart pikaraoke
```

**Service file:** add the `HOME` and `PATH` lines from step 4. Without `PATH`, some downloads fail.

**Moving off a `venv` install:** install with step 3, point `ExecStart` at `/home/pi/.local/bin/pikaraoke`, and delete `~/.venv` once it works. Songs and settings live in `~/pikaraoke-songs` and `~/.pikaraoke`, so they are untouched.

**Config moved** to `~/.pikaraoke`. PiKaraoke migrates an old `config.ini` the first time it starts, but only for the user it runs as.

**Switching the service from root to `pi`:** move your data before the first restart, or you start with an empty database:

```
sudo systemctl stop pikaraoke
sudo cp -a /root/.pikaraoke /home/pi/.pikaraoke
sudo chown -R pi:pi /home/pi/.pikaraoke /home/pi/pikaraoke-songs
sudo systemctl start pikaraoke
```

**Retired settings:** remove `?confirm=false` from the kiosk URL (PiKaraoke now tests autoplay itself) and `--force-device-scale-factor` from the Chromium flags (`?scale=` replaces it without shrinking the video). Replace `consoleblank=1` in `cmdline.txt` with the options in "Hide the boot messages".

**Streaming** now defaults to HLS, which is easier on a Pi. `--streaming-format mp4` restores the old behaviour.

**After 1.23.0, the URL and QR code hide separately.** "Hide the URL" now hides only the URL text. If you had it on, tick "Hide the QR code" as well (or add `--hide-qr-code`) to keep both hidden.

Run `pikaraoke --help` for every option. Most are also on the Settings page, which is the better place to set them.