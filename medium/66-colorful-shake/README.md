# A Colorful Shake without a stats boost throws

**Severity:** Medium | **Effect:** Item doesn't work

## What happens

Feeding a shake without the `STATS_BOOST` component (from `/give`, for example) throws.

## Cause

The null `Integer` is unboxed.

## Fix

Leave the shake unused.

## How we know

From our live server's logs; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because the return value of "net.minecraft.world.item.ItemStack.get(net.minecraft.core.component.DataComponentType)" is null
	at com.pixelmonmod.pixelmon.entities.pixelmon.interactions.InteractionColorfulShake.processInteract(InteractionColorfulShake.java:27)
	at com.pixelmonmod.pixelmon.entities.pixelmon.PixelmonEntity.mobInteract(PixelmonEntity.java:292)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/entities/pixelmon/interactions/InteractionColorfulShake.java
+++ b/com/pixelmonmod/pixelmon/entities/pixelmon/interactions/InteractionColorfulShake.java
@@ public boolean processInteract(PixelmonEntity entityPixelmon, Player player, Int @@
          ChatHandler.sendChat(player, "pixelmon.interaction.shake.fail", entityPixelmon.getNickname());
          return false;
       } else {
-         entityPixelmon.getPokemon().increaseFriendship(itemstack.get(PixelmonDataComponents.STATS_BOOST.get()));
+         Integer boost = itemstack.get(PixelmonDataComponents.STATS_BOOST.get());
+         if (boost == null) {
+            return false;
+         }
+
+         entityPixelmon.getPokemon().increaseFriendship(boost);
          if (!player.isCreative()) {
             player.getItemInHand(hand).shrink(1);
          }
```
