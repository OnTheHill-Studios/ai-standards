# Fabric Mod Standards

These standards apply to all Minecraft: Java Edition mods built on the Fabric toolchain (Fabric Loader + Fabric API, via Gradle/Fabric Loom) in this package, regardless of which AI agent is implementing. This is the Java/Fabric counterpart to `unity-standards.md` and `unity-package-standards.md` combined — a Fabric mod is a single deployable artifact rather than a multi-package UPM ecosystem, so project layout and general mod rules live in one file here. For Java language conventions (naming, Javadoc, formatting, performance, testing) see `java-coding-standards.md`. For custom Screen/Widget UI conventions see `minecraft-gui-standards.md`.

---

## Language Choice: Java, Not Kotlin

Write Fabric mods in **Java**, per `java-coding-standards.md` — not Kotlin. Kotlin is a common alternative in the wider Fabric modding community (via the `fabric-language-kotlin` entrypoint bridge), and it is a perfectly legitimate choice elsewhere, but it is not the studio's choice here. Do not add `fabric-language-kotlin` as a dependency, do not author `.kt` sources, and do not port existing Java sources to Kotlin opportunistically "while touching them anyway." If a task or reference material assumes Kotlin (a tutorial, a library that's Kotlin-first), translate the approach to Java rather than pulling in the Kotlin bridge.

---

## Canonical Project Layout

```
<modid>/
├── build.gradle
├── gradle.properties
├── settings.gradle
├── LICENSE
├── README.md
├── docs/
│   └── images/                            ← README/wiki screenshots, banners, diagrams, logo copy (never under src/)
├── src/
│   ├── main/
│   │   ├── java/com/onthehill/<modid>/
│   │   │   ├── <ModId>.java              ← common (main) entrypoint
│   │   │   ├── block/                    ← Block classes
│   │   │   ├── item/                     ← Item classes
│   │   │   ├── entity/                   ← Entity classes + EntityType registration
│   │   │   ├── block/entity/             ← BlockEntity classes
│   │   │   ├── network/                  ← Packet payloads, codecs, handlers
│   │   │   ├── registry/                 ← Mod<Category> registry-holder classes (see Registries below)
│   │   │   ├── mixin/                    ← Mixin classes only — nothing else lives here
│   │   │   ├── datagen/                  ← Fabric Data Generation API providers
│   │   │   ├── config/                   ← Mod configuration
│   │   │   └── util/                     ← Shared helpers with no other natural home
│   │   └── resources/
│   │       ├── fabric.mod.json
│   │       ├── <modid>.mixins.json       ← common mixin config
│   │       ├── assets/<modid>/           ← lang, textures, models, sounds
│   │       └── data/<modid>/             ← recipes, loot tables, tags, worldgen
│   ├── client/
│   │   ├── java/com/onthehill/<modid>/
│   │   │   ├── <ModId>Client.java        ← client entrypoint
│   │   │   ├── screen/                   ← Screen + widget classes (see minecraft-gui-standards.md)
│   │   │   ├── render/                   ← BlockEntityRenderer, EntityRenderer, etc.
│   │   │   └── mixin/                    ← client-only mixins
│   │   └── resources/
│   │       └── <modid>.mixins.client.json
│   ├── server/                            ← only if the mod has genuinely server-only logic beyond common
│   │   └── ...
│   └── test/
│       └── java/com/onthehill/<modid>/
│           └── ...                        ← mirrors src/main/java package structure
```

A mod with no dedicated server-only logic omits `src/server/` entirely — most mods only need `main` (common, runs on both physical sides) and `client`.

A mod with documentation images (README screenshots, banners, wiki diagrams, a duplicated logo) adds the `docs/images/` folder shown above — see "Documentation Assets & Icons" below.

---

## Documentation Assets & Icons

Images used for documentation — README screenshots, banners, wiki diagrams, a logo reused outside the built jar — do not belong under `src/main/resources/`. Everything in that tree (including `assets/<modid>/`) is a build input Loom packs straight into the jar; documentation images have no reason to ship inside the mod artifact and inflate it for no purpose.

Store them in the top-level `docs/images/` folder shown in the Canonical Project Layout above, outside every source set:

```
<modid>/
├── docs/
│   └── images/            ← README/wiki screenshots, banners, diagrams, logo copy
├── README.md
├── src/
│   └── main/resources/assets/<modid>/   ← in-jar assets only (icon.png, textures, lang, models, sounds)
```

If the mod's logo (`assets/<modid>/icon.png`) is also needed in documentation (README badge, wiki header), **duplicate it** into `docs/images/` rather than pointing documentation at the in-jar path — `src/main/resources/` is a build input, not a stable public path, and a README is typically rendered somewhere outside the built artifact entirely (GitHub, a wiki) where that path won't resolve. Keep the duplicate in sync by hand when the logo changes; nothing in this pipeline automates it.

### `icon.png` Sizing

Fabric Loader does not hard-enforce a resolution for `fabric.mod.json`'s `icon` field, but:

