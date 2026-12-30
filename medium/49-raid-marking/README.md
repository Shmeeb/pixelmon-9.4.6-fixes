# Spread moves fail from raid slots 3 and 4

**Severity:** Medium | **Effect:** Moves fail

## What happens

Earthquake or Precipice Blades from the third or fourth raider hits only allies or nothing. Struggle and Outrage fail from slot 2 on.

## Cause

The client marks the foes across from and beside the player's own slot, and a raid has only one foe.

## Fix

In raids, mark the boss for every move that can hit a foe and isn't aimed by hand.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/battles/BattleScreen.java
+++ b/com/pixelmonmod/pixelmon/client/gui/battles/BattleScreen.java
@@ @@
 import it.unimi.dsi.fastutil.ints.IntOpenHashSet;
 import it.unimi.dsi.fastutil.ints.IntSet;
 import java.util.ArrayList;
+import java.util.Arrays;
 import java.util.HashMap;
 import java.util.List;
 import java.util.Map;
@@ public boolean setTargeting(PixelmonClientData pig, Attack attack, int opponentT @@
          }
       }
 
+      if (this.bm.battleType == BattleType.RAID
+         && userTarget == -1
+         && opponentTarget == -1
+         && info.hitsOppositeFoe
+         && !attack.isAttack(AttackRegistry.CURSE)) {
+         Arrays.fill(this.bm.targetted[1], true);
+      }
+
       if (userTarget >= 0) {
          return this.bm.targetted[0].length > userTarget && this.bm.targetted[0][userTarget];
       } else {
```
