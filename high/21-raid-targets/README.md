# Struggle, Outrage and forced moves pick no target in raids, and Struggle can hit its own user

**Severity:** High | **Effect:** Raid ends with an error

## What happens

In a raid, a player in slot 3 or 4 who is locked into a move, or anyone whose neighbors have fainted and who uses Struggle, Outrage, Thrash, Petal Dance or Raging Fury, can force-end the raid. In single battles, Struggle can hit the Pokémon using it, which then also takes the recoil.

## Cause

`getTargets` and the random target picks only look at foes next to the user's own slot, but a raid has one foe. A spread move then reads past the end of the list, and a random pick returns null and becomes the target. In 9.4.6 `EvaluationBattleRandomness.getRandomTarget` also reads index 0 of the empty array. In singles, Struggle keeps the target the client sent, and that can be the one for the Pokémon's first move, such as Protect.

## Fix

Pick from every living foe that `canReachTarget` allows, and pick nothing if there is none. In singles, Struggle always targets the opposing Pokémon.

## How we know

From crash reports on our live server. The single battle part is reproduced on an unmodified 9.4.6 server and passes with the patch, and the empty list error also ends double battles there. The raid part has only been tested as our mixin.

## Error

```
java.lang.ArrayIndexOutOfBoundsException: Index 0 out of bounds for length 0
	at com.pixelmonmod.pixelmon.battles.controller.random.policy.EvaluationBattleRandomness.getRandomTarget(EvaluationBattleRandomness.java:176)
	at com.pixelmonmod.pixelmon.battles.attacks.specialAttacks.basic.Struggle.modifyTargets(Struggle.java:20)
	at com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.manageTargeting(PixelmonWrapper.java:1618)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
@@ private boolean hasAllyThatCanAIMegaEvolve() { @@
       return false;
    }
 
+   public List<PixelmonWrapper> getReachableOpponents(Attack attack) {
+      return this.getOpponentPokemon().stream().filter(foe -> foe != null && foe.isAlive() && attack.canReachTarget(this, foe)).toList();
+   }
+
+   @Nullable
+   public PixelmonWrapper getRandomReachableOpponent(Attack attack) {
+      PixelmonWrapper[] foes = this.getReachableOpponents(attack).toArray(new PixelmonWrapper[0]);
+      return foes.length == 0 ? null : this.getBattleController().randomness().getRandomTarget(this, foes);
+   }
+
    public List<PixelmonWrapper> getTargets(Attack chosenAttack) {
       List<PixelmonWrapper> targets = new ArrayList<>();
       if (chosenAttack == null) {
@@ public List<PixelmonWrapper> getTargets(Attack chosenAttack) { @@
          List<PixelmonWrapper> opponentPokemon = this.participant.getOpponentPokemon();
          boolean[][] targetted = new boolean[][]{new boolean[teamPokemon.size()], new boolean[opponentPokemon.size()]};
          int mypos = teamPokemon.indexOf(this);
+         if (this.getBattleController().getBattleType() != BattleType.HORDE && mypos > opponentPokemon.size()) {
+            if (info.hitsAll) {
+               teamPokemon.stream().filter(ally -> chosenAttack.canReachTarget(this, ally)).forEach(targets::add);
+               targets.addAll(this.getReachableOpponents(chosenAttack));
+            } else {
+               PixelmonWrapper target = this.getRandomReachableOpponent(chosenAttack);
+               if (target != null) {
+                  targets.add(target);
+               }
+            }
+
+            return targets;
+         }
+
          if (this.getBattleController().getBattleType() == BattleType.HORDE && info.hitsAll && info.hitsOppositeFoe && info.hitsAdjacentFoe) {
             targets.addAll(opponentPokemon);
             return targets;
--- a/com/pixelmonmod/pixelmon/battles/attacks/specialAttacks/basic/Struggle.java
+++ b/com/pixelmonmod/pixelmon/battles/attacks/specialAttacks/basic/Struggle.java
@@ @@
 public class Struggle extends SpecialAttackBase {
    @Override
    public void modifyTargets(List<PixelmonWrapper> targets, Attack a, PixelmonWrapper user) {
-      if (user.getBattleController().getBattleType().getNumPokemon() > 1) {
-         targets.clear();
-         targets.add(user.getBattleController().randomness().getRandomTarget(user, user.getAdjacentOpponents().toArray(new PixelmonWrapper[0])));
+      PixelmonWrapper target = user.getBattleController().getBattleType().getNumPokemon() > 1
+         ? user.getRandomReachableOpponent(a)
+         : user.getOppositePokemon();
+      targets.clear();
+      if (target != null) {
+         targets.add(target);
       }
    }
 
--- a/com/pixelmonmod/pixelmon/battles/attacks/specialAttacks/multiTurn/PetalDance.java
+++ b/com/pixelmonmod/pixelmon/battles/attacks/specialAttacks/multiTurn/PetalDance.java
@@ public class PetalDance extends MultiTurnSpecialAttackBase { @@
    public void modifyTargets(List<PixelmonWrapper> targets, Attack a, PixelmonWrapper user) {
       if (user.getBattleController().getBattleType().getNumPokemon() > 1) {
          targets.clear();
-         List<PixelmonWrapper> allTargets = user.getTargets(a);
-         PixelmonWrapper randomTarget = user.getBattleController().randomness().getRandomTarget(user, allTargets.toArray(new PixelmonWrapper[0]));
-         targets.add(randomTarget);
+         PixelmonWrapper randomTarget = user.getRandomReachableOpponent(a);
+         if (randomTarget != null) {
+            targets.add(randomTarget);
+         }
       }
    }
 
```
