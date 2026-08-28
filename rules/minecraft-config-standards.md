# Minecraft Mod Config Standards

These standards apply to any Fabric mod (see `fabric-mod-standards.md`) that exposes configurable settings — i.e. anything that would otherwise live only in a hand-edited JSON file under `config/`. They cover which surfaces a config field must be reachable from (GUI, commands, on-disk JSON) and how to keep those surfaces from drifting out of sync with each other. For custom `Screen`/`ClickableWidget` construction see `minecraft-gui-standards.md`; for the client/server command dispatcher split see the Commands section of `fabric-mod-standards.md`.

---

## Core Requirement: A Config GUI Is Mandatory

**Any mod with configurable settings must ship an in-game config `Screen`.** This is not an optional nice-to-have gated on time or scope — a mod with settings and no GUI is an incomplete implementation, the same way `fabric-mod-standards.md` treats a Screen opened without narration support as incomplete rather than a polish item. Hand-editing JSON is not an acceptable substitute for the primary player-facing audience: most players will never open the mod's config file, and expecting them to is not a real config surface.

Build the screen per `minecraft-gui-standards.md` (layout/rendering/logic separation, translatable text, tooltips/narration, GUI-scale testing). It reads and writes the same config object the JSON loader and any commands operate on — see Core Principle below. The screen is a **single, consolidated** entry point — see Consolidated GUI below — not a separate client screen and a separate server/admin screen a player has to know to look for.

---

## Classify Every Field: Client-Authoritative or Server-Authoritative

Before a field gets a GUI control, a command, or a JSON entry, classify it as one of:

- **Client-authoritative** — governs only the local player's own experience and has no bearing on world/gameplay state other players see (HUD toggles, keybind-adjacent preferences, purely cosmetic render options, "do I want to see this mod's particle effects" style toggles). Source of truth is a **client-side** config file, never synced to or validated by the server.
- **Server-authoritative** — governs world/gameplay state that must be consistent for everyone connected (balance values, drop rates, whether a mechanic is enabled at all, anything the server enforces). Source of truth is the **server's** (or, in singleplayer, the integrated server's) config file. If clients need to know the current value (to render UI correctly, to predict behavior), it is synced out via a Fabric networking payload — see Version Networked Config Together below — never inferred or defaulted client-side.

This classification is not cosmetic — it determines which command root the field's command lives under (see below), which GUI tab it's placed on, and whether it needs a sync payload at all. Do it explicitly per field (a doc-comment on the field, or a column in the spec) rather than deciding ad hoc during implementation; a field that's ambiguous between the two almost always turns out to be server-authoritative once you ask "does this need to be the same for every player."

**Before writing a GUI control for a server-authoritative field, locate the mod's existing config screen and extend it — do not default to building a new one.** The Core Requirement above states the screen must be single and consolidated, but that's a property of the finished mod; it doesn't by itself stop an implementer mid-task from reaching for a new `Screen` subclass when adding fields feels like it wants its own layout. Check for an existing config screen (grep for `extends Screen` under `client/screen/`, or check the Mod Menu factory / `gui` command target from Consolidated GUI below) before writing one. If a screen already exists, add the new field's controls to its admin tab; only build a new screen if none exists yet.

### Command Roots: `<modid>` (Client) vs `<modid>-admin` (Server)

Give the two categories entirely separate command roots rather than picking disjoint sub-literals under one shared root:

- **`/<modid> ...`** — the client root, registered through `ClientCommandRegistrationCallback`. This is where the GUI-opening command lives (`/<modid> gui`) along with any client-authoritative setting commands. Nothing registered here ever reaches the server.
- **`/<modid>-admin ...`** — the server root, registered through `CommandRegistrationCallback`, e.g. `/flightpotion-admin config <key> <value>`. This is where every server-authoritative setting's command lives.

