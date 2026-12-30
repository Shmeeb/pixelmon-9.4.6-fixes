# Rounded boxes can hide the world behind an open screen

**Severity:** Low | **Effect:** Visual

## What happens

With the Pokédex tab open, the sky or the void can cover parts of the world.

## Cause

`endSmoothDrawing` calls `GL11.glDepthMask` directly, so `GlStateManager` still thinks the mask is off and skips the next change.

## Fix

Go through `RenderSystem`.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/ScreenHelper.java
+++ b/com/pixelmonmod/pixelmon/client/gui/ScreenHelper.java
@@ public static void prepareSmoothDrawing(PoseStack matrix) { @@
    }
 
    public static void endSmoothDrawing(PoseStack matrix) {
-      GL11.glDepthMask(true);
+      RenderSystem.depthMask(true);
       RenderSystem.enableDepthTest();
       matrix.popPose();
       RenderSystem.blendFunc(770, 771);
```
