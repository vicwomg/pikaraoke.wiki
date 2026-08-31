This howto was written by @romeo1984. Original discussion post is [here](https://github.com/vicwomg/pikaraoke/discussions/406)

*Instructions updated August 2026 for PiKaraoke 1.23.0. The hardware and OS versions below are from the original build and were last verified on hardware in October 2024.*

***

So, I've been running PiKaraoke since it was first posted. It has undergone a necessary evaluation that allowed for ease of supportability and portability across platforms. My particular use case was to have a Pi device that was a dedicated karaoke machine that was easy to use and share with friends who also liked my parties and wanted to have their own device for their own parties. The original pikaraoke version can be installed on a server-only OS that output video directly to the video port on my pi4 device. I also have 65,000 CDG files that I had to have because there were a lot of obscure songs that don't have a more modern MP4 version out there on YouTube.

Because there are several people here who have the same use case as me, I decided to create this How-To that achieves both adaptability and functionality in line with what the code authors are trying to do here. I intend to care and feed this thread as long as I can keep up with code releases.

**What this How-To is NOT:**
If you have a different requirement, then this is not a help board. Please seek your own solution. You can post your issue as long as you found a solution and you think others can benefit from it. As an example, WiFi configuration seems to be an on-going issue for some people. Being I use Ethernet, I a not interested in seeing issues about your WiFi configuration - Please use the "Issues" section.

Here we go!

**My Requirements:**
1. Pi 4
2. Argon Case and Remote
3. The device is hooked up to an HDMI port on my 65" TV full-time
4. Use the 3.5mm headphone jack - Connected to an EQ and mixer, then to a stereo system
5. Needs to play both MP4 and CDG files
6. No system boot-up messages
7. Party members can also access pikaraoke on my private network
8. The device connects to Ethernet
9. No Desktop Env

**Skills required:**
1. Know how to install an OS onto a pi device
2. Have an understanding of Linux
3. Can use some SSH client
4. Can use Nano or VI to edit files

**My Bill of Materials:**
1. Pi4 4 GB RAM
2. Argon-1 Case
3. Argon SSD add-on (They also have an NVE version)
4. Argon Remote
5. 500 GB SSD Stick (because I have 300GB in karaoke files)

**Versions**
1. Platform == Raspberry Pi 4 Model B Rev 1.4
2. PiKaraoke == 1.23.0 (the release these instructions target)
3. OS == Debian 1:6.6.20-1+rpt1 (2024-03-07) (bookworm)
4. chromium-browser == Chromium 122.0.6261.89 Built on Raspbian, running on Raspbian 12
5. ffmpeg == 5.1.6-0+deb12u1+rpt1
6. yt-dlp == installed by pip alongside PiKaraoke; 2026.07.04 or newer

**Upgrading from an older version of this guide?** Read the "Notes for people upgrading" section at the bottom first. PiKaraoke moved its config file and added a song database since this page was first written, and the service file below no longer runs as root.

## Steps

### 1. Install the OS

Switch the Pi-4 boot source from SD to USB.

Install the OS Image on the 500GB drive. FullPageOS Image from here: https://unofficialpi.org/Distros/FullPageOS/nightly/

Get the IP address and SSH of the device. I use my networking system to see what new IP address is on my network.

### 2. Update the OS then reboot

```
sudo apt-get update && sudo apt-get upgrade -y
sudo reboot
```

### 3. Install ffmpeg

```
sudo apt-get install ffmpeg -y
```

### 4. Install PiKaraoke

Follow the pikaraoke install instructions. Create a .venv directory in the homedir:

```
python -m venv ~/.venv
source ~/.venv/bin/activate
pip install pikaraoke
```

### 5. Install a JavaScript runtime

This is new and it is not optional. yt-dlp needs a JS runtime to solve YouTube's player challenges, and without one your searches will work but some downloads will silently fail. PiKaraoke accepts Deno, Node.js, Bun or QuickJS, and picks whichever it finds.

```
sudo apt-get install nodejs -y
```

To confirm PiKaraoke found it, check the startup log for a warning beginning "No js runtime is installed".

### 6. Create the systemd service

```
sudo nano /etc/systemd/system/pikaraoke.service
```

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
ExecStart=/home/pi/.venv/bin/pikaraoke --headless --download-path /home/pi/pikaraoke-songs --enable-folder-browsing --keep-awake
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

What changed from the older version of this file, and why:

- **`User=pi`, not `User=root`.** PiKaraoke now keeps its config file, its song database and its generated cookie-signing secret in `~/.pikaraoke`. Running as root hides all of that in `/root/.pikaraoke`, where the `pi` user cannot reach it, and makes every downloaded song root-owned. The one thing you lose is the Shutdown and Reboot buttons in the web UI, which need root; the Argon remote and the physical button still work. If you would rather keep those buttons, set `User=root` and `Group=root` back, and just know your database lives in `/root/.pikaraoke`.
- **`Environment="HOME=/home/pi"`** so `~/.pikaraoke` resolves. systemd does not always set `HOME` for a service user.
- **No `--volume`.** Volume is now a stored preference. Set it once from the web UI and it survives reboots. Leaving `--volume 0.75` in this file overwrites your setting on every restart, which is maddening halfway through a party.
- **No `--high-quality`.** Same reason, with a sting: PiKaraoke treats an absent on/off flag as "leave the stored value alone", so once `--high-quality` has run once it stays on, and removing it from this file will *not* turn it back off. Turn it on from the Settings page instead, where you can also turn it off.
- **No `--admin-password`.** See step 9 - passing it here re-sets the password on every boot and logs out every device.
- **`--enable-folder-browsing`** adds a Folders view to the Songs page, which is what you want if you keep CDG and YT in separate directories (step 14).
- **`--keep-awake`** holds an idle inhibit so a long queue does not get interrupted by the system idling out. Worth having in headless mode, where there is no local player window doing it for you.
- **`--headless`** still works and is still correct. It is an alias for `--hide-splash-screen`, and `pikaraoke --help` lists both.

Install the service:

```
sudo systemctl enable pikaraoke.service
```

**Troubleshooting tip:** If you have to make changes to the pikaraoke.service file, you have to reload the service in order for the changes to load:

```
sudo systemctl --system daemon-reload
```

### 7. Point the kiosk at the splash page

```
sudo nano /boot/firmware/fullpageos.txt
```

Replace the default page with this:

```
http://localhost:5555/splash?scale=2
```

Two things to note.

The old version of this page used `?confirm=false`. **That does nothing now** - PiKaraoke tests the browser's autoplay policy itself and only shows the Confirm button if the test fails. The fix is a Chromium flag instead, in step 8a.

`?scale=2` is the replacement for the old `--force-device-scale-factor` trick. It scales the logo, QR code, session name, up-next box and score screen without touching the video, so the video still fills the panel. Start at 2 on a 65" set and adjust to taste - it takes a decimal, so `1.5` and `2.5` are both fine.

### 8. Chromium flags

```
sudo nano ~/scripts/start_chromium_browser
```

a. **Autoplay.** Add to the `flags=()` section:

```
--autoplay-policy=no-user-gesture-required
```

Without this, Chromium blocks the first video from playing and the splash screen sits there showing a Confirm button that nobody can click on a TV with no mouse. This is the same flag PiKaraoke passes when it launches its own browser on a desktop.

b. If you used `--force-device-scale-factor=4.0` from the previous version of this guide, **remove it**. `?scale=` in step 7 does the same job better.

### 9. Set an admin password

PiKaraoke now refuses host-only actions - player controls, song editing, shutdown - unless you are signed in as the admin. With no password set, everyone on your network is the admin, including whichever guest finds the reboot button.

Reboot into the web UI, go to Settings, and set the password there. It takes effect immediately and persists.

Do not put `--admin-password` in the service file. It re-sets the password on every boot, which logs out every phone in the room, and it leaves the password sitting in plain text in a file anyone with SSH can read.

The splash screen on the TV keeps working without signing in - it is meant to be public.

### 10. First boot

```
sudo reboot
```

**The first startup after installing or upgrading will take a while.** PiKaraoke scans your whole library into a database before the UI comes up. With 65,000 files on a USB SSD this is minutes, not seconds, and it happens once - later boots load instantly and sync in the background. Do not assume it has hung.

**Troubleshooting Tip:** If you turn on your pikaraoke device and the loading screen hangs, use SSH to query the service and logs to see what the error is:

```
sudo service pikaraoke status
journalctl -u pikaraoke.service
```

**At this point, pikaraoke should work.** Try searching for a YouTube file to play. If search returns results but downloads fail, go back to step 5.

### 11. Get the audio working

a. Set the Audio Out to 3.5 Headphone Jack

```
sudo raspi-config
```

`1 System Options -> S2 Audio -> 69 Headphones -> OK -> Finish`

b. Setup ALSA and default volume - The system volume needs to be set or you may experience your speakers overdriving if you try and adjust the karaoke volume in the application.

Check devices by running this, because it may move depending on which OS or pi device you are using:

```
aplay -l
```

Look to see what device and subdevices the bcm2835 Headphones jack is on:

```
card 0: vc4hdmi0 [vc4-hdmi-0], device 0: MAI PCM i2s-hifi-0 [MAI PCM i2s-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 1: vc4hdmi1 [vc4-hdmi-1], device 0: MAI PCM i2s-hifi-0 [MAI PCM i2s-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 2: Headphones [bcm2835 Headphones], device 0: bcm2835 Headphones [bcm2835 Headphones] **<-- Card #2 Device #0**
  Subdevices: 8/8
  Subdevice #0: subdevice #0
  Subdevice #1: subdevice #1
  Subdevice #2: subdevice #2
  Subdevice #3: subdevice #3
  Subdevice #4: subdevice #4
  Subdevice #5: subdevice #5
  Subdevice #6: subdevice #6
  Subdevice #7: subdevice #7
```

Edit the ALSA config to match the above settings:

```
sudo nano /usr/share/alsa/alsa.conf
```

```
defaults.ctl.card 2
defaults.pcm.card 2
defaults.pcm.device 0
defaults.pcm.subdevice 0
```

Install the PulseAudio utilities so we can set the default volume (your level may be different. Start with 70%):

```
sudo apt install pulseaudio -y
sudo reboot
```

Set the volume:

```
amixer set Master 70%
sudo alsactl store
```

### 12. Change the loading page (optional)

Here is my custom graphic. Click to download and transfer the "loading" graphic file via SCP to `/home/pi/loading.png`:

![loading](https://github.com/user-attachments/assets/94713da7-2afd-4750-8a3c-9241667b08af)

```
sudo nano /opt/custompios/scripts/run_onepageos
```

```
feh --bg-scale /home/pi/loading.png
#feh --bg-center /opt/custompios/background.png
```

![363741102-f77131ab-808d-481d-9d33-e375cf452075](https://github.com/user-attachments/assets/4a7d4714-f759-4405-b713-93f01605cdf6)

### 13. Remove the Linux system messages when booting up

```
sudo nano /boot/firmware/cmdline.txt
```

Change: `consoleblank=1`

### 14. Install the Samba share (optional)

Note that the User will depend on your OS install. I like to organize my MP4s and CDGs in separate directories. Notice that the pikaraoke startup switch will send the downloaded MP4s to `/home/pi/pikaraoke-songs/`, and `--enable-folder-browsing` in step 6 is what makes those subdirectories browsable in the web UI.

Create the directories and apply world permissions (this is for ease of functionality. You can tighten this down if you wish):

```
mkdir /home/pi/pikaraoke-songs/CDG
mkdir /home/pi/pikaraoke-songs/YT
sudo chmod 0777 /home/pi/pikaraoke-songs/CDG
sudo chmod 0777 /home/pi/pikaraoke-songs/YT
sudo chmod 0777 /home/pi/pikaraoke-songs/
```

```
sudo apt-get install samba samba-common-bin
sudo nano /etc/samba/smb.conf
```

Add the following section:

```
	[karaoke]
	comment = Shared folder
	path = /home/pi/pikaraoke-songs/
	browseable = yes
	writeable = yes
	only guest = no
	force user = pi **<-- This will be the user you configured in the OS that you have been signing in as**
	create mask = 0777
	directory mask = 0777
	public = yes
	guest ok = yes
```

```
sudo service smbd restart
sudo service nmbd restart
```

On your library computer, browse to `\\<ip>\karaoke`. Transfer your files using the share. Sign in as your pi username. In this case, it will be "pi". We will disable this service later.

After a big transfer, PiKaraoke picks the new files up in the background; you do not need to restart it.

### 15. Install ARGON utilities for the Remote and Fan (optional)

```
wget https://download.argon40.com/argon1.sh
sudo chmod 700 argon1.sh
sudo ./argon1.sh
sudo argon-config
```

Set the remote and fan to the desired parameters.

### 16. Disable unnecessary services (some may not exist)

```
sudo systemctl disable lighttpd.service
sudo systemctl disable bluetooth.service
sudo systemctl disable x11vnc.service
```

(This is a work around that corrects a bug in the OS build)

```
sudo mkdir -p /var/lib/userconf-pi
sudo touch /var/lib/userconf-pi/autologin
sudo systemctl set-default graphical.target
```

```
sudo systemctl disable triggerhappy.service
sudo systemctl disable printing.service
sudo systemctl disable splashscreen.service
```

(After your file transfer is complete)

```
sudo systemctl disable smbd.service
sudo systemctl disable nmbd.service
```

### 17. That's it! Reboot and see if everything works

![366640863-9b338e65-e08a-4689-97df-d4ca71d3db6c](https://github.com/user-attachments/assets/d0b9629b-6b75-4bcc-b42d-7862028880cf)

## Notes for people upgrading from the older version of this guide

**Your config moved.** PiKaraoke keeps `config.ini` and its song database in `~/.pikaraoke` now, not in the working directory. It migrates an old `config.ini` automatically the first time it starts, but only for the user it runs as.

**If you are switching the service from `User=root` to `User=pi`,** move your data across before the first restart, or you will start with an empty database and lose your stored preferences:

```
sudo systemctl stop pikaraoke
sudo cp -a /root/.pikaraoke /home/pi/.pikaraoke
sudo chown -R pi:pi /home/pi/.pikaraoke /home/pi/pikaraoke-songs
sudo systemctl start pikaraoke
```

**Streaming format changed.** The default is now HLS, which is easier on a Pi. If you hit playback trouble that you did not have before, `--streaming-format mp4` puts the old behaviour back.

**Other flags worth knowing about**, all settable from the Settings page rather than the service file: `--screensaver-timeout` (default 300s, `0` disables it), `--show-splash-clock`, `--hide-url` and `--hide-overlay` for a cleaner TV, and `--enable-mic-passthrough` if you want singers to hear themselves through the Pi rather than through your mixer. Run `pikaraoke --help` for the full list, which is a lot longer than it was in 1.5.1.
