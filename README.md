# Guitar Fretboard Trainer

A browser-based app for practicing note locations on the guitar fretboard. Uses your microphone to detect when you've hit the right note — no clicking required.

**[Try it live →](https://spinningplates.github.io/guitar-trainer/)**

## Modes

### Level 1 — All Strings
A random note is chosen (e.g. G#). You find it on every string one at a time — Low E through High e. The six string dots at the bottom of the card track your progress. When you've found the note on all 6 strings the session ends and shows your total time, average per string, and a history of each attempt.

### Level 2 — Random
Each challenge is a random string *and* a random note. No predetermined order — pure drill.

### Tuner
A chromatic tuner. Shows the detected note with its octave (e.g. G#₂), a needle indicating how sharp or flat you are, the cents offset, and the frequency in Hz. Turns green when you're within ±15 cents. Useful for tuning up before a practice session.

## Session history

After each challenge, a row is added to the history showing the note, string, and time taken. If you played any wrong notes during the challenge, they appear as color-coded chips below the row:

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
