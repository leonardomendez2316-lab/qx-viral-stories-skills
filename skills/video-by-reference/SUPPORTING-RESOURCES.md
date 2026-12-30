# Video by Reference — bundled supporting files

Upstream: https://github.com/ishuagrawal/skills/tree/main/skills/video-by-reference

These are the referenced guides and helper scripts needed by the main skill. They are stored together here so Gemini can read them without missing relative files.


---

# Upstream file: `skills/video-by-reference/references/reference-analysis.md`

# Studying the reference

The goal is a **style bible**: a short document of measured facts about the reference that you
will design against. "It feels punchy" is not usable; "14 cuts in 16 s, tease shots ≈ 3 beats at
160 BPM, payoff shot 4 s, 1.7 s held gag at the end" is.

## Contents
1. Get the material (local file vs. browser-only)
2. Picture measurements (cuts, holds, palette, motion)
3. Looking at every shot (the qualitative pass)
4. Audio measurements without hearing
5. Writing the style bible (template)
6. Browser gotchas (learned the hard way)

---

## 1. Get the material

**Metadata first.** Fetching a YouTube page with WebFetch usually returns only the title. Read
the rest from the player itself (built-in browser → `javascript_tool`):
`document.querySelector('video').duration`, `videoWidth/Height`, `document.title`, channel name.
Note re-uploads/cuts (a "16 s official trailer" may be a teaser cut of a longer piece) and look up
the official context (game/brand/character lore) — it explains *why* the reference makes its
choices (e.g. a crash-test robot's trailer ends with a crash gag).

**Two routes for the frames and audio:**

| Route | When | How |
| --- | --- | --- |
| Local file | User gave a file, or the user approves a download | `python3 scripts/analyze_media.py ref.mp4 --out ref-analysis/` |
| Browser-only | Streaming page, no download permission | built-in browser + `scripts/browser_probe.js` |

Downloading needs explicit permission (state source, filename, size). Don't install downloaders
without asking. The browser route measures everything you need; it is just slower.

## 2. Picture measurements

Run the analyzer (either route) and record:

- **Cut list**: timestamps where the mean absolute frame difference spikes (normalized diff
  ≳ 18–25 of 255 on small downscaled frames). Runs of high-but-not-spiky difference are camera
  moves or shake, not cuts. Flash frames show as a spike to near-white luminance.
- **Shot lengths** → average shot length, the longest shot (usually the payoff/reveal), the
  rhythm of the tease (e.g. 0.75 s / 1.1 s / 1.1 s).
- **Rhythm vs. tempo**: divide shot lengths by the beat length. If most are ≈ 2, 3 or 4 beats,
  the editor cut on the music grid — copy that habit.
- **Holds / "on twos"**: sample the same second at 60 Hz. Identical consecutive frames reveal
  the drawing rate. Typical findings: characters/FX change every 2–3 frames at 24 fps
  (8–12 drawings/s) while camera moves change every frame. That split is a signature of
  hand-crafted 2D and is cheap to reproduce (`onN(t, 2)` in the engine).
- **Palette**: k-means (k≈10) on pixels from 10–15 representative frames. Report hex + share.
  Most stylized work is 3–5 inks plus white; name them by role (sky, shadow ink, highlight,
  accent).
- **Luminance/saturation curve** over time: dark→bright reveals, flash frames, end-card fades.

## 3. Looking at every shot

Numbers don't tell you the art direction. Build contact sheets and *look*:

- Browser route: `__vbr.sheet()` stacks frames in an overlay; the built-in browser pane may be
  narrow (≈330 px), so stack vertically (≈4 frames per screenshot) and page with `scrollTop`.
  Screenshots are capped at pane size — zooming does not add resolution.
- File route: the analyzer writes `sheet_shots.png` (one frame per shot) and timed sheets.

For each shot write one line: time range · framing (ECU/CU/MS/WS, angle, lens) · subject ·
action · FX · purpose in the story. Then classify and describe the style along the eight axes in
`style-techniques.md` §1 (form, light, surface, color, motion, lens & camera, edit, sound):

- **Rendering model**: 2D flat, 2D painterly, cel/anime, 3D toon, 3D realistic, pixel art,
  line/sketch, collage/cut-out, kinetic type, live-action-like, or a mix (say which layer is
  which). This decides the technical approach, so get it right and zoom in on frames to check.
- **Form & light**: outlines (where, weight, color), how volume is shown (flat fills, hard
  shadow shapes, cel tones, soft gradients, PBR), rim lights, glows/bloom, ambient occlusion.
- **Surface & color**: textures, grain, paper, dithering; palette roles; grade; how color shifts
  across the piece (color script).
- **Motion**: the drawing rate per element (characters vs. FX vs. camera), easing character,
  smears, squash/stretch, motion blur, physicality.
- **Lens & camera**: angles, focal feel (wide/fisheye vs. long), depth of field, parallax,
  shake (stepped or smooth), signature moves.
- **Edit & transitions**: cut rhythm, flash frames, match/whip/smash cuts, dissolves, title
  treatment and duration.
- **Character presentation**: silhouette use, how identity/color is revealed, expression tools.
- **Typography/UI**: families, weights, layouts, on-screen time.
- **Narrative shape**: what is withheld until when, where the longest shot sits, where the joke
  or emotional peak is.

Then write the **principles**: for each notable trait, a sentence on *why* it works (e.g. "the
hero stays a silhouette for 60% of the runtime so the color reveal is the payoff"). Principles
are what you transfer; traits are how you check fidelity.

## 4. Audio measurements without hearing

You cannot listen. Measure, then interpret with domain knowledge:

| Measure | How | Read it as |
| --- | --- | --- |
| Loudness trace (RMS per 0.25 s) | analyzer / probe | dynamic shape; drops = intentional silence |
| Band energies (sub <80, low, mid, hi-mid 1–4 k, air) | FFT bands | sub spikes = booms on reveals; hi-mid bursts with no bass = skids/scrapes |
| Spectral flux onsets | positive log-magnitude change | hits, cuts synced to sound |
| Tempo | autocorrelation of the onset envelope **over the music section only** (also check half/double) | BPM; check onset spacing ≈ beat |
| Tonal center / key | **high-resolution** FFT (~1.5 Hz bins), spectral peaks only, power-weighted; bass (<300 Hz) pitch classes separately; correlate with major/minor profiles | the bass center is the most reliable number; treat mode/key as approximate |
| Silence | RMS < -35 dBFS stretches | the comedic "dead air" beat |
| Spectral centroid | weighted mean frequency | high + quiet = sizzles/fuses/sparkles |

Two traps, both hit in practice: (1) short FFTs (~20 Hz bins) put low notes a semitone off
(a D-centered track read as C#/F#); (2) explosions, skids and silences drag tempo and key off,
so pass the music range (`--music-range a-b` / `analyzeAudio({from, to})`). **Validate your
tools on a file whose answers you know** (e.g. your own synthesized test track) before trusting
them on the reference.

Then map sound events onto the shot list: which hits land on cuts, where the loudest moment is
(often the first big reveal, ~30% in), where music cuts out and what replaces it (a click, a
fizz), how the ending decays. Say explicitly in your bible which sound reads are inferred.

## 5. Style bible template

```markdown
# Style bible — <reference title> (<duration>, <source>)
## Numbers
- Cuts: N in T s (avg shot X s; rhythm ≈ k beats; longest shot Y s = <what>)
- Drawing rate: <per element: characters / FX / camera>; source fps …
- Palette / grade: #… (role, %), …; contrast/saturation/temperature notes
- Music: BPM …, tonal center …, genre feel …; accents at …; silence at … (before …)
- Loudness shape: …
## Shot list
| t | framing | subject/action | FX | sound | purpose |
## Style axes (trait → principle)
form · light · surface · color · motion · lens & camera · edit · sound
## Rendering model and approach
<family from style-techniques.md>, drawing layer to use, post settings to start from
## Narrative DNA (transferable principles)
1. …
## Surface (do not copy)
the specific scenes, props, characters, gags
```

Worked example (abridged, from the source production, a 16 s flat-2D game trailer): 14 cuts;
tease shots ≈ 3 beats at 160 BPM; reveal shot 4 s; characters/FX on 2s–3s and camera on 1s;
4-ink screenprint palette (hot red, ink, lemon, blue); no outlines except explosions; fisheye low
angles; hero kept in silhouette until a full-color reveal; music cut to near-silence (−36 dBFS)
before the gag; held deadpan ending. A painterly or 3D reference produces a very different
bible. Measure, don't assume.

## 6. Browser gotchas (learned the hard way)

- **The page may not be the video you asked for.** YouTube can autoplay/queue into another video
  within seconds of loading, and even land mid-way through a long stream. Pause right after
  navigating, then check `title`/`duration` before measuring (the probe refuses > 10-minute
  scans by default). Autoplay also fires at the end: pause at `duration - 0.08`.
- **Hidden pane = frozen frames.** When the built-in browser pane is hidden, the tab doesn't
  decode new frames on seek, so every capture is identical (the probe detects this). Ask the user
  to show the pane (Cmd/Ctrl+Shift+B), or use the local-file route. Audio capture still works
  hidden because it runs on the audio thread.
- **Background-tab throttling**: if the pane is hidden, `setInterval`/`requestAnimationFrame`
  samplers fire ~1×/s. Capture audio on the audio thread instead (`ScriptProcessorNode` or an
  AudioWorklet) and analyze offline in JS.
- **Ads** can play first: check `.ad-showing` before measuring; wait or skip.
- **Seeking for frame-accurate scans** works without playback: set `currentTime`, await
  `seeked`, `drawImage` to a small canvas. YouTube's MSE blob is same-origin, so `getImageData`
  is not tainted. Long scans: start them async, store results on `window`, poll — the tool call
  times out after ~45 s.
- **Navigation wipes `window` state** (SPA route changes included). Re-inject the probe after
  any navigation.
- **Unmuted capture without sound**: route `MediaElementSource → processor → gain(0) →
  destination` so you capture full-level audio while the user hears nothing.
- **Narrow pane**: screenshots are limited to the pane's pixels; build vertical frame stacks
  rather than wide grids, or ask for the file.


---

# Upstream file: `skills/video-by-reference/references/story-and-pacing.md`

# Story, concept and pacing

## Contents
1. DNA vs. surface
2. Pitching concepts
3. Grounding the story in facts
4. Structures that work
5. Pacing for comprehension (the rules)
6. Tempo grid and the cue sheet
7. Beat sheet and color script
8. Comedy and emotion mechanics
9. On-screen text and UI

---

## 1. DNA vs. surface

From the style bible, sort everything into two lists.

**DNA: transferable principles.** Examples across styles (yours will come from your bible):
- *Flat-2D game trailer*: withhold the hero (silhouette + parts-only close-ups) until a
  full-color reveal on a musical hit; cut on 2–4 beat multiples; impact frames and flash frames on
  hits; near-silence for one beat before the punchline; a held deadpan button.
- *Painterly storybook short*: long gentle shots, parallax drifts instead of cuts, warm/cool
  lighting telling time of day, sound dominated by ambience with a solo instrument motif.
- *Anime action opening*: fast cuts on the beat, sakuga bursts on 1s inside held 3s animation,
  smears and speed-line backgrounds, a title drop on the chorus.
- *Cinematic CG trailer*: slow push-ins, shallow depth of field, volumetric light, a rising
  drone with hits on black frames, the title on the final hit.
- *Kinetic-type explainer*: one idea per beat, text as the hero, strict grid, snappy expo easing,
  whooshes for every move.

**Surface: do not copy.** Its specific scenes, props, characters, banner text and gags
(e.g. a ramp, a ring of fire, a moon jump, fireworks that backfire). A user who asks for "the vibe" still
reacts badly to a near-copy ("I don't want to copy it directly").

When you design, every major shot should be traceable to at least one DNA item, and none to a
surface item.

## 2. Pitching concepts

Pitch only when the user asks for suggestions or the direction is genuinely open. Otherwise pick
the strongest concept and go. A good pitch set:

- 3–5 concepts that differ in setting and tone (spectacle, wonder, satire, sweet), not five
  variations of one idea.
- Each: **logline** · 5–8 beat outline · **the reveal** · **the button** (final beat) · *why it
  works* (which DNA it carries, why it suits this character).
- Mine the character's intrinsic traits. A pixel-art mascot suggests a resolution reveal (pixels
  → smooth shapes) or a game-world escape; a tiny mascot suggests a miniature world where desk
  objects become monumental; a helpful assistant suggests "takes the work, not the credit".
- Recommend one or two picks and say why. Offer combinations if two concepts merge well.

When the user picks or redirects ("use concept X but make it about Y"), take their direction
whole and re-derive the beats from it rather than patching the old outline.

## 3. Grounding the story in facts

If the film is about something real (a product feature, a risky practice, an event):

1. Read the official documentation for the exact behavior, names, UI strings and warnings
   (e.g. mode names, status-line text, warning screen wording, recommended safe usage).
2. Search for real incidents/case studies; note what actually happened and how it was reported.
   Prefer primary sources; flag vendor-blog framing.
3. Build gags as *exaggerations of true failure modes*, one per set piece, each with a visible
   command/label so the viewer connects joke → real risk.
4. **Accuracy pass**: if the docs say the product blocks or prompts for something, don't show it
   happening. Choose the nearest true thing (e.g. deleting `~/Documents ~/Desktop ~/Pictures`
   instead of `~/`, which still prompts). Compute numbers instead of inventing them
   (e.g. instance count × on-demand price).
5. Message films should end on the right behavior shown positively (a visual pun works well:
   a literal sandbox for "run it in a sandbox"), plus one plain-language sentence of advice.
6. Keep source links for your final summary.

## 4. Structures that work

**Micro-trailer (10–20 s):** tease (silhouette/parts, 3–4 shots ≈ 1 s each) → spectacle (2–3
shots) → reveal (longest shot) → reversal → held button.

**Show / set-piece short (60–120 s):**
- Act I setup (10–15 s): the inciting action, the stakes made legible (show what will be lost,
  e.g. `du -sh ~` → 1.8T, failing tests count), the hero's transformation/arrival.
- Act II set pieces (each 6–12 s): **title → setup → action → held payoff**. Vary the physical
  verb of each (swing, topple, chop, fall, launch) and the camera grammar.
- Act III consequence (12–20 s): calm → the reveal of what happened (read-time!) → reaction →
  silence → button.
- Epilogue/resolution + end card (8–12 s).

Budget length from content, not from the reference's length: the reference may be 16 s, your
story with five set pieces will not be.

## 5. Pacing for comprehension (the rules)

These came from direct viewer feedback ("too fast for key moments; hard to absorb everything at
once"). Apply them from the first cut.

- **Action can be fast; information cannot.** Motion reads in a few frames; text and cause-effect
  need time.
- **Read time**: on-screen text needs ≈ 0.3 s per word + 0.5 s, counted from when it is fully
  visible. Typing animations should run ≤ ~26 characters/s for text the viewer must read.
- **Title cards** (set-piece name + command/label): hold ≥ 2.5 s. Stagger: name first, the
  detail line ~0.45 s later. Place them in free space, never over the subject they introduce.
- **One new idea at a time.** Don't introduce a title, a new prop, and a gag in the same second.
  Dim background information (old transcript lines, signage) so the current beat dominates.
- **Held payoffs.** After each set piece, give the consequence its own close-up for 1–2 s (the
  photo landing, the "ALL PASSING" board, the note in the trash, the cost meter maxing out).
- **Slow motion for the emotional beat.** The one thing the audience should *feel* (the
  colleague's three weeks of work teetering) gets a slow, close, quiet moment — stop the music.
- **Breathing beats.** Insert cutaways/reaction shots (a silent onlooker character) between
  dense sections.
- **Long text → line-by-line reveal**, each line timed for reading, and a cut-away reaction
  after the last line, before the punchline.
- **Review at 1 frame/second**: if a title or payoff appears in fewer than ~3 consecutive
  samples, it's too short.

## 6. Tempo grid and the cue sheet

- Pick fps and BPM so frames-per-beat is an integer: `fps × 60 / BPM`. 24 fps: 160 BPM → 9,
  120 → 12, 144 → 10, 180 → 8.
- Anchor the music at a cue (`MUSIC`), then `bar(n)`, `beat(n, b)` helpers. Put every event in one
  `C` object: `C.s2Slam = bar(14)`, `C.s2Plant = beat(16, 3)`, `C.squeak = C.react + 2.6`.
- Shots import `C`; sound imports `C`; data shared by both (rocket launch times, burst list,
  landing times) is exported from the shot module and imported by the score — never duplicated.
- Shot boundaries in the shot list use cues. A literal like `21.0` in a shot file is a bug
  waiting to happen when you re-pace.

## 7. Beat sheet and color script

Beat sheet row: `cue range | shot name | framing/lens | action | on-screen text | sound`.

Color script: one lighting state per act, derived from the reference palette, each a small
object (wall, desk, tint color + amount, rim color, shadow color, light source position). A
story-motivated switch (e.g. the character turns the smart lights to a "showtime" scene) lets you
move between your calm palette and the reference's loud palette diegetically. Reserve the
hero's signature color: nothing else in frame uses it.

## 8. Comedy and emotion mechanics

- Silence before the punchline; the button is a tiny sound (one squeak, one tick).
- Rule of three for repeated actions (three chops on three beats), the fourth beat breaks.
- A silent judge (a rubber duck, a cat, a plant) reacting with a blink is funnier than any line.
- Visual puns land the message (literal sandbox; "the only green in the film is the fake pass").
- The hero is never malicious: let it be proudly, cheerfully wrong (eager helper energy); the
  consequence lands on the human, then the hero *realizes* (eyes: happy → wide → tiny, a sweat
  drop).
- A cheerful summary of the damage in the hero's own voice (a status report) is a strong
  reveal — but it is long text, so pace it (rule above).

## 9. On-screen text and UI

- Recreate UI faithfully but from scratch (no screenshots of real apps); paraphrase long
  warning text; keep short UI strings exact (mode names, status lines) when they're the point.
- Never impersonate a real person/company beyond depicting a public product's UI for commentary;
  invented people get first names only.
- Use monospace for terminal text, a condensed heavy italic for stunt/title cards, and check the
  fonts exist in the rendering browser (system fonts like Futura/Avenir Next Condensed/Menlo on
  macOS; Google Fonts need network at render time).
- Make on-screen numbers internally consistent across the film (1.8 TB in the setup = 1.8 TB
  "freed" in the summary; 500 × $55.04 = $27,520/hr everywhere).


---

# Upstream file: `skills/video-by-reference/references/style-techniques.md`

# From style traits to techniques

The reference decides the look. This file is how you turn the style bible into concrete
techniques for *any* style: first decompose the style into traits, then pick the technique that
reproduces each trait at the highest fidelity at viewing size, then prove it with a look-dev frame
compared side by side with reference frames. The quality bar is HIGH: choose a simpler technique
only when its result is indistinguishable, never because the better one is more work.

## Contents
1. Decompose the style (eight axes)
2. Look development: the side-by-side test
3. Style families (what to measure, how to build, pitfalls)
   - 3.1 Flat / graphic 2D (poster, screenprint, motion design)
   - 3.2 Cel / anime (limited animation)
   - 3.3 Painterly / textured 2D (gouache, watercolor, storybook)
   - 3.4 Line / sketch / hand-drawn
   - 3.5 Pixel art
   - 3.6 3D (toon or realistic CG)
   - 3.7 Collage / cut-out / stop-motion feel
   - 3.8 Kinetic typography / motion graphics / UI explainers
   - 3.9 Cinematic / live-action feel
   - 3.10 Mixed media
4. Post pass presets
5. Adapting a fixed character to a different style

---

## 1. Decompose the style (eight axes)

Write one line per axis in the style bible. Each line should name a measurable trait and the
principle behind it ("why the reference does it").

| Axis | Questions | Example findings |
| --- | --- | --- |
| Form | Shapes or lines? Geometric or organic? Outlines (where, what weight)? Silhouette clarity? | "no outlines except explosions; chunky geometric silhouettes" · "tapered ink lines, 2–4 px, darker inside folds" |
| Light | Shading model (flat, 2-tone cel, soft gradient, PBR)? Rim lights? Ambient occlusion? Glows/bloom? | "hard shadow shapes + cool rim" · "soft painted gradients, warm key/cool fill" |
| Surface | Texture, grain, paper, brush marks, noise, dithering, film grain | "fine grain held 2 frames" · "watercolor blooms at edges" |
| Color | Palette (k-means), saturation, value structure, grade, how color changes per act | "4 inks + white" · "teal-orange grade, crushed blacks" |
| Motion | Drawing rate/holds, easing character, smears, squash/stretch, motion blur, physics feel | "characters on 2s–3s, camera on 1s" · "smooth 60 fps with motion blur" |
| Lens & camera | Angles, focal feel, distortion, depth of field, parallax, shake, moves | "fisheye low angles, stepped shake" · "shallow DOF rack focus, slow dolly" |
| Edit | Shot lengths, cut rhythm vs. music, transitions (flash, match, whip), title treatment | "cuts on 2–4 beats; white flash frames" · "long takes, dissolves" |
| Sound | Genre, tempo, key, accents, silence, Foley density | "160 BPM surf rock in F#; silence before punchline" |

## 2. Look development: the side-by-side test

Before producing shots, build one **look-dev frame**: a representative set + the hero + one FX +
one piece of text, lit with the act's lighting. Render it and place it next to 2–3 reference
frames in one contact sheet (the analyzer's sheets give you reference frames; tile with ffmpeg
`hstack`/`tile`). Compare axis by axis at full resolution. Iterate until a stranger would believe
they belong to the same production and your frame looks as finished as the reference's. This one
step catches most style drift early. Repeat it whenever you add a
new kind of element (new FX, new location).

## 3. Style families

### 3.1 Flat / graphic 2D (poster, screenprint, motion design)
- Measure: palette (often 3–6 inks), outline policy, shadow shapes, grain, drawing rate.
- Build: Canvas 2D paths; `solid()` = fill + hard shadow crescent + rim crescent
  (`crescentX` for unions of overlapping parts); glows via screen blend; speed lines/impact
  frames; flat backgrounds with silhouetted midgrounds; held drawings (`onN(t, 2)`).
- Post: optional barrel lens, vignette, fine grain held on twos, flash frames.
- Pitfalls: big empty flat areas look unfinished; fill with environment detail. Heavy
  translucent light shafts look cheap; keep them subtle. A reserved hero color must stay
  reserved.
- Worked example (from the source production): flat red/ink/lemon/blue screenprint, coral hero,
  fisheye low angles, silhouette → color reveal, impact frames on hits.

### 3.2 Cel / anime (limited animation)
- Measure: line weight and color (colored lines in lit areas?), 2-tone vs. 3-tone cel, highlight
  shapes, background painting style vs. character flatness, held frames (often 3s), smears,
  impact frames, camera pans across still art, lens flares, chromatic aberration, bloom.
- Build: characters as filled shapes plus stroked lines (draw lines as filled tapered polygons
  for weight variation); cel shadow = second flat shape clipped to the form; backgrounds as
  painted layers (gradients + texture, §3.3) moving with parallax; smear frames (stretched
  shapes for 1–2 frames on fast moves); speed-line backgrounds for action; "sakuga" moments on
  1s, everything else on 2s/3s.
- Post: bloom (blur the bright pass and add), slight chromatic aberration, light grain, flares
  as additive shapes.
- Pitfalls: uniform line weight looks vector-flat; inconsistent line color between shots.

### 3.3 Painterly / textured 2D (gouache, watercolor, storybook)
- Measure: brush texture scale, edge softness, paper grain, color bleeding, value range
  (usually compressed), whether things move as rigid paintings or are animated.
- Build: generate textures once at load from seeded noise (multi-octave value noise into an
  offscreen canvas) and reuse via `createPattern` + `multiply`/`overlay` blending; soft edges
  with `ctx.filter = 'blur(…)'` on offscreen layers; stroke-like shapes (many short, slightly
  varied quadrilaterals) for brushwork; edge darkening (draw the shape slightly smaller and lighter
  on top of a darker base); atmospheric perspective (lerp distant layers toward the sky color).
- Motion: gentle, eased, often parallax-driven; limited character animation.
- Post: paper grain overlay, slight vignette, warm grade.
- Pitfalls: noise regenerated per frame (shimmers, breaks determinism); generate once, seed it.

### 3.4 Line / sketch / hand-drawn
- Measure: line boil (does the line wobble every frame?), stroke pressure, hatching for shade,
  color fills off-register from lines, paper color.
- Build: draw strokes as filled polygons with width from a pressure curve; **boil** by
  re-seeding a small jitter per held frame (`hash(Math.floor(t * 8))`); hatching = clipped
  parallel strokes whose density encodes value; fills offset 1–3 px from lines.
- Pitfalls: jitter too large reads as broken; boil on 2s or 3s, not every frame.

### 3.5 Pixel art
- Measure: native resolution (count pixels per screen height, e.g. 180 or 240), palette size,
  sprite frame counts (often 4–8 per cycle), dithering, sub-pixel motion (usually none),
  CRT/scanline treatment.
- Build: render the scene into a low-res offscreen canvas at native resolution with integer
  positions, `imageSmoothingEnabled = false`, then upscale with nearest-neighbour (the template
  supports a `pixelate` option in the post settings). Quantize colors to the palette; use
  ordered dithering for gradients; animate sprites by frame index, not by tweening rotation.
- Pitfalls: rotated or scaled sprites break the pixel grid; anti-aliased canvas paths add colors
  outside the palette (snap and quantize).

### 3.6 3D (toon or realistic CG)
- Measure: shading model (toon ramps, outlines, PBR), lighting rig (key/rim/fill colors),
  materials, DOF, bloom, motion blur, camera lenses (wide vs. tele), animation style
  (keyframed vs. physics).
- Build: Three.js in the same page (vendor the module file into the project so renders don't
  depend on the network). Drive everything from `t`; never use `Clock`. Toon: `MeshToonMaterial`
  with a gradient map, inverted-hull outlines, rim via a Fresnel term. Realistic: PBR materials
  and an environment map. Model with primitives, extrusions, lathes and simple rigs (bones or
  hierarchical groups). `preserveDrawingBuffer: true` for capture. Composite 2D overlays (titles)
  in the 2D scene canvas or a second canvas.
- Post: bloom, DOF (render depth or blur background layers), motion blur via subframes,
  grade, grain.
- Pitfalls: render time grows fast (shadows, high-res buffers, subframes); test throughput early.
  Default lighting looks like a tech demo, so match the reference's light colors deliberately.

### 3.7 Collage / cut-out / stop-motion feel
- Measure: frame rate (often 12 fps for everything, camera included), replacement jitter,
  paper or photo textures, drop shadows from cut paper, torn edges, light flicker.
- Build: hold the whole frame on 2s (camera too); add per-held-frame micro jitter to positions
  and rotations; shapes with rough edges (noise-displaced polygons) and a soft drop shadow
  underneath; textures from seeded noise; exposure flicker as a tiny brightness change per frame.
- Pitfalls: smooth camera moves break the illusion.

### 3.8 Kinetic typography / motion graphics / UI explainers
- Measure: type families/weights, grid and margins, easing signatures (expo-out, back,
  spring), how text enters (masks, slides, per-letter), sync to beats, color blocking, 60 vs.
  24 fps.
- Build: text as the hero: per-glyph animation with `measureText` layouts, masks with clip paths,
  strict alignment to a grid, custom easing curves, transitions as shape wipes. Motion blur
  subframes help a lot at speed.
- Pitfalls: too many simultaneous moves; information pacing rules apply doubly.

### 3.9 Cinematic / live-action feel
- Measure: aspect ratio (letterbox 2.39:1?), shot lengths (longer), DOF, grade, grain, gate
  weave, handheld camera, lens flares, motion blur, practical-light glow.
- Build: depth-layered scenes with blur that increases with distance from the focal plane
  (`ctx.filter = blur(px)` on layer canvases); smooth (not stepped) handheld noise; slow
  dollies; subframe motion blur (180° shutter ≈ half the frame interval); bloom on practicals.
- Post: grade (contrast/saturation/tint split), grain every frame, letterbox bars, slight
  vignette, very slight chromatic aberration.
- Pitfalls: stepped shake or on-twos holds instantly read as "animation". Don't use them here.

### 3.10 Mixed media
Treat each layer per its family (e.g. painted backgrounds + cel characters + 3D props) and unify
with a shared grade, grain and lighting direction. The side-by-side test matters most here.

## 4. Post pass presets

The template's `post.run()` parameters, returned per shot from `film.draw()`:

| Look | k (barrel) | vig | grain | grade | ca | other |
| --- | --- | --- | --- | --- | --- | --- |
| Flat graphic / trailer | 0.12–0.3 | 0.3–0.45 | 0.03 | neutral | 0 | flash frames |
| Anime | 0–0.05 | 0.25 | 0.015 | sat +10% | 0.6–1.2 px | bloom (draw glows), flares |
| Painterly | 0 | 0.35 | 0.04 | warm tint, contrast −10% | 0 | paper overlay |
| Pixel | 0 | 0 | 0 | palette-locked | 0 | `pixelate` to native res |
| Cinematic | 0–0.05 | 0.4 | 0.05 | contrast +, tint split | 0.5 px | `motionBlur` 4–8 subframes, letterbox |
| Motion graphics | 0 | 0 | 0 | neutral | 0 | `motionBlur` 4 subframes |

Settings: `{k, vig, grain, seed, flash, flashCol, contrast, saturation, tint:[r,g,b], tintAmt,
ca}`; render settings in `film.render`: `{supersample, pixelate, motionBlur, shutter}`.

## 5. Adapting a fixed character to a different style

When the brief fixes a character (a mascot sheet in `refs/`) and the reference has another style:
keep what makes the character recognizable (silhouette, proportions, signature color, eye
design) and restyle everything else to the reference's rules: line, shading model, texture,
frame rate, lighting. Measure the character from its sheet, build the rig in its own units, then
apply the reference's rendering model to the rig's parts. A blocky pixel mascot can be extruded
into voxels for a 3D reference, drawn with tapered ink lines for an anime reference, or kept as
true pixels for a pixel-art reference. Check the side-by-side test with both the character sheet
and the reference frames.


---

# Upstream file: `skills/video-by-reference/references/engine.md`

# The animation engine

The template in `assets/engine/` is a small, dependency-free browser project with a deterministic
`frame(t)` renderer, a cue sheet, a camera, a configurable post pass, a Web Audio synth, a
preview player and a headless renderer that turns it into an MP4. The **pipeline is
style-neutral**. The bundled 2D drawing kits (`draw.js`, `fx.js`) are one option for
shape-based styles. Choose, extend or replace the drawing layer per `style-techniques.md`
(e.g. painterly textures, pixel canvases, or Three.js for 3D) while keeping the rest.

## Contents
1. Layout and the FILM contract
2. Determinism rules
3. Render settings (supersample, pixelate, motion blur) and post
4. Coordinates, camera, parallax
5. Rigs (characters from a reference image)
6. Sets, props and lighting states
7. The bundled 2D kits (draw.js, fx.js)
8. Text inside the world
9. Using a different drawing layer (3D etc.)
10. Performance and engine gotchas

---

## 1. Layout and the FILM contract

```
index.html            preview player (play/scrub/step), loads src/main.js
src/main.js           canvases, render settings, post; ?render=1 exposes window.FILM
src/core.js           W,H,FPS,BPM; easing; seg/key; onN (holds); seeded rng/noise; shake/hit
src/timeline.js       THE cue sheet (MUSIC, bar(), beat(), C = {...})
src/film.js           shot list → draw(ctx, t) → post params; `render` settings
src/palette.js        colors + mix/rgba helpers (replace with the bible's palette)
src/draw.js           2D kit: shapes, solid/crescent shading, glow, cone, lines, text
src/camera.js         cam(), withCam() (parallax), toScreen()
src/fx.js             2D FX: puffs, sparks, bolt, ring, papers, explosion, firework, shards, titleCard…
src/post.js           WebGL: barrel lens, vignette, grain, grade, chromatic aberration, flash
src/audio/engine.js   synth: buses, reverbs, drums, plucks, bass, stabs, bells, pads, Foley
src/audio/score.js    renderSoundtrack(duration) → AudioBuffer; toWav()
src/shots/*.js        your scenes (export arrays of {name, start, end, draw})
render/render.mjs     headless renderer → out/*.mp4, stills, contact sheets
```

`window.FILM` (render mode) provides `ready` (Promise), `info()` → `{duration,fps,w,h}`,
`frame(t, scale)` → PNG data URL, `audioWav()` → base64 WAV. Anything honoring this contract
renders with `render/render.mjs`, including a page that draws with WebGL/Three.js.

## 2. Determinism rules

The renderer jumps to arbitrary times, renders stills out of order, and re-renders ranges. Every
frame must be a pure function of `t`:

- No `Math.random()`, no wall clock, no simulation stepping, no state carried between frames.
  Particles are analytic (p0 + v·t + ½g·t², drag via `(1 − e^{−kt})/k`), seeded per particle.
- Use `rng(seed)` / `hash()` / `noise()` from core.js. Generated textures are built once at load
  from fixed seeds and reused.
- Drawing rate is a style choice from the bible. `onN(t, n)` holds a pose for n frames (2s/3s for
  limited animation, cut-out and stop-motion). Pass raw `t` for styles that move on 1s. Camera
  usually moves on 1s even when drawings hold, except in stop-motion and cut-out styles.
- Shots receive absolute `t` and compute progress against cues: `seg(t, C.a, C.b, ease)`,
  `key(t, [[time, value, ease], ...])`.

## 3. Render settings and post

`film.render = { supersample, pixelate, motionBlur, shutter }` (all optional):
- `supersample` (default 1.25): the scene canvas resolution multiplier before post, giving crisp
  edges after lens distortion.
- `pixelate` (e.g. 240): render into a canvas this many pixels tall and upscale with
  nearest-neighbour for pixel-art styles.
- `motionBlur` (subframes, e.g. 6) and `shutter` (0..1 of the frame interval, 0.5 ≈ 180°):
  averages subframes for cinematic/motion-graphics styles. Costs `motionBlur×` render time.

Per-shot post params returned from `film.draw()`: `k` (barrel lens), `vig`, `grain` (held on
twos), `contrast`, `saturation`, `tint` + `tintAmt` (grade), `ca` (chromatic aberration in px),
`flash` + `flashCol` (flash frames). Presets per style family are in `style-techniques.md` §4. Use
only what the reference shows: a lens curve or grain the reference doesn't have is style drift.

## 4. Coordinates, camera, parallax

- Author overlays in a 1920×1080 screen space.
- Author sets in **world units that mean something** (cm on a desk, m in a street). `cam(x, y, z)`
  centers world (x, y) with `z` px per unit. The frame's half extents are `960/z × 540/z`. Compute
  them when placing props a shot needs.
- Multiplane: draw background layers with parallax < 1 (`withCam(ctx, c, 0.92, fn)`) and the
  foreground with parallax > 1. A character interacting with a background-layer object (sitting
  on a window sill) is drawn in that layer's coordinates.
- `toScreen(cam, x, y)` converts world points to screen for impact lines, labels and trackers.
- Camera behavior comes from the bible: stepped shake vs. smooth handheld, push-ins vs.
  locked-off, fisheye vs. long lens. Follow cameras must track the action's extents. Recompute
  the target every frame so a jump apex never leaves the frame.

## 5. Rigs (characters from a reference image)

1. Decode the image and measure proportions from the pixels (Python `zlib` + `struct` reads PNGs
   without dependencies): bounding boxes of the main color, row spans (head, body, limbs), eye
   positions and sizes, exact hex colors. Keep the numbers in the rig file's header comment.
2. Build the rig in the image's own units, with the origin at the ground point, scaled by
   `s / bodyWidth`. Parameters that pay off: squash/stretch about the feet, rotation about the
   center, shear (lean), per-limb lift/swing/rotation/length, eye expressions (open, happy,
   wide, tiny, closed, x, squint, worried, star, none), look direction, blink, silhouette amount,
   glowing eyes, light/shadow specs, alpha.
3. Return anchors in caller space (hands, head top, eyes, feet) so props attach without guessing.
4. Render the rig in the reference's rendering model (style-techniques §5). The rig's geometry
   is the character; its shading, line and texture come from the reference.
5. Acting (any style): anticipation before big moves, squash on landings, overshoot on pops,
   eyes carry most emotion, small bounces on the beat when happy, a freeze for realization.

## 6. Sets, props and lighting states

- One world per location, with a `room(ctx, cam, L, options)` composer that draws layers in order
  and hook callbacks (`wallExtra`, `deskBack`, `deskMid`, `deskFront`, `fg`) so shots inject
  characters and FX at the right depth.
- Props are functions `(ctx, L, x, y, opts)` in world units that read the lighting state `L`.
- Lighting state per act: background colors, tint color/amount, rim color, shadow color, light
  position (or, in 3D, a light rig preset). A story-motivated switch makes the lighting change a
  beat.
- Detail sells "high quality": labels, notes, objects that pay off later, a clock that advances.
- Plan placement against shots. Key props must be inside the frames that need them, must not hide
  behind larger props (draw order), and must leave room for the action. Avoid dead regions (a
  black slab under a desk, a wall that fills half the frame): add environment or reframe.

## 7. The bundled 2D kits (draw.js, fx.js)

For shape-based 2D styles (flat/graphic, cel fills, cut-out, motion graphics):

- `solid(ctx, path, base, {sh, rim, rim2}, complex)` = fill + shadow band + rim band(s).
  `crescent()` uses an even-odd clip (fast, for simple paths). `crescentX()` uses an offscreen layer
  (needed for unions of overlapping pieces, where even-odd would punch holes).
- `glow` (screen blend), `cone` (light shafts; keep them subtle), `speedLines` (impact frames),
  `streaks` (motion), `sparkle`, `text` with font families.
- `fx.js`: puffs (smoke/dust/sand), sparks, bolt (electricity, re-seed per held frame), ring
  (shockwave), papers/makeSheets (flurries, confetti, photos), explosion (cel fireball), firework
  (+ shapes from sampled paths), rocketTrail, shards, titleCard (name slab + delayed detail line,
  held for `dur`).
- Recipe for an impact frame (if the reference uses them): 1–3 frames with a flat accent background,
  the subject in silhouette and radial speed lines, then a 1–2 frame flash and a decaying camera hit.

For other styles, write the equivalent kit (textures and brushes, tapered lines with boil, pixel
sprites, 3D materials) following `style-techniques.md`, and keep the same determinism and
lighting-state conventions.

## 8. Text inside the world

Screens, signs and scoreboards are drawn in a **virtual canvas space** (e.g. 1600×900 for a
monitor) mapped into the prop's rectangle. Write helpers that convert virtual points to world
(`scr(vx, vy)`) and give the zoom at which N virtual pixels fill the frame (`scrZoom(vw)`). Use
them to frame text deliberately with margins, so lines are never clipped or hidden under
foreground silhouettes. Typing: `typed(str, t, t0, cps)` plus a blinking cursor. Dim old text when
new text is the point.

## 9. Using a different drawing layer (3D etc.)

Keep `main.js`'s contract and swap what `film.draw()` paints:
- **Three.js**: render into a WebGL canvas with `preserveDrawingBuffer: true`, then
  `drawImage` it into the scene canvas each frame, or adapt `main.js` to read it directly. Vendor
  `three.module.js` into the project. Set object transforms, camera and material uniforms from
  `t` before each render. Overlays (titles, UI) are drawn in 2D on top.
- **SVG / DOM** for type-heavy work: rasterize via `drawImage` of an SVG image or render on
  canvas. Avoid CSS animations, which are clock-driven and not seekable.
- **Image assets** (when the user supplies art): preload in `film.load()` and draw transformed.
  `load()` must resolve before `FILM.ready`.

## 10. Performance and engine gotchas

- Expect ~8–9 fps at 1080p with ×1.25 supersampling on a fast laptop (PNG encoding dominates), so
  a 100 s film takes about 5 minutes. Motion-blur subframes and 3D shadows multiply that. Contact
  sheets of stills are the fast iteration loop.
- Always `save()/restore()` around clips and transforms in hooks. A leaked clip blanks the layers
  drawn after it.
- `DOMMatrix` order: `translate → rotate → scale` reads outside-in. Return anchors by transforming
  local points through the same matrix you drew with.
- Clamp radii (`Math.max(0.01, r)`); shrinking FX hit 0.
- When something disappears, check in order: wrong layer or draw order, outside frame bounds,
  alpha 0 from a clamped easing, a state condition that never becomes true.
- Duplicate characters mean a state-machine bug. Give each character one position function per
  shot that returns `{x, y, mode}`, and derive everything from it.


---

# Upstream file: `skills/video-by-reference/references/audio.md`

# Sound: synthesized score and Foley

Everything is generated in an `OfflineAudioContext` from the cue sheet — no samples, no licensing,
sample-accurate sync. Quality comes from arrangement and dynamics more than from synthesis
fidelity: a modest synth with deliberate silence beats a dense bed that never breathes.

## Contents
1. Composing to the reference
2. Arranging around the story
3. Instrument recipes
4. Foley recipes
5. Mix chain and loudness
6. Verifying without hearing
7. Gotchas

---

## 1. Composing to the reference

From the style bible take: tempo, tonal center/mode, genre feel (e.g. 160 BPM surf-rock in F#,
dominant-7 flavor), where accents fall, and where silence is used. Then write **original**
material in that idiom:

- A one- or two-bar riff (8 eighth notes) built from the mode's scale, transposed per chord
  (I, I, III, IV … or whatever the genre implies). Bass follows roots with octave jumps.
- Drums: kick on 1, "and of 2", 3; snare on 2 and 4; eighth hats; 16th hats for intensity
  sections; tom fills on section ends; snare rolls into big moments.
- Stabs (detuned saw chords through a filter envelope) on section starts and hits.
- A softer arrangement of the same theme for calm sections (clean plucks, music box, pad), so the
  film feels scored, not looped.

The surf-rock recipe above is one example. Match whatever the reference uses:

| Reference sound | Synthesis approach |
| --- | --- |
| Rock / surf / punk | plucked strings (Karplus-Strong) + drive, saw bass, acoustic-style drum synthesis |
| Electronic / EDM / synthwave | saw/square leads with filter envelopes, sidechain-style gain ducking on the kick, arpeggios, big reverbs |
| Chiptune / pixel games | square/pulse/triangle waves, noise-channel drums, fast arpeggios for chords, no reverb |
| Orchestral / cinematic | layered detuned saws through slow filters for strings, low drones + taiko-like toms + braams (detuned saw stacks with pitch drop) for hits; keep it sparse, since thin synthesis shows when dense |
| Lo-fi / ambient / storybook | soft pads, bell/music-box plucks, vinyl crackle (filtered clicks), tape wobble (slow pitch LFO) |
| Jazz / funk / swing | swung timing (delay every second 8th by ~1/6 beat), walking bass, brushed snare (noise swells), stabs |
| Comedic / cartoon | pizzicato plucks, slide whistles, bassoon-like square bass, boings and stingers |

If the reference relies on something synthesis can't fake convincingly (vocals, a famous theme, a
realistic orchestra), say so to the user and offer either a stylized version or to drop in
music they supply or license. Don't imitate a recognizable copyrighted melody.

## 2. Arranging around the story

Lay the score out bar by bar against the beat sheet:

- **Section starts on cues** (title cards land on bar 1 of a section with a hit + crash).
- **Stop-time** for rule-of-three gags: band silent, a hit on each chop.
- **Drop-outs** for suspense: at a cliff edge the band thins to one held note and a pad; during
  a fall, silence except the falling whistle; the band crashes back in on the landing/BOING.
- **Slow-motion beats**: stop the band, hold a thin high tremolo; resume with a hit when the
  thing falls.
- **The mix peak** on the biggest spectacle; ring it out ~1.5 s, then **smash-cut** to silence
  for the next act (automate the master gain to ~0 in 15 ms at the cut).
- **Comedic silence**: before the punchline, cut the music entirely (a record scratch is a
  classic way in), leave room tone + clock ticks, then the button sound.
- Ending: end-card stinger (bells + chord), short final button, fade the last ~0.4 s.

## 3. Instrument recipes (all in `src/audio/engine.js`)

| Instrument | Recipe |
| --- | --- |
| Kick | sine 160→46 Hz exp in 0.11 s, amp env ~0.4 s, + 12 ms high-passed noise click |
| Snare | band-passed noise (~2.2 kHz) 0.2 s + high noise 0.08 s + triangle 210→160 Hz, reverb send |
| Hat | high-passed noise > 8 kHz, 45 ms (open 280 ms) |
| Crash | high-passed noise 2.2 s + narrow 9 kHz shimmer, reverb |
| Surf guitar | Karplus-Strong pluck buffer (cached per note) → soft-clip → LP 4.2 k → spring-ish reverb + 110 ms slapback; tremolo = repeated 16ths |
| Clean guitar | darker KS (bright 0.3, long decay) → LP 2.6 k, big reverb |
| Bass | saw + sine sub (−12) through LP 1.8 k→380 Hz env |
| Stab | 3 detuned saws per note → LP env 500→3.6 k→1.3 k |
| Bell / music box | sine partials 1, 2.756, 5.404 with fast attack |
| Pad | detuned saws, slow attack, LP ~1 k |
| Whistle (human) | sine with 5.5 Hz vibrato + faint band noise |

## 4. Foley recipes

Give every visible action a sound, timed from the same cues/data as the picture:

| Sound | Recipe |
| --- | --- |
| Key press | 18 ms band noise 3.5–5 kHz + triangle thock 260→180 Hz; randomize per key |
| Heavy key / switch | sine 120→50 Hz + band noise 1.8 kHz + tiny click |
| Impact / boom | sub sweep 80→28 Hz + low-passed noise sweep + high noise transient, reverb |
| Whoosh | band-pass noise sweeping f0→f1 with slow attack (length = motion length) |
| Glass / ceramic | many short high sines (2.5–8 kHz) + high noise burst + low thud |
| Metal clang | inharmonic partials (310, 523, 887, 1340, 2210 Hz) decaying 0.45 s |
| Boing | sine 140→320→190 Hz with 22 Hz vibrato decaying |
| Rubber squeak | saw 820→1350→980 Hz, 38 Hz FM, two formant band-passes (1.6 k, 2.9 k) |
| Record scratch | band noise + saw zig-zagging frequency over 0.35 s |
| Paper flurry | dozens of 30–100 ms band-noise bursts 2.5–6 kHz, thinning out |
| Domino/tile click | 12 ms 2.6 kHz noise + short triangle ping |
| Electric zap | square wave with random frequency every 12 ms through a band-pass + hiss |
| Riser | band-noise sweep up + saw glide up, ending on the hit |
| Firework | boom + crackle (many tiny clicks); rocket = rising whistle + hiss |
| Birds / crickets | quick sine chirps; crickets = 4.3–4.8 kHz triplets every ~0.6 s |
| Room tone | brown noise low-passed ~380 Hz at −45 dBFS — under every "silent" moment |

## 5. Mix chain and loudness

`buses (music 0.62, sfx 0.95, ambience 0.5) → master → high-pass 32 Hz → glue compressor
(-20 dB, 2.5:1) → limiter (-2 dB, 20:1, fast) → trim 0.82 → destination`, plus a convolution
reverb (generated decaying-noise IR, ~2.4 s) on sends. At mux time ffmpeg adds a true-peak
safety limiter (`alimiter=limit=0.89`). Targets: integrated −14…−16 LUFS, true peak ≤ −1 dBTP.
Leave the quiet beats genuinely quiet (≈ −40 dBFS RMS); don't normalize them away.

## 6. Verifying without hearing

You cannot listen, so verify like a mixing engineer reading meters, and say so to the user:

1. `python3 scripts/review.py out/film.mp4` → integrated loudness + true peak (ebur128),
   a loudness trace (RMS per 0.5 s) and a spectrogram PNG.
2. Read the trace against the cue sheet: hits where you expect peaks, drop-outs where you
   planned them, silence before the punchline, nothing missing (a flat −90 means a broken bus).
3. Read the spectrogram: no constant low rumble (add/raise the high-pass), no stuck whine (an
   oscillator never stopped), crackle visible where fireworks are.
4. If a section is too dense, it shows as a flat wall at −14 dB with no dynamics — thin it.

## 7. Gotchas

- `exponentialRampToValueAtTime` cannot target 0 — use 0.0001 or `setTargetAtTime`.
- Every oscillator/source needs a `stop()`; leaked nodes ring forever and cost memory.
- Rendering audio and capturing thousands of frames in the same browser session can exhaust
  memory; render audio in its own pass (`--audio-only`) and reuse it (`--reuse-audio`).
- Bus-gain automation is how you do smash cuts and "music stops here"; reverb returns that
  bypass the bus keep ringing — cut at the master if everything must stop.


---

# Upstream file: `skills/video-by-reference/references/render-pipeline.md`

# Rendering pipeline

`render/render.mjs` (in the template) serves the repo over a tiny local HTTP server, launches a
headless Chromium with the DevTools protocol, opens `index.html?render=1`, and calls
`window.FILM.frame(t)` for every frame, piping PNGs into ffmpeg. No npm dependencies (Node ≥ 22
has a built-in WebSocket).

## Commands

```bash
node render/render.mjs --stills 3.2,10.5,12 --sheet act1 --cols 2 --still-scale 0.5   # contact sheet
node render/render.mjs --audio-only                     # out/<name>.wav only
node render/render.mjs --reuse-audio                    # full film, reusing the wav
node render/render.mjs --from 20 --to 26 --reuse-audio  # partial preview (out/preview.mp4)
```

Output: H.264 High, yuv420p, `-preset slow -crf 15 -tune animation`, BT.709 tags, AAC 320 kbps
48 kHz, `+faststart`. CRF 14–16 is visually lossless for flat art; grain raises bitrate a lot
(a 100 s film ≈ 150–200 MB at CRF 15 with grain 0.03).

## Why it's built this way (failure modes we hit)

| Symptom | Cause | Fix (already in the template) |
| --- | --- | --- |
| Render freezes forever at frame ~24–200, Chrome process gone, exit code 0 | Google Chrome's auto-updater/background services shut the headless browser down ~30 s in | Prefer Playwright's `chrome-headless-shell` (auto-detected in `~/Library/Caches/ms-playwright` / `~/.cache/ms-playwright`); add `--disable-background-networking --disable-component-update --no-service-autorun ...` |
| Renderer hangs instead of failing | No handler for the browser exiting | `proc.on('exit')` prints Chrome's stderr tail and exits non-zero |
| Crash/instability on long renders | Audio synthesis + frame capture in one session (memory) | Render audio in a separate pass; `--reuse-audio` |
| Module scripts fail to load | `file://` blocks ES modules | Serve over HTTP (the renderer does; for preview use `npx serve`) |
| Built-in browser pane can't open the preview | The pane can't reach localhost servers the agent starts | Use stills/contact sheets for review; the user can preview locally |
| ffmpeg `drawtext` missing | Build without libfreetype | Contact sheets via the `tile` filter (no timestamps; order is known) |
| WebGL unavailable | Headless GPU blocklist | `--enable-unsafe-swiftshader --ignore-gpu-blocklist` |
| Fonts differ from preview | Fonts resolved at render time | Use system fonts or self-host; check with a still |

## Partial renders and stills

Stills are the main iteration loop: fast, exact and reviewable as images. Render 10–25 stills
per act at the moments that matter (title holds, impacts, payoffs, transitions) at scale 0.33–0.5
into one sheet, look at it, fix, repeat. Use full renders for pacing review.

## After rendering

```bash
python3 <skill>/scripts/review.py out/film.mp4 --fps 1 --out out/review
```

Produces timed contact sheets (one per 25 s at 1 fps), the audio report and a spectrogram. Clean
scratch files (stills, sheets, logs) out of the output folder before delivering; keep `out/` in
`.gitignore`.


---

# Upstream file: `skills/video-by-reference/references/review-checklist.md`

# Review checklist

Run this on every contact sheet and on the full render at 1 frame/second. Each item is a
correction that actually had to be made in a production; they recur.

## Framing
- [ ] Every story-critical prop/character is inside the frame (compute `x ± 960/z`, `y ± 540/z`)
      — a clock meant to show 11:59 → 12:00 was cropped out of the wide shot.
- [ ] Moving subjects stay in frame for the whole move (follow cameras on jumps/bounces; a
      character exited the top of frame at the apex of a rebound; another ended a pull-out below
      the bottom edge).
- [ ] Text is framed with margins: no clipped line starts or headers (a status line lost its
      first words; a summary lost its header when the camera also tried to keep a character in
      frame — split into two shots instead).
- [ ] Foreground silhouettes (over-the-shoulder heads, hands) don't cover text or the subject.
- [ ] Emotional close-ups are actually close: the eyes/expression must be big enough to read.

## Readability of shapes
- [ ] Silhouettes read as what they are: a hand needs fingers/cuff (an arm without them read as a
      pole); a head needs the right outline (pointy hair read as cat ears); a finger must be
      finger-wide relative to the keys it presses and aimed through the same transform as the
      target.
- [ ] Decorative shadows/shapes read as something or get cut (a projected character shadow in
      an odd pose read as a random blob; removed).
- [ ] One visual metaphor per idea: don't show the same concept twice in different forms (three
      red test bulbs + a scoreboard with three more red bulbs was confusing → one beacon).
- [ ] Iconic compositions are built deliberately: silhouette *against* the disc (lower the
      skyline, place sun/moon directly behind), no structural bar (window mullion) bisecting the
      subject.

## Draw order and continuity
- [ ] Nothing important is hidden behind another prop (a lamp head drawn before the monitor
      disappeared behind it).
- [ ] One instance of each character per frame — check state transitions (a rider remained on
      the swing while the same character tumbled into the pile).
- [ ] Props persist across shots in the state the story left them (window left open after the
      finale is still open in the morning; wreckage remains; the board stays green).
- [ ] Clock/time-of-day and lighting state match the act.

## Composition and detail
- [ ] No dead regions: large solid black/flat areas get environment detail or a reframe (the
      underside of a desk rendered as a black slab; fixed with a drawer pedestal, wall shadow,
      outlet, plant).
- [ ] Wide shots carry story detail (labels, notes, objects that pay off later).
- [ ] Overlays (title cards, receipts, meters) sit in free space, never on the subject they
      introduce, and don't stack with other overlays.

## Pacing and information (see story-and-pacing §5)
- [ ] Every title card is on screen for ≥ 3 samples at 1 fps; the detail line arrives after the
      name.
- [ ] Every on-screen sentence has read time (≈ 0.3 s/word + 0.5 s after fully visible).
- [ ] Each set piece shows: title → setup → action → **held payoff** (≥ 1 s close-up).
- [ ] The emotional beat has slow motion/closeness/quiet.
- [ ] Background information is dimmed when foreground information matters.
- [ ] Long text is revealed line by line, followed by a reaction cut.

## Style fidelity (against the bible, whatever the style)
- [ ] Side-by-side with reference frames: would a stranger believe they're from the same
      production? Check each axis (form, light, surface, color, motion, lens, edit).
- [ ] Palette/grade within the bible's range; a reserved hero color stays reserved.
- [ ] Drawing rate per element matches the bible (e.g. holds on 2s for limited animation, smooth
      1s + motion blur for cinematic). No accidental mix.
- [ ] Post treatment matches: lens curvature, grain, CA, flash frames only if the reference has
      them.
- [ ] Cuts follow the reference's rhythm (on the beat grid if it cuts to music).

## Visual quality (bar: HIGH; see SKILL.md "Quality bar")
- [ ] Viewed at full resolution, each frame holds up next to reference frames as a finished
      still from a professional production, not a draft or programmer art.
- [ ] Composition has a clear focal point, strong value structure and real depth (fg/mid/bg).
- [ ] Shapes are refined and edges crisp (raise `supersample` if soft); no placeholder props,
      unfinished areas or rough geometry.
- [ ] Motion is designed: anticipation, follow-through, overlap, secondary motion, shaped easing.
      No linear tweens or stiff rigs unless the reference moves that way.
- [ ] Type is set with care: hierarchy, spacing, grid alignment, treatment matching the
      reference.
- [ ] Every reference trait is built at full richness, not a simplified stand-in, and nothing
      the reference doesn't use was added.
- [ ] Asked "what would a top artist in this style improve here?" and fixed the answer.

## Sound (measured)
- [ ] Integrated −14…−16 LUFS, true peak ≤ −1 dBTP.
- [ ] Loudness trace shows the planned hits, drop-outs and silence; room tone under silence.
- [ ] Spectrogram has no rumble or stuck tones.

## Delivery
- [ ] Duration, resolution, fps, codecs as intended (`ffprobe`).
- [ ] Facts on screen verified; source links ready for the summary.
- [ ] Scratch files cleaned; large outputs git-ignored; nothing committed unless asked.


---

# Upstream file: `skills/video-by-reference/scripts/analyze_media.py`

```python
#!/usr/bin/env python3
"""Measure a reference video for a style bible.

Usage:
  python3 analyze_media.py <video> [--out DIR] [--max-fps 30] [--k 10] [--sheet-every 1.0]

Writes DIR/report.md and DIR/report.json plus contact sheets:
  sheet_shots.png   one frame per shot (middle of each shot), in order
  sheet_timeline_N.png  frames every --sheet-every seconds (5x5 tiles)

Measures (picture): metadata, cuts (frame-difference spikes), shot lengths, flash frames,
per-shot mean color/luma, drawing-rate holds per shot (runs of identical frames at native fps),
global palette (k-means), luminance curve.
Measures (audio): loudness trace (RMS dBFS per 0.25 s), band energies, spectral-flux onsets,
tempo (autocorrelation, with half/double alternatives), tonal center (chroma vs. major/minor
profiles), silent gaps, sub-bass accents.

Requires ffmpeg/ffprobe on PATH and numpy. Everything is approximate: read the numbers as
evidence to check against your own viewing, not as ground truth. Known biases:
- Flicker FX (lightning, strobes, impact frames) register as extra "cuts" — confirm on the sheet.
- Holds are measured on whole frames, so a moving camera masks characters animated on 2s;
  trust hold values from locked-off shots (low 'motion').
- Tempo can lock to half/double time, and SFX-heavy sections pull it off: pass --music-range.
- Key/tonal center uses high-resolution spectral peaks; the bass center is usually the most
  reliable number. Short FFTs (~20 Hz bins) misplace low notes by a semitone — don't use them.
"""
import argparse, json, math, os, subprocess, sys

try:
    import numpy as np
except ImportError:
    sys.exit("numpy is required (pip install numpy)")


def run(cmd, binary=False):
    p = subprocess.run(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE)
    if p.returncode != 0:
        raise RuntimeError(f"{cmd[0]} failed: {p.stderr.decode(errors='ignore')[-800:]}")
    return p.stdout if binary else p.stdout.decode()


def probe(path):
    j = json.loads(run(["ffprobe", "-v", "error", "-show_format", "-show_streams", "-of", "json", path]))
    v = next((s for s in j["streams"] if s["codec_type"] == "video"), None)
    a = next((s for s in j["streams"] if s["codec_type"] == "audio"), None)
    fps = None
    if v and v.get("avg_frame_rate") and v["avg_frame_rate"] != "0/0":
        n, d = v["avg_frame_rate"].split("/")
        fps = float(n) / float(d)
    return {
        "duration": float(j["format"].get("duration", 0)),
        "width": v and v["width"], "height": v and v["height"], "fps": fps,
        "video_codec": v and v["codec_name"], "audio": bool(a),
        "audio_rate": a and int(a.get("sample_rate", 0)), "title": j["format"].get("tags", {}).get("title"),
    }


LIMIT = []  # ["-t", "<seconds>"] when --max-seconds is set


def frames(path, fps, w, h):
    raw = run(["ffmpeg", "-v", "error", *LIMIT, "-i", path, "-vf", f"fps={fps},scale={w}:{h}:flags=area",
               "-f", "rawvideo", "-pix_fmt", "rgb24", "-"], binary=True)
    return np.frombuffer(raw, np.uint8).reshape(-1, h, w, 3)


def native_frames(path, w, h):
    # native frame cadence (no resampling), to see which frames are exact repeats (holds)
    raw = run(["ffmpeg", "-v", "error", *LIMIT, "-i", path, "-vf", f"scale={w}:{h}:flags=area",
               "-fps_mode", "passthrough", "-f", "rawvideo", "-pix_fmt", "rgb24", "-"], binary=True)
    return np.frombuffer(raw, np.uint8).reshape(-1, h, w, 3)


def frame_diffs(F, chunk=400):
    # mean absolute difference between consecutive frames, computed in chunks (uint8 input)
    out = [0.0]
    for i in range(1, len(F), chunk):
        a = F[i - 1:i + chunk - 1].astype(np.int16)
        b = F[i:i + chunk].astype(np.int16)
        n = min(len(a), len(b))
        out.extend(np.abs(b[:n] - a[:n]).mean((1, 2, 3)).tolist())
    return np.array(out, np.float32)


def lumas(F, chunk=400):
    w = np.array([0.2126, 0.7152, 0.0722], np.float32)
    return np.concatenate([(F[i:i + chunk].astype(np.float32) @ w).mean((1, 2)) for i in range(0, len(F), chunk)])


def kmeans(px, k, iters=14, seed=7):
    rng = np.random.default_rng(seed)
    c = px[rng.choice(len(px), k, replace=False)]
    for _ in range(iters):
        d = ((px[:, None, :] - c[None, :, :]) ** 2).sum(-1)
        lab = d.argmin(1)
        for j in range(k):
            m = px[lab == j]
            if len(m):
                c[j] = m.mean(0)
    counts = np.bincount(lab, minlength=k)
    order = counts.argsort()[::-1]
    return [("#%02x%02x%02x" % tuple(int(v) for v in c[i]), round(100 * counts[i] / len(px), 1)) for i in order]


def audio(path, sr=22050):
    raw = run(["ffmpeg", "-v", "error", *LIMIT, "-i", path, "-ac", "1", "-ar", str(sr), "-f", "f32le", "-"], binary=True)
    return np.frombuffer(raw, np.float32)


def stft_mag(x, n=2048, hop=512):
    win = np.hanning(n).astype(np.float32)
    frames_ = 1 + max(0, (len(x) - n) // hop)
    out = np.empty((frames_, n // 2 + 1), np.float32)
    for i in range(frames_):
        out[i] = np.abs(np.fft.rfft(x[i * hop:i * hop + n] * win))
    return out


KRUMHANSL_MAJ = np.array([6.35, 2.23, 3.48, 2.33, 4.38, 4.09, 2.52, 5.19, 2.39, 3.66, 2.29, 2.88])
KRUMHANSL_MIN = np.array([6.33, 2.68, 3.52, 5.38, 2.60, 3.53, 2.54, 4.75, 3.98, 2.69, 3.34, 3.17])
NOTES = ["C", "C#", "D", "D#", "E", "F", "F#", "G", "G#", "A", "A#", "B"]


def tonal(x, sr):
    N = 32768 if sr >= 32000 else 16384
    hop = N // 4
    win = np.hanning(N).astype(np.float32)
    f = np.fft.rfftfreq(N, 1 / sr)
    k0, k1 = int(np.searchsorted(f, 55)), int(np.searchsorted(f, 2000))
    lo, hi = np.zeros(12), np.zeros(12)
    for s0 in range(0, max(1, len(x) - N), hop):
        seg = x[s0:s0 + N]
        if len(seg) < N:
            break
        mag = np.abs(np.fft.rfft(seg * win))
        m = mag[k0:k1]
        pk = np.nonzero((m[1:-1] > m[:-2]) & (m[1:-1] >= m[2:]) & (m[1:-1] > np.median(m) * 6))[0] + 1 + k0
        if not len(pk):
            continue
        pc = (np.round(12 * np.log2(f[pk] / 440)) + 69).astype(int) % 12
        pw = mag[pk] ** 2
        bass = f[pk] < 300
        np.add.at(lo, pc[bass], pw[bass])
        np.add.at(hi, pc[~bass], pw[~bass])
    return lo / (lo.max() + 1e-12), hi / (hi.max() + 1e-12)


def analyze_audio(x, sr, duration, music=None):
    res = {}
    hop_s = 0.25
    hop = int(sr * hop_s)
    trace = []
    for i in range(0, len(x), hop):
        seg = x[i:i + hop]
        if len(seg) == 0:
            break
        trace.append(round(20 * math.log10(float(np.sqrt((seg ** 2).mean())) + 1e-9), 1))
    res["loudness_trace_dbfs_per_0.25s"] = trace
    n, h = 2048, 512
    M = stft_mag(x, n, h)
    freqs = np.fft.rfftfreq(n, 1 / sr)
    t_of = lambda i: i * h / sr
    bands = {"sub<80": (0, 80), "low80-250": (80, 250), "mid250-1k": (250, 1000), "himid1-4k": (1000, 4000), "hi4k+": (4000, sr / 2)}
    P = M ** 2
    be = {k: 10 * np.log10(P[:, (freqs >= a) & (freqs < b)].sum(1) + 1e-12) for k, (a, b) in bands.items()}
    # onset strength: positive log-magnitude flux
    L = np.log1p(M)
    flux = np.maximum(L[1:] - L[:-1], 0).sum(1)
    flux = np.concatenate([[0], flux])
    # adaptive peak picking
    onsets = []
    w = 15
    for i in range(3, len(flux) - 3):
        lo, hi = max(0, i - w), min(len(flux), i + w)
        med = np.median(flux[lo:hi])
        if flux[i] > med * 1.6 + flux.mean() * 0.3 and flux[i] == flux[max(0, i - 3):i + 4].max():
            onsets.append(round(t_of(i), 3))
    res["onsets_s"] = onsets
    # tempo via autocorrelation over 60-200 BPM (restricted to the music range if given — SFX,
    # silences and explosions elsewhere pull the estimate off)
    if music:
        a_, b_ = int(music[0] * sr / h), int(music[1] * sr / h)
        env = flux[a_:b_] - flux[a_:b_].mean()
    else:
        env = flux - flux.mean()
    ac = np.correlate(env, env, mode="full")[len(env) - 1:]
    fr = sr / h
    lags = np.arange(len(ac))
    bpm_of = lambda lag: 60 * fr / lag
    lo_lag, hi_lag = int(fr * 60 / 200), int(fr * 60 / 60)
    cand = sorted(((ac[l], l) for l in range(max(1, lo_lag), min(hi_lag, len(ac) - 1))), reverse=True)[:8]
    tempos = []
    for v, l in cand:
        # parabolic refinement
        a_, b_, c_ = ac[l - 1], ac[l], ac[l + 1]
        off = 0.5 * (a_ - c_) / (a_ - 2 * b_ + c_ + 1e-12)
        bpm = round(float(bpm_of(l + off)), 1)
        if all(abs(bpm - t) > 3 for t in tempos):
            tempos.append(bpm)
    res["tempo_candidates_bpm"] = tempos[:4]
    if tempos:
        beat = 60 / tempos[0]
        res["frames_per_beat_at_24fps"] = round(24 * beat, 2)
    # tonal center: high-resolution FFT, spectral PEAKS only (rejects noise/SFX), power-weighted,
    # split into bass (<300 Hz, usually the most reliable root) and upper register.
    xs = x[int(music[0] * sr):int(music[1] * sr)] if music else x
    lo, hi = tonal(xs, sr)
    chroma = 0.6 * lo + 0.4 * hi
    res["bass_pitch_classes"] = {NOTES[i]: round(float(lo[i]), 2) for i in range(12)}
    res["bass_tonal_center"] = NOTES[int(np.argmax(lo))]
    res["chroma"] = {NOTES[i]: round(float(chroma[i]), 2) for i in range(12)}
    best = []
    for i in range(12):
        for mode, prof in (("major", KRUMHANSL_MAJ), ("minor", KRUMHANSL_MIN)):
            r = np.corrcoef(chroma, np.roll(prof, i))[0, 1]
            best.append((r, f"{NOTES[i]} {mode}"))
    best.sort(reverse=True)
    res["key_candidates"] = [(k, round(float(r), 3)) for r, k in best[:3]]
    # silence gaps (< -35 dBFS for >= 0.2 s) using a 0.05 s grid
    g = int(sr * 0.05)
    rms = np.array([20 * np.log10(np.sqrt((x[i:i + g] ** 2).mean()) + 1e-9) for i in range(0, len(x) - g, g)])
    gaps, start = [], None
    for i, v in enumerate(rms):
        if v < -35 and start is None:
            start = i
        if (v >= -35 or i == len(rms) - 1) and start is not None:
            if (i - start) * 0.05 >= 0.2:
                gaps.append([round(start * 0.05, 2), round(i * 0.05, 2)])
            start = None
    res["silent_gaps_s"] = gaps
    # sub accents: peaks of sub-band energy well above its median
    sub = be["sub<80"]
    thr = np.median(sub) + 8
    acc = [round(t_of(i), 2) for i in range(2, len(sub) - 2) if sub[i] > thr and sub[i] == sub[i - 2:i + 3].max()]
    res["sub_bass_accents_s"] = acc[:60]
    res["band_mean_db"] = {k: round(float(v.mean()), 1) for k, v in be.items()}
    loud_idx = int(np.argmax(trace)) if trace else 0
    res["loudest_moment_s"] = round(loud_idx * hop_s, 2)
    return res


def contact_sheet(path, times, out_png, cols=5, w=384):
    tmpdir = out_png + ".frames"
    os.makedirs(tmpdir, exist_ok=True)
    files = []
    for i, t in enumerate(times):
        f = os.path.join(tmpdir, f"f{i:04d}.png")
        run(["ffmpeg", "-v", "error", "-y", "-ss", f"{t:.3f}", "-i", path, "-frames:v", "1", "-vf", f"scale={w}:-2", f])
        files.append(f)
    if not files:
        return
    rows = math.ceil(len(files) / cols)
    run(["ffmpeg", "-v", "error", "-y", "-i", os.path.join(tmpdir, "f%04d.png"), "-frames:v", "1",
         "-vf", f"tile={cols}x{rows}:padding=4:color=white", out_png])
    for f in files:
        os.remove(f)
    os.rmdir(tmpdir)


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("video")
    ap.add_argument("--out", default="ref-analysis")
    ap.add_argument("--max-fps", type=float, default=30)
    ap.add_argument("--k", type=int, default=10)
    ap.add_argument("--sheet-every", type=float, default=1.0)
    ap.add_argument("--cut-threshold", type=float, default=0, help="override cut threshold (mean abs diff 0-255)")
    ap.add_argument("--max-seconds", type=float, default=300, help="analyze only the first N seconds (memory)")
    ap.add_argument("--music-range", default=None, help="e.g. 0.4-10.4: restrict tempo/key analysis to the music section")
    a = ap.parse_args()
    os.makedirs(a.out, exist_ok=True)
    meta = probe(a.video)
    R = {"meta": meta}
    dur = meta["duration"]
    if dur > a.max_seconds:
        LIMIT.extend(["-t", str(a.max_seconds)])
        R["note"] = f"analyzed first {a.max_seconds}s of {dur:.1f}s"
        dur = a.max_seconds
    fps = min(meta["fps"] or 30, a.max_fps)

    # ---- cuts on a small fixed-rate decode
    F = frames(a.video, fps, 96, 54)
    diff = frame_diffs(F)
    luma = lumas(F)
    thr = a.cut_threshold or max(18.0, float(np.median(diff)) * 5)
    cuts = [0.0]
    for i in range(1, len(diff)):
        if diff[i] > thr and (i / fps - cuts[-1]) > 0.08:
            cuts.append(round(i / fps, 3))
    flashes = [round(i / fps, 3) for i in range(len(luma)) if luma[i] > 235]
    shots = []
    bounds = cuts + [dur]
    for s, e in zip(bounds[:-1], bounds[1:]):
        i0, i1 = int(s * fps), max(int(s * fps) + 1, int(e * fps))
        seg = F[i0:i1]
        mc = seg.reshape(-1, 3).mean(0) if len(seg) else np.zeros(3)
        motion = float(diff[i0 + 1:i1].mean()) if i1 - i0 > 1 else 0.0
        shots.append({"start": round(s, 3), "end": round(e, 3), "len": round(e - s, 3),
                      "mean_color": "#%02x%02x%02x" % tuple(int(v) for v in mc),
                      "mean_luma": round(float(luma[i0:i1].mean()) if i1 > i0 else 0, 1),
                      "motion": round(motion, 1)})
    R["cut_threshold"] = round(thr, 1)
    R["cuts_s"] = cuts[1:]
    R["flash_frames_s"] = flashes
    R["shots"] = shots
    lens = [s["len"] for s in shots]
    R["shot_stats"] = {"count": len(shots), "mean": round(float(np.mean(lens)), 3), "median": round(float(np.median(lens)), 3),
                       "longest": max(shots, key=lambda s: s["len"]) if shots else None}
    R["luma_per_second"] = [round(float(luma[int(i * fps):int((i + 1) * fps)].mean()), 1) for i in range(int(dur)) if int(i * fps) < len(luma)]

    # ---- holds at native cadence (drawing rate)
    try:
        N = native_frames(a.video, 64, 36)
        nfps = len(N) / dur if dur else 24
        nd = frame_diffs(N)[1:]
        for s in shots:
            i0, i1 = int(s["start"] * nfps), int(s["end"] * nfps)
            d = nd[i0:max(i0, i1 - 1)]
            if len(d) < 4:
                continue
            moving = d > 0.6
            # run lengths of 'same' frames between changes
            runs, r = [], 1
            for m in moving:
                if m:
                    runs.append(r); r = 1
                else:
                    r += 1
            if runs:
                vals, cnts = np.unique(runs, return_counts=True)
                s["hold_mode_frames"] = int(vals[cnts.argmax()])
                s["static_fraction"] = round(float((~moving).mean()), 2)
        R["native_fps_estimate"] = round(nfps, 2)
    except Exception as e:  # noqa
        R["holds_error"] = str(e)

    # ---- palette
    big = frames(a.video, max(0.5, min(fps, 24 / max(dur, 1))), 160, 90)
    px = big.reshape(-1, 3)[::7].astype(np.float32)
    R["palette"] = kmeans(px, a.k)

    # ---- audio
    if meta["audio"]:
        try:
            x = audio(a.video)
            mr = [float(v) for v in a.music_range.split("-")] if a.music_range else None
            R["audio"] = analyze_audio(x, 22050, dur, mr)
        except Exception as e:  # noqa
            R["audio_error"] = str(e)

    # ---- contact sheets
    mids = [(s["start"] + s["end"]) / 2 for s in shots]
    contact_sheet(a.video, mids, os.path.join(a.out, "sheet_shots.png"), cols=5)
    times = [i * a.sheet_every for i in range(int(dur / a.sheet_every) + 1)]
    for k in range(0, len(times), 25):
        contact_sheet(a.video, times[k:k + 25], os.path.join(a.out, f"sheet_timeline_{k // 25}.png"), cols=5)

    with open(os.path.join(a.out, "report.json"), "w") as f:
        json.dump(R, f, indent=1)
    write_md(R, os.path.join(a.out, "report.md"))
    print(open(os.path.join(a.out, "report.md")).read())


def write_md(R, path):
    m, L = R["meta"], []
    L.append(f"# Reference analysis\n\n- Duration {m['duration']:.2f}s · {m['width']}x{m['height']} · {m['fps'] and round(m['fps'], 3)} fps · audio: {m['audio']}")
    st = R["shot_stats"]
    L.append(f"- Shots: {st['count']} (mean {st['mean']}s, median {st['median']}s); longest {st['longest']['len']}s at {st['longest']['start']}s")
    L.append(f"- Cut threshold {R['cut_threshold']} · flash frames at {R['flash_frames_s'][:12]}")
    if "native_fps_estimate" in R:
        L.append(f"- Native cadence ≈ {R['native_fps_estimate']} fps (hold_mode_frames per shot below: 1 = on ones, 2 = on twos…)")
    L.append("\n## Shots\n| # | start | len | mean color | luma | motion | hold | static |\n|---|---|---|---|---|---|---|---|")
    for i, s in enumerate(R["shots"]):
        L.append(f"| {i} | {s['start']} | {s['len']} | {s['mean_color']} | {s['mean_luma']} | {s['motion']} | {s.get('hold_mode_frames', '')} | {s.get('static_fraction', '')} |")
    L.append("\n## Palette (k-means)\n" + ", ".join(f"{h} {p}%" for h, p in R["palette"]))
    au = R.get("audio")
    if au:
        L.append("\n## Audio")
        L.append(f"- Tempo candidates (BPM): {au['tempo_candidates_bpm']} → frames/beat @24fps {au.get('frames_per_beat_at_24fps')}")
        L.append(f"- Bass tonal center: {au['bass_tonal_center']} · key candidates: {au['key_candidates']}")
        L.append(f"- Pitch classes (bass): {au['bass_pitch_classes']}")
        L.append(f"- Pitch classes (combined): {au['chroma']}")
        L.append(f"- Loudest moment ≈ {au['loudest_moment_s']}s · silent gaps {au['silent_gaps_s']}")
        L.append(f"- Sub-bass accents (s): {au['sub_bass_accents_s'][:30]}")
        L.append(f"- Band means (dB): {au['band_mean_db']}")
        tr = au["loudness_trace_dbfs_per_0.25s"]
        L.append("- Loudness per 0.5s: " + " ".join(f"{i * 0.5:.1f}:{max(tr[i * 2:i * 2 + 2]):.0f}" for i in range(len(tr) // 2)))
        L.append(f"- Onsets (first 60): {au['onsets_s'][:60]}")
    L.append("\nContact sheets: sheet_shots.png (one per shot), sheet_timeline_*.png (every N s, 5x5).")
    open(path, "w").write("\n".join(L) + "\n")


if __name__ == "__main__":
    main()

```

---

# Upstream file: `skills/video-by-reference/scripts/browser_probe.js`

```javascript
// browser_probe.js — measure a reference video that only plays in a web page (e.g. YouTube).
// Paste the whole file into the built-in browser's javascript tool on the video page. It installs
// window.__vbr; then call its methods in later tool calls. Long jobs run in the background and
// store results on window.__vbr (tool calls time out after ~45 s), so poll their status.
// Navigation (even in-app route changes) wipes window — re-paste after navigating.
// Before pasting: pause the video right after navigating and check title/duration (autoplay can
// jump to another video within seconds). Frame scans need the browser pane VISIBLE (hidden tabs
// don't decode frames on seek); audio capture works hidden because it runs on the audio thread.
//
//   __vbr.meta()                               → {duration, w, h, title, ad, t}  ← CHECK the title/duration:
//                                                 YouTube can silently land on another video (autoplay/queue)
//   __vbr.stop()                               → abort any running scan/holds job
//   __vbr.guard()                              → pause at the end so autoplay can't switch videos
//   __vbr.scan({step: 1/30})                   → starts frame-difference scan; poll __vbr.scanStatus()
//   __vbr.cuts({thr: 18})                      → [[t, diff, luma], …] spikes = cuts / flashes
//   await __vbr.sheet([0, .5, 1, …])           → vertical stack overlay; __vbr.page(i) to scroll, screenshot each page
//   __vbr.closeSheet()
//   __vbr.holds([[a, b], …])                   → starts 60 Hz hold detection; poll __vbr.holdsResult
//   await __vbr.palette([t1, t2, …], 10)       → k-means hex palette with shares
//   await __vbr.captureAudio()                 → plays from 0 silently, captures PCM on the audio thread
//   __vbr.audioStatus()                        → {done, seconds}
//   __vbr.analyzeAudio({from, to})             → summary per 0.25 s, onsets, tempo, bass tonal center, key
//                                                 (pass the music section as from/to: SFX and silences skew tempo/key)
(() => {
  const V = () => document.querySelector('video');
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  const seek = t => new Promise(r => { const v = V(); const f = () => { v.removeEventListener('seeked', f); r(); }; v.addEventListener('seeked', f); v.currentTime = t; });
  if (window.__vbr) window.__vbr._stop = true; // abort jobs from a previous paste
  const S = window.__vbr = { scanRows: null, holdsResult: null, pcm: null, _stop: false };
  S.stop = () => { S._stop = true; V()?.pause(); return 'stopped'; };

  S.meta = () => { const v = V(); return { duration: v.duration, w: v.videoWidth, h: v.videoHeight, title: document.title, ad: !!document.querySelector('.ad-showing'), t: v.currentTime }; };
  S.guard = () => { const v = V(); v.loop = false; v.addEventListener('timeupdate', () => { if (v.currentTime > v.duration - 0.08) v.pause(); }); return 'guarded'; };

  // ---------- frame-difference scan (cuts, flashes, motion)
  S.scan = ({ step = 1 / 30, w = 96, h = 54, maxSeconds = 600 } = {}) => {
    S.scanRows = []; S._scanDone = false; S._stop = false;
    if (V().duration > maxSeconds) return `refusing: duration ${V().duration}s > maxSeconds ${maxSeconds} — wrong video? (pass maxSeconds to override)`;
    (async () => {
      const v = V(); v.pause(); v.muted = true;
      const c = document.createElement('canvas'); c.width = w; c.height = h;
      const x = c.getContext('2d', { willReadFrequently: true });
      let prev = null;
      for (let t = 0; t < v.duration - 0.02 && !S._stop; t += step) {
        await seek(t);
        x.drawImage(v, 0, 0, w, h);
        const d = x.getImageData(0, 0, w, h).data;
        let sl = 0, diff = 0, sr = 0, sg = 0, sb = 0;
        for (let i = 0; i < d.length; i += 4) {
          sr += d[i]; sg += d[i + 1]; sb += d[i + 2]; sl += 0.2126 * d[i] + 0.7152 * d[i + 1] + 0.0722 * d[i + 2];
          if (prev) diff += Math.abs(d[i] - prev[i]) + Math.abs(d[i + 1] - prev[i + 1]) + Math.abs(d[i + 2] - prev[i + 2]);
        }
        const n = w * h;
        S.scanRows.push({ t: +t.toFixed(3), L: Math.round(sl / n), D: prev ? +(diff / n / 3).toFixed(1) : 0, rgb: [sr / n | 0, sg / n | 0, sb / n | 0] });
        prev = d;
        // A hidden tab doesn't decode frames on seek: every capture is the same image.
        if (S.scanRows.length === 45 && S.scanRows.every(r => r.D === 0)) {
          S.scanError = `frames are not updating (document.hidden=${document.hidden}). Make the browser pane visible (Cmd/Ctrl+Shift+B) and re-run, or use the local-file route.`;
          break;
        }
      }
      S._scanDone = true;
    })();
    return 'scanning';
  };
  S.scanStatus = () => ({ done: !!S._scanDone, n: S.scanRows?.length || 0, error: S.scanError || null });
  S.cuts = ({ thr = 18 } = {}) => (S.scanRows || []).filter(r => r.D > thr).map(r => [r.t, r.D, r.L]);

  // ---------- contact-sheet overlay (stack vertically for a narrow pane)
  S.sheet = async (times, { cols = 1, cw = 313 } = {}) => {
    const v = V(); v.pause();
    S.closeSheet();
    const ov = document.createElement('div'); ov.id = '__vbr_ov';
    ov.style.cssText = `position:fixed;inset:0;z-index:2147483647;background:#111;display:grid;gap:0;align-content:start;grid-template-columns:repeat(${cols},${cw}px);overflow:auto`;
    document.body.appendChild(ov);
    for (const t of times) {
      await seek(t);
      const wrap = document.createElement('div'); wrap.style.position = 'relative';
      const c = document.createElement('canvas'); c.width = cw; c.height = Math.round(cw * 9 / 16);
      c.style.display = 'block'; c.style.borderBottom = '1px solid #444';
      c.getContext('2d').drawImage(v, 0, 0, c.width, c.height);
      const l = document.createElement('span'); l.textContent = t.toFixed(2);
      l.style.cssText = 'position:absolute;left:2px;top:2px;background:#000c;color:#ff0;font:bold 11px monospace;padding:1px 3px';
      wrap.append(c, l); ov.appendChild(wrap);
    }
    return { n: times.length, pageHeight: ov.clientHeight, cellHeight: Math.round(cw * 9 / 16) + 1 };
  };
  S.page = i => { const ov = document.getElementById('__vbr_ov'); ov.scrollTop = i * ov.clientHeight; return ov.scrollTop; };
  S.closeSheet = () => document.getElementById('__vbr_ov')?.remove();

  // ---------- holds: sample at 60 Hz; identical consecutive samples = held drawings
  S.holds = ranges => {
    S.holdsResult = null;
    (async () => {
      const v = V(); v.pause(); v.muted = true;
      const W = 128, H = 72, c = document.createElement('canvas'); c.width = W; c.height = H;
      const x = c.getContext('2d', { willReadFrequently: true });
      const res = {};
      for (const [a, b] of ranges) {
        let prev = null; const ds = [];
        for (let t = a; t < b && !S._stop; t += 1 / 60) {
          await seek(t); x.drawImage(v, 0, 0, W, H);
          const d = x.getImageData(0, 0, W, H).data;
          if (prev) { let s = 0; for (let i = 0; i < d.length; i += 4) s += Math.abs(d[i] - prev[i]) + Math.abs(d[i + 1] - prev[i + 1]); ds.push(+(s / (W * H)).toFixed(1)); }
          prev = d;
        }
        res[`${a}-${b}`] = ds.join(' ');
      }
      S.holdsResult = res;
    })();
    return 'sampling (read: runs of ~0 between changes; changes every 2 samples = 30 fps on 1s; every 5 ≈ 24 fps on 2s)';
  };

  // ---------- palette (k-means)
  S.palette = async (times, K = 10) => {
    const v = V(); v.pause();
    const W = 160, H = 90, c = document.createElement('canvas'); c.width = W; c.height = H;
    const x = c.getContext('2d', { willReadFrequently: true });
    const px = [];
    for (const t of times) { await seek(t); x.drawImage(v, 0, 0, W, H); const d = x.getImageData(0, 0, W, H).data; for (let i = 0; i < d.length; i += 8) px.push([d[i], d[i + 1], d[i + 2]]); }
    let cen = []; for (let k = 0; k < K; k++) cen.push(px[Math.floor(k * px.length / K + 37) % px.length]);
    for (let it = 0; it < 15; it++) {
      const s = cen.map(() => [0, 0, 0, 0]);
      for (const p of px) { let bi = 0, bd = 1e9; cen.forEach((c2, i) => { const dd = (p[0] - c2[0]) ** 2 + (p[1] - c2[1]) ** 2 + (p[2] - c2[2]) ** 2; if (dd < bd) { bd = dd; bi = i; } }); const q = s[bi]; q[0] += p[0]; q[1] += p[1]; q[2] += p[2]; q[3]++; }
      cen = s.map((q, i) => (q[3] ? [q[0] / q[3], q[1] / q[3], q[2] / q[3], q[3]] : cen[i]));
    }
    const hex = c2 => '#' + c2.slice(0, 3).map(n => Math.round(n).toString(16).padStart(2, '0')).join('');
    return cen.sort((a, b) => (b[3] || 0) - (a[3] || 0)).map(c2 => `${hex(c2)} ${((c2[3] || 0) / px.length * 100).toFixed(1)}%`);
  };

  // ---------- audio capture on the audio thread (immune to background-tab throttling)
  S.captureAudio = async () => {
    const v = V(); v.pause(); v.loop = false;
    const ctx = S._ac || (S._ac = new AudioContext());
    if (!S._src) S._src = ctx.createMediaElementSource(v);
    const sp = ctx.createScriptProcessor(4096, 2, 1), g = ctx.createGain(); g.gain.value = 0;
    S.pcm = { chunks: [], done: false, sr: ctx.sampleRate };
    sp.onaudioprocess = e => {
      if (v.paused || S.pcm.done) return;
      const L = e.inputBuffer.getChannelData(0), R = e.inputBuffer.getChannelData(1);
      const m = new Float32Array(L.length); for (let i = 0; i < L.length; i++) m[i] = (L[i] + R[i]) / 2;
      S.pcm.chunks.push(m);
    };
    S._src.disconnect(); S._src.connect(sp); sp.connect(g); g.connect(ctx.destination);
    await ctx.resume();
    v.muted = false; v.volume = 1;
    v.addEventListener('timeupdate', () => { if (v.currentTime > v.duration - 0.08) { S.pcm.done = true; v.pause(); } });
    v.addEventListener('ended', () => { S.pcm.done = true; }, { once: true });
    await seek(0);
    await v.play();
    return `capturing ${v.duration.toFixed(1)}s in real time; poll __vbr.audioStatus()`;
  };
  S.audioStatus = () => ({ done: !!S.pcm?.done, seconds: S.pcm ? +(S.pcm.chunks.length * 4096 / S.pcm.sr).toFixed(1) : 0 });

  function fft(re, im) {
    const n = re.length;
    for (let i = 1, j = 0; i < n; i++) { let b = n >> 1; for (; j & b; b >>= 1) j ^= b; j ^= b; if (i < j) { [re[i], re[j]] = [re[j], re[i]]; [im[i], im[j]] = [im[j], im[i]]; } }
    for (let l = 2; l <= n; l <<= 1) {
      const a = -2 * Math.PI / l, wr = Math.cos(a), wi = Math.sin(a);
      for (let i = 0; i < n; i += l) {
        let cr = 1, ci = 0;
        for (let k = 0; k < l / 2; k++) {
          const ur = re[i + k], ui = im[i + k];
          const vr = re[i + k + l / 2] * cr - im[i + k + l / 2] * ci, vi = re[i + k + l / 2] * ci + im[i + k + l / 2] * cr;
          re[i + k] = ur + vr; im[i + k] = ui + vi; re[i + k + l / 2] = ur - vr; im[i + k + l / 2] = ui - vi;
          const t = cr * wr - ci * wi; ci = cr * wi + ci * wr; cr = t;
        }
      }
    }
  }
  function spectra(x, sr, N, H) {
    const win = new Float32Array(N).map((_, i) => 0.5 - 0.5 * Math.cos(2 * Math.PI * i / N));
    const out = [];
    for (let s = 0; s + N <= x.length; s += H) {
      const re = new Float32Array(N), im = new Float32Array(N);
      for (let i = 0; i < N; i++) re[i] = x[s + i] * win[i];
      fft(re, im);
      const mag = new Float32Array(N / 2);
      for (let k = 1; k < N / 2; k++) mag[k] = Math.hypot(re[k], im[k]);
      out.push({ t: s / sr, mag });
    }
    return out;
  }
  const NOTES = ['C', 'C#', 'D', 'D#', 'E', 'F', 'F#', 'G', 'G#', 'A', 'A#', 'B'];
  const MAJ = [6.35, 2.23, 3.48, 2.33, 4.38, 4.09, 2.52, 5.19, 2.39, 3.66, 2.29, 2.88], MIN = [6.33, 2.68, 3.52, 5.38, 2.6, 3.53, 2.54, 4.75, 3.98, 2.69, 3.34, 3.17];
  const corr = (a, b) => { const ma = a.reduce((s, v) => s + v) / 12, mb = b.reduce((s, v) => s + v) / 12; let n = 0, da = 0, db = 0; for (let i = 0; i < 12; i++) { n += (a[i] - ma) * (b[i] - mb); da += (a[i] - ma) ** 2; db += (b[i] - mb) ** 2; } return n / Math.sqrt(da * db); };

  S.analyzeAudio = ({ from = 0, to = Infinity } = {}) => {
    const P = S.pcm; if (!P?.chunks.length) return 'no audio captured';
    const x = new Float32Array(P.chunks.length * 4096); P.chunks.forEach((c, i) => x.set(c, i * 4096));
    const sr = P.sr, N = 2048, H = Math.round(sr * 0.01), bin = sr / N;
    const inRange = t => t >= from && t < to;
    const F = spectra(x, sr, N, H);
    let prev = null;
    const rows = F.map(({ t, mag }) => {
      let tot = 0, cen = 0, flux = 0; const b = [0, 0, 0, 0, 0];
      for (let k = 1; k < N / 2; k++) {
        const m = mag[k], f = k * bin, p = m * m; tot += m; cen += m * f;
        if (f < 80) b[0] += p; else if (f < 250) b[1] += p; else if (f < 1000) b[2] += p; else if (f < 4000) b[3] += p; else b[4] += p;
        if (prev) { const d = Math.log1p(m) - Math.log1p(prev[k]); if (d > 0) flux += d; }
      }
      prev = mag;
      return { t, cen: cen / (tot || 1), b: b.map(v => 10 * Math.log10(v + 1e-12)), flux };
    });
    // RMS per 0.25 s
    const hop = Math.round(sr * 0.25), trace = [];
    for (let i = 0; i < x.length; i += hop) { let e = 0, n = 0; for (let j = i; j < Math.min(x.length, i + hop); j++) { e += x[j] * x[j]; n++; } trace.push(+(10 * Math.log10(e / n + 1e-12)).toFixed(0)); }
    // onsets (adaptive peak picking on flux)
    const fl = rows.map(r => r.flux), onsets = [];
    for (let i = 3; i < fl.length - 3; i++) {
      const loc = fl.slice(Math.max(0, i - 30), i + 30).sort((a, b) => a - b), med = loc[loc.length >> 1];
      if (fl[i] > med * 1.6 + 15 && fl[i] >= Math.max(...fl.slice(i - 3, i + 4))) onsets.push(+rows[i].t.toFixed(2));
    }
    // tempo: autocorrelation of flux over 60-200 BPM, inside the music range
    const flr = fl.filter((_, i) => inRange(rows[i].t));
    const fr = 1 / 0.01, m = flr.reduce((a, b) => a + b) / flr.length, z = flr.map(v => v - m), ac = [];
    for (let lag = Math.floor(fr * 60 / 200); lag <= Math.ceil(fr * 60 / 60); lag++) { let s = 0; for (let i = 0; i + lag < z.length; i++) s += z[i] * z[i + lag]; ac.push([lag, s]); }
    ac.sort((a, b) => b[1] - a[1]);
    const tempos = []; for (const [lag] of ac) { const bpm = +(60 * fr / lag).toFixed(1); if (tempos.every(t => Math.abs(t - bpm) > 3)) tempos.push(bpm); if (tempos.length === 4) break; }
    // tonal center: ~1.5 Hz bins (32k FFT), spectral peaks only, power-weighted; bass (<300 Hz) is
    // the most reliable root. (Short FFTs misplace low notes by a semitone.)
    const xs = x.subarray(Math.floor(from * sr), Math.min(x.length, Math.floor((to === Infinity ? x.length / sr : to) * sr)));
    const NN = 32768, cb = sr / NN, lo = new Array(12).fill(0), hi = new Array(12).fill(0);
    for (const { mag } of spectra(xs, sr, NN, NN / 4)) {
      const k0 = Math.floor(55 / cb), k1 = Math.floor(2000 / cb);
      const sorted = Array.from(mag.subarray(k0, k1)).sort((a, b) => a - b), med = sorted[sorted.length >> 1];
      for (let k = k0; k < k1; k++) {
        const v = mag[k]; if (!(v > mag[k - 1] && v >= mag[k + 1] && v > med * 6)) continue;
        const f = k * cb, pc = ((Math.round(12 * Math.log2(f / 440)) + 69) % 12 + 12) % 12;
        (f < 300 ? lo : hi)[pc] += v * v;
      }
    }
    const nrm = a => { const mx = Math.max(...a) || 1; return a.map(v => v / mx); };
    const lon = nrm(lo), hin = nrm(hi), chroma = lon.map((v, i) => 0.6 * v + 0.4 * hin[i]);
    const keys = [];
    for (let i = 0; i < 12; i++) for (const [mode, prof] of [['major', MAJ], ['minor', MIN]]) keys.push([corr(chroma, prof.map((_, j) => prof[(j - i + 12) % 12])), `${NOTES[i]} ${mode}`]);
    keys.sort((a, b) => b[0] - a[0]);
    // per-0.25 s band summary (sub, low, mid, hi-mid, hi) + centroid
    const sum = [];
    for (let t = 0; t < x.length / sr; t += 0.25) {
      const fs = rows.filter(r => r.t >= t && r.t < t + 0.25); if (!fs.length) continue;
      const avg = k => fs.reduce((a, r) => a + r.b[k], 0) / fs.length;
      sum.push(`${t.toFixed(2)} c${Math.round(fs.reduce((a, r) => a + r.cen, 0) / fs.length)} [${[0, 1, 2, 3, 4].map(k => Math.round(avg(k))).join(' ')}]`);
    }
    return {
      seconds: +(x.length / sr).toFixed(2),
      tempo: tempos, bassCenter: NOTES[lon.indexOf(1)], keys: keys.slice(0, 3).map(([r, k]) => `${k} ${r.toFixed(2)}`),
      bassPitchClasses: NOTES.map((n, i) => `${n}:${lon[i].toFixed(2)}`).join(' '),
      onsets, rmsPer025: trace.join(' '),
      bandsPer025: 'time c<centroid Hz> [sub<80 low mid hi-mid hi] dB:\n' + sum.join('\n'),
    };
  };
  return 'installed window.__vbr';
})();

