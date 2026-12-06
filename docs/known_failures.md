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

## EXE runtime extraction exceeded the Windows path limit

- Date: 2026-12-06
- Symptom: the EXE compiled, but a real run exited with a path-too-long error before creating its output directory.
- Cause: the embedded runtime copier duplicated transitive npm dependencies recursively under each package. Deeply repeated `node_modules` segments exceeded the classic 260-character Windows path limit during first-run extraction.
- Fix: hoist the first resolved version of each dependency into the embedded top-level `node_modules`; nest only conflicting versions under the requesting package.
- Validation: rebuilt the EXE; the embedded archive's longest path is 95 characters. `--help` passed, and packing the Demo fixture in an isolated output directory exited 0 with `Batch complete: 1/1 succeeded`; all HTML variants passed their round-trip checks. The final EXE is 81,881,088 bytes with SHA-256 `52A611714ACB45B34D915C00131F2029123559D89A3E67270FDC3211AEE49CC2`.
