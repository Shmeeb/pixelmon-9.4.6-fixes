# Clicking part of a Fossil Machine without a base throws

**Severity:** Low | **Effect:** Block error

## What happens

This happens with a single part placed by `/setblock`, for example.

## Cause

The block entity is null.

## Fix

Return early.

## How we know

From our test server's log; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot read field "pokeball" because "tile" is null
	at com.pixelmonmod.pixelmon.blocks.machines.FossilMachineBlock.useItemOn(FossilMachineBlock.java:146)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/blocks/machines/FossilMachineBlock.java
+++ b/com/pixelmonmod/pixelmon/blocks/machines/FossilMachineBlock.java
@@ public ItemInteractionResult useItemOn( @@
       if (!world.isClientSide() && hand != InteractionHand.OFF_HAND) {
          pos = this.findBaseBlock(world, pos.mutable(), state);
          FossilMachineTileEntity tile = BlockHelper.getTileEntity(FossilMachineTileEntity.class, world, pos);
+         if (tile == null) {
+            return ItemInteractionResult.FAIL;
+         }
+
          Item heldItemType = null;
          if (!heldItem.isEmpty()) {
             heldItemType = heldItem.getItem();
```