This is a stronger fix than the earlier "just pick a disjoint literal" rule (see the Commands section of `fabric-mod-standards.md` for the underlying collision mechanics). Because the client only ever registers nodes under the bare `<modid>` root, it structurally cannot match — even partially — anything typed under `<modid>-admin`; Brigadier's client-side match attempt fails at the very first literal, so the input falls through to the server unconditionally. That guarantee holds regardless of how the server-side subcommand tree grows later, whereas hand-picking a non-colliding sub-literal (`gui` vs. `config`) has to be re-verified by hand every time either tree changes shape. **Never register a server-effecting command under the bare `<modid>` root** — the moment a server command lands there, it's one accidental client-side literal away from being shadowed again.

The `-admin` suffix is a **routing convention, not an automatic permission boundary** — Brigadier does not derive a permission check from a literal's name, so `.requires(...)` must still be added explicitly to every command under this root. What's not optional is *whether* to add it: every `-admin` command must be op-gated (see CLI section below) — the suffix guarantees correct dispatch to the server, the explicit `.requires(...)` call is what actually restricts it to operators.

### Both Roots Get Their Own `gui` Subcommand, Landing on Their Own Tab

Register `gui` under both roots: `/<modid> gui` opens the consolidated config screen (see Consolidated GUI below) landing on the **client** tab; `/<modid>-admin gui` opens the same screen landing on the **admin** tab. They open the same screen instance construction path (same as the Mod Menu factory below) — only the tab they land on differs.

Because `/<modid>-admin ...` is a real server command, its executor runs with a `ServerCommandSource` that has no client-rendering context at all — it cannot call a client-only API to open a `Screen` directly the way a `ClientCommandRegistrationCallback` handler can. Its handler must instead send a clientbound networking payload to the invoking player's client (only when the command source is an actual player — return a command-feedback error for console/RCON sources, since there's no client screen to open on their behalf) instructing that client to open the config screen already positioned on the admin tab. This reuses the same sync-payload path already used to carry server-authoritative values to clients (see Version Networked Config Together) — it's the natural place to also carry a "open your screen on this tab" instruction.

`/<modid>-admin gui` is itself an `-admin` command, so per the CLI section below it is op-gated like everything else on that root — it is a convenience deep-link for operators, not a general-purpose navigation command. A non-op player cannot use it to jump straight to the admin tab; they still reach that tab, in whatever visibility the mandatory read-only setting below allows, by opening the screen via the plain (non-gated) `/<modid> gui` command and switching tabs within it, since tab-switching inside an already-open screen is a pure client-side UI action and involves no command at all.

### Soft Dependency on Mod Menu

Add a soft dependency on Mod Menu (`modmenu`) in `fabric.mod.json`'s `depends`/`suggests` (soft — the mod must run correctly with Mod Menu absent) and implement `ModMenuApi#getModConfigScreenFactory()` to return the **same screen construction path** the client command uses, not a second, separately-maintained construction path:

```java
// ModMenu integration — client-only class, registered via the "modmenu"
// entrypoint in fabric.mod.json, not referenced from main/client init.
public final class MyModMenuIntegration implements ModMenuApi
{
    @Override
    public ConfigScreenFactory<?> getModConfigScreenFactory()
    {
        // Same factory the "/mymod gui" client command calls — one
        // construction path, two entry points into it. This screen
        // internally hosts both the client and server tabs; see
        // Consolidated GUI below.
        return MyModConfigScreen::create;
    }
}
```

```java
// fabric.mod.json
"entrypoints": {
    "modmenu": [ "com.onthehill.mymod.client.MyModMenuIntegration" ]
},
"depends": {
    // omit or mark optional per fabric.mod.json schema — modmenu absent
    // must not prevent the mod from loading or from being used at all
}
```

---

## CLI: Cover the Settings Most Likely to Be Adjusted

Not every field needs a command path — but the settings most important or most likely to be tweaked live (balance values, toggles an admin adjusts per-world, anything a server operator would want to change without a client present) must be reachable through a command. Which root it lives under follows directly from the classification above: a server-authoritative setting's command lives under `/<modid>-admin ...` (`CommandRegistrationCallback`); a client-authoritative setting's command, if it gets one, lives under the plain `/<modid> ...` client root.

