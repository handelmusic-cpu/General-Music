# mõdKeys — a piano play-along app that listens

Design, 2026-11-29. Status: draft for the owner's approval.

## Why

The owner's son is 7, already plays melodies, reads music and is very
musical. The main goal is simple: **get him on the piano even more.** The app
is a reason to go to the piano — a toy and a song shelf first, a course
second. It is for home use on the family's **acoustic piano**, first for him,
maybe for kids at school later.

Success: he picks it up on his own and plays "one more tune". Every feature is
judged by whether it makes that more likely.

## What it is

A new, separate app in the mõd suite, in the spirit of piano apps that listen
while you play, but original in name, look and content.

The owner asked for:

- **A piano on screen he can play.**
- **Famous melodies shown being played** on that piano.
- Teaching and listening to playback as the focus.
- Ideal device: the owner's **iPad Air 2**; phones and laptops should also work.

## Goals (first version)

1. **Free play.** A real-looking on-screen keyboard that sounds like the
   Salamander grand piano from mõdScore and lights up as it is played.
2. **Song shelf.** A library of famous public-domain melodies.
3. **Watch.** Tap a tune: it plays, its notes light up on the keyboard, and
   the music scrolls on a staff above, with the current note highlighted.
4. **Your turn — on the real piano.** The app listens through the iPad
   microphone, highlights the next note, and **waits** until he plays it,
   then moves on. Gentle hints if he is stuck; a small celebration at the end.
