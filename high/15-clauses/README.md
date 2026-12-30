# The species and item clauses never reject a team

**Severity:** High | **Effect:** Rule not enforced

## What happens

Any team passes the "no duplicate species" and "no duplicate items" rules.

## Cause

Both check a `seen` set but never add anything to it.

## Fix

Use the result of `add`. Pokémon without a held item don't count as duplicates.

## How we know

Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

Nothing is logged. On an unmodified 9.4.6 server, two Pikachu pass the species clause, and two Pokémon that both hold Leftovers pass the item clause. With the patch both are rejected.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/api/rules/requirement/type/pokemon/NoDuplicateSpeciesBattleRequirement.java
+++ b/com/pixelmonmod/pixelmon/battles/api/rules/requirement/type/pokemon/NoDuplicateSpeciesBattleRequirement.java
@@ public boolean validate(Pokemon... party) { @@
       Set<Integer> seenSpecies = new HashSet<>();
 
       for (Pokemon pokemon : party) {
-         if (pokemon != null && seenSpecies.contains(pokemon.getSpecies().getDex())) {
+         if (pokemon != null && !seenSpecies.add(pokemon.getSpecies().getDex())) {
             return false;
          }
       }
--- a/com/pixelmonmod/pixelmon/battles/api/rules/requirement/type/item/NoDuplicateItemBattleRequirement.java
+++ b/com/pixelmonmod/pixelmon/battles/api/rules/requirement/type/item/NoDuplicateItemBattleRequirement.java
@@ public boolean validate(Pokemon... party) { @@
       Set<Item> seenItems = new HashSet<>();
 
       for (Pokemon pokemon : party) {
-         if (pokemon != null && seenItems.contains(pokemon.getHeldItem().getItem())) {
+         if (pokemon != null && !pokemon.getHeldItem().isEmpty() && !seenItems.add(pokemon.getHeldItem().getItem())) {
             return false;
          }
       }
```
