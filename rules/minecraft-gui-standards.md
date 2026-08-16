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

## Margins, Spacing & Responsive Layout

Every custom screen must reserve a fair outer margin and consistent inter-element spacing, and must lay out relative to the screen's actual current `width`/`height` rather than a hardcoded assumption — Minecraft's window is resizable and players run every aspect ratio from a narrow inset window to an ultrawide monitor, not just the 16:9 default this project targets.

### Margins & Spacing

- **Outer margin:** minimum 8px between the screen edge (or the containing panel/border texture's own edge, if the screen is drawn inside one) and the outermost widget on every side. 8px matches the edge margin vanilla's own screens use and reads comfortably at GUI Scale Auto without feeling cramped. A background panel's own texture inset counts toward this margin if present, but never reduces the *net* margin below 8px.
- **Inter-widget spacing:** minimum 4px between adjacent controls in the same row/column; step up to 8px between logically distinct groups (e.g. between a block of field rows and the button row beneath it) so grouping reads clearly without needing an explicit divider line. Set this once per layout via `LinearLayout.spacing(int)` rather than manually offsetting each child's position by hand.
- **Button height:** never below Minecraft's own default `ButtonWidget` height (20px). Shrinking button height to cram more rows onto the screen is the same anti-pattern the Scaling & Readability section already prohibits for text, and it degrades click-target size along with readability.
- **Button row width:** buttons in the same row default to equal width with consistent spacing between them (`LinearLayout` handles this directly — see Construction Method above), not ad hoc per-button sizing based on label length. A ragged, unevenly-sized button row reads as unfinished.

### Flex-Style Layout (Weighted/Proportional Sizing)

Compute widget sizes as a function of the screen's current `width`/`height` (and the space actually left over after subtracting margins and sibling widgets), not literal pixel constants baked in for one target resolution:

- Use `LinearLayout`'s child-weighting (or manual proportional math against `this.width`/`this.height` where a layout widget's own weighting API doesn't cover the case) so a row or column's children share available space proportionally — the same intent as a CSS flex row's `flex-grow` — rather than each child claiming a fixed pixel width that only happens to fit at one screen size.
- Recompute layout from the screen's *current* dimensions every time `init()`/`repositionElements()` runs, including after Minecraft's `resize()` callback fires. Do not cache a layout computed once at construction time and keep reusing it after the window is resized — that leaves stale positions/sizes rendered against a window shape they were never computed for.
- Where content genuinely doesn't fit at the current size, prefer letting the container reflow (wrap to more rows, shrink proportionally within its own min/max bounds) over letting content silently clip past the screen's edge or overlap another element.

### Scrollable Content

Any screen whose content can exceed the available vertical space at a supported GUI scale/aspect ratio (a settings list, a long button menu, a variable-length list of entries) must be wrapped in a scrollable container rather than left to run off-screen or forcibly compressed to fit:

- Use Minecraft's own scroll-capable layout/widget — `ScrollableLayout` wrapping a `LinearLayout` of content for a general mixed-content region, or `ContainerObjectSelectionList`/`ElementListWidget` for a homogeneous repeating list — rather than hand-rolling scroll-offset math against raw `DrawContext` calls.
- Per the Layout Container Semantics rule above, run the content's own arrangement pass (`arrangeElements()` or equivalent) **before** wrapping it in the scrollable container. A scrollable wrapper snapshots child positions at wrap time; wrapping still-unarranged content produces a permanently broken scroll region that a later arrangement pass elsewhere in the tree cannot retroactively fix.
- Reserve room for the scrollbar itself in the content's available width (Minecraft's default scrollbar is 6px wide) so scrollable rows don't visually collide with, or get obscured by, the scrollbar track.
- A scrollable region must stay usable by mouse wheel and by keyboard (Page Up/Down at minimum, arrow-key traversal if the contained widgets support focus traversal) — do not rely on click-and-drag as the sole scrolling input.
- Test scrolling at the smallest supported GUI scale/aspect ratio combination that actually forces scrolling to activate — a screen whose scroll path never triggers during development, because the dev's own window is large enough to fit everything, is not verified.

### Aspect Ratio & Window Size

16:9 is this project's default target and reference size for initial layout design, but every custom screen must remain fully usable outside it — Minecraft's window is freely resizable, and a meaningful share of players run something other than 16:9.

- Verify each custom screen at, at minimum: 16:9 (the reference), a narrower ratio (4:3, or a small/near-square resized window), and an ultrawide ratio (21:9 or wider). A layout computed relative to `width`/`height` per the Flex-Style Layout rule above should hold up across all three without manual per-ratio special-casing — if a screen needs ratio-specific branching to stay usable, treat that as a signal the layout math itself isn't actually proportional yet, not as a reason to add a branch.
- At narrow/small window sizes, prefer reflowing content — stacking what would be a horizontal row into a vertical column, or activating scrolling per the Scrollable Content rule above — over letting elements shrink past the button-height/text-size floors already established, or overlap/clip each other.
- At very wide (ultrawide) windows, don't stretch content edge-to-edge just because horizontal space is available. Cap a content region's width to a comfortable reading/interaction size and center it, the same restraint most vanilla Minecraft screens apply (their panels stay a fixed comfortable width even in a maximized ultrawide window). Unused side space at extreme aspect ratios is expected and acceptable; artificially stretched button rows or text lines are not.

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