```

---

# Upstream file: `skills/video-by-reference/scripts/review.py`

```python
#!/usr/bin/env python3
"""QA a rendered film: contact sheets you can "watch", plus an audio report you can read.

Usage:
  python3 review.py <film.mp4> [--out DIR] [--fps 1] [--cols 5] [--rows 5] [--cues cues.json]

Writes into DIR (default: <film dir>/review):
  sheet_00.png …     frames at --fps, tiled cols×rows (row-major, left→right, top→bottom);
                     each sheet covers cols*rows/fps seconds — sheet k starts at k*cols*rows/fps s
  spectrogram.png    log-frequency spectrogram of the soundtrack
  report.md          specs, loudness (integrated LUFS, true peak), RMS trace per 0.5 s,
                     silent stretches, and warnings

Optional --cues: a JSON object {"name": seconds, …}. The template's renderer writes out/cues.json
from src/timeline.js automatically. The trace is annotated so you can check that hits and drops
land where the cue sheet says.
"""
import argparse, json, math, os, re, subprocess, sys


def run(cmd, binary=False, check=True):
    p = subprocess.run(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE)
    if check and p.returncode != 0:
        raise RuntimeError(f"{cmd[0]} failed: {p.stderr.decode(errors='ignore')[-600:]}")
    return p if binary else (p.stdout.decode(errors="ignore"), p.stderr.decode(errors="ignore"))


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("film")
    ap.add_argument("--out", default=None)
    ap.add_argument("--fps", type=float, default=1.0)
    ap.add_argument("--cols", type=int, default=5)
    ap.add_argument("--rows", type=int, default=5)
    ap.add_argument("--width", type=int, default=400)
    ap.add_argument("--cues", default=None)
    a = ap.parse_args()
    out = a.out or os.path.join(os.path.dirname(os.path.abspath(a.film)), "review")
    os.makedirs(out, exist_ok=True)
    warn, L = [], []

    meta = json.loads(run(["ffprobe", "-v", "error", "-show_format", "-show_streams", "-of", "json", a.film])[0])
    v = next((s for s in meta["streams"] if s["codec_type"] == "video"), {})
    au = next((s for s in meta["streams"] if s["codec_type"] == "audio"), None)
    dur = float(meta["format"]["duration"])
    size_mb = int(meta["format"]["size"]) / 1e6
    L.append(f"# Review: {os.path.basename(a.film)}\n")
    L.append(f"- {dur:.2f}s · {v.get('width')}x{v.get('height')} · {v.get('r_frame_rate')} fps · {v.get('codec_name')}/{v.get('pix_fmt')}"
             f" · audio {au and au.get('codec_name')} {au and au.get('sample_rate')} Hz · {size_mb:.1f} MB")
    if size_mb > 30:
        L.append(f"- Note: {size_mb:.0f} MB exceeds typical 25–30 MB upload limits; offer a compressed copy if the user needs to share it.")

    # ---------- contact sheets
    for f in os.listdir(out):
        if f.startswith("sheet_") and f.endswith(".png"):
            os.remove(os.path.join(out, f))
    per = a.cols * a.rows
    run(["ffmpeg", "-v", "error", "-y", "-i", a.film, "-vf",
         f"fps={a.fps},scale={a.width}:-2,tile={a.cols}x{a.rows}:padding=4:color=white",
         "-start_number", "0", os.path.join(out, "sheet_%02d.png")])
    sheets = sorted(f for f in os.listdir(out) if f.startswith("sheet_"))
    L.append(f"- Contact sheets: {len(sheets)} × {per} frames at {a.fps} fps (sheet k starts at {per / a.fps:.0f}·k s)")

    if not au:
        warn.append("no audio stream")
    else:
        # ---------- loudness (EBU R128) + true peak
        _, err = run(["ffmpeg", "-hide_banner", "-nostats", "-i", a.film, "-map", "0:a", "-af", "ebur128=peak=true", "-f", "null", "-"])
        summ = err[err.rfind("Summary:"):]
        I = re.search(r"I:\s+(-?[\d.]+) LUFS", summ)
        LRA = re.search(r"LRA:\s+(-?[\d.]+) LU", summ)
        TP = re.search(r"Peak:\s+(-?[\d.]+) dBFS", summ)
        I, LRA, TP = (float(x.group(1)) if x else None for x in (I, LRA, TP))
        L.append(f"- Loudness: integrated {I} LUFS · range {LRA} LU · true peak {TP} dBTP")
        if I is not None and not (-17.5 <= I <= -12.5):
            warn.append(f"integrated loudness {I} LUFS outside -17.5…-12.5")
        if TP is not None and TP > -1.0:
            warn.append(f"true peak {TP} dBTP above -1.0 (add/raise a limiter)")
        # ---------- RMS trace
        raw = run(["ffmpeg", "-v", "error", "-i", a.film, "-ac", "1", "-ar", "16000", "-f", "s16le", "-"], binary=True).stdout
        import array
        x = array.array("h", raw)
        hop = 8000
        trace = []
        for i in range(0, len(x), hop):
            seg = x[i:i + hop:4]
            if not seg:
                break
            trace.append(20 * math.log10(math.sqrt(sum(s * s for s in seg) / len(seg)) / 32768 + 1e-9))
        cues = {}
        if a.cues:
            raw = json.load(open(a.cues))
            # flatten list-valued cues (e.g. "shake": [18.5, 19, 19.5]) into shake0, shake1, ...
            for k, v in raw.items():
                if isinstance(v, (int, float)): cues[k] = v
                elif isinstance(v, list): cues.update({f"{k}{i}": x for i, x in enumerate(v) if isinstance(x, (int, float))})
        L.append("\n## RMS per 0.5 s (dBFS)")
        line = []
        for i, db in enumerate(trace):
            t = i * 0.5
            tag = "".join(f" ←{k}" for k, c in cues.items() if t <= c < t + 0.5)
            line.append(f"{t:6.1f}: {db:6.1f} {'#' * max(0, int((db + 60) / 2))}{tag}")
        L.extend(line)
        # silent stretches and suspicious flatlines
        quiet = [i for i, db in enumerate(trace) if db < -38]
        runs, start = [], None
        for i in range(len(trace) + 1):
            q = i < len(trace) and trace[i] < -38
            if q and start is None:
                start = i
            if not q and start is not None:
                runs.append((start * 0.5, i * 0.5)); start = None
        L.append("\n## Quiet stretches (< -38 dBFS)\n" + (", ".join(f"{a_:.1f}–{b_:.1f}s" for a_, b_ in runs) or "none"))
        dead = [r for r in runs if r[1] - r[0] >= 2.0 and min(trace[int(r[0] * 2):int(r[1] * 2)]) < -80]
        if dead:
            warn.append(f"digital silence ≥2 s at {dead} (missing room tone or a broken bus?)")
        flat = sum(1 for i in range(1, len(trace)) if abs(trace[i] - trace[i - 1]) < 0.3) / max(1, len(trace) - 1)
        if flat > 0.6:
            warn.append("loudness trace is very flat — the mix may lack dynamics/drop-outs")
        # ---------- spectrogram
        run(["ffmpeg", "-v", "error", "-y", "-i", a.film, "-lavfi", "showspectrumpic=s=1600x420:legend=1:scale=log:fscale=log:color=intensity",
             os.path.join(out, "spectrogram.png")])
        L.append("\nSpectrogram: spectrogram.png (look for constant low rumble, stuck tones, missing highs)")

    L.insert(2, "\n## Warnings\n" + ("\n".join(f"- {w}" for w in warn) if warn else "- none") + "\n")
    with open(os.path.join(out, "report.md"), "w") as f:
        f.write("\n".join(L) + "\n")
    print("\n".join(L[:12]))
    print(f"\n→ {out}/report.md, {len(sheets)} sheets, spectrogram.png")


if __name__ == "__main__":
    main()

```