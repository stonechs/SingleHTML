# Known failures

## `document.body` was null in the generated chess page

- Date: 2026-12-06
- Input: `input/demo.html` (legacy 1.25K chess demo)
- Outputs affected: `dist/demo.single.html` and `dist/demo/demo.single.regpack.direct.html`
- Symptom: `Uncaught TypeError: Cannot set properties of null (setting 'innerHTML')` in the generated `W()` function.
- Cause: the HTML minifier removes the empty body after executable scripts are extracted. In the Roadroller path, the application runs after the bootstrap parser-blocking script; in the direct RegPack path, the application originally ran synchronously inside that script. The HTML standard makes `document.open()` a no-op when called from a script the active parser is executing. With no explicit body tag to transition the parser out of the head, `W()` saw a null body.
- Why earlier checks missed it: the original VM mock always exposed a body and did not model parser-active `document.open()` behavior.
- Fix: all generated branches close the rewritten document before application code. RegPack direct passes the full replacement and application code to a string-form `setTimeout`, matching the after-parser execution timing of the Roadroller branch while retaining global-scope declarations. No extra body tag is added to the minified shell.
- Regression coverage: `scripts/verify-legacy-chess.mjs` models `document.open()` as a no-op while a parser-blocking script runs, then runs deferred callbacks after parser exit and checks all five output variants in both the batch and one-file output directories.
- Validation: rebuilt the Demo into `dist/demo.single.html` and `dist/demo/demo.single.html`; `pnpm run verify`, `pnpm run verify:original`, and `pnpm run verify:protection` pass. Actual browser loading remains unverified.