- The image **must be square** — a non-square icon gets distorted or cropped in the mod menu.
- **128×128** is the studio default, matching Fabric's own example mod — use it unless a specific mod has a concrete reason to deviate.
- `icon` may instead be an object mapping sizes to paths (e.g. `{"16": "assets/<modid>/icon-16.png", "128": "assets/<modid>/icon-128.png"}`) if a mod needs multiple resolutions for different UI contexts. Default to the single 128×128 file unless a real need for multiple sizes comes up — don't add the extra files speculatively.
- Distribution platforms (Modrinth, CurseForge) have their own separate icon-upload requirements for their site listings (often larger, e.g. 512×512) — those are independent of the in-jar `icon.png` and outside this pipeline's scope.

---

## Package Naming

Base package: `com.onthehill.<modid>`. This deliberately does **not** reuse the `com.othstudios.*` root used for Unity package IDs (see `unity-package-standards.md`) — that root is grandfathered legacy Unity-package-ID naming (per the same standard's own note on `OTHStudios`/`OnTheHillStudios` being legacy), not a cross-stack convention to extend. Fabric mods are a fresh codebase with no legacy package IDs to preserve, so they start from `com.onthehill`, matching the `OnTheHill` root already used for C# code identifiers (asmdefs/namespaces) rather than the older `othstudios` package-ID root. `<modid>` is the mod's Fabric mod ID: lowercase, `snake_case` if multiple words, matching `fabric.mod.json`'s `id` field exactly.

| Sub-package | Contains |
|-------------|----------|
| *(package root)* | The mod's main/client entrypoint class only |
| `block` | `Block` subclasses |
| `item` | `Item` subclasses |
| `entity` | `Entity`/`EntityType` classes |
| `block.entity` | `BlockEntity` subclasses |
| `network` | Packet payload records, `PacketCodec`s, `S2C`/`C2S` handlers |
| `registry` | `Mod<Category>` registry-holder classes — see Registries below |
| `mixin` | Mixin classes only |
| `datagen` | `DataProvider` implementations for the Fabric Data Generation API |
| `config` | Mod configuration classes |
| `util` | Shared helpers with no other natural home |
| `client.screen` | `Screen`/`ClickableWidget` subclasses (client source set only) |
| `client.render` | Renderers (client source set only) |

Do not create a catch-all `common`/`core`/`misc` package — every class belongs in the sub-package matching what it *is* (a Block, an Item, a packet), not a package describing where it happened to be convenient to put it.

---

## Entrypoints

Fabric's manifest-declared entrypoints are the only place mod bootstrapping happens — do not rely on static initializers or classloading order for setup.

| Entrypoint key | Class | Runs on | Registers |
|---|---|---|---|
| `main` | `<ModId>.java` implementing `ModInitializer` | Both physical sides | Blocks, items, entities, block entities, recipes types, sound events, common networking |
| `client` | `<ModId>Client.java` implementing `ClientModInitializer` | Client only | Renderers, screens, keybindings, client-side networking receivers, `BlockRenderLayerMap`, model predicates |
| `server` | `<ModId>Server.java` implementing `DedicatedServerModInitializer` | Dedicated server only | Genuinely server-only setup — rare; most mods never need this entrypoint |

**The common (`main`) entrypoint must never reference a client-only class** (anything in `net.minecraft.client.*`, or this mod's own `client` package). This is the direct Fabric equivalent of the Unity package standard's Runtime/Authoring one-way dependency rule — a class reachable from `main` can run on a dedicated server, which has no client classes on its classpath at all, so a stray client reference is not a style nit, it is a `NoClassDefFoundError` crash on any dedicated server running the mod. Client-only code lives in the `client` source set and is reached only from the `client` entrypoint or classes it constructs.

### Defer Server-Only Eager Work

The `main` entrypoint's `onInitialize()` runs on **every physical install** — including a pure client that only ever joins someone else's remote server and never hosts anything itself. It is reachable from both physical sides, but that does not make its body "server code that happens to also compile for client" — everything in it runs unconditionally, every launch, on every install, client included.

Any work that is genuinely server-only — loading or writing a config file the server needs, constructing a scheduler or other server-side service object, opening a database connection — must not run eagerly in `onInitialize()` or in a field initializer reached from it. Defer it into a `ServerLifecycleEvents.SERVER_STARTED` (or `SERVER_STARTING`, if the work must finish before the server accepts connections) handler, which only fires once a real `MinecraftServer` — dedicated *or* integrated (singleplayer) — actually exists.

```java
// Bad — runs on every client launch, including a pure client that never
// hosts anything; produces a stray, unexplained config/mymod.json and a
// live scheduler on install profiles that will never use either.
@Override
public void onInitialize()
{
    ModConfig.load();
    scheduler = new TaskScheduler();
}
```

```java
// Good — deferred until a server (dedicated or integrated) actually exists.
@Override
public void onInitialize()
{
    ServerLifecycleEvents.SERVER_STARTED.register(server ->
    {
        ModConfig.load();
        scheduler = new TaskScheduler();
    });
}
```

See "Command Executors Must Resolve Deferred State Lazily, Not Capture It at Registration" under Commands below for the corollary this deferral creates: anything registered *before* `SERVER_STARTED` fires (a command dispatcher, most notably) cannot simply read `scheduler` as a field captured at registration time, because it will still be `null` when that registration runs.

### Singleplayer and LAN Fire the Same Lifecycle Events as a Dedicated Server

`ServerLifecycleEvents.SERVER_STARTED`/`SERVER_STOPPING`/`SERVER_STOPPED` and `ServerPlayConnectionEvents.JOIN`/`DISCONNECT` all fire normally for the integrated server that backs singleplayer and "Open to LAN" — this is documented directly in Fabric API's own javadocs, which call out an integrated server as a normal case for these events, not a special one requiring its own code path. If a mod registers these events at all, singleplayer and LAN run through the exact same handlers a dedicated server does.

The practical consequence worth designing around deliberately, not discovering by accident: in singleplayer, the host player is *always* counted as "online" for the entire session — `SERVER_STARTED` and the host's own `JOIN` fire together at world load, `DISCONNECT` and `SERVER_STOPPING` fire together on quit. Any logic gated on "is anyone online" — a presence-gated background task, an idle-shutdown timer, an away-message system — will typically become a permanent no-op in singleplayer/LAN. That may be exactly the intended behavior (there's no one else to notify), or it may silently disable a feature the mod author expected to keep running. Decide which one is intended and state it explicitly in the mod's own docs or spec, rather than leaving it to be discovered as a bug report.

---

## Registries

Centralize registration per category in a single `Mod<Category>` holder class under `registry/` — do not scatter `Registry.register(...)` calls across `Block`/`Item` constructors or the main entrypoint body.

```java
public final class ModBlocks
{
    private ModBlocks() { }

    public static final Block MAGIC_ORE = register(
        "magic_ore",
        settings -> new Block(settings),
        AbstractBlock.Settings.create().strength(4.0f).requiresTool()
    );

    private static Block register(String path, Function<AbstractBlock.Settings, Block> factory, AbstractBlock.Settings settings)
    {
        RegistryKey<Block> key = keyOf(path);
        Block block = factory.apply(settings.registryKey(key));
        return Registry.register(Registries.BLOCK, key, block);
    }

    private static RegistryKey<Block> keyOf(String path)
    {
        return RegistryKey.of(RegistryKeys.BLOCK, Identifier.of(MOD_ID, path));
    }

    public static void init() { } // called from the main entrypoint to force class-load
}
```

- Call `ModBlocks.init()` (and the equivalent for each registry-holder class) explicitly and early from `<ModId>.onInitialize()`. Relying on incidental classloading to trigger static-field registration is fragile and has caused real, hard-to-diagnose Fabric mod bugs — always force it explicitly.
- **Identifier paths are the one deliberate `snake_case` exception in this codebase**, mirroring the C# standard's Unity material-naming exception: Minecraft's own asset pipeline (lang keys, texture paths, model paths, recipe paths) is `snake_case` by convention and by what the game's asset loader expects, so a registry path like `"magic_ore"` is correct, not a violation of the Java naming rules in `java-coding-standards.md` — those rules govern Java identifiers (classes, fields, methods), not string-valued asset paths.
- Register items for placeable blocks (`BlockItem`) in `ModItems`, referencing the `Block` constant from `ModBlocks` — do not re-declare the block's properties.

---

## Mixins

Mixins are the mechanism for modifying vanilla/library behavior this mod does not own the source of. Because they patch bytecode the mod's author does not control the future shape of, they carry real risk (a Minecraft or library update can silently break a mixin's target) and need tighter discipline than ordinary mod code.

