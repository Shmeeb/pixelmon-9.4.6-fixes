# An update from the last battle can show up in the next one

**Severity:** Medium | **Effect:** Wrong Pokémon on screen

## What happens

When battles follow each other quickly, the last battle's final update can replace the Pokémon shown in the new one.

## Cause

The pending updates wait for animations and are only cleared when the battle screen closes, not when a battle starts.

## Fix

Clear them in `startBattle`.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/battles/ClientBattleManager.java
+++ b/com/pixelmonmod/pixelmon/client/gui/battles/ClientBattleManager.java
@@ public void startBattle( @@
    ) {
       this.context.clear();
       this.animationSession.clear();
+      this.pendingOurPokemonData = null;
+      this.pendingOpponentPokemonData = null;
       this.battleControllerIndex = battleControllerIndex;
       this.isForfeit = isForfeit;
       this.catchPossible = canCatch;
```
