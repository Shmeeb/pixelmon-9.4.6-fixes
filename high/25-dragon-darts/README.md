# Dragon Darts from a fainted user throws

**Severity:** High | **Effect:** Battle ends with an error

## What happens

A raider waiting for a revive stays on the field at 0 HP. When the raid boss's AI weighs that raider's Dragon Darts, the raid ends with an error.

## Cause

The hit loop only runs while the user is alive, and `lastResult` is read afterwards even if there was no hit.

## Fix

Fail the move when the user has fainted.

## How we know

From crash reports on our live server. Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.battles.controller.log.SingleInstanceMoveResult.getAttackResult()" because "this.lastResult" is null
	at com.pixelmonmod.pixelmon.battles.attacks.specialAttacks.basic.DragonDarts.applyEffectStart(DragonDarts.java:116)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/attacks/specialAttacks/basic/DragonDarts.java
+++ b/com/pixelmonmod/pixelmon/battles/attacks/specialAttacks/basic/DragonDarts.java
@@ public class DragonDarts extends SpecialAttackBase { @@
    public AttackResult applyEffectStart(PixelmonWrapper user, PixelmonWrapper target) {
       if (user.isEffectResolving("pixelmon:dragon_darts")) {
          return AttackResult.proceed;
+      } else if (!user.isAlive()) {
+         return AttackResult.failed;
       } else {
          PixelmonWrapper nextTarget = target;
          user.inMultipleHit = true;
```
