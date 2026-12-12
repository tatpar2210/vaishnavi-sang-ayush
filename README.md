# Vaishnavi & Ayush, wedding invitation

An animated wedding invitation website. The visitor scrolls (or taps) through the
palace: arrival, welcome, Haldi, Sangeet, the Phere, the Vidaai and a closing namaste.

## Run it

It is a plain static site. There is no build step and nothing to install.

**On your computer**

```
python3 -m http.server 8000
```

Run that in this folder, then open http://localhost:8000

Opening `index.html` by double-clicking it is not supported: most browsers block
the page from reading its picture files when it is loaded straight from disk.
It has to be served over http or https.

**On GitHub Pages**

Settings → Pages → Build and deployment → Deploy from a branch → `main`, folder `/ (root)`.
The site then appears at `https://<user>.github.io/vaishnavi-sang-ayush/`.

Any other static host works the same way: upload the whole folder as it is.

## What is in here

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: markup, styles and script in one file |
| `fonts.css` | The fonts, embedded, so nothing is loaded from other sites |
| `*.webp` in the root | Still pictures and the petal sprites |
| `live/` | Film frames: lake, parking, doors, welcome, veranda, carpet, blessing, car, drive away, namaste |
| `haldi/`, `sangeet/` | Film frames of the four Haldi and four Sangeet moments |
| `phere/`, `vid/` | Film frames of the mandap, the rice rasam and the goodbye |

The page loads the frames by file name, so keep the names and folders as they are.
`.nojekyll` tells GitHub Pages to serve the files untouched.
