# Surface Pokémon spawn in caves, and cave Pokémon don't spawn near the surface

**Severity:** High | **Effect:** Wrong spawns everywhere

## What happens

In the overworld, caves up to 64 blocks below the surface count as open sky. Surface spawns pile up in them and underground spawns never appear there.

## Cause

`Heightmap.getFirstAvailable` already returns a world Y, and the cached path in `getHeightSync` adds the minimum build height again. The first lookup of a column is right and every later one is 64 too low. In our test the same column gave 78, then 14.

## Fix

Return the cached height as it is.

## How we know

Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

Nothing is logged. On an unmodified 9.4.6 server, asking for the surface height of the same block twice in a row gives 78, then 14. With the patch it is 78 both times.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/spawning/util/SpawningHeightmap.java
+++ b/com/pixelmonmod/pixelmon/api/spawning/util/SpawningHeightmap.java
@@ private static int getHeightSync(BlockPos pos, Level level) { @@
       if (seesSkyHeights != null) {
          int height = seesSkyHeights.getFirstAvailable(x, z);
          if (height != minY) {
-            return height + minY;
+            return height;
          }
       }
 
```
