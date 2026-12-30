# Opening the inventory can crash the client after switching to a server without Pixelmon

**Severity:** High | **Effect:** Client crash

## What happens

On a network where some servers don't run Pixelmon, a player whose last inventory tab was the Pokédex, Charms, Research or Day Care crashes when they open their inventory there.

## Cause

`selectedTab` is static and survives the server switch, but `PixelmonTabs.getAll()` then only has the default tab, so `getCurrentlySelectedTab()` returns null. The extended screen also replaces the vanilla one on servers without Pixelmon, with party slots that do nothing.

## Fix

Keep the vanilla inventory on servers without Pixelmon, and go back to the default tab when the selected one doesn't exist.

## How we know

From player crash reports; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.client.gui.inventory.tabs.SurvivalTab.render(net.minecraft.client.gui.GuiGraphics, int, int, float)" because "selectedTab" is null
	at com.pixelmonmod.pixelmon.client.gui.inventory.InventoryPixelmonExtendedScreen.render(InventoryPixelmonExtendedScreen.java:102)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/gui/inventory/InventoryDetectionTickHandler.java
+++ b/com/pixelmonmod/pixelmon/client/gui/inventory/InventoryDetectionTickHandler.java
@@ @@
 package com.pixelmonmod.pixelmon.client.gui.inventory;
 
+import com.pixelmonmod.pixelmon.client.storage.ClientStorageManager;
 import net.minecraft.client.Minecraft;
 import net.minecraft.client.gui.screens.inventory.CreativeModeInventoryScreen;
 import net.minecraft.client.gui.screens.inventory.InventoryScreen;
@@ @@
 public class InventoryDetectionTickHandler {
    @SubscribeEvent
    public void onGuiOpen(Opening event) {
+      if (!ClientStorageManager.isPixelmonServer()) {
+         return;
+      }
+
       if (event.getScreen() instanceof InventoryScreen && !(event.getScreen() instanceof InventoryPixelmonExtendedScreen)) {
          event.setNewScreen(new InventoryPixelmonExtendedScreen(Minecraft.getInstance().player));
       } else if (event.getScreen() instanceof CreativeModeInventoryScreen && !(event.getScreen() instanceof CreativeInventoryExtendedScreen)) {
--- a/com/pixelmonmod/pixelmon/client/gui/inventory/InventoryPixelmonExtendedScreen.java
+++ b/com/pixelmonmod/pixelmon/client/gui/inventory/InventoryPixelmonExtendedScreen.java
@@ private static void selectTab(int tab) { @@
 
    @Override
    public void init() {
+      if (selectedTab != -1) {
+         this.resetMissingTab();
+      }
+
       super.init();
       this.inventory.initGui();
       if (selectTab()) {
@@ public void resize(Minecraft minecraft, int width, int height) { @@
 
    @Override
    public void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTicks) {
+      this.resetMissingTab();
       if (InventoryPixelmonExtendedScreen.selectedTab != 1) {
          this.renderBackground(graphics, mouseX, mouseY, partialTicks);
          this.renderTabs(graphics);
@@ protected boolean checkTabHovering(GuiGraphics guiGraphics, SurvivalTab survival @@
       }
    }
 
+   private void resetMissingTab() {
+      if (this.getCurrentlySelectedTab() == null) {
+         selectedTab = PixelmonTabs.DEFAULT_TAB.getId();
+      }
+   }
+
    public SurvivalTab getCurrentlySelectedTab() {
       for (SurvivalTab survivalTab : PixelmonTabs.getAll()) {
          if (survivalTab.getId() == selectedTab) {
```
