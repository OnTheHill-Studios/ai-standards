# Minecraft GUI / Screen Standards

These standards apply to all custom `Screen` and `ClickableWidget` UI in Fabric mod projects. This is the Minecraft/Fabric counterpart to `unity-ui-toolkit-standards.md`. Vanilla Minecraft has no declarative UI markup language (no UXML/USS equivalent) — all UI is constructed in Java code — so several rules below adapt the *intent* of the Unity UI Toolkit standard (separation of layout from logic, mandatory accessibility, minimum readable text, careful performance handling) to a code-only UI model rather than porting its declarative construction rule directly.

For the OTH brand color palette, see `brand-standards.md`. For general Java conventions (naming, Javadoc, formatting), see `java-coding-standards.md`. For any screen that edits mod settings specifically — per-field and section-wide reset-to-default buttons, tab/authority rules, the Save/Close button pair, dirty-state tracking, and the confirm-on-close prompt — see the Reset Controls, Consolidated GUI, and Save & Close sections of `minecraft-config-standards.md`.

---

## Construction Method

Minecraft's `Screen`/`ClickableWidget` API is inherently imperative — there is no declarative layout format to prefer the way UI Toolkit prefers UXML/USS. The equivalent discipline here is **separating layout/positioning from rendering and from game logic**, so a screen stays readable and its pieces are independently testable/changeable:

