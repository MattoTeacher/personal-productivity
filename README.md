# Matt's Productivity Tools

Small, simple browser tools for everyday work jobs. Each tool is a single HTML file in its own folder: no installs, no build steps.

Coded by Claude (Anthropic's AI assistant) from Matt Sanders' ideas and testing. Feel free to copy and adapt.

## Folder layout

```
index.html            ← home page with links to every tool
timer/
  index.html          ← Classroom Timer
  sounds/             ← put timer sound files here
pdf-organiser/
  index.html          ← PDF Page Organiser
```

## Adding a sound to the Classroom Timer

1. Upload the audio file (mp3 works best) to `timer/sounds/`. Keep the name simple: lower case, no spaces, e.g. `dolphin.mp3`.
2. Open `timer/index.html` and find the `SOUNDS` list near the top of the `<script>` section.
3. Copy the example line, remove the `//` at the start, and fill it in:

```js
{ id: "dolphin", name: "Dolphin", file: "sounds/dolphin.mp3",
  credit: "Dolphin clicks by Creator Name", source: "https://where-you-downloaded-it", licence: "CC0" },
```

- `id`: a short one-word name (used in bookmark links)
- `name`: what people see in the menu
- `credit`, `source`, `licence`: shown automatically in the credits on the timer page

Sounds appear in the menu in the order they're listed, and the first one is a good place for your favourite.

## Pop-out window

The timer's **Pop out** button opens a small timer window to keep beside your slides. In Chrome and Edge it uses a picture-in-picture window that stays on top of other apps; other browsers get a normal pop-up window. The main timer tab must stay open, because the timer and sounds run from there.

## Bookmark links for the timer

Settings can go in the web address, e.g.

```
timer/?time=5&warn=3,1&final=15&sound=chime&warnsound=beep
```

| Setting | Meaning |
|---|---|
| `time` | minutes (decimals allowed, e.g. `2.5`) |
| `warn` | minutes left for each warning, comma separated |
| `final` | seconds of final countdown (`0` = off) |
| `sound` / `warnsound` | sound `id` from the list (`none` for no warning sound) |
| `flash=0` | steady border instead of pulses |

The "Copy a bookmark link" button on the timer page builds this for you.

## Credits

- DSEG7 seven-segment font by Keshikan (SIL Open Font Licence), embedded in the timer page
- VT323, IBM Plex Mono and IBM Plex Sans via Google Fonts (SIL Open Font Licence)
- Lucide icons (ISC Licence)
- pdf-lib (MIT), PDF.js by Mozilla (Apache 2.0) and SortableJS (MIT), loaded from jsDelivr by the PDF Page Organiser