- **Naming:** `<TargetClassSimpleName>Mixin` (e.g. mixing into `net.minecraft.entity.LivingEntity` → `LivingEntityMixin`).
- **One target class per mixin file.** Do not mix into two unrelated vanilla classes from the same mixin class.
- **State every injected field `@Unique`** and prefix it to avoid any collision with the target class's own fields (Mixin requires `@Unique` on injected fields/methods; omitting it is a compile-time error, but the prefix convention additionally protects against silent shadowing if the target class later adds a same-named field).
- **Document *why* at the injection point**, not just what: a one-line comment above every `@Inject`/`@ModifyVariable`/`@Redirect` stating which vanilla behavior is being changed and why a mixin (rather than an event, an API hook, or composition) was necessary. A reviewer six months later — human or agent — cannot see the vanilla source at the injection line the way they can for ordinary Java; the comment is the only record of intent.
- **Prefer the least invasive injection type that accomplishes the goal:** `@Inject` (with `cancellable = true` only if actually needed) over `@Redirect` over `@Overwrite`. `@Overwrite` replaces the entire target method body and is the most fragile to future vanilla changes — use it only when no narrower injection point exists, and call that out explicitly in the comment.
- **Never mix into a class this mod already owns.** If it's your own class, just write the behavior directly — mixins exist for code you cannot otherwise modify.
- Common mixins (both physical sides) go in `mixin/` + `<modid>.mixins.json`. Client-only mixins go in `client/mixin/` + `<modid>.mixins.client.json`. A mixin into a `net.minecraft.client.*` class belongs in the client mixin config — putting it in the common config breaks dedicated servers at mixin-apply time, not just at runtime reference time, which is a stricter failure than the plain entrypoint rule above.

---

## Datagen (Fabric Data Generation API)