5. **Your turn — on the screen.** The same wait mode, played on the
   on-screen keyboard (for away from the piano, or when the mic can't be used).
6. **Slower.** A tempo control for Watch.
7. **Something to come back for.** Stars per tune and new tunes that unlock as
   he plays, saved on the device.

## Non-goals (first version)

- Hearing chords or both hands at once through the microphone. Tunes are one
  line, right hand (left-hand tunes later, still one note at a time).
- Scoring rhythm ("In time" mode) — planned for the second version.
- A MIDI keyboard. Not needed for an acoustic piano, and Safari on iPad does not
  support Web MIDI anyway.
- Accounts, several students, teacher dashboards, school use.
- Adding your own songs (a possible later home-only feature for copyrighted
  tunes, stored on the device and never published).
- App Store packaging.

## Anti-goals (a failure even if it works)

- Feels like homework: long instructions, drills before fun, nagging.
- Punishing feedback: red X screens, buzzers, "wrong!" messages.
- Guilt mechanics: streak-loss warnings, timers, lives.
- The generic AI look the owner dislikes: gradient text, identical rounded
  cards with soft shadows, pill buttons everywhere, all-caps eyebrows, emoji
  on every tile. The look comes from the subject: piano keys, a music stand,
  sheet music.
- Laggy on the iPad Air 2. A late response to a played note makes the
  listening feel broken.

## Constraints

- **Device:** iPad Air 2 tops out at iPadOS 15 / Safari 15. Modest CPU and
  2 GB RAM.
- **Microphone needs a secure page** (HTTPS or localhost). Opening the HTML
  file straight from disk will not get the mic; the hosted site will.
- **iPad audio:** while the mic is on, iOS may lower playback volume or move
  it to another speaker, and the mic hears the app's own sound. So the app
  never listens while it is playing a tune: Watch plays, Your turn listens.
- **Public site → public domain only.** The app is published with the rest of
  the suite, so every built-in melody must be out of copyright. Arrangements
  are written fresh for the app.
- **Suite conventions:** plain scripts, no build step, relative paths, works
  offline via a service worker, installable with Add to Home Screen. The suite
  naming pattern: "mõd" plus an italic second word (mõd*Keys*).

## Approaches considered

**A. A new lightweight app beside mõdScore and mõdRïff — chosen.** It lives at
`apps/modkeys/` in the Music Playground repo, as plain JavaScript like the
rest of the suite. It copies the Salamander samples, Tone.js and VexFlow from
mõdScore, and has its own small note detector and song files. It is fast on the
old iPad, simple to change, and shares the suite's sound and look. The cost is
some duplicated library files.

**B. Build on mõdScore's code.** That gives the full notation engine, but drags
in about 5,000 lines of editor built for writing music, not playing it. It
would be heavier on the iPad, and every change would risk breaking mõdScore.

**C. Lean on outside libraries** (an ML pitch detector, a game framework).
Less code, but heavier downloads, and the accurate pitch detectors are machine
learning models the iPad Air 2 can't run in real time.

The owner left the choice to Claude; Claude picked **A**, borrowing one idea
from C: use a small, proven pitch-detection method (YIN or McLeod) rather than
inventing one.

## How it works

### Screens

```
Home — the music stand                Song — Watch / Your turn
┌─────────────────────────────┐       ┌─────────────────────────────┐
│ mõdKeys                     │       │ ← Ode to Joy        ★★☆    │
│                             │       │ 𝄞 4/4 ♩ ♩ ♩ [♩] ♩ ♩ ♩ ♩ │   ← current note glows
│  [Ode to Joy ★★★] [Can-can] │       │ ▶ Watch  🎹 Your turn 🐢   │
│  [Für Elise ★]   [ 🔒 ]     │       │                             │
│                             │       │ ▌▐█▌▐█▌▌▐█▌▐█▌▐█▌▌▐█▌▐   │   ← keys light up
│  Free play ▸                │       │ ▌▐█▌▐█▌▌▐█▌▐█▌▐█▌▌▐█▌▐   │
└─────────────────────────────┘       └─────────────────────────────┘
```

- **Home:** tunes as sheet-music pages on a stand, each showing its stars;
  locked tunes show as closed covers. A way into Free play.
- **Free play:** the keyboard fills the screen; about two octaves on the iPad
  in landscape, with a control to slide up or down an octave. Note names
  on/off.
- **Song:** staff on top (one line of a few bars at a time, paging forward as
  the tune moves), keyboard below, and three controls: Watch, Your turn, Slower.
  In Your turn, a small switch picks **piano** (mic) or **screen**.

### Listening (the risky part)

- `getUserMedia` with echo cancellation, noise suppression and auto gain
  **off** — these "voice" filters damage piano tone.
- Monophonic pitch detection (YIN or McLeod) on about 2048-sample windows,
  running in an AudioWorklet (Safari 14.5+), roughly 20–40 readings a second.
- A note counts as played when there is a new **attack** (a jump in loudness)
  and a stable pitch over a few readings. The attack check matters for
  repeated notes (C C C C in Hot Cross Buns): a held, ringing note must not
  count again.
- **Tuning:** a home piano may be off pitch. A one-time "play middle C" check
  measures the piano's offset and applies it, with about ±50 cents tolerance
  after that.
- **Octaves:** detectors sometimes report a note an octave off. First version
  (Claude's call): accept the right note name in the octave written or one
  octave either side, and show the written octave on the keyboard.
- The mic is off during Watch and any app playback.

**Prove this first.** Before any screens, a throwaway test page on the
owner's iPad and piano: it shows the note it hears and counts attacks. If
single notes aren't heard reliably, the design changes before more is built.

### Playback and sound

- Tone.js `Sampler` with the Salamander samples, loading only the sample
  files the tune range needs (about C3–C6 → around 10 files), to keep memory
  and startup low on the iPad.
- Audio starts on the first tap, as Safari requires.

### Feedback (Your turn)

- The next note glows on the staff.
- **Right note:** it turns a "played" colour, and its key flashes.
- **Wrong note:** a soft wobble on the staff note, no sound effect. After two
  misses on the same note, its key lights up as a hint.
- **End of the tune:** a short celebration and 1–3 stars from the number of
  misses (Claude's call: 3 stars ≤ 1 miss, 2 stars ≤ 4 misses, else 1).

### Songs

- Stored in a plain JS data file, one entry per tune: title, composer or
  "traditional", key, time signature, tempo, level, hand, and notes as
  `[pitch, beats]` pairs (the format the Playground's `bellSongs` already
  uses), with rests as `["r", beats]`.
- **Starter shelf, about 12 tunes, easy to harder:** Hot Cross Buns, Mary Had
  a Little Lamb, Twinkle Twinkle, Ode to Joy, Jingle Bells, Frère Jacques,
  Yankee Doodle, Can-can, Brahms' Lullaby, In the Hall of the Mountain King,
  William Tell finale, Für Elise (opening). All public-domain melodies;
  arrangements written for the app.
- **Unlocks:** the first four are open; each tune finished with at least one
  star opens the next.

### Notation

VexFlow, the copy mõdScore already ships, drawing only a short window of
bars at a time so the iPad stays fast.

### Progress

Saved in `localStorage` on the device: stars per tune, which tunes are
unlocked, and the middle-C tuning offset. No login. Wrapped in try/catch so
private browsing still works (just without saving).

### Suite fit

- A tile in the Music Playground beside mõdScore and mõdRïff (in
  `js/externalapps.js`), opening in a new tab.
- Its own service worker and offline file list, like the sibling apps.
- Add the new vendored files to `THIRD-PARTY-NOTICES.md`.

## Build order

1. **Mic test** (throwaway) on the owner's iPad and piano.
2. Free play keyboard, with sound.
3. Song shelf and Watch mode, with the staff and the keys lighting up.
4. Your turn: on screen, then with the mic.
5. Stars, unlocks and the celebration; the tuning check.
6. Playground tile, offline support, credits.

Second version: In time mode (rhythm), left-hand tunes, more songs.

## Left to the builder

- Colours, type and exact layout, within the anti-goals above.
- Whether pitch detection runs in an AudioWorklet or falls back to a
  ScriptProcessor if the worklet misbehaves on Safari 15.
- Exact detector thresholds (loudness jump, readings needed), tuned from the
  mic test.
- The arrangements and keys of the starter tunes, within one hand and about a
  1.5-octave range.
