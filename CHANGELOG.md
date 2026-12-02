# Changelog

## Unreleased

- Share Kryon’s checked TypeScript project-host support with app consumers.

- Align the checked toolchain with Kryon’s clipboard lifetime fix.

- Pin Kryon to e90355f1.

- Pin Ziran 0.10.5 and Kryon 34e7b7154 with the Android JNI containment fixes, and align the integration fixtures with strict TSX props.

- Pin Ziran 0.10.2 and Kryon e29b5dcbc with its deterministic Android AVIF build.

- Pin Kryon to b0636e491 with the deterministic AVIF pin.

- Align the shared TSX dependencies with Kryon 5a08a314.

- Use the shared Ziran 52aa4063 and Kryon 7f9c3c48 toolchain for typed TSX
  components and the native, portable and web host integrations.

- Use Kryon's published Android frame readiness, portable audio and asset fixes.

- Align native CSS consumers with Kryon’s shared screenshot carousel.

- Share the published native TSX ownership fixes and in-process desktop ZX
  platform with new Kryon projects.

- Use the published Kryon shader pinning fix for native Go rendering.

- Share the published Ziran stream and Kryon tray fixes for native C and Go applications.

- Share the ZX Store graph: Kryon d9babb37 clickable app cards and Ziran c4516e81.

- Pin Kryon 18a629de with Ziran bbaac5e4 for the shared TSX consumer graph,
  native Go desktop processes and bounded idle picture caches.

- Share the published GPU image lifecycle with native and WebGL2 hosts.

- Share published Ziran bbaac5e4 and Kryon f2156efb with native GPU image consumers.

- Build against published Ziran ef3f600d and Kryon 04a6d240 so current TSX applications resolve one Kryon revision. Compose the existing integration and motion fixtures through public TSX components; retain native CSS policies and behavior assertions. End borrowed style and paint inspections before rebuilding rules or ending their frame.

- Compile each native behavior test, conformance program, sanitizer fixture and the CSS tool once, keeping their existing C flags and assertions. Rebuild the tool when its manifest, lock or build recipe changes. Run the emitted ZX bundle directly and preserve compiler failures.

- Share the Kryon revision that fixes GPU seams in rounded fills.

- `radial-gradient()` parses and paints natively in `background` and
  `background-image`: `[circle | ellipse] [<extent> | <radius> [<radius>]]?
  [at <position>]` — extent keywords `closest-corner` (default),
  `closest-side`, `farthest-corner` and `farthest-side`; a circle radius is a
  `px` length, ellipse radii are `px` or `%` — with two to six percentage
  stops sharing the linear gradient's stop list. Row, Column and Grid paint
  it as bands from the computed center and radii; other widgets keep the
  first-and-last-colors face. Conic and repeating gradients stay refused.
  Packs stay 128 words a rule. Pins Kryon 3f37001a.

- Structural sibling selectors are native: `:last-child`, `:only-child`,
  `:nth-child(an+b)`, `:first-of-type`, `:last-of-type`, `:only-of-type` and
  `:nth-of-type(an+b)` join `:first-child`. Early positions match while the
  frame builds; late positions read the previous frame's committed children,
  so a structure change converges on the next frame. The pack format is 128
  words a rule; older packs are refused as stale. Pins Kryon 35a52f70.

- Flex completes its native subset: `wrap-reverse`, percentage `flex-basis`
  (also through `flex`), `order`, `align-content` distributing wrapped lines,
  and `baseline` alignment on `align-items` and `align-self`, alongside the
  existing directions, justification, grow/shrink and min/max constraints.
  Intrinsic basis keywords (`min-content`, `max-content`, `fit-content`)
  remain browser-only.

- Pin Ziran ba28d7c0 and Kryon 6a41ba74 so applications share the fixed GPU skinning, native entry, web scene compilation and hosted package naming paths.

- Build with Ziran c041afb6 and Kryon 09664f07: the DOM test app declares `main` and runs `App.Run` like every Kryon program now that the program-export program entry is gone, and the DOM browser test expects the `kryon_program_host` runner artifacts.

- `translate` is the standard CSS property: `translate: 0 -2px` moves the whole box at paint time, after `rotate`, `scale` and `transform`, and `transition: translate` eases it (Kryon 2f9b5db2). The widget part metric it used to set is `-kryon-content-offset` (before: `NavigationBar[role=Panel] { translate: 340px 0; }`, after: `NavigationBar[role=Panel] { -kryon-content-offset: 340px 0; }`); the three presets use it, and the old meaning has no alias. In `@keyframes`, `-kryon-content-offset` animates and the transform properties say to ease through `transition`. The pack format is 118 words a rule.

- HTML type selectors that are one Kryon widget match it natively: `a` (Link), `p` (ParagraphText), `button`, `input` (TextField), `textarea` (TextArea), `select` (Dropdown), `img` (Image) and `body` (App). Headings, tables, `label` and plain containers fail with the native form (`h2`: every heading level is Heading, give each level a class). Declarations only the browser applies, and common web properties Kryon has no native form of (`position` and its offsets, `backdrop-filter`, named grid areas, `box-sizing`, `aspect-ratio`, `object-fit`, `overflow-x`/`-y`, `place-items`, `appearance`, `float`), now say what native Kryon does instead: `z-index`, `cursor`, `display: none` and `inline-*`, unequal grid tracks, and sizes in `min()` with a percentage among them; a percentage `border-radius` (999px rounds a pill), `box-shadow` through `var()` and pseudo-elements name the native form too. `css_tool check` exits with status 1 when it skipped anything natively, and stays at 0 for browser-only declarations alone.

