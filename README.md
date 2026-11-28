# Natural Living

A Minecraft Forge mod that encourages less extractive gameplay: animals repopulate on their own instead of respawning, players forage the land for basic materials, and alternate recipes let you craft essentials from renewable resources.

The mod is a collection of prototype behavior systems. Some are complete and active; others are stubs kept for future work (see [Prototypes / inactive systems](#prototypes--inactive-systems)).

- **Mod ID:** `naturalregeneration`
- **Display name:** Natural Living
- **Version:** 0.12
- **Minecraft:** 1.18.2
- **Forge:** 40.0.12 (requires Forge 40+)
- **License:** MIT

## Building and running

Requires JDK 17. The Gradle wrapper (Gradle 7.4, ForgeGradle 5.1, Parchment mappings) is included.

```sh
./gradlew build          # mod jar is written to build/libs/
./gradlew runClient      # launch a dev client with the mod loaded
./gradlew runServer      # launch a dev dedicated server
```

Eclipse launch configs (`runClient.launch`, `runServer.launch`, etc.) are also checked in; regenerate them with `./gradlew genEclipseRuns`.

## Subsystems

All active systems are registered in `NaturalRegeneration.java`. Source lives under `src/main/java/blueridger/com/github/naturalregeneration/`.

### 1. Foraging — `Foraging.java`

Right-clicking certain blocks can drop items. Each block type has a "lucky" position hash; when the sum of the clicked block's coordinates matches it (modulo a per-block value), the forage succeeds, each listed drop rolls its own chance, and the lucky hash is re-rolled. In practice, players have to search around rather than click the same block repeatedly.

| Block | Base odds (1 in N positions) | Possible drops (each with its own 1-in-X chance) |
|---|---|---|
| Any leaves (tag) | 20 | stick (1/1), feather (1/5), weaving material (1/5) |
| Oak leaves | 50 | apple |
| Gravel | 30 | flint |
| Tall grass | 15 | string, wheat seeds, wheat, weaving material (1/3 each) |
| Grass | 25 | beetroot, potato (1/3 each) |
| Vine | 20 | string, weaving material (1/2 each) |
| Dead bush | 8 | stick (1/1), string (1/10), weaving material (1/10) |
| Sand | 50 | bone |
| Cactus | 15 | apple |
| Agave plant | 15 | string |

Oak leaves match both the leaves tag and their own entry, so they roll twice.

**Modifiers** (multiply N; lower is easier):

- **Moon phase:** full moon ×0.75, gibbous ×1, quarter ×1.25, crescent ×1.5, new moon ×2.
- **Bone knife** in main hand: ×0.75.

### 2. Natural breeding — `NaturalBreeding.java`

Adult animals spontaneously enter love mode at random, roughly once per *love interval*, but only while the number of the same species within the *search radius* is below the *max herd size*. They then breed normally with nearby partners.

Defaults: interval 200 s, radius 100 blocks, max herd 5. Per-species overrides:

| Species | Max herd | Interval (s) | Radius |
|---|---|---|---|
| Rabbit | 10 | 40 | — |
| Turtle | 4 | — | 200 |
| Cow, sheep | 10 | — | 150 |
| Pig | 7 | — | — |
| Bee | — | — | 200 |
| Panda, polar bear, axolotl | 3 | — | — |

**Fish schools:** salmon (max 15) and cod (max 30) reproduce directly, about once per 400 s. A new fish spawns beside an existing one if there are at least 2 and fewer than the max nearby. The new fish is persistent and usually joins its parent's school; 1 in 30 starts a new school.

### 3. Spawn rules — `SpawnRules.java`

Works with natural breeding so that animal populations must sustain themselves:

- **Natural animal spawns are denied.** Animals no longer respawn into the world over time.
- **Animals created during chunk generation are made persistent**, so the starting population never despawns.
- **Natural salmon/cod spawns** are denied when more than 5 of the same type are within 400 blocks; otherwise the spawned fish is made persistent.

### 4. Animal drops — `AnimalDrops.java`

Extra drops on death, so animals supply crafting materials:

| Animal | Extra drops |
|---|---|
| Polar bear, panda | 1–4 animal fat, 1–4 bones, 1–2 leather, 1–4 string |
| Cow | 1 animal fat, 1–4 bones, 1–4 string |
| Horse, donkey, mule | 1–4 bones, 1–4 string |
| Llama | 1–4 bones, 1–4 string, yellow wool (1/2) |
| Pig | 1–4 animal fat, 1–2 bones, string (1/2) |
| Chicken | string (1/2) |
| Goat | 1–2 bones (1/2), string (1/2) |
| Turtle | mushroom stew |

### 5. Items, blocks and world generation

**Items** (`Item/`):

- **Animal fat**: furnace fuel (1200 ticks); crafts torches.
- **Weaving material**: furnace fuel (100 ticks); crafts thatch, barrels, etc.
- **Bone knife**: sword-type tool on the custom **bone** tier (`ModTiers.BONE`: iron-level mining, 1000 durability, repaired with bone). Improves foraging odds.

**Blocks** (`block/ModBlocks.java`):

- **Thatch block**: a building block made from weaving material.
- **Agave plant**: a desert plant that can be foraged for string and placed in a flower pot (**potted agave**).

**World generation** (`world/`): agave patches generate as vegetation in all biomes tagged `DRY` in the Forge biome dictionary.

### 6. Alternate recipes — `src/main/resources/data/naturalregeneration/recipes/`

54 data-pack recipes that make essentials from renewable materials, including:

- Stone, iron, gold, diamond and netherite tools with **bone handles**
- Bone knife (bone or stick handle); arrows from bone or iron nuggets
- **Bow-drill flint and steel** from each wood type
- Weaving material from saplings; thatch blocks and thatch doors; barrels from weaving
- String from leather or rabbit hide; leather buckets; saddles
- Beds from sticks plus wheat, leather or rabbit hide
- Torches from animal fat; furnaces from clay; wood slabs from sticks and clay

### 7. Advancements — `src/main/resources/data/naturalregeneration/advancements/`

An "Ancestral Skills" tab that teaches the systems above and **unlocks the alternate recipes as rewards**:

- **Ancestral Skills** (root): forage and let animals repopulate.
  - **Lard Lover**: get animal fat.
  - **Fruit Feast**: find an apple.
  - **Underwater Basketweaving**: forage weaving material.
  - **First Tools**: find a stick.
    - **Winged Teachers**: find a feather.
    - **Bone Carver**: find a bone.
    - **Hide and Seek**: get leather.

## Prototypes / inactive systems

These have code in the repo but are **not active**; their registration is commented out.

- **Crab mob**: `entity/custom/Crab.java`, `client/renderer/CrabRenderer.java`, `client/renderer/model/CrabModel.java`. Entity, attributes, layer and renderer registrations are commented out in `ModEntities`, `ModEvents` and `ClientModEvents`.
- **Ship**: `entity/custom/ShipEntity.java` (extends `Boat`), `Item/custom/ShipItem.java`, and an empty `client/renderer/ModBoatRenderer.java`. Item and entity registrations are commented out.
- **Config**: `Config.java` defines an empty `ForgeConfigSpec` and is not registered. All tuning values are currently hard-coded constants.

## Known limitations

- The `moonAffected` flag on foraging drop tables is stored but never checked, so every foraged block is affected by the moon phase.
- Foraging's "lucky hash" is shared per block type across all players and dimensions.
- Many debug log statements are left in (foraging rolls, love mode, every mob interaction via `debugAnimalInteract`, mob drops).
