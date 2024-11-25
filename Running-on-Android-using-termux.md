Thanks to contributor @jepes1981 for getting Android support working!

---

Install the Termux App via https://f-droid.org/en/packages/com.termux/ (available for Android 5.0 and above) or from Google Play via https://play.google.com/store/apps/details?id=com.termux (may be limited to newer OS)

Open the Termux App (A terminal emulator similar to linux)

## Optional (but recommended):

Select a repo that is closer to your geographical location, otherwise downloading might be slow:
```
termux-change-repo
```

Follow the UI to select the repo closest to you.

Update the packages using the command:
```
pkg update && pkg upgrade
```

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