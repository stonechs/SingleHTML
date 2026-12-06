# Project Status

Updated: 2026-12-06

## Current build pipeline

- Embedded `<style>` blocks are minified with Lightning CSS.
- After executable scripts are removed from static markup, HTML Minifier Next 9.1.3 runs with its `comprehensive` preset and attribute sorting.
- The HTML-minified markup is used whenever it is smaller than the pre-minified markup; the build report records the candidate size and whether it was applied.
- Closure ADVANCED, Roadroller, and Base122 continue to process the resulting application source.
- Name protection scans string-built HTML event-handler attributes, so top-level functions such as `W` remain available to generated inline click handlers after Closure ADVANCED.
- Generated wrappers close the rewritten document before running extracted application JavaScript. The direct RegPack output defers its application with a string timer until the parser-blocking bootstrap script exits; string-timer execution keeps top-level globals visible to inline handlers.

## Validation

- Isolated comparison on `klondike.min接龙.红桃方块红色.html`: static markup decreased from 8,507 to 7,344 bytes; final Roadroller + Base122 output measured 7,155 bytes versus a 7,561-byte baseline build.
- Isolated comparison on `jsnes-lite.readable.html`: static markup decreased from 3,078 to 3,044 bytes and is now used. The final Roadroller + Base122 output measured 12,097 bytes, slightly above the earlier 12,073-byte baseline measurement; minifying the intermediate markup does not guarantee a smaller final encoding.
- The build's Base122, Base64, DEFLATE, and LZMA round-trip checks passed for both inputs.
- Mainline validation on 2026-12-06: `node scripts/build-one.mjs input/demo.html dist/demo.single.html`, the same build to `dist/demo/demo.single.html`, `pnpm run verify`, `pnpm run verify:protection`, and `pnpm run verify:original` pass. The legacy chess simulation models `document.open()` being ignored inside a parser-blocking script and verifies deferred Roadroller and RegPack direct execution, the generated `W()` click handler, all 64 cells, a move, and the AI reply. It checks both generated output sets.
- The generated Demo output is `dist/demo/demo.single.html`. These are Node VM parser-lifecycle simulations; actual browser loading was not performed in this environment.
- `pnpm run build:regpack-demo` cannot run because `examples/regpack-demo.html` is absent.
- The browser-based file-open check remains unverified; see `docs/known_failures.md` for the prior failure and what the regression test now covers.

## Windows executable

- Built `HtmlSingleFilePack.exe` on 2026-12-06 with the current mainline sources. The embedded runtime hoists shared npm dependencies to avoid Windows MAX_PATH extraction failures; the longest embedded archive path is 95 characters.
- Smoke validation passed: `--help` returned usage successfully, and an isolated Demo input packed successfully with all generated variant round-trip checks passing.
- Local artifact: 81,881,088 bytes; SHA-256 `52A611714ACB45B34D915C00131F2029123559D89A3E67270FDC3211AEE49CC2`.
