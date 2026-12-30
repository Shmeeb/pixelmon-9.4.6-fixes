# Warp Plates can leave the player in unloaded chunks

**Severity:** Medium | **Effect:** Player stuck

## What happens

The player sees the void at the target and rubber-bands.

## Cause

`entityInside` runs inside the player's own movement packet. After the teleport, the rest of that packet's handling puts the server-side player back on the plate while the client is already at the target.

## Fix

Teleport players right after the packet instead.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/blocks/WarpPlateBlock.java
+++ b/com/pixelmonmod/pixelmon/blocks/WarpPlateBlock.java
@@ @@
 import com.pixelmonmod.pixelmon.api.util.helpers.BlockHelper;
 import com.pixelmonmod.pixelmon.blocks.tileentity.WarpPlateTileEntity;
 import net.minecraft.core.BlockPos;
+import net.minecraft.server.TickTask;
+import net.minecraft.server.level.ServerPlayer;
 import net.minecraft.world.entity.Entity;
 import net.minecraft.world.level.BlockGetter;
 import net.minecraft.world.level.Level;
@@ public void entityInside(BlockState state, Level world, BlockPos pos, Entity ent @@
                double x = warp.getX() + 0.5;
                double y = warp.getY();
                double z = warp.getZ() + 0.5;
-               entity.teleportTo(x, y, z);
+               if (entity instanceof ServerPlayer player) {
+                  // we are inside this player's own move packet, whose handler would put them back on the plate
+                  player.server.tell(new TickTask(player.server.getTickCount(), () -> {
+                     if (!player.isRemoved()) {
+                        player.teleportTo(x, y, z);
+                     }
+                  }));
+               } else {
+                  entity.teleportTo(x, y, z);
+               }
             }
          }
       }
```
