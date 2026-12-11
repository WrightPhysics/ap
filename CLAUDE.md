# ap

Richard Wright's AP Physics C: Mechanics section, served at **wrightphysics.org/ap/** (GitHub Pages from `main`, root, of `WrightPhysics/ap`; the custom domain comes from the `wrightphysics.github.io` repo, so no DNS change). Separate from his Advanced Physics material on the rest of the site.

- `index.html`: the AP hub page, styled like `../wrightphysics.github.io/index.html` (cards, light/dark), with a link back to the home page. Add a card here for each new AP page.
- `sling-siege/`: the AP C Mechanics Sling Siege, started 2026-12-10 as a copy of the Fall Semester game (`../sling-siege/final/`). How the game works (engine, turn loop, scoring, rooms, mastery, leaderboard protocol) is in `../sling-siege/CLAUDE.md`; this file records only what differs.
- `leaderboard.gs` + `LEADERBOARD-SETUP.md`: the AP leaderboard's Apps Script, for its own Sheet.
- `retrieval-question-bank.md`: a readable copy of the quick-review bank (`window.SSR`) for Richard to edit. Keep it and the game in step.

## Rules (Richard's)

- Commit and push only when he asks; use his wording exactly when he gives it. "Push to the demo" = commit, push, then curl + cmp the live file in a sleep-15 loop until it matches.
- g = 10 N/kg, and g only in N/kg (a_g in m/s/s). Accelerations in m/s/s as a stacked fraction (`MPSS` in HTML, `\mpss` in TeX), never m/s².
- Forces use Type-On-By subscripts (`F_{gBE}`: gravitational, on the box, by Earth). Colors: ΣF orange, a red, v green; PMPM x blue, y red.
- Circular motion: ΣF = ma with a_c = v²/R, never ΣF = mv²/R.
- No student names, rosters or class codes in the repo (they live only in the Sheet). Never copy exam, quiz or AP Classroom content into the repo; his practice sets guide the skills and level only. Exception: the three Practice MC sets (`sling-siege/mc-bank.js`), which Richard has the author's permission to publish (12/10). No test rows in his real Sheet.

## What differs from the Fall game

- **Storage keys** (same origin as the Fall game, so they must differ): `ap.player` (sign-in, not shared with the Fall game, Richard 12/10), `apf.*` (queue, board prefs, attempts, level, how-to-play, room tally), `apmp.*` (rooms, pid, name), `ap.mock.*`, BroadcastChannel `apmp`.
- **Sign-in required** (Richard, 12/10): `NEED_SIGN` / `mustSign()` in the game script. With a leaderboard URL set, every mode but the Leaderboard opens the sign-in card first, with no "play without saving". With no URL, nothing to sign in to, so it stays open.
- **`LEADERBOARD_URL`** points at the AP web app (deployed by Richard 12/10 from the "AP Sling Siege leaderboard" Sheet, with Classes and Roster tabs). Sign-in is now required in every mode but the Leaderboard. If he redeploys as a *new* deployment the URL changes; Manage deployments → New version keeps it.
- **Models and skills** (Richard, 12/10): the six Fall models at the AP level plus ETM and MTM, CED Units 1–4 **without 2.6 (gravitation) and 4.2 (impulse)**. 29 question skills (`PLAN`):
  - V CVPM: `xt` (slope of an x–t graph), `rel` (relative velocity: moving walkway, river crossing), `meet`
  - A UAPM: `der` (x(t) → v, a, time at rest by derivatives), `int` (v(t) → Δx or x, a → v by integrals), `kin`, `vt` (piecewise v–t slope and signed area)
  - P PMPM: `launch`, `vec` (speed and direction from components at a time), `dir`, `shot` (bonus)
  - B BFPM: `fbd`, `solve`, `spring` (Hooke, series and parallel)
  - U UbFPM: `fbd`, `sys` (Atwood, block + hanging mass with friction, pushing two blocks: big box, then one block), `drag` (F = −bv: v_T, a at a speed, v(t), τ = m/b)
  - C CnFPM: `fbd`, `solve`, `tan` (speeding up on a circle: total a and its angle from v)
  - E ETM: `work` (∫F dx from a polynomial, or signed area of an F–x graph), `wet` (work–energy theorem), `cons` (springs, hills, friction as ΔU_int, LOL-style), `ux` (F = −dU/dx), `pow`
  - M MTM: `com` (point masses, rod with λ(x) = a + bx), `coll` (stick together, explosions), `elas` (choice: elastic / inelastic / perfectly inelastic / not possible), `comv` (v_cm, skaters pushing apart)
  - Orbit scenarios (`orbitS`) are left out of `GENS`.
