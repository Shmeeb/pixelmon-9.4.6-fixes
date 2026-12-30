# Transform, Imposter and Mimic crash the client when they copy a Max Move

**Severity:** High | **Effect:** Client crash

## What happens

A Ditto that transforms into a Dynamax raid boss, or a Pokémon that uses Mimic on a Max or Z-Move, crashes its player's game as soon as the move menu opens.

## Cause

The copy keeps the Max Move but loses `originalMove`, so `getAttackCategory()` returns null, and `ChooseAttack` and `StylisedChooseAttack` call `getLocalizedName()` on it.

## Fix

Transform copies the normal move behind each Max Move, once. Mimic fails on Max and Z-Moves, as Sketch already does.

## How we know

Reproduced on an unmodified 9.4.6 server (the copied move has no category); passes with the patch.

## Error

We don't have the client's crash log. On an unmodified 9.4.6 server, a copied Tackle has the category `PHYSICAL` and a copied Max Strike has `null`, which is what the move menu then trips over.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/attacks/specialAttacks/basic/Mimic.java
+++ b/com/pixelmonmod/pixelmon/battles/attacks/specialAttacks/basic/Mimic.java
@@ public AttackResult applyEffectDuring(PixelmonWrapper user, PixelmonWrapper targ @@
       } else {
          Moveset originalMoveset = user.getMoveset();
          if (target.lastAttack != null
+            && !target.lastAttack.isMax
+            && !target.lastAttack.isZ
             && !target.lastAttack.isAttack(AttackRegistry.CHATTER, AttackRegistry.METRONOME, AttackRegistry.SKETCH, AttackRegistry.STRUGGLE)
             && !originalMoveset.hasAttack(target.lastAttack)) {
             Moveset moveset = originalMoveset.copy();
--- a/com/pixelmonmod/pixelmon/battles/status/Transformed.java
+++ b/com/pixelmonmod/pixelmon/battles/status/Transformed.java
@@ public Transformed(PixelmonWrapper user, PixelmonWrapper target) { @@
       this.moveset = new Moveset().withPokemon(user);
 
       for (Attack a : target.getMoveset()) {
-         Attack copy = a.copy();
+         Attack original = a.isMax && a.originalMove != null ? a.originalMove : a;
+         if (this.moveset.hasAttack(original)) {
+            continue;
+         }
+
+         Attack copy = original.copy();
          copy.setPP(copy.getMaxPP() != 1 ? 5 : 1);
          copy.overridePPMax(copy.getPP());
          this.moveset.add(copy);
```
