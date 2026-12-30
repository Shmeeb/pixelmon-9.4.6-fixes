# Shell Side Arm is never physical and uses up the target's Kebia Berry

**Severity:** Medium | **Effect:** Wrong damage

## What happens

The move should use the category that does more damage. It always stays special, and the berry is gone before the hit it should have halved.

## Cause

Both damage calculations run with the same category, and they run for real instead of in simulate mode.

## Fix

Calculate each category in simulate mode, then use the better one.

## How we know

Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

Nothing is logged. On an unmodified 9.4.6 server the move stays special against a target with 20 Defense and 148 Special Defense. With the patch it is physical.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/attacks/specialAttacks/basic/ShellSideArm.java
+++ b/com/pixelmonmod/pixelmon/battles/attacks/specialAttacks/basic/ShellSideArm.java
@@ @@
 public class ShellSideArm extends SpecialAttackBase {
    @Override
    public AttackResult applyEffectStart(PixelmonWrapper user, PixelmonWrapper target) {
-      int special = user.attack.doDamageCalc(user, target, 1.0);
-      int physical = user.attack.doDamageCalc(user, target, 1.0);
-      if (special > physical) {
-         user.attack.overrideAttackCategory(AttackCategory.SPECIAL);
-         user.attack.overrideMakesContact(false);
-      } else if (special == physical && user.bc.randomness().raw().nextRandomChance()) {
+      boolean wasSimulating = user.bc.simulateMode();
+      user.bc.simulateMode(true); // only compare: don't use up the target's Kebia Berry
+      int special;
+      int physical;
+
+      try {
          user.attack.overrideAttackCategory(AttackCategory.SPECIAL);
-         user.attack.overrideMakesContact(false);
+         special = user.attack.doDamageCalc(user, target, 1.0);
+         user.attack.overrideAttackCategory(AttackCategory.PHYSICAL);
+         physical = user.attack.doDamageCalc(user, target, 1.0);
+      } finally {
+         user.bc.simulateMode(wasSimulating);
       }
 
+      boolean isPhysical = physical > special || physical == special && user.bc.randomness().raw().nextRandomChance();
+      user.attack.overrideAttackCategory(isPhysical ? AttackCategory.PHYSICAL : AttackCategory.SPECIAL);
+      user.attack.overrideMakesContact(isPhysical);
+
       return AttackResult.proceed;
    }
 }
```
