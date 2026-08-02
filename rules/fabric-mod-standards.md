# Fabric Mod Standards

These standards apply to all Minecraft: Java Edition mods built on the Fabric toolchain (Fabric Loader + Fabric API, via Gradle/Fabric Loom) in this package, regardless of which AI agent is implementing. This is the Java/Fabric counterpart to `unity-standards.md` and `unity-package-standards.md` combined — a Fabric mod is a single deployable artifact rather than a multi-package UPM ecosystem, so project layout and general mod rules live in one file here. For Java language conventions (naming, Javadoc, formatting, performance, testing) see `java-coding-standards.md`. For custom Screen/Widget UI conventions see `minecraft-gui-standards.md`.

---

## Canonical Project Layout

```
<modid>/
├── build.gradle
├── gradle.properties
├── settings.gradle
├── LICENSE
├── README.md
├── src/
│   ├── main/
│   │   ├── java/com/onthehillstudios/<modid>/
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
│   │   ├── java/com/onthehillstudios/<modid>/
│   │   │   ├── <ModId>Client.java        ← client entrypoint
│   │   │   ├── screen/                   ← Screen + widget classes (see minecraft-gui-standards.md)
│   │   │   ├── render/                   ← BlockEntityRenderer, EntityRenderer, etc.
│   │   │   └── mixin/                    ← client-only mixins
│   │   └── resources/
│   │       └── <modid>.mixins.client.json
│   ├── server/                            ← only if the mod has genuinely server-only logic beyond common
│   │   └── ...
│   └── test/
│       └── java/com/onthehillstudios/<modid>/
│           └── ...                        ← mirrors src/main/java package structure
```

A mod with no dedicated server-only logic omits `src/server/` entirely — most mods only need `main` (common, runs on both physical sides) and `client`.

---

## Package Naming

Base package: `com.onthehillstudios.<modid>`, mirroring the studio's real domain (`onthehillstudios.com`) the same way the C# standard's `OnTheHill` root mirrors the studio name for Unity code. `<modid>` is the mod's Fabric mod ID: lowercase, `snake_case` if multiple words, matching `fabric.mod.json`'s `id` field exactly.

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

---

## Networking

- Define packet payloads as `record`s implementing `CustomPayload`, one record per packet, named `<Purpose>Payload` (e.g. `OpenMenuPayload`).
- Register the payload's `PacketCodec` and its `CustomPayload.Id` as constants on the payload record itself, not scattered elsewhere.
- Register the sender/receiver side in the appropriate entrypoint: `PayloadTypeRegistry` + `ServerPlayNetworking`/`ClientPlayNetworking` registration for `main`/`client` respectively, matching the Entrypoints rule above — a client-bound-packet receiver is client-only code and must not be reachable from `main`.
- Never trust client-sent packet data as pre-validated on the server — re-validate range/state server-side exactly as if the packet came from an untrusted source, because it does.

---

## Resource & Data Safety

Equivalent in spirit to the Unity standard's Asset Safety section — these are files a tool (Gradle, Loom, the datagen pipeline, or the game itself) manages, and hand-editing them causes the same class of silent, hard-to-diagnose breakage that hand-editing a `.meta` file does in Unity.

- **Never hand-edit generated datagen output** — see Datagen above.
- **Do not manually edit `build/`, `.gradle/`, or `run/`** — these are Gradle/Loom-managed build and dev-run directories, equivalent to Unity's `Library/`/`Temp/`/`obj/`. Treat them as untouchable exactly like the entries in `excluded-paths.md`.
- **`fabric.mod.json` `id` must never change after the mod has shipped** — it is the mod's permanent identity for dependency resolution, save-compatibility checks, and other mods declaring a dependency on this one. Treat a rename the same way the Unity package standard treats a public component rename: a breaking, major-version-only change, and avoid it if at all possible.
- **Registry identifier paths (block/item/entity IDs) must never change after shipping** to a version players have saved worlds with — a changed ID orphans existing world data (placed blocks, held items) the same way a renamed `IComponentData` orphans a baked subscene. If a rename is truly necessary, ship it with a `FabricLoader`-registered ID-remap/migration, not a silent rename.

---

## Versioning

- Follow semver for the mod's own version (`gradle.properties` / `fabric.mod.json` `version`): breaking save-data or config format changes → major; new content/features → minor; bugfixes → patch.
- Pin `fabric.mod.json`'s `depends` entries (`fabricloader`, `minecraft`, `fabric`/`fabric-api`, `java`) to the **minimum compatible versions** actually required — never an unbounded `"*"` — mirroring the Unity package standard's dependency-pinning rule. State the supported Minecraft version range explicitly rather than only the version currently being developed against.
- Every release gets a `CHANGELOG.md` entry, matching the studio-wide convention already in place for Unity packages.

---

## General Mod Rules

- Never do expensive work (world scans, pathfinding, file I/O, network calls) synchronously inside `tick()` or a render callback — offload to Fabric's scheduled-task facilities or an async path, and apply the results back on the next tick.
- Prefer Fabric API's provided hooks (`ServerTickEvents`, `AttackBlockCallback`, `UseBlockCallback`, etc.) over a mixin whenever an event/callback already covers the need — see Mixins above for when a mixin is actually justified instead.
- Before implementing against any Fabric API / Minecraft mapped API, verify the signature against the exact Minecraft + Fabric API version pinned in `gradle.properties` — Yarn mappings and Fabric API surface both change between Minecraft versions, and training data may be stale, exactly as the Unity standard warns for Unity API versions.
