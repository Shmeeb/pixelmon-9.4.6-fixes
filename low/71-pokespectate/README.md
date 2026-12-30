# /pokespectate without a name throws outside a battle

**Severity:** Low | **Effect:** Command error

## What happens

It shows the usage and then throws.

## Cause

It goes on to `battle.removeSpectator(...)` with a null battle.

## Fix

Add the missing `else`.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.battles.controller.BattleController.removeSpectator(net.minecraft.server.level.ServerPlayer)" because "battle" is null
	at com.pixelmonmod.pixelmon.command.impl.SpectateCommand.execute(SpectateCommand.java:47)
	at com.pixelmonmod.pixelmon.command.PixelCommand.executeCommand(PixelCommand.java:158)
	at com.pixelmonmod.pixelmon.command.PixelCommand.handleExecution(PixelCommand.java:128)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/command/impl/SpectateCommand.java
+++ b/com/pixelmonmod/pixelmon/command/impl/SpectateCommand.java
@@ public void execute(CommandSourceStack sender, String[] args) throws CommandSynt @@
          BattleController battle = BattleRegistry.getBattle(player);
          if (battle == null) {
             PixelmonCommandUtils.sendMessage(sender, ChatFormatting.RED, this.getUsage(sender));
+         } else {
+            battle.removeSpectator(player);
          }
-
-         battle.removeSpectator(player);
       } else if (args.length == 1) {
          ServerPlayer target = PixelmonCommandUtils.requireEntityPlayer(args[0]);
          if (Objects.equals(target.getUUID(), player.getUUID())) {
```
