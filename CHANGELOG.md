# Changelog

Standalone camera rep-counting test for REPGrind. Not part of the REPGrind app.

## v0.10.0
- **Short tour for new users** on the METGrind page: loading a metcon or building one, starting, results, WOD Code and switching between the Grind apps. It shows once (not when the page is opened with a metcon link); *Settings → Help → Show the tour again* repeats it.

## v0.9.0
- **Build your own metcon.** On the Metcon tab, *Build your own* makes a chipper for time: add movements with reps, reorder or remove them, then *Use this metcon* or *Copy link* (the same `?metcon=` link as REPGrind makes). The last 5 metcons you used are kept on the phone under *My metcons*.

## v0.8.0
- **More movements:** push-up, sit-up, toes-to-bar, box jump, box jump over (both feet must touch the box, hips not checked) and single-under. Each has its own sliders and simulator on the Practice page and works in metcons. Not tested on a real camera yet; thresholds are first guesses.

## v0.7.0
- **Pull-ups.** New movement for the camera and for metcons. Film from the front or the side with both arms and the head in the picture. Hang with straight arms to start; a rep counts when the chin comes up to the hands (the bar) and the arms are straight again. "No rep, chin not over the bar" otherwise. Sliders: straight-arm angle and how far the chin must be above the hands. Not tested on a real camera yet; the chin line is a first guess.

## v0.6.0
- **Bottom tabs like REPGrind:** Metcon, Results, History, WOD Code and Settings. Starting a metcon opens the Metcon tab; a finished metcon opens Results.
- **Apps menu** (grid button at the top): REPGrind, WODGrind, METGrind.
- Settings tab: voice setting and the link to Practice movements.

## v0.5.0
- **Practice movements page** (`practice.html`): movement testing, sliders, simulate and graph moved off the METGrind page. METGrind itself now shows only the metcon, camera, WOD Code and results. The sliders are shared between the pages.
- **Voice framing help:** before a workout the app says "Move left", "Move right", "Step back" or "Step closer" until you are fully in the picture, then "Good, you are in the frame. Ready". Uses the voice setting; silent during a workout.
- **Results and charts:** rep chart, results and history like REPGrind.
- **WOD Code:** the camera phone can send reps to a coach device and follow its start.
- Build: `python3 tools/build.py` makes `index.html` and `practice.html` from `src/app.html`.

## v0.4.6
- **Logo:** the round kettlebell with claw marks, now inside camera corner brackets.

<details><summary>Older versions (9)</summary>

## v0.4.5
- **Logo:** the kettlebell is now round (a ball with a handle), with the claw marks.

## v0.4.4
- **Logo:** a kettlebell with the REPGrind claw marks, on the orange square (v0.4.3 had a barbell, v0.4.2 a kettlebell with a check mark).

## v0.4.3
- **New logo:** a barbell with the same claw marks as REPGrind, on the orange square. Replaces the kettlebell logo of v0.4.2.

## v0.4.2
- **Logo:** orange rounded square, camera corner brackets around a kettlebell with a counted-rep check mark. Used as the header logo, favicon, home-screen icon and in a web app manifest.

## v0.4.1
- METGrind is marked **beta** (page title and a badge next to the name): it is under development.

## v0.4 – METGrind
- **New name and scope:** METGrind. REPGrind is where you make a metcon, METGrind is where you do it. REPGrind's *Open in METGrind* button sends a chipper or rep scheme here as `?metcon=<code>`; you can also paste the link or code.
- Metcon runner: 5-4-3-2-1 countdown, then the clock runs; each set switches the camera to that movement, voice says the next one, and the metcon ends when the last rep is counted. Result with total time and splits, *Copy result*, last 30 results kept on the phone.
- Movements as before: air squat, wall ball, lunge, burpee, jump burpee, Russian and American kettlebell swing. The movement test below the metcon card is unchanged.
- Competing is next: live with a code first, a shared leaderboard later.

## 0.3 (2026-11-24)
- New movements: wall ball (squat standard plus hands must reach a hand-height line at the top), lunge (front knee bend, back knee dropped, upright torso), kettlebell swing Russian (hands above eye level) and American (hands overhead), both with hips open at the top.
- Camera zoom (slider and +/- buttons where the camera supports it) and a camera list, e.g. to pick the ultra-wide lens.
- Same colours and look as the REPGrind app.
- New voice causes: not high enough, hips not open, back knee not low enough.

## 0.2 (2026-11-24)
- New movement selector: air squat, burpee (no jump), burpee with jump.
- Burpee: counts when the torso goes near horizontal (floor line slider) and you come back upright. With the jump variant, the feet must also leave the floor (jump height slider) and, optionally, the hands go above the head.
- Voice causes for burpees: not down to the floor, no jump, hands not overhead.

## 0.1 (2026-11-24)
First versioned release. Air squats only.
- Phone camera plus MediaPipe pose model, everything on the phone.
- A rep counts only if, at the bottom, the knee angle is low enough, the hips are below the knees and the torso is upright. Sliders for all three.
- Voice (English or Finnish) says "no rep" and the cause.
- Both thumbs up starts a set, both open palms stops it (hand gesture model). Start set / Stop set buttons as backup.
- Simulation button tests the counting logic without a camera.
- Live knee-angle graph, rep log, model choice (lite, full, heavy).

Versioning: 0.x while testing. Each change gets a new entry here, the version shown on the page, and a git tag `v0.x`.

</details>
