# Saving an NPC preset kicks the person who saved it

**Severity:** High | **Effect:** Kick

## What happens

The preset is saved, but the "Preset saved to ..." message disconnects the editor.

## Cause

The message has an `OPEN_FILE` click event, which 1.21.1 refuses to send from a server.

## Fix

Copy the path to the clipboard instead.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
io.netty.handler.codec.EncoderException: Failed to encode: Action not allowed: OPEN_FILE translation{key='Preset saved to %s', args=[literal{trainer.json}[style={clickEvent=ClickEvent{action=OPEN_FILE, value='generated'}}]]}
	at net.minecraft.network.codec.ByteBufCodecs$19.lambda$encode$1(ByteBufCodecs.java:311)
	at com.mojang.serialization.DataResult$Error.getOrThrow(DataResult.java:287)
	at net.minecraft.network.codec.ByteBufCodecs$19.encode(ByteBufCodecs.java:311)
```

Shortened. Full trace: [error.log](error.log)

This is the encoder refusing the same message, so there are no Pixelmon frames in it.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/comm/packetHandlers/entity/npc/SaveToPresetPacket.java
+++ b/com/pixelmonmod/pixelmon/comm/packetHandlers/entity/npc/SaveToPresetPacket.java
@@ protected void handlePacket(IPayloadContext context) { @@
                try (FileWriter fileWriter = new FileWriter(file)) {
                   Component fileNameWithLink = Component.literal(file.getName())
                      .withStyle(ChatFormatting.UNDERLINE)
-                     .withStyle(style -> style.withClickEvent(new ClickEvent(Action.OPEN_FILE, file.getParent())));
+                     .withStyle(style -> style.withClickEvent(new ClickEvent(Action.COPY_TO_CLIPBOARD, file.getPath())));
                   new GsonBuilder().setPrettyPrinting().create().toJson(json, fileWriter);
                   sender.sendSystemMessage(Component.translatable("Preset saved to %s", fileNameWithLink));
                } catch (Exception var14) {
```
