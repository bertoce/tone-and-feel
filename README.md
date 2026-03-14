# tone & feeling

A browser-based experience where you record a short musical loop, the system completes it, and then asks how it made you feel. Your answer shapes a breathing, interactive visualization.

Built with p5.js + Tone.js. No backend. No installs. One HTML file.

---

## How it works

1. **Tap the keys** — 8-note pentatonic pad. Everything sounds good together by design.
2. **Record a loop** — up to 7 seconds. Hit stop early if you want.
3. **The system layers in** — an ambient pad tuned to your notes, slow reverb, random bell chimes.
4. **Three words appear** — one from each of three feeling families, randomly selected.
5. **You pick one** — the word triggers a color palette, and a blob field blooms from center.
6. **Interact** — click to attract or repel the blobs. Drag the right edge to control volume. Hidden zones let you pause or restart.

---

## Stack

- [p5.js](https://p5js.org/) — canvas rendering, animation, interaction
- [Tone.js](https://tonejs.github.io/) — synthesis, scheduling, effects chain
- No build tools. Open the file, it runs.

---

## Files

```
index.html   — the full experience
tests.html   — browser-based unit test suite
README.md    — this
```

---

## Running tests

Open `tests.html` in a browser. No server needed. Tests cover config integrity, emotion picker logic, recording state, audio mock behavior, DOM regression for known bugs, and z-index layering.

---

## How this was built

This came out of a conversation about what makes an interactive experience feel genuinely playful — not just reactive, but alive.

The process was iterative and design-led. We didn't start with a spec. We started with a question: *what would it feel like if a system listened to you play and then asked how it made you feel?*

From there it moved fast:

**First pass** — a note pad, a loop recorder, an ambient pad layer, emotion words, five different p5.js visualizations mapped to five feeling families. Each visualization was distinct: mandalas, converging particles, rising blobs, radial pulses, a starfield.

**First big pivot** — dropped the five visualization types entirely. One animation, five color palettes. Simpler to build, truer to the idea. The feeling shapes the color, not the geometry.

**Blob system** — the final visual is a field of 9 breathing blobs that bloom from the center when you choose a word. Each blob breathes independently, at a slightly different rhythm and amplitude. Clicking attracts or repels them — they always drift back. The breathing is the thing. Everything else is secondary.

**Hidden controls** — stop/play and restart live in invisible blob-shaped zones you hover into. The text emerges when you find them. It's a small decision that mattered: no persistent UI once you're in the experience.

**Volume** — a drag zone on the right edge. A thin line and a dot. Appears only when you need it.

**What broke along the way** — two bugs that blocked the core flow. Inline `pointer-events:none` was overriding the CSS class that should have made the emotion words and pre-feel controls clickable again after re-recording. And `#ui` was sitting on top of `#pre-feel` in DOM stacking order, swallowing clicks. Both fixed with targeted edits, both documented in the test suite as regression cases.

---

## Collaboration process

This was a back-and-forth — not a brief handed off to an AI. The ideas got sharper because they were questioned at each step.

A few things that shaped how it went:

- **Define before build.** Every significant change got written out as a spec first. What does stop mean? What does the blob expansion feel like? What's the interaction model? Building started only once the idea was clear enough to hold.

- **One change at a time.** When something broke, the instinct was to isolate — not rewrite everything. Most bugs came from a single assumption that was wrong, not from a systemic failure.

- **Tests as documentation.** The test file isn't just coverage. It's a record of what the system is supposed to do, including the bugs that were found and fixed. That distinction matters.

- **The design led.** Technical decisions followed the experience, not the other way around. The ambient layer isn't real AI — it's algorithmic harmonization. But it *feels* like the system is listening. That's the point.

---

## What's next (open threads)

- The loop tempo isn't tracked — the ambient pad doesn't sync to it. A BPM-aware layer would make the music feel more coherent.
- The blob rest positions randomize on init. A more intentional layout (Poisson disk, golden spiral) might make the field feel more considered.
- Mobile touch hasn't been tested seriously.
- The emotion word pool is fixed at 15. It could grow, or words could shift based on loop characteristics (tempo, note density, register).

---

*Built in March 2026.*
