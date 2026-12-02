# Drone Show Portrait

Turn any photo of you and your person into a **drone light show**: hundreds of glowing drones
lift off over a night city, form a spinning sphere, become a beating heart, and then fly into
your photo, with your own words written in drones underneath. Fireworks included.

Made for an anniversary ("49 months of us"), but it works for any occasion.

- Only the **people** in the photo become drones; the background is removed automatically.
- Works with JPG, PNG and **iPhone HEIC** photos.
- Runs entirely in the browser. **Your photo never leaves your device**; nothing is uploaded.
- Plain HTML + JavaScript. No build step, no server, no account.

## Try it

Open the site, tap **Use your photo** (top right), pick a photo, change the words if you like,
and tap **Start the show**. Tap the sky any time to replay.

The first photo you pick downloads the people-finder model (about 90 MB, once), so it can take
up to a minute. After that it is quick.

## Put it online with GitHub Pages (free)

1. Create a new **public** repository on GitHub (e.g. `drone-show`).
2. Click **Add file → Upload files** and drag in everything from this folder
   (`index.html`, `README.md`, `LICENSE.md`, `.nojekyll`, and the `lib` folder). Commit.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`. Save.
4. After a minute your site is live at `https://<your-username>.github.io/drone-show/`.

Photo upload needs the page to be online (or served by a local web server); browsers block it
when you double-click `index.html` from your computer.

## Make your photo the one everyone sees

By default the show draws a glowing heart until someone picks a photo. To make **your** photo
the default for everyone who opens your link:

1. Make a version of your photo with a transparent background (people only) and save it as
   **`my-photo.png`** or **`my-photo.webp`**. Free tools: remove.bg, or the Photos app on iPhone/Mac
   ("Copy Subject").
2. Upload it next to `index.html` in your repository.

⚠️ Anything in a public repository is public, including that photo.

## Change the words

Use the panel in the page, or change the defaults near the top of the script in `index.html`
(search for `l1: "49 MONTHS"`):

```js
{ l1: "49 MONTHS", l2: "OF US", m1: "Happy anniversary, my love", m2: "49 months & counting" }
```

`l1` / `l2` are written in drones under the photo; `m1` / `m2` are the note at the top.

## How it works

1. The people are cut out of the photo in the browser by
   [@imgly/background-removal](https://github.com/imgly/background-removal-js) (`lib/bgremove.js`).
2. The cut-out is sampled on a honeycomb grid: every dot takes the photo's colour, and its
   brightness comes from the photo's light and shade, with a touch of local contrast so faces read clearly.
3. Every drone is assigned a place in each formation (launch pad → sphere → heart → photo),
   paired so neighbours stay neighbours, then animated on a `<canvas>` with a soft glow.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole show: drones, sky, fireworks, photo → drones |
| `lib/bgremove.js` | People cut-out ([@imgly/background-removal](https://github.com/imgly/background-removal-js) 1.4.5, bundled) |
| `lib/heic2any.min.js` | iPhone HEIC → JPEG ([heic2any](https://github.com/alexcorvi/heic2any), MIT) |
| `my-photo.png` | *Optional*: your cut-out photo, shown by default |

## License

AGPL-3.0 (see `LICENSE.md`), because the bundled background-removal library is AGPL-3.0.
You can use, change and share this freely; if you share a changed version, keep its source open
under the same license. `heic2any` is MIT licensed.

Inspired by [animated-ASCII-portrait](https://github.com/aiwithaarzoo/animated-ASCII-portrait).
