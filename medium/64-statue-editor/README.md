# The statue editor doesn't save labels, and its size box can be locked

**Severity:** Medium | **Effect:** Editor doesn't work

## What happens

A typed label is never sent to the server. On a computer that uses decimal commas, the size box refuses every edit.

## Cause

Typing sets the label on the client's statue at once, and `onClose` only sends it if it differs from that same label. The size box is filled with `String.format("%.2f")`, which gives `1,00` in those locales, and the filter only accepts a dot.

## Fix

Compare with the label from when the screen opened, and format with `Locale.ROOT`.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/statueEditor/StatueEditorScreen.java
+++ b/com/pixelmonmod/pixelmon/client/gui/statueEditor/StatueEditorScreen.java
@@ @@
 public class StatueEditorScreen extends DropDownScreen {
    public static UUID statueId;
    private StatueEntity statue;
+   private Component openLabel;
    private float rotationX = 0.0F;
    private float rotationY = 0.0F;
    private float savedX = 0.0F;
@@ public StatueEditorScreen(int entityid) { @@
       super(Component.empty());
       if (Minecraft.getInstance().level.getEntity(entityid) instanceof StatueEntity statue && Objects.equals(statue.getUUID(), statueId)) {
          this.statue = statue;
+         this.openLabel = statue.getLabel();
       }
    }
 
@@ public void init() { @@
             );
             EditBox sizeEditBox = new EditBox(this.font, this.controlWidth - 55, textFieldHeight, Component.literal("Size"));
             sizeEditBox.setPosition(this.controlLeft + 45, this.controlTop + 108);
-            sizeEditBox.setValue(String.format("%.2f", this.statue.getPokemon().getSize()));
+            sizeEditBox.setValue(String.format(Locale.ROOT, "%.2f", this.statue.getPokemon().getSize()));
             sizeEditBox.setFilter(s -> s.isBlank() || NumberHelper.DOUBLE_PATTERN.matcher(s).matches());
             sizeEditBox.setResponder(s -> {
                OptionalDouble size = NumberHelper.parseDouble(s);
@@ public void onClose() { @@
          });
       }
 
-      if (this.statue.getLabel() == null || !this.tbLabel.getValue().equalsIgnoreCase(this.statue.getLabel().getString())) {
+      if (this.openLabel == null || !this.tbLabel.getValue().equals(this.openLabel.getString())) {
          NetworkHelper.sendToServer(new StatueUpdatePacket(EnumStatuePacketMode.SetLabel, statueId, this.tbLabel.getValue()));
       }
 
```
