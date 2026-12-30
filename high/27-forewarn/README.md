# Forewarn throws when the opponents have no moves to reveal

**Severity:** High | **Effect:** Battle ends with an error

## What happens

If a Forewarn Pokémon comes in while there is no opponent on the field, the battle ends with an error.

## Cause

It picks from an empty list with `strongestAttacks.get(r)`.

## Fix

Say nothing when the list is empty.

## How we know

From crash reports on our live server. Reproduced on an unmodified 9.4.6 server, where it also ended a few AI battles; none with the patch.

## Error

```
java.lang.IndexOutOfBoundsException: Index 0 out of bounds for length 0
	at com.pixelmonmod.pixelmon.api.pokemon.ability.abilities.Forewarn.applySwitchInEffect(Forewarn.java:79)
	at com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.afterSwitch(PixelmonWrapper.java:2441)
	at com.pixelmonmod.pixelmon.battles.controller.StandardBattleController.handlePostSynchronizedSwitches(StandardBattleController.java:815)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokemon/ability/abilities/Forewarn.java
+++ b/com/pixelmonmod/pixelmon/api/pokemon/ability/abilities/Forewarn.java
@@ public void applySwitchInEffect(PixelmonWrapper newPokemon) { @@
          }
       }
 
+      if (strongestAttacks.isEmpty()) {
+         return;
+      }
+
       int r = RandomHelper.getRandomNumberBetween(0, strongestAttacks.size() - 1);
       Attack warnedAttack = strongestAttacks.get(r);
       newPokemon.getBattleController()
```
