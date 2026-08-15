# AGENTS.md

## Cursor Cloud specific instructions

This repo is The Odin Project's **CSS Exercises**: a collection of static HTML/CSS
(plus a little vanilla JS) exercises. There is **no package manager, no build step,
no backend, and no dependencies to install**. Node 22 and Python 3.12 are available on
the VM.

### Running the exercises (the "app")
Serve the repo root as static files and open an exercise in a browser:

```bash
python3 -m http.server 8080   # from repo root
# then open e.g. http://localhost:8080/foundations/flex/01-flex-center/index.html
```

`npx serve .` works too. Files can also be opened directly (`file://`), but a static
server behaves more consistently. See `README.md` for the intended learner workflow.

### Non-obvious gotchas
- Exercise structure: `foundations/`, `intermediate-html-css/`, `advanced-html-css/`,
  each containing exercise folders with `index.html`, `style.css`, `README.md`, and
  outcome images. Edit `index.html` / `style.css` to match the "Desired Outcome" image.
- Reference solutions live in each exercise's `solution/` subfolder. The solution HTML
  file is often named `solution.html` (not `index.html`), so
  `.../solution/index.html` may 404 — use `.../solution/solution.html`.
- `.eslintrc.js` exists but there is **no** `package.json`, so ESLint is not wired up
  and nothing installs/runs it automatically. There is no lint/test/build pipeline.
