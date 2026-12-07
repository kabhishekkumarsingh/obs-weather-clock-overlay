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

### Sound credits (CC BY-SA — paste into your YouTube description)
Real recordings from Wikimedia Commons, used under Creative Commons Attribution-ShareAlike:
- "Birdsong morning 01" by Matutinho — CC BY-SA 4.0 — https://commons.wikimedia.org/wiki/File:Birdsong_morning_01.ogg
- "Asian Koel warbles" by Jappalang — CC BY-SA 3.0 — https://commons.wikimedia.org/wiki/File:Asian_Koel_warbles.ogg
- "Field cricket Gryllus pennsylvanicus" by Thatcher — CC BY-SA 3.0 — https://commons.wikimedia.org/wiki/File:Field_cricket_Gryllus_pennsylvanicus.ogg
- "Rain (1)" by ezwa — Public domain — https://commons.wikimedia.org/wiki/File:Rain_(1).ogg
- "Lluvia y truenos desde la ventana 01" by Luis Alvaz — CC BY-SA 4.0 — https://commons.wikimedia.org/wiki/File:Lluvia_y_truenos_desde_la_ventana_01.mp3
- "Thunder 01" by Amuzujoe — CC BY-SA 4.0 — https://commons.wikimedia.org/wiki/File:Thunder_01.ogg
- "Cicada WG" by L. Shyamal — CC BY-SA 3.0 — https://commons.wikimedia.org/wiki/File:Cicada_WG.ogg

The files are in `audio/`. They are cut into slices, cross-faded and layered at slightly different speeds so the loop does not feel repetitive. If they fail to load, a synthesised sound is used instead.

### Sound changes with time and weather
Relative to today's sunrise/sunset: dawn chorus → busy morning → quiet noon → lively afternoon (koel) → evening (birds fade, crickets begin) → night crickets → quieter small hours. Weather changes it too: rain / thunderstorm / fog / snow mute the birds and add rain, thunder or wind (wind follows the real wind speed). The "Now playing" tag text follows the same states (edit them in `CONFIG.sounds`).

### Other cities and local time
`?city=New%20York` shows that city's weather and its **own local time**, sunrise/sunset, day/night scene and sound. Force a timezone with `?tz=Europe/Moscow`.
