# OPTOTYPE

A hands-free sentence composer. Words bloom around the centre of a dark field; you
choose one by pointing at it with your head and holding still. The look is a
projected eye-chart — duochrome red for aiming, green for committing.

It is a single static page. No build step, no bundler, no server.

**[Live demo](https://barnickelus.github.io/Nod-type/)** (once Pages is enabled — see below)

---

## Two input modes

**Touch** — the default, and always available. Tap a word to commit it. No camera,
no dwell timer, no crosshair.

**Head** — active only while the camera is running *and* a face is being tracked.
A crosshair follows your head pose; resting it on a word fills a green ring, and
the word commits when the ring closes (700 ms). Iris offset is mixed in at low
gain as a fine trim on top of the coarse head pointer, so small corrections don't
require moving your neck.

The two bottom sliders set pointer gain for horizontal and vertical travel — turn
them up if you can't reach the edges of the bloom, down if the crosshair is
twitchy. **Eye assist** toggles the iris trim.

### Calibrating

1. Press **Start camera** and allow the permission prompt.
2. Look at the centre of the screen with your head in a neutral, comfortable pose.
3. Press **Center**. That pose becomes the origin — everything is measured
   relative to it.

Re-centre any time you shift in your seat. The `Face` LED shows tracking state.

### Layout

Seven predicted words sit on the eight-slot ring, ranked outward from the top:
the likeliest word is largest and heaviest, so probability is legible as visual
weight before you read anything. Two utility petals sit at the bottom —
**⌫ undo** removes the last word, **. stop** ends the sentence and starts a
new one.

---

## Running it

Head tracking needs a camera, and browsers only grant camera access on a **secure
origin** — HTTPS or `localhost`. Opening `index.html` as a `file://` URL gives you
touch mode only.

Locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

On GitHub Pages: **Settings → Pages → Build and deployment → Source: GitHub
Actions**. The workflow in `.github/workflows/pages.yml` publishes the repo root
on every push to `main`.

---

## Word prediction

Out of the box the composer runs on **built-in word lists** — a set of sentence
starters plus a small bigram table. Fully usable, deliberately generic.

For real predictions, point it at an endpoint that returns them. It speaks a
minimal contract:

```
POST  { "context": "The morning", "n": 7 }
->    { "words": [ { "w": "light", "p": 0.31 }, ... ] }
```

A plain array of strings works too. Configure the URL either way:

```
https://your-site/?api=https://your-proxy.example/predict   # sticky, saved locally
```

```html
<script>window.OPTOTYPE_PREDICT_URL = 'https://your-proxy.example/predict';</script>
```

Pass `?api=` with an empty value to clear it. The `Predict` LED lights when a
response actually came back from the endpoint; when it's dark you're on the
built-in lists. Any failure — bad URL, offline, non-2xx — degrades silently to
those lists rather than stalling the composer.

**Why an endpoint and not a direct API call?** A static page cannot hold an API
key: everything it ships is public, and `api.anthropic.com` doesn't serve CORS
to arbitrary browser origins regardless. The key has to live somewhere you
control. `examples/predict-worker/` is a ~100-line Cloudflare Worker that does
exactly that and nothing else:

```bash
cd examples/predict-worker
npm install
npx wrangler secret put ANTHROPIC_API_KEY
npx wrangler deploy
```

It calls the Messages API with `claude-opus-5` at low effort (this fires on every
committed word, so latency is the experience) and a JSON schema so the response
needs no parsing guesswork. Set `ALLOWED_ORIGIN` in `wrangler.toml` to your Pages
origin before using it for anything real — the default `*` lets any site spend
your tokens.

---

## Dependencies

Two, both from CDN, both loaded at runtime:

- [MediaPipe FaceMesh](https://github.com/google-ai-edge/mediapipe) — 468-point
  face mesh plus refined iris landmarks
- Google Fonts — Instrument Serif for the composed line, Archivo (variable) for
  the petals, whose weight axis carries the probability encoding

Camera frames are processed in the browser and never leave the device. The only
thing that goes to a prediction endpoint, if you configure one, is the sentence
text itself.

---

## Layout

```
index.html                      the whole app
examples/predict-worker/        optional prediction proxy
.github/workflows/pages.yml     deploys the repo root to GitHub Pages
```
