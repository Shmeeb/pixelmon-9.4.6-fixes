# Clear and Tidal Bells don't show their light rays

**Severity:** Low | **Effect:** Visual

## What happens

The bell rings when it calls its legendary, but the rays never appear.

## Cause

`getUpdateTag` only sends attachments, so clients never learn that `spawning` is true.

## Fix

Send it and read it on the client.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/blocks/tileentity/BellTileEntity.java
+++ b/com/pixelmonmod/pixelmon/blocks/tileentity/BellTileEntity.java
@@ public BellTileEntity(BellBlock.Type type, BlockPos p_155229_, BlockState p_1552 @@
    @Override
    public CompoundTag getUpdateTag(Provider p_329179_) {
       CompoundTag tag = this.serializeAttachments(p_329179_);
-      return tag == null ? new CompoundTag() : tag;
+      tag = tag == null ? new CompoundTag() : tag;
+      tag.putBoolean("BellSpawning", this.spawning);
+      return tag;
    }
 
    @Override
    public void handleUpdateTag(CompoundTag tag, Provider holders) {
+      this.spawning = tag.getBoolean("BellSpawning");
+      tag.remove("BellSpawning"); // the rest is read as attachments
       this.deserializeAttachments(holders, tag);
    }
 
@@ public ClientboundBlockEntityDataPacket getUpdatePacket() { @@
 
    @Override
    public void onDataPacket(Connection net, ClientboundBlockEntityDataPacket pkt, Provider lookup) {
-      this.deserializeAttachments(lookup, pkt.getTag());
+      this.handleUpdateTag(pkt.getTag(), lookup);
       this.level.sendBlockUpdated(this.worldPosition, this.level.getBlockState(this.worldPosition), this.level.getBlockState(this.worldPosition), 3);
    }
 
```
