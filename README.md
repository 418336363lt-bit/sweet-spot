# Sweet Spot

A 90-second baseball batting mini game that trains esports aim: the bat's
sweet spot is your crosshair. Track the pitch, put the barrel on the ball,
and release to swing — position and timing are judged together, exactly like
a flick shot. Lay off bad pitches to score EAGLE EYE points: plate
discipline is trigger discipline.

Built for the Cloud9 x JetBrains "Sky's The Limit" Hackathon 2026,
Category 3 — Event Mini Game.

## How to play

Open `index.html` in any modern browser. No build step, no dependencies,
no network needed.

- **Aim** with the mouse: the gold ring is your barrel's sweet spot
  (the ring *is* the judgement radius; the inner ring is the perfect band).
- **Hold** the mouse button to set, **release** to swing. Release timing
  feels like a real swing trigger — one swing per pitch, spam clicking
  just whiffs.
- **Touch (phone):** relative trackpad-style aiming — drag anywhere on
  screen and the crosshair follows your finger's movement (no fixed
  finger-to-crosshair offset, so your finger never hides the barrel);
  release to swing. Crosshair range extends about two ball diameters
  beyond the strike zone. **Space** also swings.
- A run is 3 innings of ~30 seconds. Each inning hides 1–2 **golden
  balls** (any contact scores double points) and 1–2 **silver balls**
  (solid contact immediately pops a 1-of-3 upgrade choice: Power /
  Barrel / Eye / Focus, stackable). Foul, whiff or take a silver ball
  and the reward is gone — upgrades are earned, never automatic.
- Pitches: fastball (straight and quick), curveball (late sideways break —
  correct your tracking in the last fraction), changeup (starts like a
  fastball, then floats — don't swing early). Roughly a quarter of pitches
  are outside the zone: taking them earns EAGLE EYE points (+150, more with Eye upgrades), chasing them
  is a miss. Taking a strike is a CALLED STRIKE.
- Contact is graded by barrel position **and** swing timing: both perfect
  is a HOME RUN, one good is a hit, marginal contact fouls off. The crack
  of the bat gets brighter the better you barrel it.
- Settlement shows score, hits, home runs, average timing error (ms),
  plate-discipline %, best streak and rank (S/A/B/C), plus a local
  leaderboard stored in `localStorage`.

## Booth / Pro difficulty

Two modes, selectable on the start screen, remembered between runs, with
separate leaderboards:

| | Booth | Pro |
|---|---|---|
| Pitch flight time (innings 1–3) | 1140 / 960 / 790 ms | 920 / 750 / 600 ms |
| Timing windows (perfect/good/marginal) | ±68 / 155 / 260 ms | ±45 / 110 / 195 ms |
| Bad-pitch rate | 22% | 28% |
| Rank thresholds S/A/B/C | 12000 / 9000 / 6000 / 3500 | 16000 / 11500 / 7500 / 4500 |

Booth is tuned so a first-time event visitor can connect and chase an S;
Pro is tuned for competitive players, where sub-200 ms reactions still
have to respect the changeup. Play Again resets instantly for the next
player in line.

## Why it trains an esports skill

- **Aim tracking:** the curveball's break is concentrated in the last part
  of its flight, forcing a late tracking correction like a strafing target.
- **Flick timing:** dual position+timing judgement mirrors flick-shot
  accuracy; average timing error is reported in milliseconds.
- **Trigger discipline:** bad pitches bait you exactly like a peek you
  shouldn't take — holding fire scores points.

Depth cues make the pitch readable from a true behind-the-plate camera:
accelerating ball growth, a ground shadow that converges on the ball,
a motion trail, a contracting approach ring, a rising whoosh, and a
lingering marker where the previous pitch landed.

## Tech

- Single self-contained `index.html` (~91 KB): Canvas 2D rendering,
  original code-drawn art (no external assets, no team/league branding),
  procedural WebAudio music and SFX (stadium-rock loop that intensifies
  per inning; contact-graded bat crack retuned from a reference recording's spectrum), `localStorage` leaderboards.
- Works offline; desktop mouse is the primary input (booth/judges),
  phone touch uses relative aiming (above) with a responsive
  portrait/landscape layout.

## JetBrains tools

The game was prototyped first, then finished in a genuine **WebStorm**
session on the author's office PC on 2026-12-31: whole-project code
inspections were run (14 warnings, 20 weak warnings, no fatal errors),
and the author added the `theme-color` meta tag by hand in the editor.
The resulting `.idea` project files are committed in this repo
(`workspace.xml` excluded per JetBrains' own `.gitignore`). Junie is not
available in mainland China, so it was not used.

## Licence

MIT — see `LICENSE`.
