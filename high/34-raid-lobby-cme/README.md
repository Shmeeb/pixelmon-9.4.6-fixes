# Players joining or leaving a raid lobby can kick everyone around it

**Severity:** High | **Effect:** Kicks

## What happens

Everyone being sent the den's data at that moment is disconnected.

## Cause

`RaidData.write` runs on the network threads and loops over the live player list while the server thread changes it.

## Fix

Write from a snapshot.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.util.ConcurrentModificationException: null
	at com.pixelmonmod.pixelmon.battles.raids.data.RaidData.write(RaidData.java:440)
	at com.pixelmonmod.pixelmon.comm.packetHandlers.raids.OpenRaidPacket.encode(OpenRaidPacket.java:36)
	at com.pixelmonmod.pixelmon.comm.data.PixelmonPacket.encode(PixelmonPacket.java:23)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/raids/data/RaidData.java
+++ b/com/pixelmonmod/pixelmon/battles/raids/data/RaidData.java
@@ @@
 import com.pixelmonmod.pixelmon.entities.DenEntity;
 import com.pixelmonmod.pixelmon.entities.pokeballs.PokeBallMode;
 import java.util.ArrayList;
+import java.util.Arrays;
 import java.util.Iterator;
 import java.util.List;
+import java.util.Objects;
 import java.util.Optional;
 import java.util.UUID;
 import net.minecraft.core.Holder;
@@ public void write(RegistryFriendlyByteBuf buf) { @@
          buf.writeUUID(this.owner);
       }
 
-      buf.writeInt(this.players.size());
+      List<RaidData.RaidPlayer> players = Arrays.stream(this.players.toArray(new RaidData.RaidPlayer[0])).filter(Objects::nonNull).toList();
+      buf.writeInt(players.size());
 
-      for (RaidData.RaidPlayer player : this.players) {
+      for (RaidData.RaidPlayer player : players) {
          player.write(buf);
       }
 
```
