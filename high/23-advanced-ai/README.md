# AdvancedAI throws when no move has a target

**Severity:** High | **Effect:** Battle ends with an error

## What happens

With no foe on the field (an empty Tera raid lane, for example) the battle ends with "Too many errors".

## Cause

Even Struggle has no target then, so `pickBestChoice` returns null, and `getNextMove` reads `bestChoice.switchPokemon`. TacticalAI returns the null, which `chooseMove` handles.

## Fix

Check for null.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot read field "switchPokemon" because "bestChoice" is null
	at com.pixelmonmod.pixelmon.battles.controller.ai.type.AdvancedAI.getNextMove(AdvancedAI.java:73)
	at com.pixelmonmod.pixelmon.battles.controller.ai.BattleAI.getNextMove(BattleAI.java:65)
	at com.pixelmonmod.pixelmon.battles.controller.participants.BattleParticipant.getMove(BattleParticipant.java:421)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/ai/type/AdvancedAI.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/ai/type/AdvancedAI.java
@@ public MoveChoice getNextMove(PixelmonWrapper pw) { @@
       }
 
       bestChoice = this.pickBestChoice(pw.getBattleController(), choices, bestChoices);
-      if (!pw.getBattleController().simulateMode() && bestChoice.switchPokemon != null) {
+      if (!pw.getBattleController().simulateMode() && bestChoice != null && bestChoice.switchPokemon != null) {
          pw.getParticipant().switchingIn.add(bestChoice.switchPokemon);
       }
 
```
