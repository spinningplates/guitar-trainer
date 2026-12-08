# Guitar Fretboard Trainer

A browser-based app for practicing note locations on the guitar fretboard. Uses your microphone to detect when you've hit the right note — no clicking required.

**[Try it live →](https://spinningplates.github.io/guitar-trainer/)**

## How it works

Grant microphone access when prompted, pick a level, and hit Start.

### Level 1 — All Strings
A random note is chosen (e.g. G#). You find it on every string one at a time — Low E through High e. The six string dots at the bottom of the card track your progress. When you've found the note on all 6 strings the session ends and shows your total time, average per string, and a history of each attempt.

### Level 2 — Random
Each challenge is a random string *and* a random note. No predetermined order — pure drill.

## Pitch detection

The app listens through your mic and uses autocorrelation to identify the note you're playing, the same way a guitar tuner works. It will go green automatically when you hit the right note within ~50 cents (half a semitone), so a slightly out-of-tune guitar is fine.

The pitch panel shows:
- **VOL bar** — confirms your mic is picking up the guitar
- **Detected note + frequency** — stays on screen briefly after you stop playing so you can read it
- **Tuning bar** — shows how sharp or flat you are relative to the target note
- **SENS slider** — adjusts mic sensitivity (1–10). Turn it up if the app is slow to respond on a phone mic or quiet acoustic; turn it down if it's triggering on background noise

## Timers

- **Current** — time on the active challenge
- **Total** — full session elapsed time
- **Best** — fastest single challenge in the session

## Tips

- If the VOL bar barely moves, check your system microphone input or move closer to the mic
- If notes trigger too easily or not enough, the tolerance is set to ±50 cents — standard guitar tuner range