- All recipes, loot tables, advancement, tags, and (where the target Minecraft version supports it) block/item models are produced by a `DataProvider` under `datagen/`, registered from a `DataGeneratorEntrypoint`, not hand-written JSON.
- **Never hand-edit a file under the generated output directory** (`src/main/generated/` or the Gradle-configured datagen output). Hand edits are silently discarded the next time `runDatagen` runs and give a false sense of a fix landing. This is the direct Fabric-toolchain equivalent of the Unity standard's rule against manually editing `.meta` files — both are generated-artifact directories owned by tooling, not by hand.
- If a generated file's content is wrong, fix the `DataProvider` that generates it, then re-run datagen.
- Datagen providers are setup/tooling code, not hot-path runtime code — the Streams/allocation caution in `java-coding-standards.md`'s Performance section does not apply here; clarity is the priority.
- **Writing a `DataProvider` produces no output by itself.** Registering it from a `DataGeneratorEntrypoint` only wires it into the pipeline — nothing under `src/main/generated/` is written, updated, or even touched until the `runDatagen` Gradle task is actually executed, and the normal build/compile/`runClient` tasks do not trigger it. There is no build error, test failure, or other automated signal for "the provider exists but datagen was never run" — the mod simply behaves as if the generated recipe/loot table/tag/model doesn't exist, which looks like a bug in the provider rather than a missing invocation. Run `runDatagen` explicitly after adding or changing a `DataProvider`, and verify the expected file actually landed under the generated output directory, before considering that provider done.

---

## Networking

- Define packet payloads as `record`s implementing `CustomPayload`, one record per packet, named `<Purpose>Payload` (e.g. `OpenMenuPayload`).
- Register the payload's `PacketCodec` and its `CustomPayload.Id` as constants on the payload record itself, not scattered elsewhere.
- Register the sender/receiver side in the appropriate entrypoint: `PayloadTypeRegistry` + `ServerPlayNetworking`/`ClientPlayNetworking` registration for `main`/`client` respectively, matching the Entrypoints rule above — a client-bound-packet receiver is client-only code and must not be reachable from `main`.
- Never trust client-sent packet data as pre-validated on the server — re-validate range/state server-side exactly as if the packet came from an untrusted source, because it does.

### Type Registration Is Unconditional; Receiver Registration May Be Deferred

Fabric's networking API has two distinct steps that are easy to fold into a single "register networking" method, but they carry different, non-negotiable timing requirements:

| Step | API | When it must happen |
|---|---|---|
| **Type registration** — declares what a payload looks like | `PayloadTypeRegistry.serverboundPlay()`/`.clientboundPlay().register(id, codec)` | Unconditionally, at mod-init time, on **every** physical install (client or server) — regardless of whether a server will ever actually run |
| **Receiver registration** — declares what happens when a payload arrives | `ServerPlayNetworking.registerGlobalReceiver(...)` / `ClientPlayNetworking.registerGlobalReceiver(...)` | May be deferred to whenever the state it depends on exists (e.g. inside `ServerLifecycleEvents.SERVER_STARTED`) |

A client that never hosts anything still runs its own `onInitializeClient()`, which may register a *receiver* for a server-to-client payload before any server exists. If that payload's *type* was never declared — because type and receiver registration were bundled into one method and the whole method was deferred until server start "to avoid server-only work running on a pure client" (see "Defer Server-Only Eager Work" above) — receiver registration throws `IllegalArgumentException: Cannot register handler as no payload type has been registered...` at client startup. The type declaration itself has no server dependency at all; only the receiver's *behavior* might.

```java
// Bad — type and receiver registration bundled into one deferred call; a
// pure client's own client-side receiver registration for this payload
// has no declared type to attach to yet, and throws at startup.
ServerLifecycleEvents.SERVER_STARTED.register(server -> registerNetworking());

private static void registerNetworking()
{
    PayloadTypeRegistry.playS2C().register(SyncStatePayload.ID, SyncStatePayload.CODEC);
    ServerPlayNetworking.registerGlobalReceiver(RequestSyncPayload.ID, (payload, context) -> { ... });
}
```

```java
// Good — type registration is unconditional and early; only the receiver,
// which needs actual server state, is deferred.
@Override
public void onInitialize()
{
    PayloadTypeRegistry.playS2C().register(SyncStatePayload.ID, SyncStatePayload.CODEC);
    PayloadTypeRegistry.playC2S().register(RequestSyncPayload.ID, RequestSyncPayload.CODEC);
}

// Elsewhere — e.g. a later lifecycle hook, once server state actually exists:
ServerLifecycleEvents.SERVER_STARTED.register(server ->
    ServerPlayNetworking.registerGlobalReceiver(RequestSyncPayload.ID, (payload, context) -> { ... })
);
```

Register every payload type the mod defines — both directions, from whichever of `main`/`client` is appropriate — unconditionally at mod-init. Only the corresponding receiver's *registration timing* is free to depend on later-constructed state.

---

## Commands

### Client Commands and Server Commands Must Not Share a Literal Path Prefix

Fabric exposes two entirely separate command dispatchers: `ClientCommandRegistrationCallback` (client-only commands — e.g. one that opens a config GUI — handled entirely locally and never sent anywhere) and `CommandRegistrationCallback` (real commands executed on the server, reachable from RCON/console too). They look similar to register but do not compose the way two subtrees of the same command would.

The client intercepts *any* chat input matching a client-registered command node **before** it is ever sent to the server. Fabric's `ClientCommandInternals.executeCommand` only lets unmatched input fall through to the server when the client dispatcher fails to match *any* node at all (`dispatcherUnknownCommand` / `dispatcherParseException`); a partial match — the literal matches, but a deeper subargument doesn't — is treated as a client-side parse failure and is never forwarded. So if a mod registers a client command at `/mymod config` and *also* registers a server command tree at `/mymod config <subargs...>`, the client dispatcher matches `mymod config` as a complete, valid client command and swallows the input outright. The server-side subtree becomes permanently unreachable through chat, with a failure mode ranging from "silently does nothing" to a Brigadier parse error that looks server-side but isn't.

