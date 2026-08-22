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

### Independent Group Centering, Not Shared-Tree Centering

> Discovered as a fix for a real reported bug (buttons visibly shifting position when switching tabs) in a sibling mod already following this standard. This extends the Layout Container Semantics guidance above rather than replacing it — that guidance covers a single `Layout` tree's internal composition; this covers screens built from *multiple* logically-separate trees.

When a screen has multiple logically-separate row groups — a tab row, a scrollable content region, a bottom button row — each group must be positioned independently against `this.width / 2` (or the relevant axis midpoint for vertical grouping), never assembled as children of one combined `Layout` whose overall computed size then determines a single shared offset for all of them.

A shared-tree approach computes one bounding size for the whole combined tree and centers that tree as a unit; every group inside it is positioned relative to that shared offset, not to the screen's actual midpoint. The moment any one group's content changes size — a tab switch that swaps in a wider/narrower content panel, a scrollable region gaining or losing rows — the combined tree's overall size changes, its shared offset shifts, and *every other group* visibly moves even though nothing about those other groups changed. This reads as a layout bug to the player (buttons that "jump" when switching tabs) even though nothing is technically broken — the layout did exactly what a shared centered tree does.

```java
// Bad — tabRow, content, and buttonRow are all children of one combined
// LinearLayout; the whole group is centered as a unit. Switching tabs
// changes content's width, which shifts the combined tree's centered
// offset, which visibly moves tabRow and buttonRow even though neither
// of them changed.
LinearLayout combined = LinearLayout.vertical();
combined.add(tabRow);
combined.add(content);
combined.add(buttonRow);
combined.arrangeElements();
FrameLayout.centerInRectangle(combined, 0, 0, this.width, this.height);

// Good — each group is positioned independently against the screen's own
// midpoint. Content resizing on a tab switch only ever affects content's
// own position; tabRow and buttonRow are computed from this.width / 2
// directly and never move.
tabRow.arrangeElements();
FrameLayout.centerHorizontally(tabRow, this.width);
tabRow.setY(TAB_ROW_Y);

content.arrangeElements();
FrameLayout.centerHorizontally(content, this.width);
content.setY(CONTENT_Y);

buttonRow.arrangeElements();
FrameLayout.centerHorizontally(buttonRow, this.width);
buttonRow.setY(this.height - BUTTON_ROW_MARGIN);
```

This is additive to the Layout Container Semantics rules above, not a replacement — a single group's *internal* composition (one `FrameLayout` slot per logical piece, content arranged before being wrapped) still applies to each group individually; this rule is about how the groups relate to each other and to the screen.

---

## Margins, Spacing & Responsive Layout

Every custom screen must reserve a fair outer margin and consistent inter-element spacing, and must lay out relative to the screen's actual current `width`/`height` rather than a hardcoded assumption — Minecraft's window is resizable and players run every aspect ratio from a narrow inset window to an ultrawide monitor, not just the 16:9 default this project targets.

### Margins & Spacing

