# Bonus stats that raise more than one stat are ignored

**Severity:** Medium | **Effect:** Feature doesn't work

## What happens

A Pokémon with bonus stats in two or more stats gets none of them.

## Cause

`initBattle` skips the bonus when `getStatModified()` is null, but that's also what it returns for more than one stat. The message below already handles that case.

## Fix

Check the rank instead. The patch also removes a second post of `ApplyBonusStatsEvent.Pre`: `publishEvent` has already posted it.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/StandardBattleController.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/StandardBattleController.java
@@ protected void initBattle() throws IllegalStateException { @@
          for (PixelmonWrapper pwx : px.controlledPokemon) {
             pwx.addAttackers();
             BonusStats potentialBonusStats = pwx.getBonusStats();
-            if (potentialBonusStats.getStatModified() == null) {
+            if (potentialBonusStats.getStatModificationRank() <= 0) {
                pwx.getBattleStats().setLoweredThisTurn(false);
                pwx.getBattleStats().setRaisedThisTurn(false);
             } else {
                ApplyBonusStatsEvent.Pre applyBonusStatsEventPre = this.publishEvent(new ApplyBonusStatsEvent.Pre(this, pwx, potentialBonusStats));
-               this.publishEvent(applyBonusStatsEventPre);
                if (!applyBonusStatsEventPre.isCanceled()) {
                   BonusStats bonusStats = applyBonusStatsEventPre.getBonusStats();
                   if (bonusStats.modifyPokemon(pwx)) {
```
