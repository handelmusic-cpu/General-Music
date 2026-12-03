# mõdKeys App Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build mõdKeys, the play-along piano teacher, at modriff.com/piano, replacing the piano-check test page.

**Architecture:** Plain scripts in `modriff-site/piano/`, no build step. Pure music logic (song → bars and moments, matching, stars, unlocks) lives in one UMD file tested with `node --test`; the browser parts (sound, listening, keyboard, staff, screens) sit on top. Samples and VexFlow are loaded from mõdScore's copy on the same site (`../score/samples/salamander/`, `../score/lib/vexflow.js`).

**Tech Stack:** Web Audio (own small sampler, no Tone.js), VexFlow 4.2.2, getUserMedia, Web MIDI where the browser has it, node:test, Playwright with a fake microphone for end-to-end checks.

**Spec:** `docs/superpowers/specs/2026-11-29-modkeys-piano-teacher-design.md`, as changed on 2026-12-03: the piano is **electric** (always in tune: no tuning step), and the app lives at **modriff.com/piano**.

## Global Constraints

- iPad Air 2 / Safari 15 is the target: no Web MIDI there, modest CPU, start audio from a tap.
- The mic is never listening while the app plays: Watch plays, Your turn / In time listen.
- Public-domain melodies only; arrangements written for the app.
- Stars (owner's rule, checked in order): 5 perfect, 4 one miss, 3 up to 4 misses, 2 at least half the notes right, else 1.
- Unlocks: first four tunes open; earning a star on a tune opens the next; left hand and both hands open after the right hand earns a star.
- Mic input forgives an octave (right letter, written octave ±1); screen and MIDI input must be exact.
- In time windows: on time ±⅛ beat, early/late ±¼ beat, beyond that a miss.
- Suite look and promises (SUITE.md): mõd + italic word, dark tile, rainbow part colours, no accounts, nothing loaded from other companies, storage keys under `mk_*`.
- Anti-goals: homework feel, buzzers or red X screens, guilt mechanics, generic AI look, lag on the iPad.

## Review Focus

- A two-hand moment played with the hands slightly apart (50–120 ms): screen and MIDI must still accept it.
- The same note repeated (Hot Cross Buns' C C C C): each strike must advance exactly once.
- Leaving a song mid-play (back button, hash change): playback stops and the mic is released.
- Storage blocked (private browsing): the app still runs, with every tune open only as far as the defaults allow.
- A song whose bars don't add up would draw wrongly: a data test checks every bar of every song.

---

### Task 1: Song data and music logic

**Files:** Create `piano/js/songs.js`, `piano/js/music.js`, `piano/test/music.test.js`

**Interfaces — Produces (global `MK` in browser, `module.exports` in node):**
- `MK.SONGS`: array of `{id, title, by, time:[n,d], tempo, pickup?:beats, rh:[[pitch|[pitches]|"r", beats]], lh?:[...]}` (beats in quarter notes).
- `MK.bars(song, hand)` → `[{start, notes:[{start, beats, keys:[midi], rest}]}]`
- `MK.moments(song, hands)` → `[{t, midis:[…], idx}]`, onsets merged across hands, rests skipped.
- `MK.durCode(beats)` → VexFlow duration (`"w","hd","h","qd","q","8d","8","16"`), throws on others.
- `MK.stars({misses, firstTry, total})` → 1..5.
- `MK.unlocked(progress)` → `{songId: {open, hands:{rh, lh, both}}}`.
- `MK.matchMic(wantMidis, heardMidi)`, `MK.matchExact(wantSet, heldSet)`.
- `MK.timing(offsetBeats)` → `"on" | "early" | "late" | "miss"`.

- [ ] Test: every bar of every song sums to the time signature (pickup bar to `pickup`), every pitch parses, every duration has a code.
- [ ] Test: `stars` gives 5/4/3/2/1 for (0 misses), (1), (4), (misses 9, firstTry 6 of 10), (firstTry 4 of 10).
- [ ] Test: `moments` merges an LH whole note with the RH note at the same onset; Hot Cross Buns' bar 3 gives 8 separate moments.
- [ ] Test: `unlocked({})` opens exactly the first four tunes, right hand only; a star on tune 4 opens tune 5; a star on a tune's right hand opens its LH and both.
- [ ] Test: `matchMic([60],48)` true, `matchMic([60],62)` false; `timing(0.1)` "on", `timing(-0.2)` "early", `timing(0.3)` "miss".
- [ ] Implement; `node --test piano/test/` passes; commit.

### Task 2: Sound, keyboard, listening

**Files:** Create `piano/js/sound.js`, `piano/js/keyboard.js`, `piano/js/listen.js`

- `MKSound.init()` (on a tap), `MKSound.load(lo, hi)` loads only the Salamander files covering that range, `MKSound.play(midi, when, dur, vel)`, `MKSound.stopAll()`.
- `MKKeyboard(el, {lo, hi, labels, onPress(midi), onRelease(midi)})` with `.range(lo,hi)`, `.light(midi, on)`, `.want([midis])`, `.clear()`; multi-touch, pointer events.
- `MKListen.start({onNote(ev), onChord(want)->result})` / `MKListen.stop()`; `MKListen.expect(midis)` tells it what the next moment wants. The engine is the piano check's, unchanged apart from removing tuning. `MKMidi.start(onOn, onOff)` when `navigator.requestMIDIAccess` exists.
- [ ] Verify with the fake-mic Playwright run: Hot Cross Buns recording → every note reported in order.
- [ ] Commit.

### Task 3: Screens and modes

**Files:** Create `piano/index.html`, `piano/piano.css`, `piano/js/staff.js`, `piano/js/app.js`; replace the piano check.

- Home (song shelf with stars and locks, Free play), Free play (big keyboard, octave shift, note names), Song (staff, keyboard, Watch / Your turn / In time, Slower, hand picker, input picker: Piano mic / Screen / MIDI), celebration.
- Progress in `localStorage` `mk_progress` (best stars per song per hand), wrapped in try/catch.
- [ ] Playwright: wait mode with the fake mic playing Hot Cross Buns finishes with 5 stars; screen taps finish Mary with 5 stars; Watch lights each key in order; back button mid-play stops sound.
- [ ] Screenshots at iPad landscape and phone width.
- [ ] Commit, push, publish to modriff.com.