- Compiled packs store each rule sparse: a four-word mask of which of its 116 words are set, then only those words. The Material pack shrinks the app starter's portable bundle by 96,289 bytes (4,105,197 to 4,008,908). A pack carries `compiled.rule_count`; one without it is refused as stale, and `css_tool` regenerates it.

- Builds on Kryon 2f9b5db2, which paints the translate property as a move of the whole box, so an app pinning both resolves one Kryon.

- `transform` (translate, scale and rotate functions with their X and Y forms), `scale`, `rotate` and `transform-origin` are native: Kryon applies them at paint time on every host to Row, Column, Grid, Button, Card, Text, Heading, Link and Image and to what they contain, with `:hover` and `:active` following the pointer, and `transition: transform …` eases them. They are opt-in paint code: the app calls `PaintTransformInstall()` (kryon/paint_transform) once, and `CssSheetInstall` refuses a sheet that sets a transform until it has, with that instruction. Skew, `matrix()`, 3D functions, `translate()` percentages and shearing lists fail a plain native parse with the reason. The pack format is 116 words a rule. Pins Kryon fdd70c4b.

- `linear-gradient()` takes any angle (`deg`, `turn`, `rad`, `grad`) or `to` a side or corner, and two to six color stops with `%` positions, in `background` and `background-image`; Row, Column and Grid paint them, other widgets a top-to-bottom gradient of the first and last colors (`css_tool check` says so). Conic and repeating gradients are refused natively with the reason; `radial-gradient()` joins above. The pack format is 101 words a rule. Pins Kryon d0711324.

- Selectors take tree context natively: one ancestor by class or id (`.card Text`), the parent (`.card > Text`), `:first-child`, and `:not(.class)` or `:not(:state)`, also in nested `&` rules, and the DOM export writes them as browser selectors. Typed or second ancestors and sibling combinators fail with the native idiom; the structural `:last-child` and `:nth-child()` family joins above. The pack format is 87 words a rule. Pins Kryon 56777c65.

- Per-side borders are native on Row, Column and Grid: `border-top|right|bottom|left`, `border-block-start|end` and `border-inline-start|end`, each with `-width`, `-color` and `-style`, with `var()` values; a uniform border later in the same rule clears earlier sides. With a border radius the box paints its uniform border and `css_tool check` reports it. `outline`, `outline-width` (also `thin`, `medium`, `thick`) and `outline-offset` size the native focus ring; `outline: none` keeps it, and `css_tool check` says so. Border widths take `thin`, `medium` and `thick`. The pack format is 82 words a rule. Pins Kryon d97c19e8.

- Percentages are native in `width`, `height`, `min-width`, `max-width`, `max-height` and the logical aliases on Row, Column and Grid, in `min-height` on those containers, and in `flex-basis` (also through `flex`): the parser keeps the percentage with a `percent` mask and Kryon layout resolves it against the parent's content box. A percentage inside `calc()`, `min()`, `max()` or `clamp()`, or on another widget's size, fails a plain native parse with the reason. The pack format gains the three masks (72 words a rule); older packs are refused as stale. Pins Kryon 60f081a4.

- The README property table is generated by `css_tool properties` from the parser catalog (src/parser/catalog.zi); `make check` fails when it is stale, and the tests parse every row natively on its target.

- A plain `CssSheetParse` refuses browser-only declarations instead of skipping them silently; `CssSheetParseWithDiagnostics` reports them. The browser-only declaration counters are gone, and packs refuse such declarations through the same parse.

- `box-shadow` maps to Kryon elevation roles, the `font` shorthand sets size, line height, weight and style, and generic font families map to the theme face or the code font role.

- Rules nest `&:state`, `&.class`, `&#id` and `&[attribute]` rules one level deep, flattened into compound selectors and exported with the parent selector. Combinator, `:not()` and child-position errors name the native idiom.

- Lengths take em, vw and vh and calc(), min(), max() and clamp(): static ones fold while the sheet is read, viewport ones resolve at install and packs keep them; CssSheetSameMedia reports a change when a new viewport changes an active length. var() fallbacks may nest one var(), and var(--kryon-NAME) reads the installed theme palette.

- Lower margin, min/max width, max height, overflow and text-align to native box styles. Packs use one rule layout; a pack in an older layout is refused as stale.

- Resolve flex direction, wrapping, sizing, gaps and alignment from stylesheets and compiled packs.

- Add recoverable native stylesheet diagnostics and `css_tool check --strict`
  with source locations for rejected and browser-only CSS.

- Resolve native viewport-width media queries and responsive equal-width grid
  tracks in parsed sheets and compiled packs while preserving browser export.

- Align the native stylesheet runtime with Kryon size serialization so compiled
  width and height rules survive widget transport.

- Added opt-in native CSS transitions and keyframes for parsed and compiled
  stylesheets, with browser motion declarations preserved in CSS export.

- Added native `color-mix(in srgb, ...)` for two literal color stops with
  browser-compatible percentages and premultiplied alpha.
- Added native `prefers-reduced-motion` queries through `CssEnvironment`,
  including compiled packs and browser-controlled web export.
- Added native CSS gaps and axis padding for `Row` and `Column`, plus font
  weight, font style, signed letter spacing and typed line height for text.
- Added `hwb()` colors, hue angle units and `min-block-size` for horizontal
  layouts. Opacity is clamped after custom properties resolve.
- Updated browser export for Kryon DOM selection and verified style IDs,
  computed styles and widget identity in the production DOM runner.
- Retired the KSS migration tool and legacy system-style loader. Applications
  use CSS sheets and the compiled CSS style packs.
