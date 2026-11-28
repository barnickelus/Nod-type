# OPTOTYPE

A sentence composer for people who can't speak. Compose by tapping, typing, or
pointing with your head and holding a slow blink — then press **speak** and the
sentence is said aloud. Words bloom around the centre of a dark field; the look
is a projected eye-chart — duochrome red for aiming, green for committing.

Two static pages, no build step, no bundler, no server: a setup page that grants
the camera, calibrates the pointer and configures predictions, and the composer
itself.

**[Live demo](https://barnickelus.github.io/Nod-type/)**

---

## Setup page

`index.html` is a three-step setup, and the front door. Nothing in it is required —
every step can be skipped, and the composer still works by touch on built-in word
lists.

1. **Camera** — reports whether the origin is secure *before* you press anything,
   then requests the camera and loads the face tracker. Failures are named
   (permission refused, no camera, camera busy) rather than left opaque.
2. **Calibrate** — sets the neutral pose and tunes pointer gain against a live
   preview that uses the composer's own mapping and ring layout. Try to touch all
   eight rings: reaching them here means reaching the petals there.
3. **Predictions** — takes a prediction endpoint, saves it, and tests it against
   the real contract, showing the words that come back.

What it captures is written to `optotype.*` keys in this browser's local storage,
which the composer reads on load, so a pointer calibrated here arrives there
already centred. The camera grant carries over too — the composer opens straight
into head mode rather than asking again. The `Setup` link in the composer's bottom
strip comes back.

---

## Two input modes

**Touch** — the default, and always available. Tap a word to commit it. No camera,
no dwell timer, no crosshair. The **Touch only** toggle in the strip strips the
page down to just this — every head-tracking control disappears and the camera
never runs. It's sticky across reloads, and `app/?mode=touch` links straight to
it (`?mode=head` switches back).

**Head** — active only while the camera is running *and* a face is being tracked.
A crosshair follows your head pose; iris offset is mixed in at low gain as a fine
trim on top of the coarse head pointer, so small corrections don't require moving
your neck. Committing is a deliberate act, in one of two ways:

- **Blink select** (the default): rest the crosshair on a word, then close your
  eyes and hold them closed for about half a second — the green ring fills and
  the word commits. The pointer freezes the instant your eyes close, so the
  choice can't slide off target, and a natural blink is far too short to
  trigger anything. The closed-eye threshold rides on a rolling baseline of
  your own open-eye reading, so it self-calibrates to your face and lighting.
- **Dwell** (untick Blink select): resting on a word for 700 ms commits it,
  no blink needed.

The two bottom sliders set pointer gain for horizontal and vertical travel — turn
them up if you can't reach the edges of the bloom, down if the crosshair is
twitchy. **Eye assist** toggles the iris trim.

### Calibrating

The setup page does this with a live preview and a reach test, and what it saves
carries over. The composer keeps the same controls for adjusting in place:

1. Press **Start camera** and allow the permission prompt.
2. Look at the centre of the screen with your head in a neutral, comfortable pose.
3. Press **Center**. That pose becomes the origin — everything is measured
   relative to it, and it is saved for next time.

Re-centre any time you shift in your seat. The `Face` LED shows tracking state.

### Layout

The whole screen is the control surface — no small targets anywhere. Five
predicted words each own a **wedge of the field** radiating from the centre
(top, the two diagonals, the two sides), and pointing or tapping anywhere
inside a wedge selects its word: the entire region tints red while aimed at
and flashes green on commit. The likeliest word is largest and heaviest, so
probability is legible as visual weight before you read anything. A small
dead spot at the exact centre is a neutral rest position.

Below the field sits a five-key bar, each key a full-height region of its own:

| Key | Action |
|---|---|
| **⌫ undo** | remove the last word |
| **◂** | back a page of predictions |
| **space** | with a word typed on the keyboard, commit exactly that word; otherwise commit the biggest word shown |
| **more ▸** | your word isn't here: page forward, and past the last page fetch genuinely *new* words (the endpoint is told which to avoid; offline, a spare pool fills in) |
| **. stop** | end the sentence and start the next — it watches the sentence's form and becomes **? stop** when you're asking a question ("What…", "Can…", "How…"), ending it with a question mark instead |
| **🔊 speak** | say the composed text aloud (the browser's own speech synthesis — no network, works offline) |

Between the field and the key bar sits an **on-screen keyboard** (a physical
keyboard works too, no clicking into a field needed). Each letter typed shows
in the centre circle and narrows the predictions to words starting with it;
the wide ⌫ key (or the undo key, or Backspace) peels letters off, and Escape
clears. **Space commits exactly the word you typed**, so anything can be said
even when prediction doesn't offer it — and tapping a suggested completion
commits that instead. With an endpoint configured, the typed root is passed
along so the model ranks real continuations that start with it; offline, a
built-in word list is filtered the same way.

The pad also carries the compass: the likeliest word by name with an arrow at
its wedge (**↑ light · 1/3**) and the page count — so the eye knows where to
go before reading the bloom, and knows when more pages exist.

---

## Running it

Head tracking needs a camera, and browsers only grant camera access on a **secure
origin** — HTTPS or `localhost`. Opening the pages as `file://` URLs gives you
touch mode only; the setup page says so up front instead of letting the permission
prompt fail mysteriously.

Locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000        setup
#      or http://localhost:8000/app/     straight to the composer
```

On GitHub Pages: **Settings → Pages → Build and deployment → Source: GitHub
Actions**. The workflow in `.github/workflows/pages.yml` publishes the repo root
on every push to `main`.

---

## Word prediction

Out of the box the composer runs on a **built-in hierarchical model**. Each
candidate list is ordered by the most specific evidence available, and the
typed root filters every tier:

1. patterns on the last **two** words — "I want" → to, some, more; "Can you" →
   help, get, turn, bring
2. pairs on the last word — "some" → water, food, help, medicine
3. plain frequency of conversational English, with daily-care vocabulary
   ranked high

So "I want some" plus a typed "he" offers *help* first, not a dictionary run
of he/her/head. Fully usable offline; still no substitute for the endpoint,
which reads the whole sentence rather than the last two words.

For real predictions, point it at an endpoint that returns them. It speaks a
minimal contract:

```
POST  { "context": "The morning", "n": 5 }
->    { "words": [ { "w": "light", "p": 0.31 }, ... ] }
```

A plain array of strings works too. Step 03 of the setup page is the easy way to
configure it — it saves the URL and tests it in place. The query string still
works, and is still sticky:

```
https://your-site/app/?api=https://your-proxy.example/predict   # saved locally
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
needs no parsing guesswork. The prompt makes it attend to sentence form — a
question ("What is…", "Can you…") continues with question word order — and the
more-key sends the words already offered so fresh requests never repeat them.
Without an endpoint the composer runs on a small built-in bigram table: usable,
but generic — the endpoint is what makes prediction genuinely contextual. Set `ALLOWED_ORIGIN` in `wrangler.toml` to your Pages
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

## Files

```
index.html                      setup: camera, calibration, prediction endpoint
app/index.html                  the composer — the whole app, one file
examples/predict-worker/        optional prediction proxy
.github/workflows/pages.yml     deploys the repo root to GitHub Pages
```

The composer stays self-contained: it reads the settings the setup page leaves in
local storage, but it has no dependency on that page and works opened on its own.
