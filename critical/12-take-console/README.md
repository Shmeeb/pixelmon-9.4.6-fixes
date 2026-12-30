# /poketake and /comptake delete the Pokémon when run from the console

**Severity:** Critical | **Effect:** Lost Pokémon

## What happens

Run from the console or a command block, both commands remove the Pokémon from the player and then fail, so nobody has it.

## Cause

The slot is cleared before the command checks that the sender is a player who can receive the Pokémon.

## Fix

Check the sender first.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

There is no stack trace. The console only gets the "No player was found" error, after the Pokémon is already gone.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/command/impl/CompTakeCommand.java
+++ b/com/pixelmonmod/pixelmon/command/impl/CompTakeCommand.java
@@ public void execute(CommandSourceStack sender, String[] args) throws CommandSynt @@
       int slot = PixelmonCommandUtils.requireInt(args[2], 1, 30, "pixelmon.command.slot", 30);
       StoragePosition storagePosition = new StoragePosition(box - 1, slot - 1);
       Pokemon pokemon = PixelmonCommandUtils.require(storage.get(storagePosition), "pixelmon.command.compslot.nothing", target.getName());
+      ServerPlayer senderPlayer = PixelmonCommandUtils.requireEntityPlayer(sender);
       storage.set(pokemon.getPosition(), null);
-      ServerPlayer senderPlayer = (ServerPlayer)sender.getEntity();
       PixelmonCommandUtils.getComputerStorage(senderPlayer).add(pokemon);
       sender.sendSuccess(
          () -> PixelmonCommandUtils.format(ChatFormatting.GREEN, "pixelmon.command.comptake.success", pokemon.getLocalizedName(), args[0]), false
--- a/com/pixelmonmod/pixelmon/command/impl/PokeTakeCommand.java
+++ b/com/pixelmonmod/pixelmon/command/impl/PokeTakeCommand.java
@@ public void execute(CommandSourceStack sender, String[] args) throws CommandSynt @@
       PlayerPartyStorage storage = PixelmonCommandUtils.require(PixelmonCommandUtils.getPlayerStorage(target), "pixelmon.command.general.invalidplayer");
       int slot = PixelmonCommandUtils.requireInt(args[1], 1, 6, "pixelmon.command.pokeedit.slot");
       Pokemon pokemon = PixelmonCommandUtils.require(storage.get(slot - 1), "pixelmon.command.partyslot.nothing", target.getName());
-      storage.set(pokemon.getPosition(), null);
       PlayerPartyStorage selfStorage = PixelmonCommandUtils.require(
          PixelmonCommandUtils.getPlayerStorage(PixelmonCommandUtils.requireEntityPlayer(sender)), "pixelmon.command.general.invalidplayer"
       );
+      storage.set(pokemon.getPosition(), null);
       selfStorage.add(pokemon);
       sender.sendSuccess(
          () -> PixelmonCommandUtils.format(
```
