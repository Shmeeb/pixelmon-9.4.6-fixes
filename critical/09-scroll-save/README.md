# Using a scroll can stop a player from being saved at all

**Severity:** Critical | **Effect:** Lost progress

## What happens

Right-click a block with a Scroll of Waters or Darkness where it can't be placed. From then on that player can't be saved, and they lose everything since the last good save when they log out. In creative, moving the scroll in the inventory kicks the player.

## Cause

`ScrollItem.useOn` writes `BLOCK_ENTITY_DATA` onto the stack before it knows whether the scroll can be placed. The data has no block entity `id`, and 1.21 refuses to save an item like that.

## Fix

Add the id.

## How we know

From crash reports on our live server. Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.IllegalStateException: Missing id for entity in: {Type:0b}
	at com.mojang.serialization.DataResult$Error.getOrThrow(DataResult.java:287)
	at com.mojang.serialization.DataResult.getOrThrow(DataResult.java:81)
	at net.neoforged.neoforge.common.util.DataComponentUtil.wrapEncodingExceptions(DataComponentUtil.java:36)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/items/ScrollItem.java
+++ b/com/pixelmonmod/pixelmon/items/ScrollItem.java
@@ @@
 import com.pixelmonmod.pixelmon.blocks.ScrollBlock;
 import com.pixelmonmod.pixelmon.blocks.tileentity.ScrollTileEntity;
 import com.pixelmonmod.pixelmon.init.registry.BlockRegistration;
+import com.pixelmonmod.pixelmon.init.registry.TileEntityRegistration;
 import net.minecraft.advancements.CriteriaTriggers;
 import net.minecraft.client.resources.language.I18n;
 import net.minecraft.core.BlockPos;
@@ @@
 import net.minecraft.world.item.context.BlockPlaceContext;
 import net.minecraft.world.item.context.UseOnContext;
 import net.minecraft.world.level.Level;
+import net.minecraft.world.level.block.entity.BlockEntity;
 import net.minecraft.world.level.block.state.BlockState;
 
 public class ScrollItem extends PixelmonItem {
@@ public InteractionResult useOn(UseOnContext context) { @@
             tag = itemstack.get(DataComponents.BLOCK_ENTITY_DATA).getUnsafe();
          }
 
+         BlockEntity.addEntityType(tag, TileEntityRegistration.SCROLL.get());
          tag.putByte("Type", (byte)this.type.ordinal());
          itemstack.set(DataComponents.BLOCK_ENTITY_DATA, CustomData.of(tag));
          if (player.mayUseItemAt(pos, facing, itemstack)) {
```
