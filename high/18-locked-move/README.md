# Picking a locked-out move ends the battle

**Severity:** High | **Effect:** Battle ends with an error

## What happens

A Pokémon locked by a Choice item, Encore, Disable, Taunt, Torment or Gigaton Hammer can still pick another move from the menu that opens right after the foe's fainted Pokémon is replaced. The server answers by force-ending the battle. The same happens when a move arrives for a Pokémon that has just left the field.

## Cause

That menu is sent without the lock, and `AttackBattleAction` treats a move it can't use as a crash.

## Fix

Use the first move the Pokémon may use, or Struggle if there is none, as the games do. Ignore a move for a Pokémon that is in the party but no longer on the field.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.Exception: Invalid pokemon
	at com.pixelmonmod.pixelmon.api.battles.action.type.AttackBattleAction.execute(AttackBattleAction.java:63)
	at com.pixelmonmod.pixelmon.comm.packetHandlers.battles.BattleActionPacket.handlePacket(BattleActionPacket.java:62)
	at com.pixelmonmod.pixelmon.comm.data.AbstractPixelmonPacket.lambda$handle$0(AbstractPixelmonPacket.java:27)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/battles/action/type/AttackBattleAction.java
+++ b/com/pixelmonmod/pixelmon/api/battles/action/type/AttackBattleAction.java
@@ @@
 
 import com.pixelmonmod.pixelmon.api.battles.action.BattleAction;
 import com.pixelmonmod.pixelmon.api.battles.action.BattleActionType;
+import com.pixelmonmod.pixelmon.api.battles.attack.AttackRegistry;
 import com.pixelmonmod.pixelmon.api.registries.PixelmonSpecies;
 import com.pixelmonmod.pixelmon.api.storage.PlayerPartyStorage;
 import com.pixelmonmod.pixelmon.api.util.helpers.ArrayHelper;
 import com.pixelmonmod.pixelmon.battles.attacks.Attack;
 import com.pixelmonmod.pixelmon.battles.controller.BattleController;
+import com.pixelmonmod.pixelmon.battles.controller.ai.MoveChoice;
 import com.pixelmonmod.pixelmon.battles.controller.participants.BattleParticipant;
 import com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper;
 import com.pixelmonmod.pixelmon.client.render.shader.PixelmonCodecs;
+import java.util.ArrayList;
+import java.util.List;
 import java.util.UUID;
 import net.minecraft.network.RegistryFriendlyByteBuf;
 import net.minecraft.network.codec.ByteBufCodecs;
@@ public BattleActionType<? extends BattleAction> type() { @@
    public boolean execute(BattleController battleController, BattleParticipant participant) {
       PixelmonWrapper pixelmonWrapper = participant.getPokemonFromUUID(this.pokemonUUID);
       if (pixelmonWrapper == null) {
-         battleController.battleLog()
-            .onCrash(new Exception("Invalid pokemon"), "Invalid pokemon selected! participant:" + participant.getName() + " pokemon:" + this.pokemonUUID);
+         if (participant.getPartyPokemonFromUUID(this.pokemonUUID) == null) {
+            battleController.battleLog()
+               .onCrash(new Exception("Invalid pokemon"), "Invalid pokemon selected! participant:" + participant.getName() + " pokemon:" + this.pokemonUUID);
+         }
+
          return false;
       } else {
          BattleParticipant parent = pixelmonWrapper.getParticipant();
@@ public boolean execute(BattleController battleController, BattleParticipant part @@
 
             Attack attack = pixelmonWrapper.getUsableSelectedAttack(this.buttonId, dynamax);
             if (attack == null) {
+               List<MoveChoice> choices = new ArrayList<>();
+
+               for (Attack move : pixelmonWrapper.getMoveset()) {
+                  if (move != null && move.canUseMove()) {
+                     move.createMoveChoices(pixelmonWrapper, choices, false);
+                  }
+               }
+
+               if (choices.isEmpty()) {
+                  new Attack(AttackRegistry.STRUGGLE).createMoveChoices(pixelmonWrapper, choices, false);
+               }
+
+               if (!choices.isEmpty()) {
+                  pixelmonWrapper.setAttack(choices.getFirst().attack, choices.getFirst().targets, mega || dynamax, tera);
+                  participant.setWait(false);
+                  return true;
+               }
+
                battleController.battleLog()
                   .onCrash(
                      new Exception("Invalid attack"),
```
