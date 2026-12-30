# AI look-ahead turns an unknown move into a switch to nobody

**Severity:** High | **Effect:** Battle ends with an error

## What happens

When a Pokémon has to use a move outside its moveset (Struggle, or a move called by Copycat and then locked by Encore), the AI's look-ahead goes wrong and can end the battle.

## Cause

`MoveChoice.copyFor` looks the move up in the copy's moveset and gets null. `isAttack()` is then false, so the choice is played as a switch to a null UUID. (9.4.6 fixed the exception on empty move slots here, but not this part.)

## Fix

Use Struggle, which is what the real battle falls back to.

## How we know

From crash reports on our live server. Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.battles.attacks.Attack.isAttack(com.pixelmonmod.pixelmon.battles.attacks.ImmutableAttack[])" because "attack" is null
	at com.pixelmonmod.pixelmon.api.pokemon.stats.Moveset.getMove(Moveset.java:665)
	at com.pixelmonmod.pixelmon.battles.controller.ai.MoveChoice.copyFor(MoveChoice.java:702)
	at com.pixelmonmod.pixelmon.battles.controller.ai.type.kingfisher.KingfisherAI.simulateTurn(KingfisherAI.java:582)
```

Shortened. Full trace: [error.log](error.log)

This is how it looked on 9.4.4. 9.4.6 no longer throws here. On an unmodified 9.4.6 server the copied choice comes back as a switch to nobody instead of an attack.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/ai/MoveChoice.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/ai/MoveChoice.java
@@ public MoveChoice copyFor(PixelmonWrapper wrapper) { @@
          return new MoveChoice(wrapper, this.switchPokemon);
       } else {
          Attack attack = wrapper.getMoveset().getMove(this.attack.getActualMove());
+         if (attack == null) {
+            attack = new Attack(AttackRegistry.STRUGGLE);
+         }
+
          List<PixelmonWrapper> targets = new ArrayList<>(this.targets.size());
 
          for (PixelmonWrapper target : this.targets) {
```
