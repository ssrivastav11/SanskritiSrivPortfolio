# Portfolio — working rules

Live site = root `index.html`, served by GitHub Pages from the root of `main`. Single file (HTML + CSS + JS inline), no build step.

## Rules
- Only edit the root `index.html` (and root `assets/`, `robots.txt`, `sitemap.xml`, `llms.txt`). Never edit anything in `sanskritisriv-site/` — it is an old, non-live duplicate.
- Keep everything in the single `index.html`. No frameworks, no build tools, no new dependencies.
- Content lists that are JS arrays (currently only `var NOTES = [...]`) must be edited in the array, not in rendered HTML. Experience, projects, tools and credentials are plain HTML in their sections — edit them there.
- Every change must work in light and dark mode and on mobile (375px wide). Colors are CSS variables: light on `:root`, dark in both the `prefers-color-scheme: dark` block and `:root[data-theme="dark"]` — update both dark blocks.
- Make the smallest change that fixes the issue. Don't reformat or rewrite unrelated code.
- After each change, give a 2–3 line summary of what changed and which line numbers.
- Never commit, push, or touch GitHub/`main` until the user explicitly confirms.

## Map of index.html (approx. lines, 991 total)
Lines 571–573 are huge (~70–90 KB each: base64 inline photos). Don't read them; use `cut -c1-200` or targeted line ranges.

| Part | Lines |
|---|---|
| `<head>`, meta, JSON-LD, theme/intro pre-script | 1–21 |
| **CSS** `<style>` | 22–393 |
| ↳ tokens light `:root` / dark (media query 37, `[data-theme=dark]` 43) | 24–62 |
| ↳ nav 63 · shell 82 · mascot 99 · chapters 138 · hero 150 · filters 173 · notes 179 · experience 195 · projects 227 · tools 246 · credentials 260 · contact 273 · modals 295 · loader 341 · typewriter 357 · mobile/tablet 374–391 | |
| Loader | 396–403 |
| Header nav + theme button | 405–423 |
| Mascot stage (SVG, per-stage props) | 426–498 |
| Hero `#idea` | 502–511 |
| Think / notes `#think` (grid filled from `NOTES`) | 514–527 |
| Plan / experience `#plan` (incl. leadership, inline photos 571–573) | 530–575 |
| Build / projects `#build` (`#board` tickets) | 578–637 |
| Tools `#tools` | 640–658 |
| Proof / credentials `#proof` (testimonial slot comment at 679) | 661–680 |
| Launch / contact `#launch` | 683–701 |
| Footer | 705 |
| Contact modal `#contactDlg` | 707–731 |
| Note reader modal `#readerDlg` | 733–740 |
| **JS 1**: `NOTES` data (format doc comment 743–755, array starts 756) | 742–810 |
| **JS 2**: app logic | 811–988 |
| ↳ typewriter 819 · `STAGES` 868 · stage observer 884–900 · notes render/reader 934–958 · filters 960 · contact form 966–980 · theme toggle 981 | |

Note: `assets/photos/*.jpg` exist but `index.html` does not reference them — the "in the room" photos are inlined as base64.
