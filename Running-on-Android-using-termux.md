Thanks to contributor @jepes1981 for getting Android support working!

---

Install the Termux App via https://f-droid.org/en/packages/com.termux/ or from Google Play via https://play.google.com/store/apps/details?id=com.termux

Open the Termux App (A terminal emulator similar to linux)

Optional (but recommended):

Update the packages using the command:
```
pkg update && pkg upgrade
```

Install python and ffmpeg:

```
pkg install python ffmpeg
```

From this point onwards, you only need to follow the installation for Raspberry pi / Linux / OSX in the readme via `pip install pikaraoke`. Note that Android will only run in headless mode. 