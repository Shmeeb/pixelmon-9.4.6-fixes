# Some screens leave the player with a stuck camera and no HUD

**Severity:** Medium | **Effect:** Player stuck

## What happens

Outside a battle, a move tutor's "replace a move" prompt uses the battle screen. If another screen replaces it, the view, HUD and movement don't come back.

## Cause

The screen takes over the camera when it's created, and only its own close button gives it back.

## Fix

Give the camera back in `removed()`, unless a newer battle screen has already put its own there.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/battles/BattleScreen.java
+++ b/com/pixelmonmod/pixelmon/client/gui/battles/BattleScreen.java
@@ @@
 import com.pixelmonmod.pixelmon.client.ClientProxy;
 import com.pixelmonmod.pixelmon.client.ServerStorageDisplay;
 import com.pixelmonmod.pixelmon.client.battles.animation.ClientBattleAnimationUiState;
+import com.pixelmonmod.pixelmon.client.camera.CameraEntity;
 import com.pixelmonmod.pixelmon.client.camera.ChattableCameraScreen;
 import com.pixelmonmod.pixelmon.client.gui.EvolveScreen;
 import com.pixelmonmod.pixelmon.client.gui.ItemDropsScreen;
@@ public class BattleScreen extends ChattableCameraScreen { @@
    public boolean showGlobalInfo = true;
    public boolean devEnvDebug = false;
    private final boolean stylised;
+   private final CameraEntity camera = ClientProxy.camera;
    private final StylisedBattlerCard battlerCard;
    private final StylisedInfoView fieldInfoView;
    private final StylisedInfoView battleLogView;
@@ public void added() { @@
    @Override
    public void removed() {
       super.removed();
+      // a battle screen opened in place of this one has already put its own camera here
+      if (this.bm.battleEnded && this.camera != null && ClientProxy.camera == this.camera) {
+         this.bm.resetViewEntity();
+         PixelmonOverlayScreen.isVisible = true;
+      }
+
       if (this.bm.battleEnded && !this.bm.hasNewAttacks()) {
          NetworkHelper.sendToServer(new BattleGuiClosedPacket());
       }
```
