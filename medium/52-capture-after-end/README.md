# A catch that finishes after the battle ended breaks the next battle screen

**Severity:** Medium | **Effect:** Player stuck

## What happens

If a battle is ended while the ball is still shaking and the catch then succeeds, the next prompt outside a battle shows the old battle menu, and only a relog gets rid of it.

## Cause

The message and Exp. go into the ended battle, whose screen has closed, so the message stays unread. `failCapture` already checks for this.

## Fix

Send the message to chat and skip the Exp. once the battle is over.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/entities/pokeballs/EmptyPokeBallEntity.java
+++ b/com/pixelmonmod/pixelmon/entities/pokeballs/EmptyPokeBallEntity.java
@@ private void storeCapture() { @@
                ((ServerPlayer)this.thrower).getPartyNow().add(this.pokemon);
                if (this.isBattleThrown) {
                   PlayerParticipant p = (PlayerParticipant)this.battleController.getParticipantForEntity(this.thrower);
-                  if (this.pokemon.getPixelmonWrapper().isPresent()) {
+                  if (this.pokemon.getPixelmonWrapper().isPresent() && !this.battleController.battleEnded()) {
                      Experience.awardExp(this.battleController.participants(), p, this.pokemon.getPixelmonWrapper().get());
                   }
 
@@ protected void catchPokemon() { @@
             }
 
             BattleController bc = wrapper.getBattleController();
-            bc.sendToAll(message);
-            Experience.awardExp(bc.participants(), wrapper.getParticipant(), wrapper);
+            if (bc.battleEnded()) {
+               ChatHandler.sendChat(this.thrower, message);
+            } else {
+               bc.sendToAll(message);
+               Experience.awardExp(bc.participants(), wrapper.getParticipant(), wrapper);
+            }
          }
 
          this.tryApplyRibbons();
```