- **Layout** — where widgets are positioned and sized. Use Minecraft's layout widgets (`GridWidget`, `DirectionalLayoutWidget`/`LinearLayout`, `FrameLayout`) to compute positions rather than hand-computing every widget's pixel `x`/`y` inline in `init()`. Hand-placed pixel coordinates are acceptable only for a screen with two or three fixed elements where a layout widget would be pure overhead — anything with a repeating or reflowable structure (a list, a grid of slots, a form, a row of buttons) must use a layout widget. Button rows and other grouped repeating controls default to equal-width buttons and consistent spacing (`LinearLayout` handles this directly) rather than ad hoc per-button sizing — a structured, symmetrical control group, not a visually uneven one.
- **Rendering** — what gets drawn each frame (`render()` / a widget's own `renderWidget()`). Keep this to drawing calls; it should not contain business logic (state transitions, validation, network calls).
- **Logic** — state changes, validation, and network calls triggered by widget callbacks (button `onPress`, text field `setChangedListener`, etc.). Keep this in named methods on the `Screen`, not inlined as sprawling anonymous lambdas at the call site once a callback body exceeds a couple of lines.

### Custom Widgets

A custom interactive element extends `ClickableWidget` (or the more specific base it composes, e.g. `PressableWidget`, `TextFieldWidget`) rather than being hand-assembled from raw `DrawContext` calls scattered inside the owning `Screen`'s `render()`. This keeps the widget reusable across screens and keeps `Screen.render()` from growing into an unmanageable single method as UI complexity increases — the same motivation as UI Toolkit's rule against building `VisualElement` trees imperatively inline.

### Layout Container Semantics: `FrameLayout` Overlays, `LinearLayout` Stacks

Two pitfalls recur when composing a screen from Minecraft's `Layout` tree (`FrameLayout`/`LinearLayout`/`GridWidget`) instead of hand-positioned coordinates. Both compile cleanly and pass a full build — they only show up when the client is actually run, so treat any newly-built `Layout`-tree screen as unverified until visually confirmed on-screen, the same way generated code isn't trusted until its tests actually run.

**Don't add more than one unrelated child to a `FrameLayout`.** `FrameLayout` positions every direct child independently within the *same* full bounds, per that child's own alignment — unlike `LinearLayout`, it never advances a cursor between children. Adding two logically separate pieces of UI (e.g. a title and a button row) as two direct children of the same `FrameLayout` silently superimposes them: nothing errors, because the layout did exactly what it's built to do. This is easy to miss because a single-child convenience call reads identically to a second call that now shares the same space instead of following after it. If a `FrameLayout` slot conceptually needs more than one element, group them into a single `LinearLayout` first and add that one group as the `FrameLayout`'s sole child for that slot.

```java
// Bad — title and buttonRow both land as direct FrameLayout children and
// render superimposed; FrameLayout aligns each independently, it doesn't stack.
band.addChild(titleLabel);
band.addChild(buttonRow);

// Good — grouped into one LinearLayout first, so the FrameLayout only
// ever positions a single, self-contained element for this slot.
LinearLayout group = LinearLayout.vertical();
group.addChild(titleLabel);
group.addChild(buttonRow);
band.addChild(group);
```

**Call the content's own arrangement pass before handing it to a wrapper that snapshots or measures it** — a scrollable region, or anything else that needs to know child positions/sizes up front. Such a wrapper snapshots its content at the moment it receives it; if that content hasn't had its own layout pass run yet, every child is still sitting at its default (0,0) position, fully overlapping, and the wrapper's snapshot permanently reflects that broken pre-arranged state. A later arrangement pass triggered further up the tree does **not** retroactively fix an already-taken snapshot.

```java
// Bad — wrapper snapshots content before it has ever been arranged; every
// child is still at (0,0), fully overlapping, and the snapshot is stuck that way.
LinearLayout content = buildContentList();
ScrollableLayout scrollable = new ScrollableLayout(content, width);

// Good — content is positioned first, so the wrapper's snapshot reflects
// real, non-overlapping positions.
LinearLayout content = buildContentList();
content.arrangeElements();
ScrollableLayout scrollable = new ScrollableLayout(content, width);
```

Confirming the `Layout` API's classes/methods actually exist (`javap` against the real mod-loader/mappings jar, or equivalent) verifies signatures, not composition semantics — whether a container overlays or stacks children, whether a wrapper snapshots eagerly or reads lazily, isn't visible from a method signature. Confirm those either from a known-working usage example already in the codebase, or by actually rendering the screen.

---

## Texture & Identifier Naming

GUI textures follow Minecraft's own asset convention (see the Identifier-path exception in `fabric-mod-standards.md`):

```
assets/<modid>/textures/gui/<screen_name>.png
assets/<modid>/textures/gui/widgets/<widget_name>.png
```

- `snake_case`, matching Minecraft's asset-path convention — this is the same deliberate exception to the Java `PascalCase`/`camelCase` identifier rules that registry paths get, because these are asset paths, not Java identifiers.
- Resolve each texture's `Identifier` once (a `static final Identifier` constant on the `Screen`/widget class), never inline `Identifier.of(...)` inside `render()` — see the Performance section in `java-coding-standards.md` on caching identifier lookups out of hot paths; `render()` runs every frame and is exactly such a path.

---

## Text & Localization

**Never hardcode a literal UI string.** Every piece of player-facing text — button labels, titles, tooltips, narration — must go through `Text.translatable(String, Object...)` with a lang key defined in `assets/<modid>/lang/en_us.json`, never `Text.literal(...)` for anything the player is meant to read as mod content. `Text.literal` is reserved for genuinely non-localizable content (a player's own chosen name, raw debug output).

Lang keys follow Minecraft's own convention: `<category>.<modid>.<name>`, e.g. `gui.magic_forge.title`, `gui.magic_forge.smelt_button`.

```java
// Bad — hardcoded literal string, not localizable
this.addDrawableChild(ButtonWidget.builder(Text.literal("Smelt"), this::onSmelt).build());

// Good — translatable, keyed
this.addDrawableChild(ButtonWidget.builder(
    Text.translatable("gui.magic_forge.smelt_button"),
    this::onSmelt
).build());
```

---

## Tooltips & Narration

Unlike Unity UI Toolkit (which ships no runtime tooltip renderer at all, requiring a hand-built one — see `unity-ui-toolkit-standards.md`), Minecraft's `ClickableWidget` has **built-in** tooltip rendering (`setTooltip(Tooltip.of(...))`) and a built-in narrator/accessibility system. The rule here is not "build a renderer," it's "actually wire up the built-in one" — the same recurring-mistake shape as the Unity rule, just with the opposite missing piece.

### When Tooltips Are Required

- **Anything interactable** without immediately self-evident behavior from its label alone — icon-only buttons, sliders, toggles.
- **Abbreviated or symbolic UI text** — same rule as the Unity standard: any abbreviated unit/measurement shown in the UI must have a tooltip spelling out the full meaning.
- Tooltips are **not required** for a clearly-labeled text button whose translatable label already states its full action, or for purely decorative background elements.

### Narration Is Not Optional

Every custom `Screen` must override `appendClickableNarrations` (or otherwise ensure its widgets participate in the default narration builder) so the built-in narrator announces the screen's title and each widget's purpose — this is Minecraft's accessibility feature and is on by default for many players, not an opt-in add-on. A screen that adds custom widgets without narration support is an incomplete implementation, exactly as the Unity standard treats a tooltip-authored-but-unrendered screen as incomplete, not a polish item.

```java
@Override
protected void addScreenNarrations(NarrationMessageBuilder builder)
{
    builder.put(NarrationPart.TITLE, this.title);
    // Widgets added via addDrawableChild already narrate themselves if given
    // a translatable Text via their constructor/builder — verify custom
    // ClickableWidget subclasses implement appendNarrations() rather than
    // silently inheriting a no-op default.
}
```

---

## Color Configuration Fields

Any config field where the player sets a color value — a hex string, RGB/HSV sliders, a dye/named-color dropdown — must be paired with a live visual swatch showing the color currently configured, not just the raw value. A player should never have to mentally decode `#3A6EA5` or three slider numbers to know what color they're about to apply.

- The swatch updates immediately as the field changes (each keystroke, each slider drag) — not only after the field loses focus or the screen is saved.
- A small filled rectangle rendered next to the field (a plain `DrawContext.fill(...)` call in the owning widget's `renderWidget()`, or a dedicated tiny `ClickableWidget`) is the default. Tinting the field's own text/border the configured color is an acceptable substitute only when a separate swatch element doesn't fit the row (e.g. a compact dropdown of named colors).
- Applies to every color-bearing setting, not just a screen whose sole purpose is color picking — chat/text colors, particle or beam colors, HUD accent colors, waypoint colors, and similar all qualify.

```java
// Bad — hex text field with no visual representation; the player can't tell
// what "#3A6EA5" looks like without rendering it themselves.
this.addDrawableChild(new TextFieldWidget(
    textRenderer, x, y, 100, 20, Text.translatable("config.mymod.beam_color")));

// Good — the field's listener updates a swatch alongside it on every edit.
TextFieldWidget hexField = new TextFieldWidget(
    textRenderer, x, y, 100, 20, Text.translatable("config.mymod.beam_color"));
hexField.setChangedListener(value -> {
    this.beamColor = parseHexColor(value);
    // swatch is a small ClickableWidget/DrawContext.fill() next to hexField,
    // repainted with the new color on the very next frame.
});
```

---

## Scaling & Readability

Minecraft's GUI scale (`Options.guiScale`, Auto/1x–4x, and beyond on high-DPI displays) is entirely player-controlled and changes the effective pixel density the UI renders at — there is no single "reference resolution" the way Unity UI Toolkit's 1080p reference makes sense for. The equivalent discipline:

- Design and test every custom screen at **GUI Scale: Auto** (the default most players use) *and* at the smallest scale the layout is expected to still support, not just whichever scale happens to be convenient during development.
- Never author literal pixel font scaling below Minecraft's default (`textRenderer.getWidth`/default font is already Minecraft's floor) — do not shrink text below the vanilla default font size to fit more content; widen the screen or restructure the layout instead, mirroring the Unity rule "enlarge the container instead of shrinking the text."
- Verify long translated strings (other locales run longer than English) do not clip or overlap at any supported GUI scale — hardcode-testing only against the English string is a common way this rule gets missed.

---

## Performance

- **Cache everything resolvable once** — `Identifier`s (see Texture & Identifier Naming above), `Text.translatable` results if reused unchanged across frames, and any computed layout that doesn't change between frames. Do not reconstruct these inside `render()`.
- **Batch draw calls** through `DrawContext` the way it's designed to be used (its own internal buffer batching) rather than issuing many single-quad draws where one multi-region draw would do.
- **Avoid unnecessary `MatrixStack` push/pop pairs** — each pair has real cost at scale; only push a new transform when the drawn content actually needs a different transform than its parent already established.
- **Do not allocate inside `render()` or a widget's `renderWidget()`** — same rule and rationale as the general Java hot-path performance guidance in `java-coding-standards.md`; a screen's `render()` runs every client frame, not every tick, so allocation pressure here is even more frequent than a per-tick hot path.
