# "Defaulting to the opponent's first Pokémon" doesn't do that

**Severity:** Low | **Effect:** AI turn wasted

## What happens

The log says so, but the move is still used without a target and fails. We saw it on 9.4.5 with Kingfisher's forced moves. 9.4.6 gives those a target, so this is now only a safety net.

## Cause

`chooseMove` logs the message and passes the empty list on.

## Fix

Get the targets from `getTargets`.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

There is no exception, only the log line about defaulting to the opponent's first Pokémon.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
@@ public void chooseMove() { @@
    public void chooseMove(MoveChoice moveChoice) {
       if (moveChoice != null) {
          if (moveChoice.isAttack()) {
+            if (moveChoice.targets.isEmpty()) {
+               moveChoice.targets = this.getTargets(moveChoice.attack);
+            }
+
             if (moveChoice.targets.isEmpty() && !this.getBattleController().isSimulatedBattle()) {
                Pixelmon.LOGGER
                   .error(
-                     "No targets were found for an attack. Defaulting to targeting the opponent's first Pokémon. This shouldn't happen and may be a bug, so please report this if you see it."
+                     "No targets were found for an attack. This shouldn't happen and may be a bug, so please report this if you see it."
                   );
             }
 
```
