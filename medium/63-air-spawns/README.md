# Flying Pokémon despawn right after spawning over tall trees

**Severity:** Medium | **Effect:** Missing spawns

## What happens

In the Ultra Forest, air spawns disappear within three seconds.

## Cause

They are placed 8 to 20 blocks above the highest block, leaves included. Over 50 block trees that is outside the despawn radius of the player they spawned for.

## Fix

If the spot is out of range, let them fly under the leaves.

## How we know

Seen on our live server.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/spawning/PlayerTrackingSpawner.java
+++ b/com/pixelmonmod/pixelmon/spawning/PlayerTrackingSpawner.java
@@ @@
 import com.pixelmonmod.pixelmon.api.spawning.archetypes.spawners.TickingSpawner;
 import com.pixelmonmod.pixelmon.api.storage.PlayerPartyStorage;
 import com.pixelmonmod.pixelmon.api.storage.StorageProxy;
+import com.pixelmonmod.pixelmon.api.util.helpers.RandomHelper;
+import com.pixelmonmod.pixelmon.api.world.MutableLocation;
 import com.pixelmonmod.pixelmon.entities.SpawnLocationType;
 import com.pixelmonmod.pixelmon.entities.pixelmon.PixelmonEntity;
 import com.pixelmonmod.pixelmon.enums.heldItems.EnumHeldItems;
@@ @@
 import java.util.List;
 import java.util.UUID;
 import javax.annotation.Nullable;
+import net.minecraft.core.Direction;
 import net.minecraft.server.level.ServerPlayer;
 import net.minecraft.world.entity.Entity;
 import net.minecraft.world.phys.AABB;
@@ public boolean isTrackedPlayerOnline() { @@
       return this.getTrackedPlayer() != null;
    }
 
+   private void applyLocationMutations(SpawnAction<?> action) {
+      MutableLocation location = action.spawnLocation.location;
+      int ground = location.pos.getY();
+      action.applyLocationMutations();
+      ServerPlayer player = this.getTrackedPlayer();
+      int radius = PixelmonConfigProxy.getSpawning().getDespawnRadius();
+      if (player != null && location.pos.getY() != ground && player.distanceToSqr(Vec3.atBottomCenterOf(location.pos)) >= radius * radius) {
+         // above the treetops it would despawn at once: fly under the leaves instead
+         int top = ground + RandomHelper.getRandomNumberBetween(8, 20);
+         location.pos.setY(ground);
+
+         while (location.pos.getY() < top && !location.world.getBlockState(location.pos.above(2)).isSolid()) {
+            location.pos.move(Direction.UP);
+         }
+      }
+   }
+
    @Override
    public List<SpawnAction<? extends Entity>> getSpawns(int pass) {
       if (pass != 0) {
@@ public List<SpawnAction<? extends Entity>> getSpawns(int pass) { @@
                      if (action == null) {
                         return false;
                      } else {
-                        action.applyLocationMutations();
+                        this.applyLocationMutations((SpawnAction<?>)action);
                         return !this.canSpawn((SpawnAction<?>)action)
                            ? true
                            : !action.spawnLocation
```