### Config Field Tooltips: Label Describes, Input Field States Units

Every config field row in a settings/config `Screen` (see `minecraft-config-standards.md`) carries **two separate tooltips**, attached to two separate widgets — not one combined tooltip hung on the row as a whole:

- **Hovering the field's label** shows a tooltip giving the plain-language description of what the setting controls, followed by the exact key name that field corresponds to in the on-disk JSON file. A player (or a mod-pack author cross-referencing the JSON) must be able to hover any label and immediately know both *what it does* and *what to type/grep for* in the config file — never one without the other.
- **Hovering the field's input control** (the slider, text field, number box, etc. — not its label) shows a tooltip stating the unit the field's value is expressed in (ticks, seconds, blocks, percent, and so on). If a field is genuinely unitless (a boolean toggle, an enum/dropdown, a free-text name), no units tooltip is required on the input — do not invent a unit that doesn't apply just to satisfy this rule.

Both tooltips are real player-facing text and follow the same localization rule as everything else in this document — `Text.translatable(...)` with a lang key, never a hardcoded literal (see Text & Localization above). The JSON key name itself is not translated (it's a literal identifier, not prose), but the surrounding description text around it is.

```java
// Label tooltip: description + exact JSON key, as one translatable string
// (the key is interpolated as a %s argument, not concatenated as a literal).
fieldLabel.setTooltip(Tooltip.of(
    Text.translatable("config.mymod.spawn_rate.label_tooltip", "spawnRate")));
// lang: "config.mymod.spawn_rate.label_tooltip":
//   "How often this mob spawns, relative to vanilla spawn weight. JSON key: %s"

// Input-field tooltip: units only, attached to the control itself, not the label.
spawnRateSlider.setTooltip(Tooltip.of(
    Text.translatable("config.mymod.spawn_rate.unit_tooltip")));
// lang: "config.mymod.spawn_rate.unit_tooltip": "Percent (0-100)"
```

This is additive to, not a replacement for, the general tooltip rule above (icon-only controls, abbreviated text still need their own tooltips per "When Tooltips Are Required") — a config field row can end up with a label tooltip, an input-units tooltip, and (if the control is itself icon-only or abbreviated) a third tooltip layered from that general rule. Each covers a distinct question — what does this do, what key is it, what unit is it in — and collapsing them into a single tooltip on one widget loses the ability to answer just one of those questions without reading all three.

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

## Item ID Input Fields

Any GUI text field that asks the player to type an item ID — a `minecraft:stone`-style identifier, whether targeting `Registries.ITEM` or a modded registry — must offer live autocomplete/suggestions as the player types, matching the assistance players already get from Minecraft's own in-game command line. Vanilla's chat/command input is never a bare text field for this case: typing an item argument (`/give`, `/summon`, loot table and predicate commands, etc.) drives a filtered suggestion popup as you type, built on `net.minecraft.client.gui.screen.CommandSuggestor` (the same class backing `ChatScreen` and `CommandBlockScreen`). A raw `TextFieldWidget` with no suggestion list is a regression from that baseline — it forces the player to already know, and spell exactly right, a namespaced registry ID with zero help, when the game itself doesn't require that anywhere else an ID is typed.

- Drive the field from `CommandSuggestor` (or an equivalent suggestion-popup widget if the target Minecraft/Fabric version's class differs — confirm the exact constructor/API against the project's actual mappings jar rather than assuming it matches another version, the same caution as the `Layout` API note above) rather than hand-rolling a dropdown from scratch.
- Suggestions must filter case-insensitively and match on both the bare path (`stone`) and the full id (`minecraft:stone`), since the player may type either.
- Rebuild/filter the suggestion list from the *live* registry (`Registries.ITEM.getIds()`, or the relevant modded registry) rather than a hardcoded/baked-in list — modded and custom items must surface exactly like vanilla ones, and a static list goes stale the moment a new item is registered.
- The popup must be navigable and dismissible the same way the command line's is: selectable by click or Tab, dismissible with Escape, and updating on every keystroke — not only once the field loses focus.
- Applies anywhere a player types an item id in a custom screen — recipe editors, loot table/config editors, filter/whitelist fields, give-item debug tools, and similar — not just command-block-style screens.

```java
// Bad — plain text field, no assistance; the player must already know the
// exact namespaced id with zero help, unlike typing an item id anywhere
// in vanilla's own command line.
TextFieldWidget itemIdField = new TextFieldWidget(
    textRenderer, x, y, 120, 20, Text.translatable("gui.mymod.item_id"));
this.addDrawableChild(itemIdField);

// Good — CommandSuggestor drives the same live, filtered suggestion popup
// the player already sees typing an item id at the chat/command line.
TextFieldWidget itemIdField = new TextFieldWidget(
    textRenderer, x, y, 120, 20, Text.translatable("gui.mymod.item_id"));
this.addDrawableChild(itemIdField);

CommandSuggestor suggestor = new CommandSuggestor(
    client, this, itemIdField, textRenderer, /* isChatSuggestor */ false,
    /* slash-optional */ false, 0, 7, /* aboveOtherWidgets */ true, Formatting.GRAY);
suggestor.refresh();
itemIdField.setChangedListener(value -> {
    suggestor.setWindowActive(!value.isEmpty());
    suggestor.refresh();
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
