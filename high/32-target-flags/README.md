# Opening the move menu can crash the client in battles with allies

**Severity:** High | **Effect:** Client crash

## What happens

In raids and multi battles the move screen can crash with an `ArrayIndexOutOfBoundsException` in `BattleScreen.setTargeting`.

## Cause

`setTeamPokemon(PixelmonClientData[])` sizes the player's row of `targetted` by the Pokémon in the update, which leaves out allies and fainted Pokémon. Every reader indexes that row by `teamPokemon`.

## Fix

Size it by `teamPokemon`.

## How we know

From a player's crash report; the code is the same in 9.4.6.

## Error

```
java.lang.ArrayIndexOutOfBoundsException: Index 1 out of bounds for length 1
	at com.pixelmonmod.pixelmon.client.gui.battles.BattleScreen.setTargeting(BattleScreen.java:681)
	at com.pixelmonmod.pixelmon.client.gui.battles.battleScreens.ChooseAttack.renderMoveButtonsAndTargeting(ChooseAttack.java:161)
	at com.pixelmonmod.pixelmon.client.gui.battles.battleScreens.ChooseAttack.render(ChooseAttack.java:98)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/battles/ClientBattleManager.java
+++ b/com/pixelmonmod/pixelmon/client/gui/battles/ClientBattleManager.java
@@ public void setTeamPokemon(PixelmonClientData[] data) { @@
 
          if (!displayedOurPokemon.isEmpty() || data.length == 0) {
             this.displayedOurPokemon = displayedOurPokemon.toArray(new PixelmonClientData[0]);
-            this.targetted[0] = new boolean[this.displayedOurPokemon.length];
+            this.targetted[0] = new boolean[this.teamPokemon != null ? this.teamPokemon.length : this.displayedOurPokemon.length];
 
             for (PixelmonClientData pig : this.displayedOurPokemon) {
                pig.xPos = 120;
```