```java
// Bad — client GUI-opener and server config tree share the "config" literal.
// "/mymod config foo" is fully matched by the client dispatcher and never
// reaches the server's own "/mymod config <arg>" node.
ClientCommandRegistrationCallback.EVENT.register((dispatcher, registryAccess) ->
    dispatcher.register(ClientCommandManager.literal("mymod")
        .then(ClientCommandManager.literal("config").executes(ctx -> openConfigScreen()))));

CommandRegistrationCallback.EVENT.register((dispatcher, registryAccess, environment) ->
    dispatcher.register(CommandManager.literal("mymod")
        .then(CommandManager.literal("config")
            .then(CommandManager.argument("key", StringArgumentType.word()).executes(ctx -> setConfig(ctx))))));
```

```java
// Good — disjoint literal names; the client dispatcher can never shadow
// the server's subtree, because their paths don't overlap at any node.
ClientCommandRegistrationCallback.EVENT.register((dispatcher, registryAccess) ->
    dispatcher.register(ClientCommandManager.literal("mymod")
        .then(ClientCommandManager.literal("gui").executes(ctx -> openConfigScreen()))));

CommandRegistrationCallback.EVENT.register((dispatcher, registryAccess, environment) ->
    dispatcher.register(CommandManager.literal("mymod")
        .then(CommandManager.literal("config")
            .then(CommandManager.argument("key", StringArgumentType.word()).executes(ctx -> setConfig(ctx))))));
```

If a mod exposes both a client-side command and a server-side command tree under the same mod namespace (a common shape — a local GUI opener plus a real server config command), give them disjoint literal names starting from the first token, never overlapping paths.

### Opening a Screen from a Chat-Executed Command Must Wait a Tick

A command typed into chat runs synchronously inside the same call that submits the chat message, and the chat screen closes itself (`setScreenAndShow(null)`) immediately after that call returns. A `Screen` opened synchronously inside the command's `executes()` callback gets clobbered by that close a moment later — the symptom is the new screen flashing for a single frame and then vanishing back to gameplay, which reads as a UI bug rather than the timing issue it actually is.

Defer the screen-open to the next client tick with `MinecraftClient.execute(Runnable)` — the client extends `BlockableEventLoop`/`ReentrantBlockableEventLoop`, which provides `execute(Runnable)` for exactly this "run after the current event finishes" purpose — so it runs after the chat screen has already finished closing itself.

```java
// Bad — opened synchronously inside the command; the chat screen's own
// close-on-submit runs immediately after and clobbers it.
.executes(ctx ->
{
    MinecraftClient.getInstance().setScreenAndShow(new ConfigScreen());
    return Command.SINGLE_SUCCESS;
});
```

```java
// Good — deferred to the next tick, after the chat screen has closed.
.executes(ctx ->
{
    MinecraftClient client = MinecraftClient.getInstance();
    client.execute(() -> client.setScreenAndShow(new ConfigScreen()));
    return Command.SINGLE_SUCCESS;
});
```

This applies to any `setScreenAndShow` call made from inside a command's `executes()` body, not just an obvious GUI-opener command — a command that conditionally opens a confirmation screen partway through its own logic needs the same deferral.

### Command Executors Must Resolve Deferred State Lazily, Not Capture It at Registration

Corollary to "Defer Server-Only Eager Work" under Entrypoints above: Minecraft builds its command dispatcher well before most `ServerLifecycleEvents` fire — around `MinecraftServer` construction, ahead of `SERVER_STARTED`. If a command's `executes()` callback captures a field that gets populated later (per that deferral rule), it captures whatever that field held at registration time — typically `null` — **permanently**. The dispatcher is not rebuilt just because the field's value changed afterward.

```java
// Bad — scheduler is null at command-registration time (it's populated
// later, in a SERVER_STARTED handler); every invocation of this command
// NPEs forever, because the executor closed over the null reference.
TaskScheduler scheduler = null; // assigned later in a SERVER_STARTED handler

dispatcher.register(CommandManager.literal("mymod")
    .then(CommandManager.literal("status")
        .executes(ctx -> { scheduler.reportStatus(ctx.getSource()); return Command.SINGLE_SUCCESS; })));
```

```java
// Good — a Supplier is captured instead of the value; each invocation
// resolves it fresh, after it has actually been populated.
Supplier<TaskScheduler> schedulerSupplier = () -> scheduler;

dispatcher.register(CommandManager.literal("mymod")
    .then(CommandManager.literal("status")
        .executes(ctx -> { schedulerSupplier.get().reportStatus(ctx.getSource()); return Command.SINGLE_SUCCESS; })));
```

Pass a `Supplier<T>` (or an equivalent lazy accessor) into command registration whenever the referenced state comes from deferred initialization, and call it inside the executor — never pass the not-yet-initialized value itself at registration time.

### Permission Predicates Must Not Fail Silently

