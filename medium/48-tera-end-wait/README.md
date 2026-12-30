# A beaten Tera raid boss can stay on the field for 20 seconds

**Severity:** Medium | **Effect:** Raid end delayed

## What happens

When an NPC ally lands the last hit, the other players keep attacking a fainted boss with "no targets" for up to 20 seconds.

## Cause

An NPC lane waits 20 seconds after each attack (`waitTicks`), and `update()` returns before it gets to the pending defeat.

## Fix

Clear the wait when a defeat is pending.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/StandardBattleController.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/StandardBattleController.java
@@ private void processPendingDefeatedChecks() { @@
          if (this.pendingDefeatedSinceTick == -1) {
             this.pendingDefeatedSinceTick = this.ticks;
          }
+
+         this.waitTicks = 0; // an NPC lane's rest must not hold up the end of the raid
       }
    }
 
```
