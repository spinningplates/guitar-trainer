# Guitar Fretboard Trainer

A browser-based app for practicing note locations on the guitar fretboard. Uses your microphone to detect when you've hit the right note — no clicking required.

**[Try it live →](https://spinningplates.github.io/guitar-trainer/)**

## Modes

### Level 1
A random note is chosen (e.g. G#). You find it on every string one at a time — Low E through High e. The six dots at the bottom of the card track your progress. When you've found the note on all 6 strings the session ends and shows your score.

### Level 2
Each challenge is a random string and a random note. A dropdown lets you choose how many questions per session: **6, 12, 24, or 36**. Each batch of 6 cycles through all 6 strings in a randomized order with no repeats, so you always cover the full fretboard. Progress is shown in the subtitle (e.g. `3/6`).

### Tuner
A chromatic tuner. Shows the detected note with its octave (e.g. G#₂), a needle indicating how sharp or flat you are, the cents offset, and the frequency in Hz. Turns green when you're within ±15 cents. Useful for tuning up before a practice session.

### Stats
A dedicated view showing your practice history and progression. Three sub-tabs let you filter the data:

- **Overall** — all sessions combined
- **Level 1** — Level 1 sessions only
- **Level 2** — Level 2 sessions only

Each sub-tab shows:
- **Best score** — highest score with grade, date, and avg time per note
- **Progression graph** — line chart of your last 20 sessions with grade-colored dots and a score label on the most recent session. Hover any dot for details.
- **Session history** — up to 40 recent sessions with score, grade, level, and note/question count

## Scoring

Each completed session receives a score out of 100, calculated as:

> **Score = 60% accuracy + 40% speed**

- **Accuracy** — percentage of challenges completed with no wrong notes
- **Speed** — based on average time per note (1 second = 100 pts, 10 seconds = 0 pts)

Grades: **S** (90–100) · **A** (80–89) · **B** (70–79) · **C** (60–69) · **D** (below 60)

Sessions are saved automatically to your browser's local storage.

## Session history

After each challenge, a row is added to the in-session history showing the note, string, and time taken. If you played any wrong notes during the challenge, they appear as color-coded chips below the row:

- **Lime** — 1 semitone away (very close)
- **Yellow** — 2 semitones away
- **Orange** — 3 semitones away
- **Red** — 4+ semitones away

Chips are sorted closest-to-target first. Hover a chip to see the exact semitone distance.

## Pitch detection

The app listens through your mic and uses autocorrelation to identify the note you're playing. It will go green automatically when you hit the right note within ~50 cents (half a semitone), so a slightly out-of-tune guitar is fine.

The pitch panel shows:
- **VOL bar** — confirms your mic is picking up the guitar
- **Detected note + frequency** — stays on screen briefly after you stop playing so you can read it
- **Tuning bar** — shows how sharp or flat you are relative to the target note
- **SENS slider** — adjusts mic sensitivity (1–10). Turn it up if the app is slow to respond on a phone mic or quiet acoustic; turn it down if it's triggering on background noise
- **IN selector** — appears after mic permission is granted if more than one audio input is detected. Use this to switch between your built-in mic and an external input like an iRig

## Audio interfaces

**iRig (mobile)** — plug the iRig into your phone before hitting Start. The IN selector will appear letting you choose the iRig input over the built-in mic. On iOS, inputs may show as generic names like "Input 1 / Input 2" rather than "iRig" — just try each one. Automatic gain control is disabled so the guitar signal comes through cleanly.

**Focusrite or other USB interface (desktop)** — set it as your system default audio input before opening the app, or use the IN selector to pick it after granting mic permission.

## Timers

- **Current** — time on the active challenge
- **Total** — full session elapsed time
- **Best** — fastest single challenge in the session

## Tips

- If the VOL bar barely moves, check your system microphone input or move closer to the mic
- If notes trigger too easily or not enough, the tolerance is set to ±50 cents — standard guitar tuner range
