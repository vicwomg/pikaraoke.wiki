A headless pikaraoke server can be accessed on a Chromecast a couple of ways:

First, start a pikaraoke server with the `--headless` option. Make a note of the splash screen URL.

# Method 1: 

## Cast a browser tab (requires a computer with a Chrome browser)

- On computer that is connected to the same wifi, open Chrome browser
- Open the splash screen URL (ex: http://192.168.86.34:5555/splash )
- Cast this tab to your chromecast (cast is under the triple dot menu > Cast, save, and share > Cast )

# Method 2: 

## Open the splash screen on the chromecast browser natively

- On another computer on the same wifi, visit: [URL Cast Receiver - https://demille.github.io/url-cast-receiver/ ](https://demille.github.io/url-cast-receiver/ ) (this is a utility for sending a URL to your chromecast to open it in its native browser)
- Click "start cast session" and select your chromecast
- Select "location" from the dropdown (not "iframe")
- Enter the splash screen URL, but add `?confirm=false` to the end of it to hide the interaction confirmation prompt (ex: http://192.168.86.34:5555/splash?confirm=false )
- Click "send" to tell the chromecast to open this URL in the browser

<img width="768" alt="Screenshot 2025-01-21 at 11 02 56 AM" src="https://github.com/user-attachments/assets/855075bd-701d-4d09-ac3d-47a31abeb718" />


