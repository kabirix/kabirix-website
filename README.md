# kabirix-website

Source for [kabirix.azimulkabir.com](https://kabirix.azimulkabir.com), the home page of Kabirix, publisher of the Android apps Actua, Kor and Sotorko.

Plain static HTML with no build step. Cloudflare Pages deploys every push to `main`.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The page |
| `styles.css` | Responsive website styles |
| `assets/actua-preview.webp` | Optimized app preview from the [Actua repository](https://github.com/azimul-kabir/actua/blob/main/artwork/actua-hero.png) |
| `favicon.svg` | Favicon (K with a wider gap so it stays open at 16 px) |
| `apple-touch-icon.png` | 180×180 home-screen icon |
| `assets/logo-light.svg` | Full logo for light backgrounds (ink `kabir`, indigo `ix`) |
| `assets/logo-dark.svg` | Full logo for dark backgrounds (white `kabir`, light-indigo `ix`) |
| `assets/wordmark-dark.svg` | Two-tone wordmark for the website header and footer |
| `assets/wordmark-white.svg` | All-white wordmark for coloured backgrounds that clash with light indigo, such as the Kor Facebook cover |
| `assets/mark.svg` | The K on its own |
| `assets/icon.svg`, `assets/icon-512.png` | White K on indigo, full square. Use for Google Play and the GitHub org avatar |
| `assets/icon-rounded.svg` | Rounded-corner icon for places that don't mask corners |

## Brand colours

| Name | Hex |
| --- | --- |
| Ink | `#111A2E` |
| Indigo | `#4038C0` |
| Light indigo (dark backgrounds) | `#8F89FF` |

Wordmark: Plus Jakarta Sans ExtraBold, converted to outlines in the logo files.

## Local preview

```sh
python3 -m http.server 8000
```