`/<modid>-admin` commands are what make server-authoritative settings reachable over RCON as well as in-chat: RCON executes against the server's own command dispatcher, so anything registered there is automatically RCON-reachable with no separate integration. A client-only command is not RCON-reachable at all — one more reason a server-authoritative setting must never be implemented as only a client command.

**Every command registered under `/<modid>-admin` — including its own `gui` subcommand — requires operator permission.** This is not a per-field implementer choice: `-admin` is specifically the server-authoritative/administrative root, so gate all of it uniformly with `.requires(source -> source.hasPermissionLevel(N))` (pick one `N` for the mod, or a higher level for a subset of especially sensitive settings if warranted) rather than deciding field-by-field whether to bother. A non-op player is expected to be refused at the command level for anything under this root, full stop; their only path to *seeing* server settings, if the mandatory setting below allows it, is the read-only GUI view — never the command tree.

---

### Singleplayer/LAN Host Is Exempt From Op-Gating

The op-gating rule above (`.requires(source -> source.hasPermissionLevel(N))` on every `/<modid>-admin` command) assumes a trust boundary between the server owner and untrusted remote clients — a concept that only exists in multiplayer. Applied literally to a singleplayer world, it locks the host out of their own mod's settings: a freshly created world defaults to "Allow Cheats" off, which means vanilla never auto-grants the local player operator status, so a plain `hasPermissionLevel(N)` check sees permission level 0 for the host — indistinguishable from a non-op player on someone else's dedicated server. Requiring the host to enable cheats just to reach their own `-admin` commands (with unrelated side effects like disabling achievements) is not a real permission boundary; it is the standard's own gating rule misfiring against a player who has no one else to be untrusted relative to.

**Every `-admin` permission check must special-case `MinecraftServer#isSingleplayer()` before falling back to the real op/permission check:**

```java
// Bad — locks out a singleplayer host with cheats off, since a fresh
// integrated server grants permission level 0 to the local player.
private static boolean hasPermission(final CommandSourceStack source)
{
    return Permissions.check(source, "mymod.admin", PermissionLevel.GAMEMASTERS);
}
```

```java
// Good — the integrated-server host (and any LAN guest) is always
// permitted; the real permission check only runs against a genuine
// dedicated server's remote clients.
private static boolean hasPermission(final CommandSourceStack source)
{
    final MinecraftServer server = source.getServer();
    if (server.isSingleplayer())
    {
        return true;
    }
    return Permissions.check(source, "mymod.admin", PermissionLevel.GAMEMASTERS);
}
```

Apply this same `isSingleplayer()` special-case everywhere the standard elsewhere gates on op/permission status for a server-authoritative field: the `-admin` command tree's `.requires(...)` checks (CLI section above), the admin GUI tab's interactive-vs-read-only presentation (Consolidated GUI below), and what the sync payload includes for the mandatory non-op read-only setting (below) — all of them should treat the singleplayer/LAN host as permitted, full stop, rather than running the real check against them.

**"Open to LAN" counts as `isSingleplayer()` too, and that is deliberate, not an oversight.** `MinecraftServer#isSingleplayer()` returns `true` for both a true singleplayer world and one opened to LAN — the same case `fabric-mod-standards.md`'s "Singleplayer and LAN Fire the Same Lifecycle Events" note already treats as one throughout that file. A player who opens their world to LAN is choosing to extend host-level trust to whoever joins; LAN guests get the same exemption as the host himself under this rule. If a mod ever needs a narrower exemption that covers the host but not LAN guests, that is a deliberate deviation from this rule requiring its own justification in the spec — not the default.

---

## Mandatory Setting: Non-Op Read-Only View of Server Settings

Every mod must define one additional server-authoritative setting: whether non-op players are permitted a **read-only** view of server-authoritative settings at all. It follows the same rules as any other server-authoritative field (getter/setter, stored in the server JSON, settable via an op-gated `-admin` command, synced to clients) — but its value governs what the server is willing to *send* a non-op client in the first place, not merely what the client chooses to render, so treat it as gating the sync payload's contents, not as a pure UI toggle.

