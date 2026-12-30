# /checkspawns forage throws on a dedicated server

**Severity:** Low | **Effect:** Command error

## What happens

The command fails.

## Cause

`SpawnInfoCollection.toString()` uses the client-only `I18n` class.

## Fix

Use a translatable component.

## How we know

Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.RuntimeException: Attempted to load class net/minecraft/client/resources/language/I18n for invalid dist DEDICATED_SERVER
	at com.pixelmonmod.pixelmon.api.spawning.archetypes.entities.collection.SpawnInfoCollection.toString(SpawnInfoCollection.java:76)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/spawning/archetypes/entities/collection/SpawnInfoCollection.java
+++ b/com/pixelmonmod/pixelmon/api/spawning/archetypes/entities/collection/SpawnInfoCollection.java
@@ @@
 import com.pixelmonmod.pixelmon.api.spawning.SpawnInfo;
 import com.pixelmonmod.pixelmon.api.spawning.SpawnLocation;
 import java.util.ArrayList;
-import net.minecraft.client.resources.language.I18n;
+import net.minecraft.network.chat.Component;
 import net.minecraft.world.entity.Entity;
 
 public class SpawnInfoCollection extends SpawnInfo {
@@ public SpawnAction<? extends Entity> construct(AbstractSpawner spawner, SpawnLoc @@
 
    @Override
    public String toString() {
-      return I18n.get(this.collectionLabel);
+      return Component.translatable(this.collectionLabel).getString();
    }
 }
```
