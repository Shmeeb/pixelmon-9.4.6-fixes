# Choosing a target or move crashes the client when no foe is left

**Severity:** High | **Effect:** Client crash

## What happens

If an ally beats the last foe while a player is still choosing, pressing A, D or an arrow key, or just having the move menu open, can crash the game.

## Cause

`OverlayNew` takes element 0 of an empty list, and `ChooseAttack` takes `displayedEnemyPokemon[0]` after only ruling out more than one foe.

## Fix

Return null, which the caller handles. Your new `StylisedOverlay` already does this. The extra length check in `StylisedChooseAttack` is a precaution: we haven't seen that one crash.

## How we know

From a player's crash report; the code is the same in 9.4.6.

## Error

This one does crash the client, but we don't have a log to attach.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/battles/pokemonOverlays/OverlayNew.java
+++ b/com/pixelmonmod/pixelmon/client/gui/battles/pokemonOverlays/OverlayNew.java
@@ public PixelmonWidget getNextOpponentPokemon(OpponentElement currentlyHoveredOpp @@
          }
       }
 
-      return nonFaintedOpponents.get(0);
+      return nonFaintedOpponents.isEmpty() ? null : nonFaintedOpponents.get(0);
    }
 
    @Override
@@ public PixelmonWidget getNextAllyPokemon(AllyElement currentlyHoveredAlly, boole @@
          }
       }
 
-      return nonFaintedAllies.get(0);
+      return nonFaintedAllies.isEmpty() ? null : nonFaintedAllies.get(0);
    }
 
    @Override
@@ public OpponentElement getNonFaintedOpponentElement() { @@
          }
       }
 
-      return this.opponents.get(0);
+      return this.opponents.isEmpty() ? null : this.opponents.get(0);
    }
 
    public AllyElement getNonFaintedAllyElement() {
--- a/com/pixelmonmod/pixelmon/client/gui/battles/battleScreens/ChooseAttack.java
+++ b/com/pixelmonmod/pixelmon/client/gui/battles/battleScreens/ChooseAttack.java
@@ private void renderAttackPPAndType(GuiGraphics graphics, boolean struggle, boole @@
       }
 
       private boolean shouldRenderTypeEffectiveness() {
-         if (ClientProxy.battleManager.displayedEnemyPokemon.length > 1) {
+         if (ClientProxy.battleManager.displayedEnemyPokemon.length != 1) {
             return false;
          } else {
             PixelmonClientData enemyPokemon = ClientProxy.battleManager.displayedEnemyPokemon[0];
--- a/com/pixelmonmod/pixelmon/client/gui/battles/stylised/StylisedChooseAttack.java
+++ b/com/pixelmonmod/pixelmon/client/gui/battles/stylised/StylisedChooseAttack.java
@@ static float plainMoveRowHeight(float u) { @@
 
    @Nullable
    private PixelmonClientData caughtSoleOpponent() {
-      if (this.parent.pokemonOverlay instanceof StylisedOverlay overlay && overlay.opponents().size() == 1 && this.bm.displayedEnemyPokemon != null) {
+      if (this.parent.pokemonOverlay instanceof StylisedOverlay overlay && overlay.opponents().size() == 1 && this.bm.displayedEnemyPokemon != null && this.bm.displayedEnemyPokemon.length > 0) {
          PixelmonClientData enemy = this.bm.displayedEnemyPokemon[0];
          boolean known = enemy != null
             && enemy.getBaseStats() != null
```
