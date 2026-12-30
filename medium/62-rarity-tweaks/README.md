# A second rarity tweak breaks the spawn chances

**Severity:** Medium | **Effect:** Spawns stop (addons)

## What happens

With two or more `RarityTweak`s, the total can drop below zero. `/checkspawns` then shows negative chances and nothing spawns. Pixelmon itself has one tweak, so this only affects addons.

## Cause

Inside the loop, `raritySum += rarity - original` adds the earlier tweaks' change again for every later tweak.

## Fix

Add only what the current tweak changed.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/spawning/calculators/SelectionAlgorithm.java
+++ b/com/pixelmonmod/pixelmon/api/spawning/calculators/SelectionAlgorithm.java
@@ default Map<String, Double> getPercentages(AbstractSpawner spawner, Map<SpawnLoc @@
             float rarity = adjustedRarities.get(spawnInfo);
 
             for (RarityTweak rarityTweak : spawner.rarityTweaks) {
+               float previous = rarity;
                rarity *= rarityTweak.getMultiplier(spawner, spawnInfo, raritySum, rarity);
-               raritySum += rarity - adjustedRarities.get(spawnInfo);
+               raritySum += rarity - previous;
             }
 
             adjustedRarities.put(spawnInfo, rarity);
@@ default SpawnInfo choose(AbstractSpawner spawner, SpawnLocation spawnLocation, L @@
                float rarity = finalRarities.get(spawnInfo);
 
                for (RarityTweak rarityTweak : spawner.rarityTweaks) {
+                  float previous = rarity;
                   rarity *= rarityTweak.getMultiplier(spawner, spawnInfo, raritySum, rarity);
-                  raritySum += rarity - finalRarities.get(spawnInfo);
+                  raritySum += rarity - previous;
                }
 
                finalRarities.put(spawnInfo, rarity);
```
