# Kinetic (`@wildflowerjs/kinetic`)

Kinetic is a WildflowerJS extension, used in code as `wildflower.kinetic`. It
turns a WildflowerJS page into a video, where every value is a function of
time, previewed, checked and rendered in the browser. A scene has no
timeline to register. The renderer seeks, and the scene's computeds answer.

The same scenes run in two modes. In video mode the page is a video that
plays straight through and renders to an MP4. In interactive mode it is a
lesson that plays one step at a time, waits for the learner, and follows
their input.

Kinetic is HyperFrames-compatible, so the same page also renders through
[HyperFrames](https://github.com/heygen-com/hyperframes) with its runtime's
script tag added. HyperFrames is by HeyGen, and Kinetic is not affiliated
with HeyGen.

- A first video: https://kinetic.wildflowerjs.com/docs/first-video/
- Layers: https://kinetic.wildflowerjs.com/docs/layers/
- Reference: https://kinetic.wildflowerjs.com/docs/reference/
- Error codes: https://www.wildflowerjs.com/docs/error-codes/

## Use

Serve `dist/kinetic.wf.min.js` (or `dist/kinetic.wf.js`, the development
build) and load it after the framework, before the page's own scripts. On
npm the package is `@wildflowerjs/kinetic`. It is loaded with a script tag
and has no module build to `import`.

The package has three files in `dist/`, each as a development build and a
`.min.js` build:

- `kinetic.wf.js` is Kinetic itself, and every page loads it.
- `kinetic.tools.js` holds the passes of `check()` and `render.batch()`.
  Kinetic loads it when `check()` is given a pass or `render.batch()` is
  called, so serve both builds beside `kinetic.wf.js`. The page needs no
  script tag for it.
- `kinetic.25d.js` draws solid layers, which are lit 3D shapes drawn as SVG
  paths. A page with a solid layer loads it in its own script tag after
  `kinetic.wf.js`.

```html
<script defer src="/js/wildflower.lite.min.js"></script>
<script defer src="/js/kinetic.wf.min.js"></script>
<script defer src="/js/scenes.js"></script>
```

Kinetic settles readiness after `DOMContentLoaded`, when every deferred and
module script has registered its scenes. A second copy of the file does
nothing, and development builds say so (KN-102). Loaded before the
framework, Kinetic installs nothing and prints KN-105.

## A video

The composition is an element with `data-composition-id`, and each scene is
a component inside it, timed by the clip attributes HyperFrames reads.

```html
<div data-composition-id="main" data-start="0" data-duration="6" data-fps="30" data-width="1920" data-height="1080">
  <div class="card" data-component="title" data-start="1" data-duration="3">
    <h1>Launch</h1>
  </div>
</div>
```

The page's CSS sets the video's background, text color, and font, and
centers the title in the frame.

```css
[data-composition-id] { position: relative; overflow: hidden; background: #efe8db; color: #26282d; font-family: system-ui, sans-serif; }
.card { position: absolute; inset: 0; display: grid; place-items: center; }
.card h1 { margin: 0; font-size: 200px; }
```

`layers.scene()` gives the scene its layers, a list that says what each
element does over the clip's seconds. Here the heading rises 40 px on a
spring and fades in and out.

```js
wildflower.kinetic.layers.scene('title', {
  layers: [{
    id: 'heading', kind: 'html', src: 'h1',
    place: { translate: [0, { at: [0, 0.6], to: [40, 0], ease: 'spring' }] },
    look: { opacity: { at: [0, 0.5, 2.5, 3], to: [0, 1, 1, 0] } }
  }]
});
```

There are nine kinds of layer: HTML, SVG, text, Lottie animations, groups
of layers, a camera, solid shapes, nulls, and paths. Each kind and every
key is at https://kinetic.wildflowerjs.com/docs/layers/.

Open the page with `?preview` on the URL and a preview bar appears: play,
scrub, step a frame, check and render. The same render from code:

```js
const report = await wildflower.kinetic.check({ samples: 30 });   // { ok: true, frames: 180, ... }
const { blob, frames, ms } = await wildflower.kinetic.render();   // an MP4, with its sound
```

### A scene in code

A picture no layer can describe is written as a scene in code: `scene()`
with `keyframes`, `computed`, and `seek(local)`. To write the title this
way, replace the `<h1>` line in the page above with the first snippet, and
the `layers.scene()` call with the second.

```html
<h1 data-bind-style="style">Launch</h1>
```

```js
wildflower.kinetic.scene('title', {
  keyframes: {
    style: {
      opacity:    { at: [0, 0.5, 2.5, 3], to: [0, 1, 1, 0] },
      translateY: { at: [0, 0.6], to: [40, 0], ease: 'spring' }
    }
  }
});
```

## Scenes and time

`scene(name, definition)` registers a component, so `name` is its
`data-component`. The definition is an ordinary component definition plus
`keyframes`, `edges`, `follow`, `inputs`, `waitFor` and `seek(local)`, and
the scene gets the computeds `time`, `local` (seconds since its clip's
`data-start`, held at 0 before the clip and at its duration after it, where
the scene is hidden and costs nothing), `clipFrame`, `progress`,
`remaining`, `enter`, `exit`, `presence` and `vars`.

The clock is the store `kinetic` (`time`, `frame`, `fps`, `duration`,
`playing`, `mode` and the step fields). HyperFrames drives it through
`hf-seek`, and without the runtime on the page Kinetic drives it from
`requestAnimationFrame` and hides each clip outside its window, so a scene
file previews in a plain tab as it renders. The controls are `seek()`,
`play()`, `play({ from, to })`, `pause()` and `config(options)`.

Clips are timed as HyperFrames times them: `data-start` in seconds or
relative to another clip (`"intro - 0.5"`), `data-duration` or `data-end`,
and `data-playback-start` on a nested composition. Kinetic also reads
`"voice.start"`, when the clip `voice` starts, which HyperFrames does not. Seeks land on whole
frames, so a moment such as an impact is tied to a frame with
`this.clipFrame`. `seek(local)` runs after every seek and before the frame's
bindings are written, and a promise it returns holds the capture.

## Motion

The motion helpers are pure functions on `wildflower.kinetic`, so the same
frame always gives the same value.

- Tracks and keyframes: `interpolate()`, `styleAt()`, `ease()` (the CSS names,
  GSAP's, and `'smooth'`, one curve through every key of a track), `spring()`
  and `settle()`, `ramp()`, `mix()`, with colors
  per channel or in OKLCh, and text values with numbers in them, SVG path
  data included.
- Time: `stagger()`, `sweep()` (a range selector over letters or rows),
  `posterize()`, `loop()` and `hold()`.
- Copies: `repeat()`, a repeater whose copies each take the transform of
  the one before again.
- Noise: `random()`, `noise()`, `noise2()`, `noise3()` and `wiggle()`.
- Camera: `camera()`, `depth()`, `shake()` and `focus()`, for a camera
  moving through layers of HTML, CSS and SVG.
- Motion blur in the preview: `smear()`.
- Paths: `matchPaths()`, which makes any paths morphable, and `shape()`.
- Many things as one: `distribute()` and `falloff()`.
- Text and data: `split()`, `typewriter()`, `scramble()`, `format()`,
  `ticks()`, `rank()`, `captions()`, `srt()` and `beat()`.

## Interactive mode

`config({ mode })` takes `'auto'`, `'interactive'` or `'video'`, and
`$kinetic.mode` holds the mode in force. A render, `check()`, the
HyperFrames runtime and the preview bar under `'auto'` are video mode, and a
plain page is interactive.

A step is a clip with an `id` and `data-step`, and steps chain with relative
starts. `wildflower.kinetic.step(id, { wait, until, entry, script })` gives a
step what markup cannot carry: where it holds, a store path that plays the
rest of the step and readies Next, values written on entry, and a
script that writes store paths on
every seek in video mode. `next()`, `back()`, `go(step)` and `play()` move
through the lesson, and Kinetic never moves to the next step by itself:
`canAdvance` follows the step's `until` path (true with none), and the step
holds on its last frame until the learner presses Next. One store field has two writers: a slider writes
`sine.angle` in interactive mode, the script writes it in video mode, and
the scene reads it either way. A scene's `follow` block eases values toward
store paths by a spring, the same in both modes.

The demo `www/demos/kinetic-sine/` is the running example.

## Clips, media and effects

Blur, grain, music, and a clip's fade each have more than one route in
Kinetic. The Which to use page
(https://kinetic.wildflowerjs.com/docs/which-to-use/) has a table for each,
with the route for each case and the default where there is one.

- Transitions: `data-clip-transition` on a clip that overlaps the one before
  makes the overlap a transition, and `data-clip-enter` and `data-clip-exit`
  give a clip an entrance or an exit. The kinds are `fade`, `push`, `cover`,
  `reveal`, `wipe`, `iris`, `clock`, `zoom`, `blur`, `flip`, `luma`,
  `halftone` and `dissolve`. `transition(kind, p)` gives the same styles for
  a layer inside a scene.
- Sound: an `<audio>` with `data-start` is an audio clip, played through Web
  Audio in the preview and mixed into the render. `data-tempo`,
  `data-downbeat`, `data-meter` and `data-markers` name the moments of a
  song, read by `timeOf()` and `tempo()`, and the Beat grid page
  (https://kinetic.wildflowerjs.com/docs/beat-grid/) finds them in the
  browser. `level()` and `spectrum()` read the mix.
- Footage: a `<video>` with `data-start` is a footage clip, sought to the
  frame for each seek. `data-remap` gives a footage or audio clip a speed
  ramp, its time as a track of file seconds, holds included.
- `lottie(animation)` and `animatedImage(src)` put a Lottie animation and an
  animated GIF, WebP or APNG on Kinetic's clock.
- `effect(canvas, { scene, source, kind })` draws halftone, stipple, splatter,
  dither or duotone with WebGL 2.
- `shade(canvas, { scene, kind, marks })` paints shading from marks (a band, a
  glow, a shape's edge, a fill, or the author's own painting) and draws it
  as stipple, splatter, halftone or dither, as light or grain, or in up to
  four printing inks as crachis (sprayed drops) or ink (smooth); `fps: n`
  gives the noise a new seed n times a second. `blur(element, { scene, radius,
  marks })` blurs what is under an element where the same marks paint.
- `text(canvas, { scene, font, lines })` draws lines of type from a variable
  font's outlines, each letter at its own weight, slant or any other baked
  axis; the outline
  baker (`bake/outlines.mjs`, and a page on the Kinetic site) makes the
  outlines from a font file.
- `scene: this`, given to any of those layers or to `lottie()` in a
  scene's own methods, puts the layer on that scene's local time and
  disposes it with the scene. Without it, a layer runs on composition time
  until its `dispose()`.
- Line boil: `boil(d)` for SVG path data and `effect()`'s `boil` kind for
  a canvas, an image or a video move edges by a little noise, each with a
  new seed `fps` times a second.
- A Trillium view whose canvas sits inside a scene is drawn once per seek.

## Readiness, check() and render()

Readiness waits for the scenes, the fonts, every `waitFor` query, the images
under the scenes, the audio and footage clips, the transition maps and the
Lottie animations and animated images. `await wildflower.kinetic.ready()` is
the same promise, and Kinetic sets `data-kinetic-ready` on the root when the
page may be shown. Kinetic's cloak, one rule in the page, hides the stage
until then:

```css
[data-composition-id]:not([data-kinetic-ready]) { visibility: hidden; }
```

It is named after WildflowerJS's `[data-cloak]`, which lifts when the
components initialize. Kinetic's cloak lifts later, when Kinetic is ready
(fonts, media decoded, effects drawn, the first seek landed), and hides with
`visibility`, keeping the layout Kinetic measures, where `[data-cloak]` uses
`display: none`. Kinetic gives the root its `data-width` and `data-height`
when the page's CSS sets no size, so the CSS need not repeat them.

`check()` seeks a sample of frames twice in different orders and compares
what the root held, so a composition that depends on the order of seeks is
caught before a render is. With other options, such as
`check({ reading: true, layout: true, frames: 6 })`, it loads
`kinetic.tools.js` from beside `kinetic.wf.js` and runs passes in the page:
text that leaves before it can be read, text out of place or under its
contrast floor, PNGs of frames, a lesson's steps, the pace, a loop's seam
and sudden jumps. `render()` writes an MP4 from the page itself:
each frame a seek, drawn with `drawElementImage`, encoded with WebCodecs and
written by Kinetic's own MP4 writer, with the audio clips mixed into the
sound track. `render({ shutter: 180 })` blurs motion, and
`render({ finish })` gives every frame grain, a vignette, bloom, aberration,
a grade, a soften or dust; set in `config()`, the finish also shows live in
the page where the browser can carry it. `render({ alpha: true })` writes a
transparent video for editors such as After Effects and Premiere instead: a
`.mov` of PNG frames, with the root's background cleared, no finish and no
sound. It is large, about 6.7 GB for two minutes at 1080p.

## Many videos from one page

`render.batch(rows, options)` renders a page once for each row, in Chrome
through the page's own `render()`, with the row's values as the
composition's variables (`data-composition-variables` on the root, `inputs`
in a scene). Each row renders in a hidden copy of the page. The rows are an
array, `{ rows }`, or a JSON or CSV `File` (a header row of ids). On a page
with variables the preview bar's Render batch button asks for the file and
a folder.

```js
button.addEventListener('click', () =>
  wildflower.kinetic.render.batch(input.files[0], { name: 'name' }));
```

Files are named `<composition id>-<row number>.mp4`, or by the `name`
field, and end in `.mov` with `alpha: true`. From a click the files go into a folder the user picks; `save:
'download'` downloads each and `save: false` returns the Blobs. A row whose
input fails (KN-130) stops the batch and rejects with that row's error. The
call loads `kinetic.tools.js` from beside `kinetic.wf.js` (KN-103 when it
cannot).

## HyperFrames compatibility

A Kinetic page uses the composition attributes HyperFrames reads, so the
same page runs under HyperFrames with the HyperFrames runtime, 0.8.0 or
later, after Kinetic's tag and before the page's own script.
`wildflower.kinetic.compat.hyperframes` is the runtime version Kinetic is
tested against, and https://kinetic.wildflowerjs.com/docs/hyperframes/ has
what changes on the page while the runtime is present.

```html
<script defer src="https://cdn.jsdelivr.net/npm/@hyperframes/core@0.8.133/dist/hyperframe.runtime.iife.js"></script>
```

## Requirements

wildflowerjs 1.5.5 or later, on every tier (nano, mini, mini-pool, lite,
core, spa, full), in development and production builds. Rows from
`data-list` need a tier with lists, pools need one with pools, and `waitFor`
and queries need full.

`render()` needs Chrome. A canvas source renders in any Chrome, and the
composition's DOM needs
[HTML-in-Canvas](https://developer.chrome.com/blog/html-in-canvas-origin-trial)
enabled (KN-201 otherwise), until Chrome 157 a setting: paste
`chrome://flags/#canvas-draw-element` into the address bar, set the entry to
Enabled and restart Chrome. In Chrome 157 alone, a `<canvas>` in the
composition that has a border or padding is drawn that much up and left in
the file; Chrome 158 draws it where the page does. WebCodecs needs a secure
context, https or localhost (KN-200). Media from another origin needs CORS (KN-204).
`animatedImage()` needs `ImageDecoder`, which Safari lacks at the time of
writing.

## Diagnostics

The codes carry the prefix `KN`. Errors are thrown on every build with the
code in `error.code`, and readiness failures print on every build and reject
`ready()`. Warnings are development builds only. Build with
`kinetic.wf.js`, whose messages say what is wrong and how to fix it; the
production file's messages carry the code, where the error came from and a
link to its entry on the
[error codes](https://www.wildflowerjs.com/docs/error-codes/) page.

| Range | |
|---|---|
| KN-10x | Install and the seek channel; KN-100 is a bad call. |
| KN-11x | The composition's markup: root, timing, transitions, steps. |
| KN-12x | Tracks and eases. |
| KN-13x | Inputs, readiness, audio clips and footage. |
| KN-14x | Determinism hazards seen during a seek. |
| KN-15x | The scene definition. |
| KN-16x | `check()`. |
| KN-17x | Seek cost. |
| KN-18x | Lottie and animated images. |
| KN-19x | WebGL: Trillium's views and effects. |
| KN-20x | `render()`. |

## TypeScript

`types.d.ts` declares `WildflowerKinetic` and the type of every option and
result, and inside a scene's computeds and methods `this` is the scene
context plus the scene's own properties. On a page that loads the files by
script tag, add
`/// <reference types="@wildflowerjs/kinetic/types.global" />`.

## The skill for Claude Code

`skills/wildflower-kinetic/` is a skill in the Claude Code layout, shipped
in the package: `SKILL.md`, the rules, the API, and the patterns with their
code. The assistant checks its work in the page with
`check({ reading: true, layout: true, frames: 6 })`, in a browser it can
drive, or asks you to press Check on the preview bar and paste the result.
Copy the folder into a project's
`.claude/skills/` (or `~/.claude/skills/` for every project). It applies to
any brief that asks for a video: a title, motion graphics, a chart or
captions from data, a lesson, or many videos from one page.

## Tests

```
node scripts/build-extension.cjs kinetic
node scripts/fetch-hyperframes.cjs          # once: the pinned runtime for test/runtime.test.js
node scripts/fetch-lottie.cjs               # once: the pinned lottie-web for test/lottie.test.js
npx vitest run --config packages/kinetic/vitest.config.js
node scripts/test-extension.cjs kinetic   # every tier and build the manifest declares
node --test packages/kinetic/test/coverage-skill-check.test.cjs   # scripts/check.cjs, in Node
node packages/kinetic/test/fixtures/make-footage.cjs             # rewrites the committed footage fixtures, with FFmpeg
node packages/kinetic/test/fixtures/make-images.cjs              # rewrites the committed animated images (GIF and APNG with FFmpeg)
```

## License

MIT
