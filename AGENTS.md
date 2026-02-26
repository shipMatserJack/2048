## Cursor Cloud specific instructions

This is the **2048** sliding tile puzzle game — a pure client-side static web app (vanilla JS, HTML, SCSS/CSS). There is no backend, no database, no package manager, and no build step required.

### Running the app

Serve the repo root with any static HTTP server:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in Chrome.

### Linting

```
jshint js/
```

The codebase has 2 pre-existing jshint warnings (prototype extension in `bind_polyfill.js` and nesting depth in `game_manager.js`). These are expected and not regressions.

### SCSS compilation (optional)

Only needed when editing `.scss` files under `style/`. The compiled `style/main.css` is checked in, so CSS changes don't require SCSS tooling for testing. See `CONTRIBUTING.md` for details on `sass` gem usage.

### No automated test suite

This project has no automated test framework. Verification is done by manually playing the game in a browser and running `jshint js/` for lint.
