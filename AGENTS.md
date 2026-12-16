# BEATMATCH: rules for AI agents

Music-themed match-3 phone game. The owner does not write code, so explain everything in plain English and give exact steps.

## Hard rules
1. Work only on the `astra-test` branch. Never commit to, merge into, or push to `main`. `main` is the live game.
2. Do not push, open a pull request, or deploy unless the owner says so.
3. Never spend money: no paid assets, fonts, services, APIs or subscriptions. Free only.
4. No API keys, passwords or PINs in this repo. It is public.
5. Do not remove or simplify a feature to make a redesign easier. If something has to go, ask first.
6. Report bugs honestly, including ones you could not fix. Do not say something works unless you ran it.

## Files
There is no build step or package install. These files are served as they are.
- `index.html`: the whole game (CSS, HTML, JS and embedded tile art). Some lines are huge base64 images, so search it instead of printing it all.
- `sw.js`: offline support. `index.html` and `version.json` must always come from the network first.
- `version.json`: build number for the self-updater.
- `manifest.webmanifest` and the PNG icons: home-screen install.

The game code is divided by `/* ===== NAME ===== */` comments: SAVE, AUDIO, DRAWING, CHARACTERS, STORY, UI helpers, BOOSTERS / SHOP, STUDIO, MATCH-3 CORE, BOOTLEG BANDIT, POP-UP EVENT, RETENTION LOOP, CONCERT BACKDROP, TOUR MAP, LAYOUT + LOOP, WIRING.

## Do not break
- **Player saves.** Progress is in localStorage under `beatmatch_v2`. Do not rename the key or change the meaning of existing fields. New fields need defaults in `DEF`, and old saves must still load.
- **Updates.** Keep the "Update ready" button and the self-updater at the bottom of `index.html`. `BUILD` in that script and `build` in `version.json` must be the same value. If they differ, the game keeps reloading itself. Leave both alone unless the owner asks for a release, then change both together.
- **Offline play and home-screen install on iPhone.**

## Controls and gameplay (decided)
- Swipe to swap. Never tap-then-tap.
- A 2x2 square of matching tiles makes a power-up (Metronome).
- One tap fires a power-up. Swiping two together makes a combo.
- Unused Drop charge carries over to the next level.
- Difficulty must be fair. No level or boss should need paid continues to beat.
- Boosters are bought with in-game coins. Do not add real payments.

## Look
- It is a phone game first: portrait, 480px max width, and it has to respect iPhone safe areas.
- Nothing may scroll left to right at any screen size.
- No full-screen flashes and no board border pulsing on the beat. The owner had both removed. The ring on the DROP button is the only beat cue.
- It should feel like a polished, original mobile game, not a generic template. Do not copy another game's art, characters or logos.
- Text must be readable at 320px wide. Tap targets should be at least 44px.
- The owner judges by how it looks and plays. Show screenshots, not descriptions.

## Testing
Serve the folder with any static server (for example `python -m http.server 8000`) and open it in a browser. Do not open the file directly, because the updater and offline support need a server.

Before calling anything done:
- Load it with a fresh save and with an existing save. No console errors in either.
- Check the five screens (home, game, event, popup, map) at 320x568, 390x844 and 1366x768.
- Play a level through a win and a loss. Test swipes, each power-up, the Drop and the boosters.
- Open the shop, studio fixes, album, daily gift, quests, Gig Rush and settings.
- Confirm it does not reload in a loop on the home screen.

`window.__bm` exposes helpers for testing. Call `__bm.preLevel(n)` before `__bm.startLevel(new Set())`.

## When you finish
Commit to `astra-test` and report: what changed, bugs found, bugs fixed, what you tested, what you could not test, and before/after screenshots of the five screens.