- **Outer margin:** minimum 8px between the screen edge (or the containing panel/border texture's own edge, if the screen is drawn inside one) and the outermost widget on every side. 8px matches the edge margin vanilla's own screens use and reads comfortably at GUI Scale Auto without feeling cramped. A background panel's own texture inset counts toward this margin if present, but never reduces the *net* margin below 8px.
- **Inter-widget spacing:** minimum 4px between adjacent controls in the same row/column; step up to 8px between logically distinct groups (e.g. between a block of field rows and the button row beneath it) so grouping reads clearly without needing an explicit divider line. Set this once per layout via `LinearLayout.spacing(int)` rather than manually offsetting each child's position by hand.
- **Button height:** never below Minecraft's own default `ButtonWidget` height (20px). Shrinking button height to cram more rows onto the screen is the same anti-pattern the Scaling & Readability section already prohibits for text, and it degrades click-target size along with readability.
- **Button row width:** buttons in the same row default to equal width with consistent spacing between them (`LinearLayout` handles this directly — see Construction Method above), not ad hoc per-button sizing based on label length. A ragged, unevenly-sized button row reads as unfinished.

### Fixed Pixel-Width Columns for Repeating Field Rows

> Discovered as a fix for a real reported bug (misaligned columns) in a sibling mod already following this standard. This extends the Margins & Spacing rules above rather than replacing them — the "Button row width" rule above solves equal-width sizing *within* one row; this rule solves alignment *across* many rows stacked vertically, which equal-width row sizing alone does not address.

A settings screen with multiple field rows (label + control + reset button, etc.) must define its column widths as named constants — e.g. `ROW_WIDTH`, `LABEL_WIDTH`, `CONTROL_WIDTH`, `RESET_WIDTH` — and apply them uniformly to every row via explicit `.bounds(x, y, w, h)` calls or fixed-width widget constructors, rather than letting each widget size itself naturally from its label text.

Each field row is typically built independently (its own `LinearLayout.horizontal()` or hand-placed widgets), so there is no single parent container forcing consistent widths across rows the way `LinearLayout` forces consistent widths *within* a row. Left to size naturally, a label widget sized to its own text produces a different width for `"Spawn Rate"` than for `"Enable Particles"`, so the control that follows it lands at a different x on every row — a ragged, misaligned column even when the row-internal spacing is otherwise correct.

```java
// Bad — each row's label sizes itself from its own text, so the controls
// that follow land at a different x on every row, even though spacing
// between label and control is consistent within each row individually.
LinearLayout row1 = LinearLayout.horizontal().spacing(4);
row1.add(ButtonWidget.builder(Text.translatable("config.mymod.spawn_rate"), b -> {}).build());
row1.add(sliderWidget);

LinearLayout row2 = LinearLayout.horizontal().spacing(4);
row2.add(ButtonWidget.builder(Text.translatable("config.mymod.enable_particles"), b -> {}).build());
row2.add(toggleWidget);

// Good — named constants applied uniformly via explicit bounds, so every
// row's label/control/reset columns line up regardless of label text length.
private static final int ROW_WIDTH = 200;
private static final int LABEL_WIDTH = 100;
private static final int CONTROL_WIDTH = 80;
private static final int RESET_WIDTH = 20;

Text spawnRateLabel = Text.translatable("config.mymod.spawn_rate");
this.addDrawableChild(ButtonWidget.builder(spawnRateLabel, b -> {})
    .bounds(x, y, LABEL_WIDTH, 20).build());
this.addDrawableChild(sliderWidget); // constructed with CONTROL_WIDTH, at x + LABEL_WIDTH + spacing
this.addDrawableChild(resetButton);  // constructed with RESET_WIDTH, at row's right edge
```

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
- **Compute the available height from known fixed reserved space, not from a shared layout's emergent size.** When wrapping content in `ScrollableLayout`, the height passed to its constructor must be derived from `this.height` minus named constants for whatever fixed-height chrome surrounds it (a header row, a footer/button row, top/bottom margins) — not from measuring some other part of the same shared `Layout` tree, whose size can change for reasons unrelated to how much room the scroll region should get. Deriving it from a sibling's emergent size ties the scroll region's height to that sibling's content, so the scroll region silently grows or shrinks whenever the sibling does, independent of the actual available screen space. *(Discovered as a fix for a real reported bug — content not fitting at 16:9 — in a sibling mod already following this standard; this extends the Scrollable Content rules above rather than replacing them.)*

```java
// Bad — scrollable height derived from measuring another part of the tree;
// if headerGroup's own height changes (e.g. a longer title wraps to two
// lines), the scroll region's available height silently changes too, for
// a reason that has nothing to do with actual available screen space.
int availableHeight = this.height - headerGroup.getHeight() - footerGroup.getHeight();
ScrollableLayout scrollable = new ScrollableLayout(content, availableHeight);

// Good — available height computed from this.height minus named constants
// for the fixed-height chrome around it, independent of any other part of
// the tree's emergent size.
private static final int HEADER_HEIGHT = 24;
private static final int FOOTER_HEIGHT = 28;
private static final int TOP_MARGIN = 8;
private static final int BOTTOM_MARGIN = 8;

int availableHeight = this.height - HEADER_HEIGHT - FOOTER_HEIGHT - TOP_MARGIN - BOTTOM_MARGIN;
ScrollableLayout scrollable = new ScrollableLayout(content, availableHeight);
```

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

**Every `Label` and `Button` in a custom screen must have a tooltip — no exceptions for a plainly-labeled control.** Earlier drafts of this standard exempted a "clearly-labeled text button whose translatable label already states its full action" (e.g. `Save`, `Cancel`) from needing one; that carve-out is removed. A tooltip is required even when the label is unambiguous, so tooltip coverage doesn't depend on a case-by-case judgment call about whether a given label counts as "self-evident enough" — that judgment call is exactly where coverage gaps crept in. This applies specifically to `Label`s and `Button`s (including plain text buttons); it does not create a requirement for non-interactive, non-label decorative elements (background textures, divider lines, panel art) that are neither.

- **Anything interactable** without immediately self-evident behavior from its label alone — icon-only buttons, sliders, toggles — still needs a tooltip, as before; this was already required and remains so.
- **Abbreviated or symbolic UI text** — same rule as the Unity standard: any abbreviated unit/measurement shown in the UI must have a tooltip spelling out the full meaning.
- **Every other `Label` and `Button`**, including a plainly-labeled text button like `Save`, `Cancel`, or `Close` — a tooltip is required even though the label alone would otherwise be understandable. Restate the action in the tooltip rather than leaving it blank or duplicating the label verbatim with no added information (e.g. a `Save` button's tooltip can note *what* gets saved and to where, not just repeat the word "Save").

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

## Toggle & Enum Fields: Prefer `CycleButton`

> Discovered as a fix for a real reported bug (inconsistent click/label behavior across settings rows) in a sibling mod already following this standard.

A boolean or fixed-enum-valued field must use `CycleButton.onOffBuilder(...)` (for booleans) or `CycleButton.builder(...).withValues(...)` (for a fixed set of enum values) rather than a plain `ButtonWidget` whose label text is manually re-rendered on every click to show the current value. A hand-rolled toggle button re-implements, and easily gets subtly wrong, several things `CycleButton` already provides:

- The vanilla-standard "Label: Value" combined display (e.g. `Enable Particles: ON`), matching how every other vanilla options screen presents a toggle — a hand-rolled label string is an easy place for that formatting to drift row-to-row.
- Consistent click behavior (left-click advances, right-click reverses) and narration text describing both the field and its current value, generated automatically rather than authored per-field.
- An `active`-gating pattern for read-only/non-interactive states (`.build()` widgets support `.active = false` the same as any `ClickableWidget`) without extra bookkeeping to separately track "is this field currently editable" alongside "what is this field's current value."

```java
// Bad — hand-rolled toggle; label text must be manually re-rendered on every
// click, and click/narration/disabled-state behavior are all reimplemented
// rather than inherited from a shared, tested widget.
boolean[] enabled = { config.particlesEnabled };
ButtonWidget toggle = ButtonWidget.builder(
    Text.literal("Enable Particles: " + (enabled[0] ? "ON" : "OFF")),
    b -> {
        enabled[0] = !enabled[0];
        b.setMessage(Text.literal("Enable Particles: " + (enabled[0] ? "ON" : "OFF")));
        config.particlesEnabled = enabled[0];
    }).build();

// Good — CycleButton owns the value, the "Label: Value" display, click
// behavior, and narration; the callback only needs to react to the change.
CycleButton<Boolean> toggle = CycleButton.onOffBuilder(config.particlesEnabled)
    .build(Text.translatable("config.mymod.enable_particles"),
        (button, value) -> config.particlesEnabled = value);
```

For a fixed-enum field (not just boolean), `CycleButton.builder(Enum::displayName).withValues(MyEnum.values())` gives the same benefits — do not hand-roll a "click to advance through values" button for an enum any more than for a boolean.

---

## Confirm/Dialog Screens

> Discovered as a fix for a real reported bug (message text overflowing/overlapping the button row) in a sibling mod already following this standard.

A confirm/dialog screen presenting a message plus multiple buttons (a "delete this?" confirmation, a "discard changes?" prompt) must use `MultiLineTextWidget` for the message, not `StringWidget` — `StringWidget` does not wrap, so any message longer than the dialog is wide either overflows past the dialog's edges or gets silently truncated, and neither is acceptable for a message the player is meant to read before making a destructive choice.

- Size the `MultiLineTextWidget` wider than the button column beneath it — dialog messages are typically full sentences and need more horizontal room than a row of short button labels does.
- Group the message and the button row in a `LinearLayout` using `LinearLayout.defaultCellSetting().alignHorizontallyCenter()` so the wider message and the narrower button row still share a single visual centerline, rather than each being centered against a different reference width and reading as misaligned relative to each other.

```java
// Bad — StringWidget doesn't wrap; a longer confirmation message overflows
// past the dialog's edges instead of wrapping to a second line.
StringWidget message = new StringWidget(
    Text.translatable("gui.mymod.confirm_delete_message"), textRenderer);

// Good — MultiLineTextWidget wraps at its given width, sized wider than the
// button row beneath it, with both centered on a shared centerline.
MultiLineTextWidget message = new MultiLineTextWidget(
    Text.translatable("gui.mymod.confirm_delete_message"), textRenderer)
    .setMaxWidth(220);

LinearLayout dialog = LinearLayout.vertical().spacing(8);
dialog.add(message, LinearLayout.createLayoutSettings());
dialog.add(buttonRow, LinearLayout.defaultCellSetting().alignHorizontallyCenter());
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
