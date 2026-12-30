# A Pokémon is lost if its catcher logs out right after "You captured ...!"

**Severity:** Critical | **Effect:** Lost Pokémon

## What happens

The Pokémon is only stored two seconds after the message. If the player logs out in between and the chunk stops ticking, both the Pokémon and the ball are gone.

## Cause

`storeCapture()` waits for the ball to tick 40 more times.

## Fix

Finish any pending captures at logout, before the battle and storage cleanup runs.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/entities/pokeballs/EmptyPokeBallEntity.java
+++ b/com/pixelmonmod/pixelmon/entities/pokeballs/EmptyPokeBallEntity.java
@@ public void tick() { @@
       }
    }
 
+   public void finishPendingCapture() {
+      if (this.capturedPokemon && !this.isRemoved()) {
+         this.storeCapture();
+         this.discard();
+      }
+   }
+
    private void storeCapture() {
       if (this.pixelmon != null) {
          this.pixelmon.retrieve("PokemonCaught");
--- a/com/pixelmonmod/pixelmon/listener/PixelmonPlayerTracker.java
+++ b/com/pixelmonmod/pixelmon/listener/PixelmonPlayerTracker.java
@@ @@
 import com.pixelmonmod.pixelmon.comm.packetHandlers.daycare.SendEntireDayCarePacket;
 import com.pixelmonmod.pixelmon.entities.pixelmon.drops.DropItemQueryList;
 import com.pixelmonmod.pixelmon.entities.pixelmon.helpers.EvolutionQueryList;
+import com.pixelmonmod.pixelmon.entities.pokeballs.EmptyPokeBallEntity;
 import com.pixelmonmod.pixelmon.enums.EnumMegaItem;
 import net.minecraft.server.level.ServerPlayer;
 import net.minecraft.world.entity.Entity;
 import net.minecraft.world.entity.player.Player;
 import net.minecraft.world.level.GameRules;
+import net.minecraft.world.level.entity.EntityTypeTest;
 import net.neoforged.bus.api.EventPriority;
 import net.neoforged.bus.api.SubscribeEvent;
 import net.neoforged.neoforge.event.entity.living.LivingDeathEvent;
@@ public static void onPlayerLogin(PlayerLoggedInEvent event) { @@
    @SubscribeEvent
    public static void onPlayerLogout(PlayerLoggedOutEvent event) {
       Player player = event.getEntity();
-      if (player instanceof ServerPlayer) {
-         removePlayer((ServerPlayer)player, BattleEndCause.PLAYER_QUIT);
+      if (player instanceof ServerPlayer serverPlayer) {
+         for (EmptyPokeBallEntity ball : serverPlayer.serverLevel()
+            .getEntities(EntityTypeTest.forClass(EmptyPokeBallEntity.class), ball -> ball.getThrower() == serverPlayer)) {
+            ball.finishPendingCapture();
+         }
+
+         removePlayer(serverPlayer, BattleEndCause.PLAYER_QUIT);
       }
    }
 
```
