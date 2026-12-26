# Reading

An Observable Notebook Kit project. Playback uses the shared engine
[observable2/scoringthespeltair](https://github.com/observable2/scoringthespeltair),
which this project pins to a release tag.

## Commands

- `npm run preview` — local preview at http://localhost:5173
- `npm run build` — build to `../dist`

## Working with the engine

`package.json` depends on `github:observable2/scoringthespeltair#vX.Y.Z`, a
tagged engine release. `package-lock.json` pins the exact commit, so **nothing
updates until you change the tag**. Because the tag is fixed, `npm update`
will not move it.

To bump to a new engine release:

1. In the engine repo, commit, **push**, and tag the release (`vX.Y.Z`), then
   push the tag. Unpushed changes and tags are invisible here.
2. Skim what changed (`git log vOLD..vNEW --stat` in the engine repo) and
   check that its `peerDependencies` (rita) still match this project.
3. From this folder run `node node_modules/scoringthespeltair/scripts/bump.js vX.Y.Z`
   (add `--dry` to preview). It sets the tag in `package.json` and regenerates
   `package-lock.json` in a temporary folder. Do not run plain `npm install`
   or `npm update` instead: this folder is in the `scored-air` workspace, so
   npm would update the shared root lockfile, not this project's own, which is
   the one the deploy builds from.
4. Confirm the `scoringthespeltair` entry in `package-lock.json` shows the new
   version and commit hash.
5. Restart `npm run preview` and hard-reload. If it still serves old code,
   delete `node_modules/.vite` and restart. Play through each notebook in
   `nbks/` and check timing.
6. Run `npm run build` to confirm a clean build.
7. Commit `package.json` and `package-lock.json`. Pushing to main triggers the
   deploy workflow.

Notes:

- If the engine seems unchanged, check that the version and commit hash for
  `scoringthespeltair` in `package-lock.json` have moved.
- `npm run build` uses the locked commit, so a build never picks up engine
  changes until you bump the tag.
- Avoid bumping just before a class or deploy; a new engine release can change
  timing.
- Import from the engine with `import { play, defaultConfig } from
  "scoringthespeltair"` (the engine's `index.js`). A new engine export must be
  re-exported from `index.js`; a new engine file must also be added to `files`
  and `exports` in the engine's `package.json`.

## Engine 0.21.0: not adopted here (2026-12-26)

This project stays on engine **v0.20.0** on purpose. Engine v0.21.0 changes
how the fade window works, and this piece is affected.

**What this piece does.** `nbks/data/config.js` spreads `defaultConfig`, which
has `fadeWords: 5` and no `fadeOut`, so the engine reads it as a fade window of
five spels. The piece is one score of 91 items timed from `reading.m4a`.

**What v0.20.0 does with it.** It times each fade from an *estimate* of reading
time, which is shorter than the recorded durations. In a simulation (the
engine's `play()` run in jsdom on this project's own `scores.json`, at 1/50
speed, so the event order is checked, not the look or the sound) at most **two**
spels showed at once, not five. The same simulation shows the title
`reading_0` coming back: it is the first two items of the score, the second
toggling it off after 3.4 s, but the stale fade timer of the first item toggled
it on again, and the second's off again, so it was shown eight times over about
one cycle.

**What v0.21.0 does.** `fadeWords` is a count: up to five spels show, and the
oldest fades as the next appears. In the same simulation at most **five** showed
at once, `reading_0` showed once, and nothing was left showing at the end. A
spel named twice (as `reading_0` is) now leaves the window when its second item
toggles it off. The last five spels fade in turn at the end of the score. Every
spel is still shown.

**So, if you move to 0.21.0:**

- The piece will look different: five words linger where two did. If the old
  density was what you wanted, set `fadeWords: 2` (or 3) in `nbks/data/config.js`;
  it is now exactly the number of words showing. `paraFadeWords` in that file
  is still the way to give one value per score.
- The title will no longer flash back on.
- Follow "To bump to a new engine release" above (`bump.js v0.21.0`). The tag
  must be pushed first.
- Not seen yet: this in a real browser, or against the recording by ear.

Co-implemented with Claude Sonnet 5.5.
