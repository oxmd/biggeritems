# BiggerItems (Fabric, Minecraft 1.21.11)

Makes selected dropped items bigger on the ground.
Open **Mod Menu -> BiggerItems -> Configure**:
- Search box (matches display name or id, e.g. `diamond`, `minecraft:diamond`)
- Item gallery: click an item to select/deselect (green = selected), mouse wheel to scroll
- Size slider (1.00x - 8.00x)
- "Show selected only" + "Clear selection"

Config file: `config/biggeritems.json`

## Build
1. Open https://fabricmc.net/develop , choose 1.21.11, and copy the exact versions
   (yarn_mappings, loader_version, fabric_version) into `gradle.properties`.
   Mod Menu version: https://modrinth.com/mod/modmenu/versions
2. Add the Gradle wrapper (copy `gradlew`, `gradlew.bat`, `gradle/` from the Fabric example mod
   or the generator zip), then run `./gradlew build`.
3. The jar is in `build/libs/biggeritems-1.0.0.jar` (not the -sources one).
