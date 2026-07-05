# Designing screens in Paper (the approval gate)

The human approves **pixels, not prose**. Produce real screen mockups in Paper from the scope, then hand over the link for approval. The Paper MCP writes to the user's active **Saturn** team via API — it works whether or not the Paper desktop app is open.

## Tool sequence

1. **Load the guide once:** `mcp__paper__get_guide({ topic: "paper-mcp-instructions" })`. This is required before serious Paper work — it covers artboards, write_html, review checkpoints, and quality rules.
2. **File:**
   - Default: `mcp__paper__create_file({ name: "<project> — design" })`, then `mcp__paper__open_file({ fileId })`.
   - If the user pasted a Paper link: `mcp__paper__open_file({ fileId: <link> })` and draw into it.
3. **Context:** `mcp__paper__get_basic_info` (artboards, dimensions, fonts, tokens). `mcp__paper__get_font_family_info` before any typography.
4. **Brief first:** decide a small design system — palette, type scale, spacing, radius, direction — before drawing. This becomes the app's `@theme` tokens later, so choose deliberately (tasteful, not generic).
5. **Draw screens** with `mcp__paper__write_html` — one artboard per screen, ~one visual group per call. Always draw: the hero/novel screens, plus at least one representative CRUD screen as the pattern. Use fixed-width slots for icons/trailing actions in repeated rows; switch artboards to `height: fit-content` when content clips.
6. **Self-review:** `mcp__paper__get_screenshot` and critique honestly — spacing, hierarchy, alignment, consistent tokens, empty/loading/error states. Iterate until it is genuinely not sloppy. (The `frontend-design` / `interface-craft` skills can help raise the bar.)
7. **Finish:** `mcp__paper__finish_working_on_nodes` when done.
8. **Hand off:** give the user the Paper link and ask for approval or redlines. Do not show raw node IDs.

## The gate

- Wait for explicit approval before writing any app code.
- On redlines: revise in Paper, re-screenshot, re-present.
- If something genuinely ambiguous surfaces that the scope didn't settle, ask — otherwise keep moving.

## Carry the design into code

After approval, translate the approved screens into:

- `apps/web/src/index.css` `@theme` tokens — palette, type scale, `--radius-*`, shadows — so the built UI matches the mockup.
- Screen structure in `apps/web/src/pages/*` built from `components/ui/*`.

Use `mcp__paper__get_computed_styles` / `get_jsx` for exact colors/sizes rather than eyeballing the screenshot.
