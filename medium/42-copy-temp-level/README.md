# Look-ahead copies use the stored level instead of the battle level

**Severity:** Medium | **Effect:** Weak AI

## What happens

In raise-to-cap battles the AI plans with the wrong numbers. In our test a level 5 Pokémon raised to 100 had 300 max HP, and 24 in the copy.

## Cause

The copy is rebuilt from the stored Pokémon. The temporary level is copied afterwards, but the stats aren't recalculated.

## Fix

Recalculate them.

## How we know

Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

Nothing is logged. On an unmodified 9.4.6 server, a level 5 Pokémon raised to 100 had 300 max HP in the battle and 24 in the copy. With the patch the two match.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
@@ public PixelmonWrapper copy(BattleController battleController, BattleParticipant @@
       wrapper.noteIfNeutralizingGas(wrapper.getBattleAbility(false));
       wrapper.temporaryMoveset = this.temporaryMoveset != null ? this.temporaryMoveset.copy() : null;
       wrapper.temporaryPokemonLevel = this.temporaryPokemonLevel;
+      if (wrapper.tempLevel) {
+         wrapper.getStats().setLevelStats(wrapper.getNature(), wrapper.getForm(), wrapper.getPokemonLevel());
+         wrapper.recalculateMaxHP();
+      }
+
       wrapper.willUseItemInStack = this.willUseItemInStack;
       wrapper.willUseItemPokemon = this.willUseItemPokemon;
       wrapper.zMove = this.zMove;
```
