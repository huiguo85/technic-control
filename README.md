# Technic hub control

Drive LEGO Technic hubs over Bluetooth with sliders, or with programs written in advance.
Plain HTML and JavaScript. Nothing to build or install.

## Computer
Open `index.html` in Chrome or Edge on Windows, Mac or ChromeOS. Press **Connect hub**.

## Phone or tablet
Browsers only allow Bluetooth on `https` pages, so put this folder on any static web host
(GitHub Pages, Netlify, Cloudflare Pages) and open its address:
- Android: Chrome. Menu > Add to Home screen installs it, and it then works offline.
- iPhone and iPad: the free Bluefy browser. Safari and Chrome there have no Web Bluetooth.

## Hubs
- Uses LEGO Wireless Protocol 3: Technic Hub (88012), and also City and Boost hubs.
- Technic Move Hub (88019) support is experimental. It may need pairing in the system's
  Bluetooth settings, and its steering may need calibrating.
- SPIKE Prime and Mindstorms Robot Inventor hubs use another protocol and will not connect.
- Close the LEGO app first. A hub talks to one app at a time.
