# Setting up the AP Sling Siege leaderboard (about 10 minutes)

The AP game gets its **own** Google Sheet and Apps Script, separate from the Fall Semester one, so the two courses' classes, rosters, scores and progress never mix. The steps are the same as for the Fall game (`../sling-siege/LEADERBOARD-SETUP.md`); this page lists only what differs. The repo never holds student names or class codes: they live only in the Sheet.

## 1. Make the Sheet

1. Create a new Google Sheet, for example "AP Sling Siege leaderboard".
2. **Classes** tab: headers `Class` and `Code` in row 1, then one row per AP class and one **All classes** row with your teacher code.
3. **Roster** tab: headers `Class`, `First` and `Last` in row 1, then one row per student. `Class` must match the Classes tab exactly.
4. Don't make the other tabs. The script makes **Scores Final** and **Attempts** the first time it saves.

## 2. Add the script

1. In the Sheet: **Extensions → Apps Script**. Delete what's there and paste all of `leaderboard.gs` from this folder (not the Fall one: this copy knows the AP models, ETM and MTM, and the AP skill count).
2. **Deploy → New deployment → Web app**. Execute as: **Me**. Who has access: **Anyone**. Deploy, allow access, and copy the web app URL (it ends in `/exec`).
3. Send Claude the URL. It goes in `LEADERBOARD_URL` near the top of the leaderboard script block in `sling-siege/index.html`.

Until the URL is set the AP game runs without a leaderboard: nobody signs in, progress stays on each device, and rooms work only between tabs on one computer. Once it is set, **every student must sign in** before playing (Play, Practice, rooms and My progress; the Leaderboard screen needs only the class code), and rooms work across devices.

## Settings in `leaderboard.gs`

- `SKILL_COUNT = 37`: 29 question skills plus a Concept check (multiple choice) under each of the eight models. The AP game has no model step, so no "Choosing the model" skill.
- `GOAL_PER_STUDENT = 15`: the class goal bar is 15 skills mastered per student on the roster.
- `ATT_RE` accepts model letters V A P B U C E M.

If the game's skills change, these must change with it, then **Deploy → Manage deployments → pencil → New version**.
