# #FYP — Tap to 100

A single shared tap counter, live across every device/tab currently on the page.
Tap the icon (or anyone else does, from anywhere) → it grows from 70% to 150% of
the stage → at 100 taps it bursts into particles, plays `burst.mp3`, and after
3 seconds the logo + slogan appear. Stays on the logo screen until someone enters
the passcode to reset.

## Files

```
index.html          ← everything: markup, styles, logic (single file)
assets/logo.png      ← revealed at 100 taps
assets/burst.mp3      ← plays on burst
```

## How the shared state works

There is no server — GitHub Pages only hosts static files. Instead, `index.html`
talks directly to a **Firebase Realtime Database** from the browser:

- `state/{count, celebrated}` — the shared counter and whether it has hit 100.
- `presence/{clientId}` — one entry per open tab, removed automatically on
  disconnect, used to show "N here now".

Every connected tab listens for changes, so a tap on one phone updates the
counter, ring, music tempo, and (at 100) the burst animation on every other
open tab simultaneously.

### Firebase Realtime Database rules

In the Firebase console → Realtime Database → **Rules**, use:

```json
{
  "rules": {
    "state": { ".read": true, ".write": true },
    "presence": { ".read": true, ".write": true }
  }
}
```

⚠️ **Heads up:** because this is a static site with no server, the Firebase
config keys *and* the reset passcode (`101613`) are visible to anyone who
views the page source or opens dev tools. The passcode is a light deterrent
against accidental resets, not real security — anyone determined can bypass
it or write to the database directly. Don't reuse this Firebase project for
anything sensitive.

## Deploying to GitHub Pages

1. Push this folder's contents to a GitHub repo (keep `index.html` and
   `assets/` at the same level — `assets/` at the repo root, or inside
   whichever folder you point Pages at).
2. Repo → **Settings → Pages** → Source: deploy from a branch → pick
   `main` (or your branch) and `/ (root)` → Save.
3. Your page will be live at `https://<username>.github.io/<repo>/`.

No build step, no dependencies to install — it's plain HTML/CSS/JS plus the
Firebase SDK loaded from a CDN.

## Notes / things to know

- **Audio autoplay:** browsers block sound until a user interacts with the
  page, so it opens on a "Join in" screen — tapping that button both starts
  the ambient music and dismisses the overlay.
- **Music:** fully procedural (Web Audio API oscillators/noise), no audio
  file needed for it. Tempo rises from ~92 BPM to ~170 BPM as the shared
  count climbs to 100, with extra hi-hats and a melodic layer kicking in
  past the halfway point.
- **Late joiners:** if someone opens the page after it already hit 100, they
  land straight on the logo/slogan screen (no replayed burst) until it's
  reset.
- **Reset:** bottom-right button → passcode `101613` → sets the shared
  counter back to 0 for everyone.
- **Caption:** the slogan auto-shrinks its font size on load/resize so it
  always stays on one line, at any screen width.
- Respects `prefers-reduced-motion`.
