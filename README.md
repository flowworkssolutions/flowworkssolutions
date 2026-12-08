# FlowWorks website v3

Drop these files into the root of the GitHub Pages repo, next to the existing `trailer.html`:

- `index.html`: the new landing page (plain HTML/CSS/JS, no React or build step)
- `terminal-demo.html`: the Terminal Insights demo
  - `terminal-demo.html?mode=loop` plays the guided tour on repeat (used as the hero video)
  - `terminal-demo.html` is the interactive version (opened from "Try the live demo")
  - light theme is the default; add `theme=dark` (e.g. `?mode=loop&theme=dark`) for the original dark look
- `assets/`: logo and founder photos (previously inlined as base64)

`trailer.html` (container trailer) is not included. The page loads your existing one.
