# Clicking an NPC dialogue that has just closed throws

**Severity:** Medium | **Effect:** Error on click

## What happens

If the dialogue closes or changes between the click and the packet, the handler throws. A click on an unknown button can also be read as closing the screen.

## Cause

`getOpenDialogue(...)` can be null, and an unknown button isn't told apart from no button.

## Fix

Drop clicks that don't match the open dialogue.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.api.dialogue.DialogueFactory$InputPlayerData.settings()" because the return value of "com.pixelmonmod.pixelmon.api.dialogue.DialogueFactory.getOpenDialogue(net.minecraft.server.level.ServerPlayer)" is null
	at com.pixelmonmod.pixelmon.comm.packetHandlers.dialogue.DialogueInputActionPacket.handlePacket(DialogueInputActionPacket.java:80)
	at com.pixelmonmod.pixelmon.comm.data.AbstractPixelmonPacket.lambda$handle$0(AbstractPixelmonPacket.java:27)
	at com.pixelmonmod.pixelmon.comm.data.AbstractPixelmonPacket.handle(AbstractPixelmonPacket.java:25)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/comm/packetHandlers/dialogue/DialogueInputActionPacket.java
+++ b/com/pixelmonmod/pixelmon/comm/packetHandlers/dialogue/DialogueInputActionPacket.java
@@ @@
 import com.pixelmonmod.pixelmon.comm.data.AbstractPixelmonPacket;
 import com.pixelmonmod.pixelmon.comm.data.PacketDirection;
 import com.pixelmonmod.pixelmon.comm.data.PacketInfo;
+import java.util.Arrays;
 import java.util.Objects;
 import java.util.UUID;
 import net.minecraft.client.Minecraft;
@@ @@
 public class DialogueInputActionPacket extends AbstractPixelmonPacket {
    protected DialogueButton button;
    protected String input;
+   private boolean unknownButton;
 
    public DialogueInputActionPacket() {
       super(true);
@@ public void decode(RegistryFriendlyByteBuf buf) { @@
                }
             }
          }
+
+         this.unknownButton = this.button == null;
       } else {
          this.button = null;
       }
@@ public void encode(RegistryFriendlyByteBuf buf) { @@
 
    @Override
    protected void handlePacket(IPayloadContext context) {
+      if (this.unknownButton) {
+         return; // the dialogue closed or changed between the click and now
+      }
+
       if (this.input == null && this.button == null) {
          Pixelmon.EVENT_BUS.post(new DialogueInputEvent.ClosedScreen((ServerPlayer)context.player()));
       } else {
+         DialogueFactory.InputPlayerData dialogue = DialogueFactory.getOpenDialogue((ServerPlayer)context.player());
+         if (dialogue == null || this.button != null && Arrays.stream(dialogue.settings().buttons()).noneMatch(current -> current == this.button)) {
+            return;
+         }
+
          DialogueInputEvent.Submitted submitted = new DialogueInputEvent.Submitted(
-            (ServerPlayer)context.player(), this.button, this.input, DialogueFactory.getOpenDialogue((ServerPlayer)context.player()).settings()
+            (ServerPlayer)context.player(), this.button, this.input, dialogue.settings()
          );
          Pixelmon.EVENT_BUS.post(submitted);
          if (!submitted.isCloseUI()) {
```
