# Install pikaraoke globally

Note that this may conflict with other python packages, so is best suited for a standalone pikaraoke server:

```
pip install pikaraoke --break-system-packages
```

# Set up a pikaraoke autolaunch

## Raspberry Pi

```
mkdir /home/pi/.config/autostart
nano /home/pi/.config/autostart/pikaraoke.desktop
```

If you installed pikaraoke globally with pip, setting the contents of that file to this should work:

```
[Desktop Entry]
Type=Application
Name=Pikaraoke
Exec=/home/pi/.local/bin/pikaraoke
```

## OSX

// todo

## Windows

// todo