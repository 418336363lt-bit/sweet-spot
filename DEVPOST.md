# Sweet Spot — Devpost draft

**Category:** 3 — Event Mini Game
**Tagline:** The bat's sweet spot is your crosshair. A 90-second batting
game that trains aim tracking, flick timing and trigger discipline.

## Inspiration

Every FPS player knows the sweet spot: the exact point where crosshair,
target and click timing line up. Baseball has the same point — the barrel
of the bat. We asked what happens if you judge a swing exactly like a
flick shot: crosshair position plus release timing, nothing else. Add bad
pitches you must not chase, and plate discipline becomes trigger
discipline. The idea came from a former school baseball player who wanted
the swing mechanics to be *right*, not decorative.

## What it does

A complete 90-second run: 3 innings against a pitcher throwing fastballs,
late-breaking curveballs and deceptive changeups from a true
behind-the-plate camera. You aim the barrel ring with the mouse, hold to
set, release to swing. Position and timing are graded together — barrel
it perfectly for a home run, get under it for a foul, chase a pitch
outside the zone and whiff, or lay off and bank EAGLE EYE points. Each inning hides 1–2 golden balls (contact
scores double) and 1–2 silver balls — solid contact on silver
immediately pops a one-of-three stackable upgrade choice (Power /
Barrel / Eye / Focus); foul, whiff or take it and the reward is gone,
so upgrades are earned under pressure, never handed out between innings. The settlement screen reports score, hits, home runs, average
timing error in milliseconds, plate-discipline percentage, best streak
and an S/A/B/C rank, with a persistent local leaderboard.

Two difficulties fit the event floor: **Booth** (slower pitches, wider
timing windows — a first-timer can connect within three pitches and chase
an S) and **Pro** (600 ms third-inning heat, ±45 ms perfect window —
built for competitive players). Separate leaderboards, one-click reset
for the next person in line, understandable with zero tutorial: the first
three pitches are slow and centred so anyone makes contact.

## How we built it

One self-contained HTML file: Canvas 2D, original code-drawn art, and
fully procedural WebAudio — a stadium-rock loop that speeds up each
inning, a whoosh that rises as the pitch approaches, and a bat crack
whose brightness grades your contact quality (retuned by analysing the
spectrum of a real reference recording — dominant ~1.6 kHz, 30–50 ms
decay — after playtests said the first version sounded metallic). No assets, no dependencies,
runs offline in any browser.

JetBrains tooling: the finishing session was done in **WebStorm** on
the author's office PC on 2026-12-31 — whole-project inspections run
(14 warnings, no fatal errors) and a hand-made `theme-color` meta edit,
with the resulting `.idea` project files committed in the repo. Junie is
unavailable in mainland China and was not used.

## Challenges we ran into

**Making depth readable.** From behind the plate a pitch travels
top-to-bottom of the screen, so distance is invisible — early versions
were pure guesswork and trained nothing. We fixed it in layers: the ball
grows with accelerating perspective, its ground shadow converges on it,
a trail lengthens as it nears, an approach ring contracts onto the
arrival point, the whoosh rises in pitch, and the previous pitch's
landing spot lingers for a moment as a reference.

**Camera and proportions.** The scene went through many iterations:
offset camera → true centre behind-the-plate axis; high broadcast angle →
low catcher-eye height so pitch height reads directly against the strike
zone; strike zone, plate and batter's boxes re-anchored to real
proportions (zone = knees to chest, plate width ≈ a quarter of batter
height) after playtests where the box could, quote, "fit an elephant".

**Honest swing mechanics.** The batter is a simple stick figure by
design, but the motion had to be correct: side stance, left leg lifts as
the pitcher releases, stride plants before contact, hips rotate first
and drive toward the pitcher, bat whips through a near-horizontal plane.
A former player playtested every version and rejected anything that read
as a vertical chop or lateral lunge — including one version where the
wrong leg lifted.

## Accomplishments we're proud of

- Dual position+timing judgement that genuinely feels like a flick shot,
  with millisecond timing-error feedback on the settlement screen.
- Late-break pitch design: curveball movement concentrated in the final
  fraction of flight, changeup that baits early swings — reaction
  training, not memorisation.
- Calibration from real playtests: Booth S for a casual run (after one
  final easing pass when two A runs said it was a touch tight),
  consistent B on Pro for an experienced player — headroom where it
  should be. Final playtest verdict: the loop is coherent and, quote,
  "the more you play, the more hooked you get."
- Everything procedural and self-contained: ~91 KB, zero assets, instant
  booth reset.

## What we learned

Simple figures, correct motion: players forgive stick figures instantly
but feel wrong mechanics immediately. Depth in a 2D view is a design
problem with concrete solutions (shadow convergence did more than any
scaling curve). And difficulty should be tuned from a distribution of
runs, never one — Booth/Pro split came from watching where S ranks were
too easy and where B was the honest ceiling.

## What's next

Submission packaging; screenshots and a
≤3-minute demo video. Phone play already uses relative trackpad-style
touch aiming (drag anywhere, release to swing) so the finger never
hides the barrel. Longer term: the same reaction core could wear other
skins for wider audiences.

## AI workflow bonus story

This game was built by a small human+AI team with clear roles. **Muse**
acted as commander and lead developer: design, code, difficulty maths,
and final judgement on every change. **Gemini** (free-tier API) was
brought in specifically as *eyes* — reviewing screenshots for proportion
and perspective errors Muse cannot see in its own coordinate-drawn art.
**Felton**, the human, was the baseball-mechanics authority and final
visual judge: every animation was playtested against his playing
experience, and his annotated screenshots drove the camera rework. The
loop was honest about its limits: Gemini's suggestions were adopted only
after checking them against coordinates — two were rejected (moving the
strike zone off the plate; a foot-on-the-line call that the geometry
disproved). AI proposed, evidence disposed, the human decided what felt
right.