A `.requires()` predicate on a Brigadier command node determines whether that node is even visible to, or executable by, a given source. Some permission integrations require an unchecked cast to call — Fabric's own `fabric-permission-api-v1`, for example, adds `checkPermission(...)` to `Entity`/`CommandSourceStack` via mixin/interface injection rather than a real compile-time interface. If a `.requires()` predicate throws for any reason — a missing mixin target on an unexpected mod combination, a misconfigured permission backend — Brigadier's node-visibility filtering does not guarantee a loud failure: the observable symptom is typically just "the command silently does nothing," with nothing in-game or in the log pointing at a permission check as the actual cause.

```java
// Bad — an exception inside the predicate surfaces as a silently missing command.
.requires(source -> Permissions.check(source, "mymod.command.reload", 2))
```

```java
// Good — a predicate failure is a loud, logged, fail-closed warning instead
// of an invisible dead end.
.requires(source ->
{
    try
    {
        return Permissions.check(source, "mymod.command.reload", 2);
    }
    catch (Exception exception)
    {
        LOGGER.warn("Permission check for 'mymod.command.reload' threw; denying access.", exception);
        return false;
    }
});
```

Wrap any `.requires()` predicate that depends on an external permission integration in a try/catch that logs a warning and defaults to denying access — a permission-check bug should be loud, not silent.

---

## Resource & Data Safety

Equivalent in spirit to the Unity standard's Asset Safety section — these are files a tool (Gradle, Loom, the datagen pipeline, or the game itself) manages, and hand-editing them causes the same class of silent, hard-to-diagnose breakage that hand-editing a `.meta` file does in Unity.

- **Never hand-edit generated datagen output** — see Datagen above.
- **Do not manually edit `build/`, `.gradle/`, or `run/`** — these are Gradle/Loom-managed build and dev-run directories, equivalent to Unity's `Library/`/`Temp/`/`obj/`. Treat them as untouchable exactly like the entries in `excluded-paths.md`.
- **`fabric.mod.json` `id` must never change after the mod has shipped** — it is the mod's permanent identity for dependency resolution, save-compatibility checks, and other mods declaring a dependency on this one. Treat a rename the same way the Unity package standard treats a public component rename: a breaking, major-version-only change, and avoid it if at all possible.
- **Registry identifier paths (block/item/entity IDs) must never change after shipping** to a version players have saved worlds with — a changed ID orphans existing world data (placed blocks, held items) the same way a renamed `IComponentData` orphans a baked subscene. If a rename is truly necessary, ship it with a `FabricLoader`-registered ID-remap/migration, not a silent rename.

### `pack.mcmeta` Above Format 64 Requires `min_format`/`max_format`

`pack.mcmeta`'s `pack` object supports two ways of declaring compatibility: the legacy single-integer `pack_format`, and the newer `min_format`/`max_format` pair, which declare a *range* the pack supports instead of one exact number. Either field can be a plain integer or a `[major, minor]` two-element array — Minecraft's pack-format numbering gained a minor/sub-version component in recent versions because rapid snapshot churn made a single integer too coarse to express partial compatibility. This is verified directly against the vanilla Minecraft 26.2 jar (`minecraft-common-deobf-26.2.jar`, e.g. `data/minecraft/datapacks/trade_rebalance/pack.mcmeta`) — Mojang's own bundled datapacks use this exact shape:

```json
{
  "pack": {
    "description": { "translate": "dataPack.trade_rebalance.description" },
    "max_format": 107,
    "min_format": [107, 1]
  }
}
```

The enforcement point is Minecraft/Fabric's pack-metadata parser (`ResourceMetadata`, surfaced through `fabric-resource-loader-v1`'s `ModNioPackResources.getMetadataSection`), which requires `min_format`/`max_format` once `pack_format` exceeds **64**. Below that threshold, a bare `pack_format` is still accepted. Above it, an omission throws `JsonParseException: Pack declares support for version newer than 64, but is missing mandatory fields min_format and max_format` every time pack metadata is read (options screen, pack-selection screen, any resource reload) — non-fatal (the game falls back to a default pack type), but it spams the log continuously, and it is a real, observed bug: it fired in `hide-my-hud`'s own `pack.mcmeta` (`pack_format: 89`, no min/max) on every resource reload in a real playtest.

Any mod-bundled `pack.mcmeta` (or `data/<modid>/datapacks/*/pack.mcmeta` for a built-in datapack) with `pack_format` above 64 MUST also declare `min_format` and `max_format`. Since studio mods rebuild per targeted Minecraft version rather than shipping one jar across a version range, the default is to pin all three fields to the same value — only widen the range deliberately, with a comment explaining why in the mod's own docs (JSON itself has no comments), if the mod is intentionally built to run unmodified across multiple pack-format versions.

```json
// Bad — pack_format is above 64 with no min_format/max_format; every pack
// metadata read (options screen, pack selection, resource reload) throws
// JsonParseException in the log.
{
  "pack": {
    "description": "My Mod",
    "pack_format": 89
  }
}
```

```json
// Good — pinned to a single supported format, the default case for a mod
// that rebuilds per targeted Minecraft version.
{
  "pack": {
    "description": "My Mod",
    "pack_format": 89,
    "min_format": 89,
    "max_format": 89
  }
}
```

```json
// Good — a deliberate range, only when the mod is intentionally built to
// run unmodified across multiple pack-format versions; document why in the
// mod's own docs, since JSON has no comments to carry that reasoning here.
{
  "pack": {
    "description": "My Mod",
    "pack_format": 89,
    "min_format": [89, 0],
    "max_format": [92, 3]
  }
}
```

