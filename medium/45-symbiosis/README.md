# All Symbiosis Pokémon on the server share one state

**Severity:** Medium | **Effect:** Wrong battle effects

## What happens

One battle's Symbiosis can make a Pokémon in another battle hand over its item.

## Cause

`willGiveItem` and `itemConsumerUUID` are fields on the ability, and Pokémon loaded from storage share the registry's ability object.

## Fix

Keep the state on the Pokémon with a `ContextKey`, as you did for Quick Claw in 9.4.6. (Our mixin gives each battle Pokémon its own ability object instead.)

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokemon/ability/abilities/Symbiosis.java
+++ b/com/pixelmonmod/pixelmon/api/pokemon/ability/abilities/Symbiosis.java
@@ @@
 package com.pixelmonmod.pixelmon.api.pokemon.ability.abilities;
 
+import com.pixelmonmod.pixelmon.api.context.ContextKey;
 import com.pixelmonmod.pixelmon.api.pokemon.ability.AbstractAbility;
+import com.pixelmonmod.pixelmon.api.util.helpers.ResourceLocationHelper;
 import com.pixelmonmod.pixelmon.battles.attacks.Attack;
 import com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper;
+import com.pixelmonmod.pixelmon.client.render.shader.PixelmonCodecs;
 import com.pixelmonmod.pixelmon.items.HeldItem;
 import java.util.UUID;
 
 public class Symbiosis extends AbstractAbility {
-   protected boolean willGiveItem = false;
-   protected UUID itemConsumerUUID = null;
+   private static final ContextKey<UUID> ITEM_CONSUMER = ContextKey.immutable(
+      ResourceLocationHelper.pixelmon("ability/symbiosis/item_consumer"), UUID.class, PixelmonCodecs.UUID_CODEC
+   );
 
    @Override
    public void onItemConsumed(PixelmonWrapper pokemon, PixelmonWrapper consumer, HeldItem heldItem) {
@@ public void onItemConsumed(PixelmonWrapper pokemon, PixelmonWrapper consumer, He @@
          && consumer.onBattlefield
          && !consumer.nextSwitchIsMove
          && !this.hasSameTargetAsAnotherSymbiosis(pokemon, consumer)) {
-         this.willGiveItem = true;
-         this.itemConsumerUUID = consumer.getPokemonUUID();
+         pokemon.set(ITEM_CONSUMER, consumer.getPokemonUUID());
       }
    }
 
@@ public void applyRepeatedEffectAfterStatus(PixelmonWrapper symbiosisUser) { @@
 
    @Override
    public void applyEndOfBattleEffect(PixelmonWrapper pokemon) {
-      this.willGiveItem = false;
-      this.itemConsumerUUID = null;
-   }
-
-   @Override
-   public boolean needNewInstance() {
-      return true;
+      pokemon.remove(ITEM_CONSUMER);
    }
 
    protected boolean hasSameTargetAsAnotherSymbiosis(PixelmonWrapper symbiosisUser, PixelmonWrapper itemConsumer) {
       for (PixelmonWrapper pw : symbiosisUser.getTeamPokemon()) {
-         if (pw.getBattleAbility() instanceof Symbiosis symbiosis && itemConsumer.getUUID().equals(symbiosis.itemConsumerUUID)) {
+         if (pw.getBattleAbility() instanceof Symbiosis && itemConsumer.getPokemonUUID().equals(pw.get(ITEM_CONSUMER))) {
             return true;
          }
       }
@@ protected boolean hasSameTargetAsAnotherSymbiosis(PixelmonWrapper symbiosisUser, @@
    }
 
    protected void passItemFromSymbiosisUser(PixelmonWrapper symbiosisUser) {
-      if (this.willGiveItem) {
-         PixelmonWrapper itemConsumer = symbiosisUser.getBattleController().getPokemonFromUUID(this.itemConsumerUUID);
+      if (symbiosisUser.has(ITEM_CONSUMER)) {
+         PixelmonWrapper itemConsumer = symbiosisUser.getBattleController().getPokemonFromUUID(symbiosisUser.get(ITEM_CONSUMER));
          if (itemConsumer != null) {
             HeldItem passedItem = symbiosisUser.getHeldItemAsItemHeld();
             itemConsumer.setNewHeldItem(passedItem);
             symbiosisUser.removeHeldItem();
             symbiosisUser.getBattleController()
                .sendToAll("pixelmon.effect.bestow", new Object[]{symbiosisUser.getDisplayName(), passedItem.getLocalizedName(), itemConsumer.getDisplayName()});
-            this.willGiveItem = false;
-            this.itemConsumerUUID = null;
+            symbiosisUser.remove(ITEM_CONSUMER);
          }
       }
    }
```
