# Known failures

## `document.body` was null in the generated chess page

- Date: 2026-12-05
- Input: `input/demo.html` (legacy 1.25K chess demo)
- Output: `dist/demo.single.html`
- Symptom: `Uncaught TypeError: Cannot set properties of null (setting 'innerHTML')` in the generated `W()` function.
- Cause: the wrapper called `document.open()`, wrote the static markup, ran the extracted application JavaScript, and only then called `document.close()`. After `document.open()`, the replacement document body was not available yet when `W()` tried to assign `document.body.innerHTML`.
- Why the earlier check missed it: its simulated DOM kept `document.body` present across `document.open()` and `document.write()`, unlike the failing lifecycle.
- Fix: close the replacement document immediately after writing the static markup and before running the extracted application code. The direct RegPack branch uses the same order.
- Regression coverage: `scripts/verify-legacy-chess.mjs` now clears `body` on `document.open()` and restores it only on `document.close()`. The old output fails with the reported null-body error; the rebuilt output passes board, click-move, and AI-reply checks.
- Validation: `node scripts/build-one.mjs input/demo.html dist/demo.single.html`, `pnpm run verify`, `pnpm run verify:original`, and `pnpm run verify:protection` pass on mainline. The generated HTML was not opened in an actual browser during this check.