---

## Gradle Dependency Conventions (`include` vs `implementation`/`compileOnly`)

Loom's `include(...)` configuration performs **jar-in-jar bundling**: it copies the entire contents of that dependency's jar into the mod's own built jar under `META-INF/jars/`, and registers it in `fabric.mod.json`'s `"jars"` array so Fabric Loader extracts and loads it as a nested jar at runtime. This is meaningfully different from `implementation`/`compileOnly`, which only affect the compile/runtime classpath during development and bundle nothing into the shipped artifact. Treat `include` as a heavyweight, opt-in mechanism — not the default way to "make sure a dependency is there."

**Before adding `include` for any dependency, check whether it's already provided by the platform.** A library the loader or a required companion mod already supplies at runtime does not need — and must not get — a redundant bundled copy.

- **MixinExtras specifically:** do not `include` `io.github.llamalad7:mixinextras-fabric` (or the equivalent MixinExtras artifact) if the project's minimum `loader_version` is **0.15.0 or higher**. Fabric Loader 0.15.0+ bundles and self-bootstraps its own copy of MixinExtras, so an `include`d copy is a redundant duplicate shipped to every player regardless of their other mods. Use `compileOnly` instead — it puts the annotations/API on the compile classpath (so the code compiles and mixins using MixinExtras features resolve correctly) without bundling anything into the output jar. Only fall back to `include` if the project's `loader_version` floor is ever dropped below 0.15.0 for a specific compatibility reason.

**General rule for `include`:** only use it for a library that satisfies *both* of the following. Treat every `include` line as something to actively justify, not a default to reach for when a dependency "should probably be there":

1. **Not already available at runtime some other way** — not loader-provided (like MixinExtras on Loader 0.15.0+), and not something a required companion mod already brings in that the player must install anyway (e.g. depending on Fabric API itself never needs `include`, since every player is already expected to have it installed).
2. **Actually needed present in the shipped jar for every player**, regardless of which other mods they have installed — i.e. there is no reasonable expectation the runtime environment already provides it, and requiring the player to separately install it as its own mod would be worse UX than bundling it.

**Pre-submission check.** Before submitting a build to Modrinth, CurseForge, or any other distribution platform, unzip the built jar and inspect it:

```bash
unzip -l build/libs/<modid>-<version>.jar | grep "META-INF/jars/"
unzip -p build/libs/<modid>-<version>.jar fabric.mod.json | grep -A5 '"jars"'
```

Anything listed under `META-INF/jars/` or in `fabric.mod.json`'s `"jars"` array must have a clear, written-down reason it can't just be `implementation`, `compileOnly`, or a declared player-facing dependency (`depends`/`recommends` in `fabric.mod.json`) instead. If you can't articulate that reason in one sentence, it's very likely an accidental `include` that will get the submission rejected — remove it before submitting.

**Incident precedent:** `com.onthehill.climbing` was rejected from Modrinth review ("Unnecessary redistribution of dependencies... This project appears to include libs or dependencies, unnecessarily redistributing their entire contents.") because `build.gradle` had `include "io.github.llamalad7:mixinextras-fabric:${version}"` alongside an `implementation` line for the same artifact, bundling all ~571 classes (~727KB) of MixinExtras into the shipped jar via Loom's jar-in-jar mechanism. The project's `loader_version` was pinned to 0.19.3 — well above the 0.15.0 floor at which Fabric Loader already bundles and self-bootstraps its own copy of MixinExtras — so the `include`d copy was a pure redundant duplicate. The fix was switching that line to `compileOnly`, which keeps the annotations on the compile classpath without bundling anything into the output jar. Future contributors should treat this as the concrete example of the check above, rather than rediscovering it via a rejected submission.

---

## Versioning

- Follow semver for the mod's own version (`gradle.properties`'s `mod_version`): breaking save-data or config format changes → major; new content/features → minor; bugfixes → patch.
- **The published/artifact version — the Gradle project `version`, the built jar's filename, and `fabric.mod.json`'s `version` field — must be `<mod_version>-<minecraft_version>`**, e.g. `1.0.0-26.2`. `mod_version` in `gradle.properties` stays a bare semver string (no MC version embedded in it); `build.gradle` is responsible for composing the two into `project.version` (`version = "${project.mod_version}-${project.minecraft_version}"`), and `fabric.mod.json`'s `"version": "${version}"` placeholder picks that composed value up via `processResources`' existing `expand` — no separate templating is needed. This keeps the mod's own semver history clean while making the Minecraft version a release targets unambiguous from the version string alone (a `1.2.0-26.2` release is trivially distinguishable from a hypothetical `1.2.0-26.3` rebuild for a newer Minecraft version). Bump the `-<minecraft_version>` suffix whenever the mod is rebuilt against a new Minecraft/`minecraft_version` target, independent of whether `mod_version` itself changed.
- Pin `fabric.mod.json`'s `depends` entries (`fabricloader`, `minecraft`, `fabric`/`fabric-api`, `java`) to the **minimum compatible versions** actually required — never an unbounded `"*"` — mirroring the Unity package standard's dependency-pinning rule. State the supported Minecraft version range explicitly rather than only the version currently being developed against.
- Every release gets a `CHANGELOG.md` entry, matching the studio-wide convention already in place for Unity packages.

---

