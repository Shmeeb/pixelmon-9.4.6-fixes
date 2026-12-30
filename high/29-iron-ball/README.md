# Checking a move against a Flying-type with an Iron Ball throws

**Severity:** High | **Effect:** Battle ends with an error

## What happens

The battle can end while an AI is weighing its moves against a Flying-type that holds an Iron Ball.

## Cause

`getTypeEffectiveness` reads `user.attack`, which is null until a move has been picked.

## Fix

With no move picked, use the move that is being checked.

## How we know

From crash reports on our live server. Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.battles.attacks.Attack.getType()" because "user.attack" is null
	at com.pixelmonmod.pixelmon.battles.attacks.Attack.getTypeEffectiveness(Attack.java:2349)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/attacks/Attack.java
+++ b/com/pixelmonmod/pixelmon/battles/attacks/Attack.java
@@ public double getTypeEffectiveness(PixelmonWrapper user, PixelmonWrapper target) @@
          && (
             !target.hasType(Type.FLYING)
                || target.getUsableHeldItem().getHeldItemType() != EnumHeldItems.ironBall
-               || !user.attack.getType().is(Type.GROUND)
+               || !(user.attack != null ? user.attack : this).getType().is(Type.GROUND)
                || target.getBattleController().globalStatusController().hasStatus(StatusType.Gravity)
                || target.hasStatus(StatusType.SmackedDown)
          )) {
```