- **Default: `true`** — non-op players can see a read-only view by default. A mod author has to deliberately turn this off; it must never come out disabled by omission.
- When `true`: the server includes real, current values for server-authoritative fields in the sync payload sent to every connected client, regardless of that client's permission level. The admin tab renders those real values.
- When `false`: the server must not include those values in the sync payload for a non-op client at all — hiding them only in the rendered UI is not sufficient, since the underlying payload is inspectable independently of what the client chooses to draw. A client that hasn't been sent the values has nothing to render, greyed out or otherwise.

---

## Consolidated GUI: One Screen, Client/Server Tabs

Ship **one** config screen (one command opens it, one Mod Menu entry point returns it), internally split into tabs/pages by the same client-vs-server classification used for command roots — not two separate screens the player has to know to look for, and not one flat list mixing both kinds of field. Use Minecraft's tab-widget support (or a hand-rolled paged layout per the layout guidance in `minecraft-gui-standards.md`) to give a "Client" tab and a "Server"/"Admin" tab (or further sub-tabs within each, if a mod's config is large enough to warrant it).

- **Tabs are drawn along the authority line, not by arbitrary category.** A client tab holds only client-authoritative fields; a server tab holds only server-authoritative fields. Putting a server-authoritative field on the client tab (or vice versa) defeats the point of having classified fields in the first place, and it's exactly the kind of mistake the Core Principle checklist below is meant to catch.
- **The server tab reflects synced, confirmed-current server state — never a locally-cached default rendered as if it were live.** The screen must read server-authoritative values from the sync payload the server actually sent (see Version Networked Config Together), not from whatever was last saved to a client-side file. If that sync hasn't happened yet (e.g., not yet connected to a world, or the server hasn't sent it), the server tab shows a loading/unavailable state rather than stale or default values.
- **The admin tab's presentation follows the mandatory read-only setting above, combined with the viewer's own op status.** The real security boundary is always the `.requires(...)` check on each `-admin` command (see CLI section) plus the server's choice of what to include in the sync payload (see the mandatory setting above) — the GUI only reflects what the server actually told this client, never something guessed or assumed client-side. Three cases:
  - **Viewer is op:** the admin tab is fully interactive — every control is enabled and editable, and writes go out as `-admin` commands/payloads as described above.
  - **Viewer is not op, and the read-only setting is `true`:** the admin tab renders every field with its real, server-synced value, but every control is disabled/greyed out — visible, not interactive — and a note is shown near the top of the tab stating the player does not have operator permission and cannot change these settings.
  - **Viewer is not op, and the read-only setting is `false`:** the admin tab shows no settings at all. Replace the tab's entire content with a single centered message stating the player does not have operator permission. There's nothing to grey out here because the server never sent the underlying values to this client to begin with.
- **Saves route to the correct source of truth per tab**, even though both tabs live in the same in-process screen: a client-tab save writes straight to the client-side config object/file; a server-tab save is sent to the server as a command execution or dedicated network payload — it is never written directly to a local file, because the client is not the source of truth for that data.

This extends the Multi-Surface State Freshness rule below: switching between tabs must not carry an unsaved edit from one tab's data-authority domain into the other, and the server tab in particular must treat its displayed values as potentially stale the moment it's reopened — another admin could have changed server state via RCON in the meantime.

---

## Reset Controls: Per-Field and Section-Wide

Every config field exposed in the GUI ships with an adjacent **reset-to-default** control, and every tab/section of the consolidated screen (see Consolidated GUI above) additionally ships one **section-wide reset** control that reverts every field on that tab back to its default in a single action. Neither is optional polish — a config screen that lets a player change a value but gives them no way to discover or recover its original value is an incomplete implementation, the same category of gap as shipping no config GUI at all (see Core Requirement above).

