# Electric Terrain and Taunt throw when a Pokémon has no move this turn

**Severity:** High | **Effect:** Battle ends with an error

## What happens

Effect Spore putting an attacker to sleep on Electric Terrain can end the battle if the Effect Spore Pokémon has just switched in. Taunt has the same problem on a turn without a move.

## Cause

Both read the category of a move that is null.

## Fix

Treat no move as not a status move. Electric Terrain still blocks the sleep, as Misty Terrain does.

## How we know

From crash reports on our live server. Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.battles.attacks.Attack.getAttackCategory()" because "user.attack" is null
	at com.pixelmonmod.pixelmon.battles.status.ElectricTerrain.stopsStatusChange(ElectricTerrain.java:60)
	at com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.cannotHaveStatus(PixelmonWrapper.java:4199)
	at com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.cannotHaveStatus(PixelmonWrapper.java:4160)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/status/ElectricTerrain.java
+++ b/com/pixelmonmod/pixelmon/battles/status/ElectricTerrain.java
@@ public int[] modifyPowerAndAccuracyTarget(int power, int accuracy, PixelmonWrapp @@
    @Override
    public boolean stopsStatusChange(StatusType t, PixelmonWrapper target, PixelmonWrapper user) {
       if (this.affectsPokemon(target) && (t == StatusType.Sleep || t == StatusType.Yawn)) {
-         if (user != target && user.attack.getAttackCategory() == AttackCategory.STATUS) {
+         if (user != target && user.attack != null && user.attack.getAttackCategory() == AttackCategory.STATUS) {
             target.getBattleController().sendToAll("pixelmon.effect.effectfailed", new Object[0]);
          }
 
--- a/com/pixelmonmod/pixelmon/battles/status/Taunt.java
+++ b/com/pixelmonmod/pixelmon/battles/status/Taunt.java
@@ public void applyEffect(PixelmonWrapper user, PixelmonWrapper target) { @@
 
    @Override
    public boolean canAttackThisTurn(PixelmonWrapper user, Attack a) {
-      if (a.getAttackCategory() != AttackCategory.STATUS || a.isAttack(AttackRegistry.ME_FIRST)) {
+      if (a == null || a.getAttackCategory() != AttackCategory.STATUS || a.isAttack(AttackRegistry.ME_FIRST)) {
          return true;
       } else if (user.usingZ && a.getAttackCategory() == AttackCategory.STATUS && !user.hasStatus(StatusType.MultiTurn)) {
          return true;
```
