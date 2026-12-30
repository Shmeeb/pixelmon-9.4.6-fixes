# The egg hatching screen crashes if the Pokémon leaves its slot

**Severity:** High | **Effect:** Client crash

## What happens

Anything that moves the Pokémon out of its party slot during the animation crashes the client.

## Cause

The screen reads the party slot again on every frame without a null check.

## Fix

Close the screen.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

This one does crash the client, but we don't have a log to attach.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/egg/EggHatchingScreen.java
+++ b/com/pixelmonmod/pixelmon/client/gui/egg/EggHatchingScreen.java
@@ public void tick() { @@
 
    @Override
    public void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTicks) {
+      Pokemon pokemon = ClientStorageManager.party().get(this.slot);
+      if (pokemon == null) {
+         this.onClose();
+         return;
+      }
+
       super.render(graphics, mouseX, mouseY, partialTicks);
       PoseStack matrix = graphics.pose();
       matrix.pushPose();
       matrix.mulPose(QuaternionHelper.fromEuler(partialTicks > 50.0F ? 20.0F : -20.0F, 0.0F, 0.0F, 0.0F));
       int loop = this.ticks % 301;
-      Pokemon pokemon = ClientStorageManager.party().get(this.slot);
       ResourceLocation egg = pokemon.getPalette().getEggSprite(11);
       if (this.firstSound == null) {
          this.firstSound = SimpleSoundInstance.forMusic(SoundRegistration.EGG_HYPE.get());
@@ public void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTi @@
             this.lastAngleX = 0.0F;
             this.complete = true;
             this.button.setMessage(ANIMATION_COMPLETE);
-            egg = ClientStorageManager.party().get(this.slot).getSprite();
+            egg = pokemon.getSprite();
          }
       }
 
```
