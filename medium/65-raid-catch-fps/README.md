# The raid catch animation never ends at high frame rates

**Severity:** Medium | **Effect:** Player stuck

## What happens

At around 500 FPS the ball keeps shaking and the result never shows.

## Cause

`ticker` is an int, so `ticker + ms / 2.5` is cut off on every frame. With 2 ms frames, 0.8 becomes 0.

## Fix

Make it a float.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/raids/RaidCatchScreen.java
+++ b/com/pixelmonmod/pixelmon/client/gui/raids/RaidCatchScreen.java
@@ public class RaidCatchScreen extends Screen { @@
    private boolean pcFull = false;
    private boolean inCatchAnimation = false;
    private int shakes = 0;
-   private int ticker = 0;
+   private float ticker = 0.0F;
    private int delay = -1;
    private boolean shakeSound = false;
    private boolean shouldRefresh = false;
@@ public void render(GuiGraphics matrix, int mouseX, int mouseY, float partialTick @@
                   }
 
                   if (this.delay > 0) {
-                     this.delay = (int)(this.delay - ms);
+                     this.delay = (int)Math.max(0L, this.delay - ms);
                      tick = false;
                   }
 
@@ public void render(GuiGraphics matrix, int mouseX, int mouseY, float partialTick @@
                matrix.pose().mulPose(QuaternionHelper.fromEuler(angle, 0.0F, 0.0F, 1.0F));
                matrix.pose().translate(-8.0F, -16.0F, 0.0F);
                if (tick) {
-                  this.ticker = (int)(this.ticker + ms / 2.5);
+                  this.ticker += ms / 2.5F;
                }
             } else {
                this.inCatchAnimation = false;
```
