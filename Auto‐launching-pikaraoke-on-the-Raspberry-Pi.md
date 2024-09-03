# Install pikaraoke globally

Note that this may conflict with other python packages, so is best suited for a standalone pikaraoke server:

```
pip install pikaraoke --break-system-packages
```

# Set up a pikaraoke.service 

`pi@pikaraoke:~ $ nano /etc/systemd/system/pikaraoke.service`

Add:

```
[Unit]
Description=pikaraoke
After=multi-user.target

[Service]
WorkingDirectory=/home/pi/
Type=simple
ExecStart=/home/pi/.local/bin/pikaraoke --headless --youtubedl-path /home/pi/.local/bin/yt-dlp --download-path /home/pi/pikaraoke-songs --volume 0.75
User=pi
Group=pi
Environment="PYTHONPATH=$PYTHONPATH:/home/pi/.local/lib/python3.11/site-packages"

[Install]
WantedBy=multi-user.target
```