- **Concept check** (Richard, 12/10): `mc.V` … `mc.M`, one multiple-choice skill per model (37 skills in all), from his Practice MC sets (Kinematics, Laws of Motion, Conservation Laws) in `sling-siege/mc-bank.js` (`window.APMC`, loaded before the game script). 112 questions, only covered topics: oscillations (Conservation 19–23) and impulse (Conservation 25–27, 33) are left out. Figures are redrawn as SVG; explanations are ours. IDs: `MC-<model>-<set><number>`, e.g. `MC-UAPM-108` = Kinematics #8 (codes CVPM UAPM PMPM BFPM UBFPM CNFPM ETM MTM). Choices keep their printed order. Kinematics #16: the printed key says E, but the right answer (and the key's own reasoning) is C; C is used. `leaderboard.gs`: `SKILL_COUNT = 37`, `GOAL_PER_STUDENT = 15`.
- **No model step** (Richard, 12/10): `ASK_MODEL = false` in the question engine. A question opens straight to the answer, there is no "Choosing the model" skill (29 skills), the Practice "model choices right" tile is hidden, and the model point is folded into the question points: Play first try +4, second +2 (`PTS`); rooms first +5, second +2 (`MPPTS`), the same totals as the Fall game with the model right. Attempts still send a model field (always 0). Setting `ASK_MODEL = true` brings Step 1 back (with `FAMS`: CVPM/UAPM/PMPM, or BFPM/UbFPM/CnFPM/ETM/MTM), but then `SKILL_COUNT` in `leaderboard.gs` must go up by one (the model skill).
  - The model letter in each skill id (`work.E`) still groups skills by model in Practice and My progress. der/int use constant-acceleration polynomials only; non-constant a(t) could be added now that no model answer is needed.
- New builders live in one block after the PMPM code ("AP C Mechanics questions"): `NQ()` makes a numeric question from TeX steps (`plainTeX()` is the no-KaTeX fallback; unicode minus is turned into `-` in TeX). Each question ID is `TYPE-CODE-seed` as before.
- **Play hits score like multiplayer** (Richard, 12/10): accuracy (10 on the middle down to 3 at 2.25 m) × (1 + H / 80 m), H = the arc's peak above the release point, to one decimal; up to 20 a hit. The score is rounded when it is sent, and `MAX_SCORE` in `leaderboard.gs` is 104 (the script drops a score above it).
- `checkNum` also accepts the boxed answer of the worked solution (a boxed value rounded from shown in-between values was being marked wrong, e.g. LAUNCH-BALL-10447; this bug is also in the Fall game).
- The retrieval bank adds AP vocabulary, units (J, W, kg·m/s, N/m, kg/s, kg/m), symbols, one-step equations (K, U_g, F_s, P, p, W) and facts.

## Checks run (2026-12-10)

In the browser console on a local server (`python3 -m http.server` in `ap/`): `SSQ.build(type, code, seed)` for every skill, 3,000 seeds each (66,000 questions): no KaTeX errors, no NaN/undefined, no zero answers (except `meet`, where 0 m is a real answer), exactly one boxed answer within 5% of `q.val`. Scenario skills (`fbd`, `solve`, `dir`) 300 seeds per scenario: clean. `SSR.make` 6,000 seeds per category: four distinct choices, one right.

## Status

Live at wrightphysics.org/ap/ (Pages: main, root), with the AP leaderboard connected (12/10). Open: a home-page card on wrightphysics.org linking to /ap/ (offered); a linearization skill (asked about, not started).
