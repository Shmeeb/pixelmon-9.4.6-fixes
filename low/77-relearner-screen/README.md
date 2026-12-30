# The move relearner screen can hide its own controls and shows an empty cost

**Severity:** Low | **Effect:** Visual

## What happens

With some mods (Sodium Extra's FPS counter, for example) the background covers the controls. A free relearner still shows the "Cost" label.

## Cause

The background is drawn at z = 2, above the controls, which only works while depth testing is off. An empty cost arrives as an empty stack, not null.

## Fix

Draw the background behind the controls and check `isEmpty()`.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/npc/RelearnerScreen.java
+++ b/com/pixelmonmod/pixelmon/client/gui/npc/RelearnerScreen.java
@@ public void init() { @@
    @Override
    public void render(GuiGraphics graphics, int mouseX, int mouseY, float mFloat) {
       ScreenHelper.drawImageQuad(
-         Resources.cwPanel, graphics, 2.0F, 2.0F, this.width - 6.0F, this.height - 6.0F, 0.0F, 1.0F, 1.0F, 0.0F, 1.0F, 1.0F, 1.0F, 0.75F, 2.0F
+         Resources.cwPanel, graphics, 2.0F, 2.0F, this.width - 6.0F, this.height - 6.0F, 0.0F, 1.0F, 1.0F, 0.0F, 1.0F, 1.0F, 1.0F, 0.75F, -1.0F
       );
       String text = I18n.get("gui.choosemoveset.relearnmove");
       graphics.drawString(this.font, text, this.width / 2.0F - this.font.width(text) / 2.0F, this.height / 2.0F - 110.0F, 0, false);
@@ public void render(GuiGraphics graphics, int mouseX, int mouseY, float mFloat) { @@
          }
       }
 
-      if (this.cost != null) {
+      if (this.cost != null && !this.cost.isEmpty()) {
          text = I18n.get("gui.choosemoveset.cost");
          graphics.drawString(this.font, text, this.width / 2.0F + 130.0F - this.font.width(text), this.height / 2.0F + 60.0F, 0, false);
          graphics.renderItem(this.cost, this.width / 2 + 130, this.height / 2 + 55);
```
