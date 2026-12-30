# /pc <box> opens the wrong box

**Severity:** Low | **Effect:** Command doesn't work

## What happens

The PC opens on the box the player last looked at, not the one they asked for.

## Cause

The box is only set on the server.

## Fix

Send it to the client before opening the screen.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/command/impl/PcCommand.java
+++ b/com/pixelmonmod/pixelmon/command/impl/PcCommand.java
@@ @@
 import com.pixelmonmod.pixelmon.api.command.PixelmonCommandUtils;
 import com.pixelmonmod.pixelmon.api.storage.PCStorage;
 import com.pixelmonmod.pixelmon.api.storage.StorageProxy;
+import com.pixelmonmod.pixelmon.api.util.helpers.NetworkHelper;
 import com.pixelmonmod.pixelmon.battles.BattleRegistry;
+import com.pixelmonmod.pixelmon.comm.packetHandlers.clientStorage.newStorage.pc.ClientChangeOpenPCPacket;
+import com.pixelmonmod.pixelmon.comm.packetHandlers.clientStorage.newStorage.pc.ClientSetLastOpenBoxPacket;
 import com.pixelmonmod.pixelmon.command.PixelCommand;
 import java.util.List;
 import java.util.Objects;
@@ public void execute(CommandSourceStack sender, String[] args) throws CommandSynt @@
          throw PixelmonCommandUtils.getException("pixelmon.command.other.nopermission");
       } else {
          pc.setLastBox(box - 1);
+         if (args.length > 0) {
+            NetworkHelper.sendPacket(new ClientChangeOpenPCPacket(pc.getUniqueId()), player);
+            NetworkHelper.sendPacket(new ClientSetLastOpenBoxPacket(player, box - 1), player);
+         }
+
          pc.open(player);
       }
    }
```
