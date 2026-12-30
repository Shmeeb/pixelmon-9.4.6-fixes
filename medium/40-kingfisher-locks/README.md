# KingfisherAI never switches out of a useless locked move

**Severity:** Medium | **Effect:** Weak AI

## What happens

A Choice Band Groudon locked into Earthquake keeps using it against a Levitate Pokémon. An AI Pokémon holding a Metronome (the item) repeats its first move all battle.

## Cause

`getForcedChoices` returns only the locked move, so switching is never considered. The Metronome item stores its last move in `choiceLocked` too, although it doesn't lock anything.

## Fix

Treat the lock as forced only while the move can affect an opponent, and ignore `choiceLocked` for the Metronome item.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/ai/type/kingfisher/KingfisherAI.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/ai/type/kingfisher/KingfisherAI.java
@@ @@
 import com.pixelmonmod.pixelmon.api.battles.AttackCategory;
 import com.pixelmonmod.pixelmon.api.battles.BattleEndCause;
 import com.pixelmonmod.pixelmon.api.battles.attack.AttackRegistry;
+import com.pixelmonmod.pixelmon.api.pokemon.ability.abilities.Levitate;
 import com.pixelmonmod.pixelmon.api.pokemon.stats.BattleStatsType;
 import com.pixelmonmod.pixelmon.api.pokemon.type.Type;
 import com.pixelmonmod.pixelmon.battles.attacks.Attack;
@@ @@
 import com.pixelmonmod.pixelmon.battles.status.StatusBase;
 import com.pixelmonmod.pixelmon.battles.status.StatusPersist;
 import com.pixelmonmod.pixelmon.battles.status.StatusType;
+import com.pixelmonmod.pixelmon.items.heldItems.MetronomeItem;
 import java.util.ArrayList;
 import java.util.Arrays;
 import java.util.Collections;
@@ private Attack movesetEntryFor(PixelmonWrapper wrapper, Attack held) { @@
       }
    }
 
+   private static boolean cannotAffectOpponents(PixelmonWrapper user, Attack attack) {
+      List<PixelmonWrapper> opponents = user.getOpponentPokemon();
+      return attack.getAttackCategory() != AttackCategory.STATUS
+         && !opponents.isEmpty()
+         && opponents.stream()
+            .allMatch(
+               foe -> attack.getTypeEffectiveness(user, foe) == 0.0
+                  || foe.getBattleAbility(user) instanceof Levitate levitate && !levitate.allowsIncomingAttack(foe, user, attack)
+            );
+   }
+
    public List<MoveChoice> getForcedChoices(PixelmonWrapper wrapper) {
       if (wrapper.hasStatus(StatusType.Recharge)) {
          return null;
@@ public List<MoveChoice> getForcedChoices(PixelmonWrapper wrapper) { @@
          if (wrapper.hasStatus(StatusType.Encore)) {
             Encore encore = (Encore)wrapper.getStatus(StatusType.Encore);
             Attack locked = this.movesetEntryFor(wrapper, encore.attack);
-            if (locked != null) {
+            if (locked != null && !cannotAffectOpponents(wrapper, locked)) {
                return this.withTargets(wrapper, locked);
             }
          }
 
-         if (wrapper.choiceLocked != null) {
+         if (wrapper.choiceLocked != null && !(wrapper.getHeldItemAsItemHeld() instanceof MetronomeItem)) {
             Attack locked = this.movesetEntryFor(wrapper, wrapper.choiceLocked);
-            if (locked != null) {
+            if (locked != null && !cannotAffectOpponents(wrapper, locked)) {
                return this.withTargets(wrapper, locked);
             }
          }
```
