# A raid that starts after a player has walked off crashes the server

**Severity:** Critical | **Effect:** Server crash

## What happens

If a lobby player leaves the 30 block range or dies during the countdown, the den's tick crashes the server when the raid starts. Dynamax and Tera raids both do this.

## Cause

Both start strategies build an NPC ally for every slot that isn't a valid player. A player's slot has no `ally` and no name, so `player.ally.skin()` throws.

## Fix

Before starting, abort if a slot without an ally isn't a valid player. Everyone is ejected and can rejoin, the same as when a player disconnects.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "String.isEmpty()" because "p_304441_" is null
	at com.pixelmonmod.pixelmon.battles.raids.dynamax.strategy.start.DynamaxBattleStartStrategy.getAllies(DynamaxBattleStartStrategy.java:116)
	at com.pixelmonmod.pixelmon.battles.raids.dynamax.strategy.start.DynamaxBattleStartStrategy.start(DynamaxBattleStartStrategy.java:47)
	at com.pixelmonmod.pixelmon.battles.raids.data.RaidData.startRaid(RaidData.java:413)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/raids/data/RaidData.java
+++ b/com/pixelmonmod/pixelmon/battles/raids/data/RaidData.java
@@ public void populateWithNPCs() { @@
    }
 
    public void startRaid(DenEntity den) {
+      for (RaidData.RaidPlayer player : this.players) {
+         if (player.ally == null && !player.isValidPlayerFor(den)) {
+            this.abort();
+            return;
+         }
+      }
+
       BattleController battleController = this.type.value().battleStartStrategy().start(den, this);
       if (battleController != null) {
          den.setInUseRaidData();
```
