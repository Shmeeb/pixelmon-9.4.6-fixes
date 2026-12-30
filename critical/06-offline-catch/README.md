# A catch that finishes after the thrower logs out crashes the server or loses the Pokémon

**Severity:** Critical | **Effect:** Server crash, lost Pokémon

## What happens

A ball keeps shaking after its thrower logs out. When the catch succeeds, the Pokédex update crashes the server. If the storages were saved in the meantime, the Pokémon instead goes into a party that is never saved again.

## Cause

`ServerStoredPokedex` reads the registries through its owner, who is offline. `NetworkHelper.sendPacket(Player, CustomPacketPayload)` also doesn't check for a missing player, unlike its twin with the arguments the other way around. Separately, the thrower still holds the storages that were dropped from memory after the logout save.

## Fix

Read the registries from the server, let both `sendPacket` versions skip a missing player, and refresh an offline thrower's cached storages before the catch uses them.

## How we know

From crash reports on our live server. Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.NullPointerException: Cannot invoke "net.minecraft.server.level.ServerPlayer.registryAccess()" because the return value of "com.pixelmonmod.pixelmon.api.pokedex.ServerStoredPokedex.getOwner()" is null
	at com.pixelmonmod.pixelmon.api.pokedex.ServerStoredPokedex.getAvailablePokedexes(ServerStoredPokedex.java:46)
	at com.pixelmonmod.pixelmon.api.pokedex.StoredPokedex.setCaught(StoredPokedex.java:84)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokedex/ServerStoredPokedex.java
+++ b/com/pixelmonmod/pixelmon/api/pokedex/ServerStoredPokedex.java
@@ @@
 package com.pixelmonmod.pixelmon.api.pokedex;
 
 import com.pixelmonmod.pixelmon.api.pokedex.data.PlayerDexData;
+import com.pixelmonmod.pixelmon.api.util.helpers.RegistryHelper;
 import com.pixelmonmod.pixelmon.api.util.helpers.ResourceLocationHelper;
 import com.pixelmonmod.pixelmon.comm.packetHandlers.pokedex.ClearPokedexPacket;
 import com.pixelmonmod.tcg.api.util.helper.NetworkHelper;
@@ protected PokedexStorage createPokedex(ResourceKey<Pokedex> key) { @@
 
    @Override
    protected List<Reference<Pokedex>> getAvailablePokedexes() {
-      RegistryAccess registryAccess = this.getOwner().registryAccess();
+      RegistryAccess registryAccess = RegistryHelper.registryAccess();
       Registry<Pokedex> registry = registryAccess.registryOrThrow(Pokedex.REGISTRY);
       return registry.holders().toList();
    }
--- a/com/pixelmonmod/tcg/api/util/helper/NetworkHelper.java
+++ b/com/pixelmonmod/tcg/api/util/helper/NetworkHelper.java
@@ public static void sendPacket(CustomPacketPayload packet, Player serverPlayer) { @@
    }
 
    public static void sendPacket(Player serverPlayer, CustomPacketPayload packet) {
-      PacketDistributor.sendToPlayer((ServerPlayer)serverPlayer, packet);
-      if (Pixelmon.LOG_PACKETS) {
-         Pixelmon.LOGGER.info("Packet sent: " + packet.getClass().getSimpleName());
-      }
+      sendPacket(packet, serverPlayer);
    }
 
    public static void sendNearbyPacket(CustomPacketPayload packet, ServerLevel level, double x, double y, double z, double radius) {
--- a/com/pixelmonmod/pixelmon/api/util/helpers/NetworkHelper.java
+++ b/com/pixelmonmod/pixelmon/api/util/helpers/NetworkHelper.java
@@ public static void sendPacket(CustomPacketPayload packet, Player serverPlayer) { @@
    }
 
    public static void sendPacket(Player serverPlayer, CustomPacketPayload packet) {
-      PacketDistributor.sendToPlayer((ServerPlayer)serverPlayer, packet);
-      if (Pixelmon.LOG_PACKETS) {
-         Pixelmon.LOGGER.info("Packet sent: " + packet.getClass().getSimpleName());
-      }
+      sendPacket(packet, serverPlayer);
    }
 
    public static void sendNearbyPacket(CustomPacketPayload packet, ServerLevel level, double x, double y, double z, double radius) {
--- a/com/pixelmonmod/pixelmon/entities/pokeballs/EmptyPokeBallEntity.java
+++ b/com/pixelmonmod/pixelmon/entities/pokeballs/EmptyPokeBallEntity.java
@@ public void tick() { @@
    }
 
    private void storeCapture() {
+      this.refreshOfflineThrower();
       if (this.pixelmon != null) {
          this.pixelmon.retrieve("PokemonCaught");
       }
@@ private void storeCapture() { @@
       }
    }
 
+   private void refreshOfflineThrower() {
+      if (this.thrower instanceof ServerPlayer player && player.hasDisconnected()) {
+         player.invalidateCache();
+      }
+   }
+
    protected void catchPokemon() {
+      this.refreshOfflineThrower();
       if (!this.isBattleThrown && this.pokemon != null && this.pokemon.getBattleController() != null) {
          boolean inBattle = this.pokemon.getBattleController().checkValid();
          if (inBattle) {
```
