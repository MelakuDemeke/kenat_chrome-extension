# kenat_chrome_extention

Ethiopian calendar new-tab extension — Geez clock, weather, agenda, todos, countdowns, quick links, and search with suggestions. Works in **Chrome** and **Firefox**.

## Develop (Chrome)

```bash
npm install
npm run dev
```

Then in Chrome → `chrome://extensions` → **Load unpacked** → select the `dist/chrome` folder (CRXJS writes an HMR build there while Vite runs on `http://localhost:5173`).

Keep `npm run dev` running while developing. Reload the extension after changing `manifest.config.ts` or `background.ts`.

## Develop (Firefox)

```bash
npm run dev:firefox
```

Then in Firefox → `about:debugging` → **This Firefox** → **Load Temporary Add-on…** → select `dist/firefox/manifest.json`.

## Production build

Chrome:

```bash
npm run build
```

Load unpacked from `dist/chrome/` (or zip that folder for distribution).

Firefox:

```bash
npm run build:firefox
```

Load temporary add-on from `dist/firefox/manifest.json`.

Both:

```bash
npm run build:all
```

Do **not** ship a build produced only by `npm run dev` / `npm run dev:firefox` — those point at localhost.

## Features

- Ethiopian calendar + Geez/Arabic/Roman clock
- Weather drawer (Open-Meteo)
- Agenda, countdown, and to-do widgets
- Quick links (browser bookmarks / local)
- Search with live suggestions (Google, DuckDuckGo, Bing, YouTube)
- Themes, accent color, wallpaper modes

## Branding

- Chrome package / extension name: **kenat_chrome_extention**
- Firefox package name: **kenat_extension**
- Version: **1.0.0**

## Privacy

See [PRIVACY.md](./PRIVACY.md).

## Fonts

- **Outfit** — used for UI (`public/fonts/Outfit.ttf`)
- **Hibur Mono** — Ethiopic UI (`public/fonts/HiburMono-Regular.ttf`)

Confirm license terms of each font before commercial store distribution.

## Wallpaper photos

Daily Unsplash landscape URLs are hardcoded for the photo wallpaper mode. Follow [Unsplash license](https://unsplash.com/license) attribution guidelines where required.