- **Every field needs a defined default, not just a getter/setter.** Add a `defaultValue()` (or equivalent) alongside the getter/setter pair the Core Principle section below already requires — a reset button has nothing to reset to without one. Define it once on the config object so the GUI's per-field reset, the section-wide reset, and JSON-load fallback-on-missing-key all read the same constant rather than each hardcoding their own copy of "what counts as default."
- **Per-field reset only edits the screen's pending state, not a save.** Clicking a field's reset button sets that control back to the field's default value in the currently-open screen, exactly as if the player had typed/toggled it there themselves — it does not write through to disk or to the server on its own. It participates in the screen's normal Save flow like any other edit (see Apply Atomically below).
- **Section-wide reset touches every field visible on that tab, and only that tab.** A "Reset All" on the client tab reverts client-authoritative fields; the equivalent control on the admin tab reverts only server-authoritative fields on that tab. A section-wide reset must never reach across tabs — that's the same tab/authority-line violation the Consolidated GUI section above already prohibits for individual field placement.
- **Admin-tab resets are still writes, and follow the same authority rules as any other admin-tab edit.** A non-op viewer sees the admin tab's controls — including its reset buttons — disabled/greyed-out under the same three-case rule Consolidated GUI describes above; a section-wide reset on the admin tab, once saved, goes out through the same op-gated `-admin` command/payload path a normal field edit would, never as a silent local write.
- **Both reset actions are undoable up to the next Save.** Since reset only edits in-screen pending state (see above), a player who resets a field or an entire section by mistake can still back out by navigating away without saving, the same as any other unsaved edit.

### Field Row Layout: Label, Value-Only Control, Reset — All Reset Buttons Aligned

