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

**On Vercel**

Import this repository as a new project. There is nothing to configure: no framework, no build
command. Every push to `main` goes live by itself.

`vercel.json` does two things there:

- It asks search engines not to list the site (`X-Robots-Tag: noindex`). Remove that line if the
  invitation should be findable.
- It lets browsers keep the pictures for good, so a second visit starts at once. This is safe
  because, on a `*.vercel.app` address, the page asks for every picture with a version on the end
  (`haldi/a00.webp?v=1`). **When any picture file changes, raise that number**: it is the `VQ`
  line near the top of the script in `index.html`. If the site moves to its own domain, add that
  domain to the same line.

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
`.nojekyll` tells GitHub Pages to serve the files untouched. `vercel.json` is only read by Vercel.
