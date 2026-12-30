# Pixelmon Spawners can spawn Pokémon in closed spaces under the floor

**Severity:** Low | **Effect:** Spawner stops

## What happens

Those Pokémon can't be reached and use up the spawner's limit.

## Cause

When nothing fits above, the search goes down and accepts any air pocket.

## Fix

For land spawns, require open space up to the spawner.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/blocks/tileentity/PixelmonSpawnerTileEntity.java
+++ b/com/pixelmonmod/pixelmon/blocks/tileentity/PixelmonSpawnerTileEntity.java
@@ private void spawnPixelmon(PokemonSpecification spec) { @@
             boolean valid = false;
             if (this.spawnLocation == SpawnLocationType.LAND) {
                y = this.getTopSolidBlock(x, y, z);
-               valid = isBlockValidForPixelmonSpawning(this.level, new BlockPos(x, y, z), PixelmonSpawnerTileEntity.AreaType.LAND);
+               valid = isBlockValidForPixelmonSpawning(this.level, new BlockPos(x, y, z), PixelmonSpawnerTileEntity.AreaType.LAND)
+                  && this.isOpenUpToSpawner(new BlockPos(x, y, z));
             } else if (this.spawnLocation == SpawnLocationType.AIR) {
                y = this.getTopSolidBlock(x, y, z);
                valid = isBlockValidForPixelmonSpawning(this.level, new BlockPos(x, y, z), PixelmonSpawnerTileEntity.AreaType.LAND);
@@ private void spawnPixelmon(PokemonSpecification spec) { @@
       }
    }
 
+   private boolean isOpenUpToSpawner(BlockPos pos) {
+      // a spawner hidden in the floor has a solid block on top: the column must be open at floor height too
+      int top = this.worldPosition.getY() + (this.level.getBlockState(this.worldPosition.above()).isSolid() ? 1 : 0);
+
+      for (int y = pos.getY() + 2; y <= top; y++) {
+         if (!this.level.getBlockState(pos.atY(y)).is(PixelmonBlockTags.LOCATION_TYPE_AIR_BLOCKS)) {
+            return false;
+         }
+      }
+
+      return true;
+   }
+
    private int getTopSolidBlock(int x, int y, int z) {
       boolean valid = false;
 
```
