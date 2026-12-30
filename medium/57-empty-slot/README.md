# Picking an empty party slot at an NPC throws

**Severity:** Medium | **Effect:** NPC doesn't answer

## What happens

The selection screen always shows six slots. Confirming an empty one makes the NPC do nothing.

## Cause

The slot index can be past the end of the list the server offered.

## Fix

Ignore those slots. Picking only empty ones then counts as picking nothing.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.IndexOutOfBoundsException: Index 1 out of bounds for length 1
	at com.pixelmonmod.pixelmon.comm.packetHandlers.selection.SelectionResponsePacket.handlePacket(SelectionResponsePacket.java:89)
	at com.pixelmonmod.pixelmon.comm.data.AbstractPixelmonPacket.lambda$handle$0(AbstractPixelmonPacket.java:27)
	at com.pixelmonmod.pixelmon.comm.data.AbstractPixelmonPacket.handle(AbstractPixelmonPacket.java:25)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/comm/packetHandlers/selection/SelectionResponsePacket.java
+++ b/com/pixelmonmod/pixelmon/comm/packetHandlers/selection/SelectionResponsePacket.java
@@ protected void handlePacket(IPayloadContext context) { @@
                   List<Pokemon> selected = Lists.newArrayList();
 
                   for (Integer integer : this.selected) {
-                     selected.add(pokemon.get(integer));
+                     if (integer >= 0 && integer < pokemon.size()) {
+                        selected.add(pokemon.get(integer));
+                     }
                   }
 
                   if (selectionConsumer.getConsumer() != null) {
```
