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
6. **Slower.** A tempo control for Watch and In time.
7. **In time (rhythm scoring).** He plays along with a moving beat instead of
   the app waiting; each note is scored for pitch *and* timing (on time,
   early, late).
8. **Two hands.** Tunes can have a left-hand part on a bass staff. He can
   practise right hand alone, left hand alone, or both together (see
   "Two hands" below for how the microphone copes).
9. **Something to come back for.** 1–5 stars per tune and new tunes that
   unlock as he plays, saved on the device.

## Non-goals (first version)

- Hearing *any* chord through the microphone. Hands-together listening only
  checks for the notes the music says should sound; it never works out
  unknown notes from scratch.
- Big chords: hands-together tunes stay at two or three notes sounding at
  once (a melody plus a simple left-hand note or interval).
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

**A. A new lightweight app beside mõdScore and mõdRïff — chosen.** It lives on
modriff.com with the other web apps, at `/piano/` (the `modriff-site` repo),
as plain JavaScript like the rest of the suite. (First drafted for
`apps/modkeys/` in the Music Playground repo; the owner moved it to
modriff.com/piano on 2026-12-03, and the piano check is already there.) It copies the Salamander samples, Tone.js and VexFlow from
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
│ mõdKeys                     │       │ ← Ode to Joy      ★★★★☆    │
│                             │       │ 𝄞 4/4 ♩ ♩ ♩ [♩] ♩ ♩ ♩ ♩ │   ← current note glows
│  [Ode to Joy ★★★] [Can-can] │       │ ▶ Watch 🎹 Your turn ⏱ In time│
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
  In Your turn and In time, a small switch picks **piano** (mic) or
  **screen**, and for two-hand tunes a hand picker: right, left, both.
  Two-hand tunes show a grand staff.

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
owner's iPad and piano: it shows the note it hears and counts attacks, shows
the timing of each attack against a steady beat, and tries the two-hand check
below on a few left-hand + right-hand pairs. If single notes aren't heard
reliably, the design changes before more is built; if only the two-hand check
fails, the fallback below applies.

### Two hands

- Songs can carry a second line, the left hand, drawn on a bass staff under
  the treble (a grand staff, joined with a brace).
- **Hands separately:** each hand alone is one note at a time, so the normal
  detector handles it. This is where two-hand tunes start.
- **Hands together:** the app knows which notes *should* sound at each moment,
  so instead of transcribing what it hears it checks the expected notes: on
  each attack it looks in the sound's frequency spectrum (FFT, about 4096
  samples) for each expected pitch's fundamental and first harmonics, and
  counts the moment right when all are present and no strong wrong note is.
  This is far lighter and more reliable than general chord transcription, and
  fits the iPad Air 2.
- **Known weak spot:** a left-hand note exactly an octave (or two) below a
  right-hand note hides inside it, since the upper note is one of the lower
  note's harmonics. Two-hand tunes are arranged to avoid exact octave
  doublings where possible, and in that case only the bass note's presence is
  checked.
- **Fallback if the mic test shows hands-together isn't reliable:** hands
  together is played on the screen, or the app plays the left hand while he
  plays the right on the piano — with headphones on the iPad, so the mic does
  not hear the app (the app also ignores pitches it is playing itself).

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
- **End of the tune:** a short celebration and 1–5 stars (the owner's rule),
  checked in this order:
  - **5 stars:** perfect, no misses
  - **4 stars:** 1 miss
  - **3 stars:** up to 4 misses
  - **2 stars:** at least half the notes right
  - **1 star:** otherwise (finishing always earns a star)

  In wait mode a *miss* is a wrong note played, and a note is *right* when it
  was played correctly first time. In In-time mode a miss is a wrong note, a
  skipped note, or a note outside the timing window.

### In time (rhythm scoring)

- A short visual count-in, then a beat line moves across the staff at the
  chosen tempo; the app doesn't wait.
- **No click track by default:** the app must not make sound while it is
  listening (see Constraints). The beat is shown, not heard. If the mic test
  shows a short quiet click doesn't confuse the detector, it can become an
  option.
- Each detected attack is matched to the nearest expected note. Timing
  windows (Claude's call, tuned in testing, wider at slower tempos):
  **on time** within ±⅛ beat, **a bit early/late** within ±¼ beat, beyond
  that a miss.
- Afterwards the staff shows each note marked on time / early / late, so he
  can see where he rushed.
- On-screen keyboard In time works the same, from taps.

### Songs

- Stored in a plain JS data file, one entry per tune: title, composer or
  "traditional", key, time signature, tempo, level, and one or two lines
  (`rh`, optional `lh`), each a list of `[pitch, beats]` pairs (the format the
  Playground's `bellSongs` already uses), with rests as `["r", beats]`. A
  two-hand step can be a chord: `[["C3","G3"], beats]`.
- **Starter shelf, about 12 tunes, easy to harder:** Hot Cross Buns, Mary Had
  a Little Lamb, Twinkle Twinkle, Ode to Joy, Jingle Bells, Frère Jacques,
  Yankee Doodle, Can-can, Brahms' Lullaby, In the Hall of the Mountain King,
  William Tell finale, Für Elise (opening). All public-domain melodies;
  arrangements written for the app. About a third get simple left-hand
  parts (single bass notes or open fifths), unlocked after the right-hand
  version.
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
6. In time (rhythm scoring).
7. Two hands: grand staff, hands separately, then hands together.
8. Playground tile, offline support, credits.

Later: more songs, a home-only "add your own tune".

## Left to the builder

- Colours, type and exact layout, within the anti-goals above.
- Whether pitch detection runs in an AudioWorklet or falls back to a
  ScriptProcessor if the worklet misbehaves on Safari 15.
- Exact detector thresholds (loudness jump, readings needed, spectrum
  levels for the two-hand check, timing windows), tuned from the mic test.
- The arrangements and keys of the starter tunes, within one hand and about a
  1.5-octave range.
