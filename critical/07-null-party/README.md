# A player whose party failed to load crashes the server when they leave

**Severity:** Critical | **Effect:** Server crash

## What happens

When Pixelmon logs "Failed to load party for ...", the server stays up until that player logs out, and then stops.

## Cause

`removePlayer` calls `getPartyNow(player).retrieveAll(...)` without a null check.

## Fix

Nothing can be recalled without a party, so skip only that step. The rest of the logout cleanup still runs.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.api.storage.PlayerPartyStorage.retrieveAll(String)" because the return value of "com.pixelmonmod.pixelmon.api.storage.StorageProxy.getPartyNow(net.minecraft.world.entity.player.Player)" is null
	at com.pixelmonmod.pixelmon.listener.PixelmonPlayerTracker.removePlayer(PixelmonPlayerTracker.java:123)
	at com.pixelmonmod.pixelmon.listener.PixelmonPlayerTracker.onPlayerLogout(PixelmonPlayerTracker.java:96)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/listener/PixelmonPlayerTracker.java
+++ b/com/pixelmonmod/pixelmon/listener/PixelmonPlayerTracker.java
@@ @@
 import com.pixelmonmod.pixelmon.api.config.PixelmonConfigProxy;
 import com.pixelmonmod.pixelmon.api.economy.BankAccountProxy;
 import com.pixelmonmod.pixelmon.api.pokemon.LearnMoveController;
+import com.pixelmonmod.pixelmon.api.storage.PlayerPartyStorage;
 import com.pixelmonmod.pixelmon.api.storage.StoragePosition;
 import com.pixelmonmod.pixelmon.api.storage.StorageProxy;
 import com.pixelmonmod.pixelmon.api.trading.NPCTrades;
@@ public static void onPlayerDeath(LivingDeathEvent event) { @@
    }
 
    public static void removePlayer(ServerPlayer player, BattleEndCause cause) {
-      StorageProxy.getPartyNow(player).retrieveAll("Forced");
+      PlayerPartyStorage party = StorageProxy.getPartyNow(player);
+      if (party != null) {
+         party.retrieveAll("Forced");
+      }
+
       BattleQuery bq = BattleQueryManager.getQuery(player);
       if (bq != null) {
          bq.declineQuery(player);
```
