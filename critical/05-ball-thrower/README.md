# A thrown Poké Ball that is unloaded and loaded again crashes the server

**Severity:** Critical | **Effect:** Server crash

## What happens

A ball that is still in the air when its chunk unloads comes back without its thrower, slot, type or mode. When it lands or hits a Pokémon, the server crashes.

## Cause

None of those fields are saved, and the hit code asks for `getPartyNow((ServerPlayer)this.thrower)` with a null thrower.

## Fix

Remove a ball without a thrower on its first server tick. The Pokémon it would have sent out is still in the party.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "net.minecraft.world.entity.player.Player.getUUID()" because "player" is null
	at com.pixelmonmod.pixelmon.api.storage.StorageManager.getParty(StorageManager.java:139)
	at com.pixelmonmod.pixelmon.api.storage.StorageManager.getPartyNow(StorageManager.java:127)
	at com.pixelmonmod.pixelmon.api.storage.StorageProxy.getPartyNow(StorageProxy.java:198)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/entities/pokeballs/PokeBallEntity.java
+++ b/com/pixelmonmod/pixelmon/entities/pokeballs/PokeBallEntity.java
@@ protected <A> void define(Builder builder, DataSync<?, A> sync, A value) { @@
 
    @Override
    public void tick() {
+      if (!this.level.isClientSide && this.thrower == null) {
+         this.discard();
+         return;
+      }
+
       super.tick();
       if (this.level.isClientSide) {
          this.animationTick();
```