Every field row uses three fixed-width columns, left to right: a **label** (the portion of the row's text that never changes for that field, e.g. "Keybind Item Requirement"), a **control** showing only the current value (e.g. "Hotbar" — not the label baked into the same widget as "Keybind Item Requirement: Hotbar"), and this field's own **reset button**. All three columns use the same fixed pixel widths on every row in the tab/section, so every row's reset button lands at the exact same X coordinate — the reset buttons read as one aligned column down the right edge of the screen, not scattered at whatever X each row's own label/value text happened to push it to.

- **Separate the label from the value in the control itself.** A `CycleButton` (or equivalent toggle/enum control) defaults to rendering `"Label: Value"` as one combined string — call its `displayOnlyValue()` builder method (or the equivalent on whatever widget kit the project uses) so the control shows only the value, and place the label as its own separate `StringWidget` (or equivalent) immediately to its left. This is what makes the fixed-column alignment possible: a combined "Label: Value" string's length depends on the value's current selection, so its column width would need to change per-row and per-selection — splitting them lets both columns stay a fixed width regardless of which value is currently selected.
- **Give the label column a comfortable fixed width, not the longest label's full width.** Sizing the label column to fit the single longest label on the screen wastes horizontal space on every shorter-labeled row. Pick a width that fits most labels comfortably and let the scrolling-text rule below handle the rest.
- **A label (or any other fixed-width text) that doesn't fit its column scrolls into view, per the Scrollable Content rules in `minecraft-gui-standards.md`** — the same standard's Text Legibility principle applies to a fixed-width label the same way it applies to a scrollable content region: text a player cannot fully read is not readable text. Where the widget kit provides one (e.g. vanilla's `StringWidget#setMaxWidth(int, TextOverflow.SCROLLING)`), use its built-in scrolling/marquee overflow mode rather than silently clipping or hand-rolling a truncation-with-ellipsis scheme — a label that's cut off with no way to see the rest is a worse outcome than a label that takes an extra moment to read as it scrolls.
- **A section-wide "Reset All" reads as words, not an icon**, per the project owner's explicit preference established for this pattern — `Text.translatable("gui.mymod.reset_section")` rendered as the button's own label (e.g. "Reset All"), not an icon-only button relying on a tooltip to explain itself. Per-field resets may still use a small icon-only button (see the existing icon-button pattern in this file's sibling `minecraft-gui-standards.md`) since a whole column of them repeating "Reset" as text on every row would be noisier than one recognizable icon repeated down that column; a section-wide reset has no such repetition problem since it appears once.

```java
// Per-field row: label (own widget, fixed LABEL_WIDTH, scrolling if it
// overflows), value-only control (fixed CONTROL_WIDTH), and this field's own
// reset button (fixed RESET_WIDTH, always the row's last child) — together
// filling ROW_WIDTH, so every row's reset button lands at the same X.
LinearLayout row = LinearLayout.horizontal().spacing(INTRA_ROW_SPACING);

StringWidget label = new StringWidget(LABEL_WIDTH, ROW_HEIGHT, fieldLabelText, font);
label.setMaxWidth(LABEL_WIDTH, StringWidget.TextOverflow.SCROLLING);
row.addChild(label);

CycleButton<SomeEnum> control = CycleButton.builder(SomeEnum::displayName, currentValue)
    .withValues(SomeEnum.values())
    .displayOnlyValue() // value only — the label above already carries the field's name
    .create(0, 0, CONTROL_WIDTH, ROW_HEIGHT, fieldLabelText, (button, newValue) -> { /* ... */ });
row.addChild(control);

row.addChild(ButtonWidget.builder(
    Text.translatable("gui.mymod.reset_field"),
    button -> fieldControl.setValue(MyModConfig.SPAWN_RATE.defaultValue())
).build());

// Section-wide reset: full-width text button, words not an icon, reverts
// every field on the currently-active tab's pending state.
Button.builder(
    Text.translatable("gui.mymod.reset_section"), // e.g. "Reset All"
    button -> currentTab.getFields().forEach(f -> f.setValue(f.defaultValue()))
).bounds(0, 0, ROW_WIDTH, ROW_HEIGHT).build();
```

---

## Save & Close: Dirty-State Tracking and Confirm-on-Close

The consolidated screen's button row places **Save** immediately next to **Close** — per the equal-width/consistent-spacing button-row default in `minecraft-gui-standards.md` — never separated across the screen or hidden behind a different control, since they're the two most common ways a player ends the screen.

- **Track a dirty flag** — true the moment any field's pending value differs from its last-saved (client tab) or last-synced-confirmed (admin tab, see Consolidated GUI above) value, false immediately after a successful Save, and false again if a reset control (see Reset Controls above) brings every field back to matching that same baseline. Compare against the actual last-saved/last-synced value, not the field's default — resetting a field to its default does not by itself clear the dirty flag unless the last-saved value happened to equal that default too.
- **Intercept Close when dirty.** Close covers every path back to the parent screen — the screen's own close button, Escape, and any other UI element that would exit the screen. If the dirty flag is set at the moment Close is triggered, do not close immediately; open a confirmation prompt instead. Never silently discard unsaved edits, and never silently save on the player's behalf without asking — both are surprising, unrecoverable-feeling behavior from the player's side.
- **The confirmation prompt offers exactly three actions, no more and no fewer:**
  - **"Save and Close"** — runs the same Save path the Save button uses (per-tab routing to the client file vs. the admin command/payload, per Consolidated GUI above), then closes the screen once that save completes or is acknowledged.
  - **"Close without Saving"** — discards all pending edits and closes without writing anything.
  - **An "X"/cancel in the corner** — dismisses the prompt and returns to the still-open config screen with every pending edit intact. This is not a third destructive choice sitting alongside the other two; it's "never mind," and must not itself close the screen or touch any field.
- **If the dirty flag is false, Close exits immediately with no prompt.** A confirm-on-close prompt on an unmodified screen is the same confirmation-fatigue anti-pattern as an overused warning dialog — it trains players to click through prompts without reading them. Reserve the prompt for when there is actually something the player could lose.
- **The prompt is itself subject to the same GUI rules as any other screen** — translatable text, tooltips/narration, and GUI-scale readability all apply (see `minecraft-gui-standards.md`). It is not an exempt system dialog just because it's short-lived.

```java
// Dirty tracking: compare against last-saved/last-synced baseline, not default.
private boolean isDirty()
{
    return !currentPendingValues().equals(this.lastSavedValues);
}

@Override
public void close()
{
    if (isDirty())
    {
        // Opens a confirm screen; does NOT close this screen yet.
        this.client.setScreen(new ConfirmSaveScreen(this,
            this::saveThenClose,      // "Save and Close"
            this::discardAndClose,    // "Close without Saving"
            () -> this.client.setScreen(this) // "X" — return here, nothing changed
        ));
        return;
    }
    super.close();
}
```

---

## Core Principle: No Field Reachable From Only One Surface

A mod's config typically has three surfaces once the above is implemented: the GUI screen (on the correct tab per its client/server classification), a command (under the correct root — `<modid>` or `<modid>-admin` — per that same classification), and the on-disk JSON file. No field may be reachable from only one of them. If a value can be hand-edited in JSON but has no equivalent GUI control, or is settable from the GUI but has no command path despite being an important/frequently-adjusted setting (see CLI section above), treat that as a bug, not a partial feature. At minimum, every field needs: a getter, a setter, a defined default value (see Reset Controls above), a GUI control on the correct tab with its own reset-to-default button, a command path under the correct root (for fields the CLI section above says need one), and validation enforced in exactly one shared place every surface calls into.

Audit parity field-by-field, not surface-by-surface — "does field X have a getter, a setter, a GUI control, and a command path" catches drift that "does the screen look complete" does not.

### Centralize Validation, Don't Duplicate It

Every write path — the GUI's save handler, each config command's executor, and JSON deserialization on load — must call the same validation function rather than re-implementing range checks inline in three places.

- **Rejection messages name the field and state its bounds.** A shared `describeViolations(...)`-style helper, built once and called from all three surfaces, keeps error text in sync: which field, its min/max, and what was actually supplied. "That value was rejected" with no detail forces the player to guess-and-check.
- **Report every violation, not just the first.** If a JSON edit or a batched command sets two fields out of range at once, say so for both.
- Different surfaces validate differently by default — a Brigadier ranged-integer argument type gets bounds-checking for free from its own parser, while a bare `StringArgumentType.word()` (needed to support a unit suffix like `500c`) gets none, and a hand-edited JSON value gets none at all until the shared validator runs on load. When auditing parity, check each surface's actual parsing mechanism, not just whether a control/subcommand/field exists — a field with weaker validation on one surface than another is still a parity gap.

### Apply Atomically

Validate the complete proposed set of changes before writing anything — whether that's every field on a GUI screen's "Save" press, every key/value pair in one command invocation, or every field in a freshly-loaded JSON file. Partial application (some fields saved, others silently dropped) leaves the config in a state nobody actually asked for and is confusing to reconstruct after the fact.

### Bundle Related Fields Into One Value Type

Once a method's parameter list starts mirroring the config object's own field list, transposition errors become easy and diffs get hard to review ("which field is actually being read here"). Bundle related fields into a single record/DTO as soon as this happens — the GUI, the command executor, and the JSON (de)serializer all pass/receive the bundle, not N loose primitives.

### Guard Against Side-Effect Leakage

If any config field triggers a side effect when changed (invalidating a cache, resetting tracked state, forcing a recompute), that check and the "did anything relevant change" comparison usually sit close together in code — easy to accidentally widen when a new field lands nearby. Whenever a new field is added to a config object that already has side-effecting fields, write an explicit negative test proving the new field's change does **not** trigger side effects reserved for other fields. Don't rely on the side-effect code "obviously" only checking what it always checked.

### Version Networked Config Together

If any config value is synced client/server over a Fabric networking payload (see the Networking section of `fabric-mod-standards.md`), and that payload's type already carries a version-style identifier, adding or changing a config field is a breaking change to the whole payload group — bump every coupled payload identifier together in the same change, even if only one payload's field list actually changed. Bumping only the one you touched leaves the pair internally inconsistent and produces a confusing partial-mismatch failure instead of a clean "client/server out of date" signal.

### Multi-Surface State Freshness

If the config GUI is split across multiple screens/tabs, each screen must independently load fresh, confirmed-current state when it opens — never assume another open screen's currently-edited-but-unsaved values are available. Saving from one screen should compose that screen's own edited fields with the last known confirmed values for fields it doesn't own, not with another screen's in-memory unsaved state. The same applies across surfaces generally: a command executed while the GUI is open should not be clobbered by a stale GUI "Save" a moment later, and vice versa — always write against freshly-read state, not a value cached at screen-open or command-registration time.

### Coordinate Parallel Work on a Shared Surface

When two specs or agents both add fields to the same config screen, command group, or JSON schema, each author's assumption about current layout/key ordering goes stale the moment the other lands first. Any spec that adds to a shared config surface should instruct the implementer to verify that surface's actual current state before adding to it, rather than hard-coding an assumed layout from spec-authoring time.

---

## Checklist

For any config field, before calling it done:

- [ ] The field has been explicitly classified as client-authoritative or server-authoritative
- [ ] Getter and setter both exist on the shared config object
- [ ] Reachable and settable from the in-game config GUI, on the tab matching its classification (never mixed onto the other tab)
- [ ] The field's label has a tooltip stating its description plus its exact on-disk JSON key name, and (if it has a meaningful unit) its input control has a separate tooltip stating that unit — see Config Field Tooltips in `minecraft-gui-standards.md`
- [ ] The field has a defined default value (`defaultValue()` or equivalent), read by the GUI's per-field reset, the tab's section-wide reset, and JSON-load fallback alike — not three separate hardcoded copies
- [ ] The field's GUI control has an adjacent reset-to-default button, and the field is included in its tab's section-wide "Reset All" control
- [ ] If it's among the most important/likely-to-be-adjusted settings: reachable and settable from a command under the root matching its classification (`/<modid>` for client-authoritative, `/<modid>-admin` for server-authoritative — and therefore RCON for the latter)
- [ ] No server-effecting command is registered under the bare `/<modid>` root
- [ ] `/<modid> gui` opens the consolidated screen on the client tab; `/<modid>-admin gui` opens the same screen on the admin tab
- [ ] Every `/<modid>-admin` command, including its own `gui` subcommand, is op-gated via `.requires(...)` — no exceptions decided per-field
- [ ] Op-gating exempts the singleplayer/LAN host via `isSingleplayer()` — permission is enforced only against a real dedicated server's remote clients
- [ ] Mod Menu's `getModConfigScreenFactory()` returns the same single screen-construction path as both `gui` commands, not a duplicate
- [ ] `fabric.mod.json` declares Mod Menu as a soft/optional dependency — the mod loads and works fully with Mod Menu absent
- [ ] The mod defines the mandatory "allow non-op read-only view" server-authoritative setting, defaulting to `true`
- [ ] When that setting is `false`, the server withholds server-authoritative values from non-op clients' sync payloads entirely — not just at render time
- [ ] Non-op rendering of the admin tab matches the setting: real values shown greyed-out with a permission note (`true`), or a single centered "no permission" message replacing the tab entirely (`false`)
- [ ] If server-authoritative: the GUI's server tab reads from the actual sync payload, not a locally-cached default, and shows an unavailable state until that sync has happened
- [ ] Out-of-range values are rejected (not silently clamped) via one shared validation path called from the GUI, commands, and JSON load
- [ ] Rejection messages name the field and state its valid min/max and what was actually given
- [ ] Multiple simultaneous violations are all reported in one response, not just the first
- [ ] Writes are atomic — nothing is saved/applied if any field in the batch fails validation
- [ ] If this field is part of an already-versioned networking payload, every coupled version identifier is bumped together in the same change
- [ ] If the config object has side-effecting fields, a test proves this field's change does NOT trigger side effects reserved for other fields
- [ ] If config is split across multiple GUI screens/tabs, each independently re-fetches current confirmed state rather than trusting another surface's in-memory value
- [ ] A deliberate choice was made (and documented) on whether this field's `-admin` command is operator-gated — the `-admin` root itself does not gate permission
- [ ] The config screen's Save button sits immediately next to its Close button, not separated or hidden behind another control
- [ ] The screen tracks a dirty flag against the last-saved/last-synced baseline (not the default), cleared on successful Save and on a reset that restores that same baseline
- [ ] Closing the screen while dirty (close button, Escape, or any other exit path) opens a confirm prompt instead of closing immediately
- [ ] The confirm prompt offers exactly "Save and Close," "Close without Saving," and an "X"/cancel that returns to the still-open screen with pending edits intact — no silent save, no silent discard
- [ ] Closing the screen while not dirty exits immediately with no confirm prompt
