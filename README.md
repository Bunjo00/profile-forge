# Profile Forge

A one-page Steam profile designer. Pick a theme, hit randomize or have an AI write it, drop in your own pics and GIFs, and copy the result into your Steam profile.

**Live site:** https://bunjo00.github.io/profile-forge/

## Features
- 8 built-in themes, a randomizer, and a theme maker for your own
- Undo and redo (buttons, or Ctrl+Z and Ctrl+Y)
- Customize the accent color, font, avatar frame, glow and panel darkness, and show or hide sections
- Animated effects, plus an effect maker (shapes, emoji or your own image; fall, rise, drift or twinkle)
- Add fonts by Google Fonts name or by uploading a font file
- Upload an avatar, background and artwork (GIFs animate in the preview, and nothing gets uploaded anywhere)
- Copy-ready Summary and Info Box text, with buttons for Steam's formatting tags and fancy Unicode text (𝐁𝐨𝐥𝐝, 𝓢𝓬𝓻𝓲𝓹𝓽, 𝕲𝖔𝖙𝖍𝖎𝖈, ᴛɪɴʏ ᴄᴀᴘꜱ…) that works on Steam
- **Use any AI**: copies a prompt for ChatGPT, Gemini or any other AI, then you paste its answer back
- Steam artwork maker: draws your name, font, glow and effect into matching main and side pieces, as an animated GIF or a PNG
- Long artwork cutter for the 506 px and 100 px showcase pieces
- Auto-saves everything (pictures included), named saves, and project files you can download and open again later
- Add-on packs and setup codes to share

## Related
Need to crop, resize or edit a picture or GIF first? Use [Glint](https://bunjo00.github.io/glint/), linked from the Your pics & GIFs panel.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole site. No build step. |
| `gifenc.esm.js` | GIF encoder used by the artwork maker (MIT license, by Matt DesLauriers). |
| `addons.json` | Optional. Fonts, effects and themes that load for everyone who visits. Edit it on GitHub to add your own. |

## Adding things for everyone (`addons.json`)
Anything in `addons.json` shows up for every visitor, marked "site". Packs saved from the site with **Add-ons → Add-on packs → Save my pack** use the same format, so you can paste a saved pack's contents straight in.

```json
{
  "fonts":   [ { "name": "Bungee" } ],
  "effects": [ { "id": "hearts", "name": "Floating hearts", "shape": "text", "text": "♥ ♡",
                 "motion": "rise", "count": 40, "speed": 0.8, "size": 7, "sway": 1.2,
                 "useAcc": true, "glow": true } ],
  "themes":  [ { "n": "Candy Arcade", "f": "Bungee", "a": "#ff6ad5", "t": "#fff6fd",
                 "pan": "#2a0f3a", "c1": "#5b2a86", "c2": "#1a0b2e", "fx": "x:hearts",
                 "art": "♥ ─── PLAYER ONE ─── ♥", "dv": "· · · · · ·",
                 "tags": ["sweet tooth, sharp aim"] } ]
}
```

**Fonts:** `name` is any Google Fonts family name. Uploaded font files are stored as `data` (saved packs include them).

**Effects:**
- `shape`: `dot`, `ring`, `petal`, `line`, `text` or `image`
- `motion`: `fall`, `rise`, `drift` or `twinkle`
- `text`: the symbols to use, separated by spaces (for the `text` shape)
- `count` (amount), `speed`, `size` and `sway`: numbers
- `useAcc`: use the theme's accent color; set it to `false` and set `color` to pick your own
- `glow`: `true` or `false`

**Themes:**
- `n`: the theme name
- `f`: the font
- `a`: the accent color
- `t`: the text color
- `pan`: the panel color
- `c1` and `c2`: the top and bottom background colors
- `fx`: a built-in effect (`stars`, `snow`, `petals`, `embers`, `rain`, `bubbles`, `matrix`, `none`), or `x:` followed by the `id` of one of your effects
- `art`: the header decoration
- `dv`: the divider line
- `tags`: taglines for the randomizer

## Run it
Open `index.html` in a browser, or host it with GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
`addons.json` only loads when the site is hosted, not when you open the file directly.
