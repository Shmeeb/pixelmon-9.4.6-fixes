# The full heal rule doesn't heal the Pokémon that are fighting

**Severity:** Medium | **Effect:** Rule doesn't work

## What happens

With the full heal rule on, hurt or fainted Pokémon still start the battle that way. If the battle also uses temporary levels, the player's own Pokémon keep the damage afterwards.

## Cause

`preBattleChecks` heals the stored party, but the battle copies were made before that. In `writeChangesToOriginalPokemon`, the temporary level branch ignores the rule.

## Fix

Heal the battle copies too, and restore the starting HP in both branches.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/BattleParticipant.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/BattleParticipant.java
@@ public void preBattleChecks() { @@
          partyStorage.heal();
       }
 
+      if (fullHeal) {
+         for (PixelmonWrapper p : this.allPokemon) {
+            if (p != null) {
+               p.setHealth(p.getMaxHealth());
+               p.getStatuses().clear();
+            }
+         }
+      }
+
       for (PixelmonWrapper px : this.controlledPokemon) {
          this.releasePokemon(px);
          this.clearMovement(px);
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
@@ public void writeChangesToOriginalPokemon() { @@
             this.getOriginalPokemon()
                .getStats()
                .setLevelStats(this.getOriginalPokemon().getNature(), this.getOriginalPokemon().getForm(), this.getOriginalPokemon().getPokemonLevel());
-            this.getOriginalPokemon().setHealth(Math.round(healthPercentage / 100.0F * this.getOriginalPokemon().getMaxHealth()), false);
+            this.getOriginalPokemon()
+               .setHealth(fullHeal ? this.startHealth : Math.round(healthPercentage / 100.0F * this.getOriginalPokemon().getMaxHealth()), false);
             this.getOriginalPokemon().markDirty(EnumUpdateType.Stats);
          } else {
             if (fullHeal) {
```
