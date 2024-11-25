Thanks to contributor @jepes1981 for getting Android support working!

---

Install the Termux App via https://f-droid.org/en/packages/com.termux/ (available for Android 5.0 and above) or from Google Play via https://play.google.com/store/apps/details?id=com.termux (may be limited to newer OS)

Open the Termux App (A terminal emulator similar to linux)

## Optional (but recommended):

Run the following command to select a package repo that is closer to your geographical location, otherwise downloading might be slow. Follow the UI to select the location closest to you:
```
termux-change-repo  
```

Next, update the packages using the command:
```
pkg update && pkg upgrade
```

Note that screen off and backgrounding the app might halt the network connection, so keep it open while it completes.

## Install python and ffmpeg:

```
pkg install python ffmpeg
```

## Install Pikaraoke via pip:

From this point onwards, you only need to follow the installation for Raspberry pi / Linux / OSX in the readme via 

```
pip install pikaraoke
```

Then launch with 

```
pikaraoke
```

Current known issues:
- Will only run in headless mode. 
- Transposing doesn't work (ffmpeg needs to be recompiled with lib-rubberband
- Backgrounding/screen off will halt network connectivity

## Fixing transposing issues (advanced)

You will need to re-compile ffmpeg with the `librubberband` feature to allow pitch shifting.

Install git and rubberband

```
pkg install git rubberband
```

Git clone the Termux packages repo, then set it up:

```
git clone https://github.com/termux/termux-packages.git
cd termux-packages
./scripts/setup-termux.sh
```

edit the file `./packages/ffmpeg/build.sh` For simplicity, this is using the nano editor:

```
nano ./packages/ffmpeg/build.sh
```

Find the line `$TERMUX_PKG_SRCDIR/configure` and underneath it, add the following line to enable `librubberband` in the compilation. You may just want to add it where it fits in alphabetically with the other enabled libraries:

```
--enable-librubberband \
```

Ctrl+X to save and quit nano. 

Uninstall ffmpeg (if already installed) then rebuild:

```
pkg uninstall ffmpeg
./build-package.sh -I ffmpeg
```

This will take 10 minutes or more on a slower device. After it's done, run `ffmpeg` and it should list `--enable-librubberband` in its configuration output. Relaunch pikaraoke and it should now support transposing!

