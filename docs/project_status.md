# Project Status

Updated: 2026-12-05

## Current build pipeline

- Embedded `<style>` blocks are minified with Lightning CSS.
- After executable scripts are removed from static markup, HTML Minifier Next 9.1.3 runs with its `comprehensive` preset and attribute sorting.
- The HTML-minified markup is used whenever it is smaller than the pre-minified markup; the build report records the candidate size and whether it was applied.
- Closure ADVANCED, Roadroller, and Base122 continue to process the resulting application source.
- Name protection scans string-built HTML event-handler attributes, so top-level functions such as `W` remain available to generated inline click handlers after Closure ADVANCED.

## Validation

- Isolated comparison on `klondike.min接龙.红桃方块红色.html`: static markup decreased from 8,507 to 7,344 bytes; final Roadroller + Base122 output measured 7,155 bytes versus a 7,561-byte baseline build.
- Isolated comparison on `jsnes-lite.readable.html`: static markup decreased from 3,078 to 3,044 bytes and is now used. The final Roadroller + Base122 output measured 12,097 bytes, slightly above the earlier 12,073-byte baseline measurement; minifying the intermediate markup does not guarantee a smaller final encoding.
- The build's Base122, Base64, DEFLATE, and LZMA round-trip checks passed for both inputs.
- `pnpm run verify`, `pnpm run verify:protection`, and `pnpm run verify:original` pass in the isolated worktree. The legacy chess simulation now runs the deferred Roadroller startup callback before inspecting the board, and verifies the generated `W()` click handler, all 64 cells, a move, and the AI reply.
- `pnpm run build:regpack-demo` cannot run because `examples/regpack-demo.html` is absent.
- No browser runtime check was performed.
