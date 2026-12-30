# Boss trainers ignore the level cap and start hurt

**Severity:** Medium | **Effect:** Wrong level and HP

## What happens

A trainer with a boss tier is leveled from the players' stored levels, even when the rules cap or raise them. Its team keeps the HP of its old level.

## Cause

The NPC side's `preBattleChecks` can run before the player's side has applied the cap. `applyLevelScaling` sets HP after changing the level; the boss branch doesn't.

## Fix

Use the level the opponent will fight at, and start the team at full HP.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/EntityParticipant.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/EntityParticipant.java
@@ public void preBattleChecks() { @@
 
          for (BattleParticipant p : this.bc.participants()) {
             if (p.team != this.team && p.isPlayer()) {
-               lvl = Math.max(lvl, p.getHighestLevel());
+               lvl = Math.max(lvl, this.getBattleLevel(p));
             }
          }
 
@@ public void preBattleChecks() { @@
 
          for (PixelmonWrapper pw : this.allPokemon) {
             pw.setTempLevel(lvl);
+            pw.setHealth(pw.getMaxHealth());
          }
       } else if (this.levelScaling != null) {
          this.applyLevelScaling();
       }
    }
 
+   private int getBattleLevel(BattleParticipant opponent) {
+      int cap = this.getLevelCap();
+      return this.bc.getOrDefault(ContextKeys.RAISE_TO_CAP, false) ? cap : Math.min(opponent.getHighestLevel(), cap);
+   }
+
    private void applyLevelScaling() {
       if (PixelmonConfigProxy.getBattle().isNpcLevelScaling()) {
          if (!this.bc.getOrDefault(ContextKeys.RAISE_TO_CAP, false)) {
@@ public void checkAndHandleBossTier(PixelmonWrapper wrapper) { @@
 
          for (BattleParticipant p : this.bc.participants()) {
             if (p.team != this.team && p.isPlayer()) {
-               lvl = Math.max(lvl, p.getHighestLevel());
+               lvl = Math.max(lvl, this.getBattleLevel(p));
             }
          }
 
```
