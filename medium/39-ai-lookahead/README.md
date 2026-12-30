# The AI's look-ahead battles reach the real player and the real battle

**Severity:** Medium | **Effect:** Confusing or wrong battle state

## What happens

KingfisherAI plays turns on a copy of the battle. Some effects in that copy still reach the player or keep their result:
- **Emergency Exit, Wimp Out, Eject Pack:** the player gets a real switch screen before anyone has moved, and a Pokémon picked there comes in at once.
- **Illusion:** the copy's data overwrites the active Pokémon's name and HP on screen. Its end-of-battle refresh also arrives after the screen has closed and shows up in the next battle.
- **Ditto and Mimic:** after Transform, the move menu goes back to only Transform every turn.
- **Genesect:** "Genesect changed form!" is sent many times a turn, because copying a Pokémon sets its held item and that posts the event even when the form stays the same.
- **Berries:** a berry "eaten" while an AI weighs a move leaves `eatenBerry` set, so Belch works without one.

## Cause

These places send packets directly, or change state, without checking `disableCommunication()`, `isSimulatedBattle()` or `simulateMode()`. The moveset packet is sent while the copy is being built, before it's marked as a simulation, so it needs `boundToWorld`.

## Fix

Add the missing check in each place.

## How we know

Seen on our live server. The berry part is reproduced on an unmodified 9.4.6 server and passes with the patch.

## Error

Nothing is logged. On an unmodified 9.4.6 server, a Kee Berry eaten in a simulated turn marks the real Pokémon's berry as eaten. With the patch it doesn't.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokemon/ability/abilities/EmergencyExit.java
+++ b/com/pixelmonmod/pixelmon/api/pokemon/ability/abilities/EmergencyExit.java
@@ private void handleSwitch(PixelmonWrapper user, PixelmonWrapper target) { @@
             target.getBattleController().sendToAll("pixelmon.effect.escape", new Object[]{target.getNickname()});
             target.setUpSwitchMove();
             if (targetParticipant.isPlayer()) {
-               NetworkHelper.sendPacket(
-                  new EnforcedSwitchTask(target.getBattleController().getPositionOfPokemon(target, targetParticipant), target.nextSwitchIsMove),
-                  target.getPlayerOwner()
-               );
+               if (!target.getBattleController().disableCommunication()) {
+                  NetworkHelper.sendPacket(
+                     new EnforcedSwitchTask(target.getBattleController().getPositionOfPokemon(target, targetParticipant), target.nextSwitchIsMove),
+                     target.getPlayerOwner()
+                  );
+               }
             } else {
                target.getBattleController().switchPokemon(target.getPokemonUUID(), target.getBattleAI().value().getNextSwitch(target), true);
             }
--- a/com/pixelmonmod/pixelmon/items/heldItems/EjectPackItem.java
+++ b/com/pixelmonmod/pixelmon/items/heldItems/EjectPackItem.java
@@ private void setUpSwitch(PixelmonWrapper target) { @@
    private void handleSwitching(PixelmonWrapper itemHolder, BattleParticipant itemHolderParticipant) {
       this.setUpSwitch(itemHolder);
       if (itemHolderParticipant.isPlayer()) {
-         NetworkHelper.sendPacket(
-            new EnforcedSwitchTask(itemHolder.getBattleController().getPositionOfPokemon(itemHolder, itemHolderParticipant), true), itemHolder.getPlayerOwner()
-         );
+         if (!itemHolder.getBattleController().disableCommunication()) {
+            NetworkHelper.sendPacket(
+               new EnforcedSwitchTask(itemHolder.getBattleController().getPositionOfPokemon(itemHolder, itemHolderParticipant), true), itemHolder.getPlayerOwner()
+            );
+         }
       } else {
          itemHolder.getBattleController().switchPokemon(itemHolder.getPokemonUUID(), itemHolder.getBattleAI().value().getNextSwitch(itemHolder), true);
       }
--- a/com/pixelmonmod/pixelmon/api/pokemon/ability/abilities/Illusion.java
+++ b/com/pixelmonmod/pixelmon/api/pokemon/ability/abilities/Illusion.java
@@ private void updateOpponents(BattleParticipant participant) { @@
    }
 
    private void updateOwner(PixelmonWrapper pokemon) {
-      if (pokemon.getBattleController() != null) {
+      if (pokemon.getBattleController() != null && !pokemon.getBattleController().isSimulatedBattle()) {
          NetworkHelper.sendPacket(new SetPokemonBattleDataPacket(PixelmonClientData.convertToGUI(pokemon.getTeamPokemon()), false), pokemon.getPlayerOwner());
          pokemon.getBattleController()
             .spectators()
@@ public void applySwitchOutEffect(PixelmonWrapper oldPokemon) { @@
       }
    }
 
-   @Override
-   public void applyEndOfBattleEffect(PixelmonWrapper pokemon) {
-      ServerPlayer player = pokemon.getPlayerOwner();
-      if (player != null) {
-         this.updateOwner(pokemon);
-      }
-   }
-
    @Override
    public boolean needNewInstance() {
       return true;
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
@@ public void setTemporaryMoveset(Moveset moveset) { @@
    @Override
    public void markDirty(EnumUpdateType... dataTypes) {
       super.markDirty(dataTypes);
-      if (this.participant != null && this.participant.getPlayer() != null) {
+      if (this.boundToWorld && this.participant != null && this.participant.getPlayer() != null) {
          if (this.participant.isPlayer()) {
             for (EnumUpdateType dataType : dataTypes) {
                if (dataType == EnumUpdateType.Moveset) {
--- a/com/pixelmonmod/pixelmon/PixelmonEventHandler.java
+++ b/com/pixelmonmod/pixelmon/PixelmonEventHandler.java
@@ public void onHeldItemChanged(HeldItemChangedEvent.Post event) { @@
             }
          }
 
+         if (newFormx.equals(event.getPokemon().getForm().getName())) {
+            return;
+         }
+
          if (Pixelmon.EVENT_BUS
             .post(new ItemFormChangeEvent.Pre(event.getPlayer(), event.getHeldItem(), event.getPokemon().getOrCreatePixelmon()))
             .isCanceled()) {
--- a/com/pixelmonmod/pixelmon/items/HeldItem.java
+++ b/com/pixelmonmod/pixelmon/items/HeldItem.java
@@ public List<Holder<Type>> modifyEffectiveTypes(PixelmonWrapper user, PixelmonWra @@
    }
 
    public void eatBerry(PixelmonWrapper user) {
+      if (user.getBattleController().simulateMode()) {
+         return;
+      }
+
       user.getBattleController().getActiveUnfaintedPokemon().forEach(pw -> pw.getBattleAbility().onBerryEaten(pw, user, this));
       user.eatenBerry = true;
    }
 
    public void eatBerry(PixelmonWrapper berryEater, PixelmonWrapper itemHolder) {
+      if (berryEater.getBattleController().simulateMode()) {
+         return;
+      }
+
       berryEater.getBattleController().getActiveUnfaintedPokemon().forEach(pw -> pw.getBattleAbility().onBerryEaten(pw, berryEater, this));
       berryEater.eatenBerry = true;
    }
```
