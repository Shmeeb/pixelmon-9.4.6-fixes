# Almost any pickaxe breaks a raid den in one hit

**Severity:** Medium | **Effect:** Dens too easy to break

## What happens

Stone pickaxes need two hits, all others need one.

## Cause

`Tier.getLevel()` (0 to 4) became `getEnchantmentValue()` (5 to 22), so `7 - value` is negative.

## Fix

Get the old level back from the tier's `INCORRECT_FOR_..._TOOL` tag. That gives 7 hits for wood and gold, 6 for stone, 5 for iron, 4 for diamond and 3 for netherite. Modded tiers with their own tag count as level 0.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/entities/DenEntity.java
+++ b/com/pixelmonmod/pixelmon/entities/DenEntity.java
@@ @@
 import net.minecraft.sounds.SoundEvents;
 import net.minecraft.sounds.SoundSource;
 import net.minecraft.stats.Stats;
+import net.minecraft.tags.BlockTags;
+import net.minecraft.tags.TagKey;
 import net.minecraft.world.InteractionHand;
 import net.minecraft.world.InteractionResult;
 import net.minecraft.world.damagesource.DamageSource;
@@ @@
 import net.minecraft.world.item.Item;
 import net.minecraft.world.item.ItemStack;
 import net.minecraft.world.item.PickaxeItem;
+import net.minecraft.world.item.Tier;
 import net.minecraft.world.level.ChunkPos;
 import net.minecraft.world.level.Explosion;
 import net.minecraft.world.level.Level;
 import net.minecraft.world.level.biome.Biome;
+import net.minecraft.world.level.block.Block;
 import net.minecraft.world.level.block.Blocks;
 import net.minecraft.world.level.block.LightBlock;
 import net.minecraft.world.level.block.state.BlockState;
@@ private boolean attemptWishingPiece(Item item, Player player, boolean consumeHel @@
       }
    }
 
+   private static int getHarvestLevel(Tier tier) {
+      TagKey<Block> incorrect = tier.getIncorrectBlocksForDrops();
+      if (incorrect == BlockTags.INCORRECT_FOR_NETHERITE_TOOL) {
+         return 4;
+      } else if (incorrect == BlockTags.INCORRECT_FOR_DIAMOND_TOOL) {
+         return 3;
+      } else if (incorrect == BlockTags.INCORRECT_FOR_IRON_TOOL) {
+         return 2;
+      } else {
+         return incorrect == BlockTags.INCORRECT_FOR_STONE_TOOL ? 1 : 0;
+      }
+   }
+
    @Override
    public boolean hurt(DamageSource source, float amount) {
       if (source.getDirectEntity() instanceof Player
@@ public boolean hurt(DamageSource source, float amount) { @@
 
                this.lastPickTime = time;
                this.pickHits++;
-               int rank = 7 - pick.getTier().getEnchantmentValue();
+               int rank = 7 - getHarvestLevel(pick.getTier());
                if (this.pickHits >= rank) {
                   this.removeAfterChangingDimensions();
                   player.getMainHandItem().hurtAndBreak(1, player, EquipmentSlot.MAINHAND);
```
