# Choosing a move for a fainted Pokémon ends the battle

**Severity:** High | **Effect:** Battle ends with an error

## What happens

If a Pokémon levels up, faints, and the player then answers a "replace a move" prompt, the client opens the move menu while the server waits for a replacement. Picking a move ends the wait with no replacement chosen, and the next turn force-ends the battle.

## Cause

The attack, Struggle and bag actions don't check whether the Pokémon is waiting to be switched out.

## Fix

Ignore the action and ask for the replacement again.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.copy()" because "switchingTo" is null
	at com.pixelmonmod.pixelmon.battles.controller.log.action.type.SwitchAction.<init>(SwitchAction.java:13)
	at com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.lambda$switchThisTurn$14(PixelmonWrapper.java:2235)
	at com.pixelmonmod.pixelmon.battles.controller.log.BattleLog.logEvent(BattleLog.java:71)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/BattleParticipant.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/BattleParticipant.java
@@ @@
 import com.pixelmonmod.pixelmon.battles.controller.ai.MoveChoice;
 import com.pixelmonmod.pixelmon.battles.controller.context.ContextHolder;
 import com.pixelmonmod.pixelmon.battles.status.StatusBase;
+import com.pixelmonmod.pixelmon.comm.packetHandlers.battles.BackToMainMenuPacket;
 import com.pixelmonmod.pixelmon.comm.packetHandlers.battles.SyncBattleContextPacket;
 import com.pixelmonmod.pixelmon.entities.pixelmon.PixelmonEntity;
 import com.pixelmonmod.pixelmon.enums.heldItems.EnumHeldItems;
@@ public List<PixelmonWrapper> getTeamPokemon() { @@
       return teamPokemon;
    }
 
+   public boolean askForReplacementAgain(UUID pokemonUUID) {
+      PixelmonWrapper pokemon = this.getPokemonFromUUID(pokemonUUID);
+      if (pokemon == null || !pokemon.isFainted() || pokemon.newPokemonUUID != null || !this.switchingOut.contains(pokemon)) {
+         return false;
+      }
+
+      // the client still counts its first prompt as open; a menu for no Pokémon clears that
+      this.sendPacket(new BackToMainMenuPacket(List.of(), false, List.of()));
+
+      for (PixelmonWrapper fainted : this.switchingOut) {
+         this.getNextPokemon(fainted.battlePosition);
+      }
+
+      return true;
+   }
+
    public List<PixelmonWrapper> findTargets(boolean[][] targetting) {
       ArrayList<PixelmonWrapper> targets = new ArrayList<>();
       List<PixelmonWrapper> teamPokemon = this.getTeamPokemon();
--- a/com/pixelmonmod/pixelmon/api/battles/action/type/AttackBattleAction.java
+++ b/com/pixelmonmod/pixelmon/api/battles/action/type/AttackBattleAction.java
@@ public BattleActionType<? extends BattleAction> type() { @@
 
    @Override
    public boolean execute(BattleController battleController, BattleParticipant participant) {
+      if (participant.askForReplacementAgain(this.pokemonUUID)) {
+         return false;
+      }
+
       PixelmonWrapper pixelmonWrapper = participant.getPokemonFromUUID(this.pokemonUUID);
       if (pixelmonWrapper == null) {
          battleController.battleLog()
--- a/com/pixelmonmod/pixelmon/api/battles/action/type/StruggleBattleAction.java
+++ b/com/pixelmonmod/pixelmon/api/battles/action/type/StruggleBattleAction.java
@@ public BattleActionType<? extends BattleAction> type() { @@
 
    @Override
    public boolean execute(BattleController battleController, BattleParticipant participant) {
+      if (participant.askForReplacementAgain(this.pokemonUUID)) {
+         return false;
+      }
+
       PixelmonWrapper pokemon = participant.getPokemonFromUUID(this.pokemonUUID);
       if (pokemon != null && !pokemon.getMoveset().hasUsableAttack()) {
          pokemon.setStruggle(participant.findTargets(this.targetting));
--- a/com/pixelmonmod/pixelmon/api/battles/action/type/UseBagItemBattleAction.java
+++ b/com/pixelmonmod/pixelmon/api/battles/action/type/UseBagItemBattleAction.java
@@ public BattleActionType<? extends BattleAction> type() { @@
 
    @Override
    public boolean execute(BattleController battleController, BattleParticipant participant) {
+      if (participant.askForReplacementAgain(this.pokemonUUID)) {
+         return false;
+      }
+
       if (!(participant.getEntity() instanceof ServerPlayer player)) {
          return false;
       } else {
```
