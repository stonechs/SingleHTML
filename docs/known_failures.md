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

## Empty minified shell had no `<body>` element

- Date: 2026-12-05
- Output: `dist/demo/demo.single.regpack.direct.html`
- Symptom: the same `document.body` null error remained after moving `document.close()` before the application code.
- Cause: the comprehensive HTML minifier removed the empty `<body>` element completely. The written output contained only the chess page's `<title>`. Closing that input stream did not create a `document.body` for this empty shell.
- Fix: after minification, ensure the static shell contains an explicit `<body>` start tag, inserting it before `</html>` or at the end when needed. Include that tag in the minifier candidate byte count.
- Regression coverage: the Node VM restores its simulated body on `document.close()` only if the written HTML explicitly contains a `<body>` start tag. It verifies both `dist/demo/` and root output sets, including RegPack direct.
- Validation: rebuilt the Demo into both `dist/demo.single.html` and `dist/demo/demo.single.html`; `pnpm run verify`, `pnpm run verify:original`, and `pnpm run verify:protection` pass. Actual browser loading remains unverified.
