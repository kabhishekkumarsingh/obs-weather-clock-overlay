# OBS Weather & Clock Overlay

Single-file animated weather + IST digital clock overlay. Weather data by Open-Meteo.com (no API key).

## Run locally
Double-click `index.html` to preview in a browser (needs internet for weather, fonts, icons).

## Add to OBS Studio
1. Sources → **+** → **Browser**.
2. Tick **Local file**, click **Browse**, pick `index.html`.
3. **Width: 1920**, **Height: 1080**.
4. Leave **Custom CSS** empty (the page is already transparent). Remove OBS's default `body { background-color: rgba(0,0,0,0) ... }` only if you added custom CSS before.
5. Untick "Shutdown source when not visible" and "Refresh browser when scene becomes active" for 24/7 use.
6. Place the source above your video layer, size it to fill the canvas (Ctrl+F = fit to screen).

## Change the city
Open `index.html`, find `const CONFIG = {` and edit `city: "Patna"`.
- Any name works ("Delhi", "Tokyo", "London") — it's looked up automatically.
- Or add your own entry in `CITIES` with exact lat/lon.
- Or no file editing: in OBS set Local file off and use URL `file:///.../index.html?city=Delhi`.

## Customize
All options are in `CONFIG`: unit (C/F), clockFormat (12/24), theme (dark/light/glass),
position (6 spots), animationIntensity (off/low/medium/high), showHumidity / showWind /
showSunriseSunset, fontScale, width.

URL parameters also work: `?theme=dark&position=top-right&clock=24&intensity=low&scale=1.2&width=900`

Colors: edit the `[data-theme="..."]` blocks at the top of the `<style>` (`--accent`, `--accent2`, `--card`, `--text`).
Sky tints: `[data-sky="..."] .sky` rules. Sun/cloud/fog speeds: `animation-duration` in `.sun .rays`, `.c1–.c3`, `.fog i`.
Rain/snow/star counts: `base` values in `build()` inside the `FX` block.

## Notes
- Clock keeps running even if the weather API fails; last good weather is shown (and cached) while offline and refreshes automatically when internet returns.
- Weather refreshes every 10 minutes. Animations use transform/opacity and a 15–30 fps canvas to stay light.
- Fonts (Google Fonts) and icons (Font Awesome via cdnjs) are third-party assets with their own open licenses (OFL / Font Awesome Free); all graphics and animations here are original. Check licenses yourself before commercial use.

## Built-in nature sound
Synthesised live with Web Audio (no audio files): birds by day, crickets (jhingur) at night, rain and thunder when the weather is wet/stormy.
- In OBS Browser source tick **Control audio via OBS** so the sound reaches your stream.
- Turn off with `natureSound: false` in CONFIG or `?sound=0`; volume `soundVolume` or `?vol=0.4`.
- In a normal browser, click once on the page (or the "Tap for nature sound" button) to start audio.