## Licensing & Attribution

- **License: MIT, always.** Every Fabric mod ships the `LICENSE` file called out in Canonical Project Layout, containing the standard MIT text with a copyright line naming the studio (or the appropriate individual, if applicable) and the current year. This is the studio default for every Minecraft mod project — not GPL, not Apache, not "All Rights Reserved," and not an empty/missing `LICENSE` file.

- **A mod that is a modern-version port or continuation of an older mod MUST credit the original creator and original mod, on the landing page/README, plus anywhere else legally applicable.**
  - The credit must be visible on the README/landing page itself, near the top (a short "Original Mod" / "Credits" line, e.g. `Based on [OriginalModName](link) by OriginalAuthor`) — not buried in a changelog, a code comment, or a footer nobody scrolls to.
  - Also credit the original in the port's own description wherever it's listed — `fabric.mod.json`'s `description` field and any distribution-platform listing (Modrinth, CurseForge, etc.) — since a player finding the mod through a platform listing may never open the README at all.
  - "Wherever legally applicable" depends on the **original mod's own license**, and a README credit line alone is not automatically sufficient once the port reuses any of the original's actual source, assets, or textures rather than being a from-scratch reimplementation. Check what the original's license actually requires before assuming a courtesy credit covers it — e.g. Apache-2.0 requires preserving retained license headers and `NOTICE` content, MIT requires keeping the copyright/permission notice with any substantial reused portion, and a CC-BY-licensed asset requires attribution wherever that asset is distributed, not just in the README.
  - **If the original mod's license is unknown, unclear, or proprietary/all-rights-reserved, do not treat porting as self-evidently permitted.** That's a legal question, not an implementation detail to resolve silently by writing code — flag it to whoever requested the port and confirm the original author was contacted or permission was otherwise obtained, rather than shipping a port on the assumption that crediting the original author is enough to make reusing their (proprietary) source legal.

---

## General Mod Rules

- Never do expensive work (world scans, pathfinding, file I/O, network calls) synchronously inside `tick()` or a render callback — offload to Fabric's scheduled-task facilities or an async path, and apply the results back on the next tick.
- Prefer Fabric API's provided hooks (`ServerTickEvents`, `AttackBlockCallback`, `UseBlockCallback`, etc.) over a mixin whenever an event/callback already covers the need — see Mixins above for when a mixin is actually justified instead.
- Before implementing against any Fabric API / Minecraft mapped API, verify the signature against the exact Minecraft + Fabric API version pinned in `gradle.properties` — Yarn mappings and Fabric API surface both change between Minecraft versions, and training data may be stale, exactly as the Unity standard warns for Unity API versions.

  **When there is no public documentation to check against** — a very recent Minecraft version, a mapping set with no published changelog, an API that changed shape entirely rather than just moving — do not fall back on "how this API usually looks" from prior familiarity. Verify directly against the dependency jars already sitting in the local Gradle cache: run `javap -p` on the mapped/deobfuscated jar under `~/.gradle/caches/fabric-loom/...` (the Loom cache path for the project's configured mappings), or unzip a library's `-sources.jar` from `~/.gradle/caches/modules-2/...` when one is cached. Real examples this technique catches that guessing from training data would not: `GuiGraphics` being renamed, `Minecraft.setScreen` being renamed to `setScreenAndShow` with no plain getter left for the current screen, and `GameProfile.getName()` becoming `GameProfile.name()` once the type became a `record`. Each produces code that reads as plausible and compiles against nothing that exists — the only way to catch it before a build failure is to check the actual jar.

  **The same hazard shows up outside Java entirely, in schema/format details that changed shape across MC versions with no compile-time signal at all.** `pack.mcmeta`'s `min_format`/`max_format` requirement above pack format 64 (see "`pack.mcmeta` Above Format 64 Requires `min_format`/`max_format`" under Resource & Data Safety) is a concrete example: it's JSON, so a stale example with a bare `pack_format` never fails to compile — the only way to catch it is to check the real `pack.mcmeta` shipped in the target version's jar (`unzip -p <deobf-jar> "data/minecraft/datapacks/*/pack.mcmeta"`) rather than trusting an older `pack_format`-only example.

  **A stricter, more dangerous variant of this same hazard exists: a member that still compiles, still runs, and still returns a plausible-looking value, but has quietly stopped reflecting real state for a networked player.** This produces no build failure and no runtime exception at all — only silently wrong behavior. Minecraft 1.21.2's replacement of ad-hoc per-tick player-input/collision fields (`LivingEntity#jumping`/`isJumping()`, `LivingEntity#xxa`/`yya`/`zza`, `Entity#horizontalCollision` and its siblings) with the `Input` record (`ServerPlayer#getLastClientInput()`) is a concrete, jar-verified example: those legacy members still exist, unrenamed and undeprecated, but stopped being populated for a real `ServerPlayer` — see `minecraft-version-api-drift.md` for the full member-by-member findings and verification trail. **Before relying on any `Entity`/`LivingEntity`/`Player` field or boolean-returning method for gating logic — movement, input, or collision — verify it is actually live-tested in a running client/server for the target Minecraft version.** "It compiles and the name sounds right" is not verification for this class of bug; when no changelog covers the specific member, trace with `javap -p`/`javap -c` not just whether the field exists but which method actually writes to it, and whether that method still runs in the code path that handles a real networked player.
