# The shop pays for items it never takes

**Severity:** High | **Effect:** Free money

## What happens

A modified client can sell items that sit in the 2x2 crafting grid: the shop pays and leaves the items there. Selling from the offhand or armor slots pays and then throws.

## Cause

`countItems` counts the whole inventory menu, but the removal loop only covers the player inventory and clears slots through `items.set(i, ...)`, which only has the 36 main slots. Your shop screen only offers those 36.

## Fix

Count and remove from the 36 main slots only, and count again after `ShopEvent.Sell.Pre`, since a listener may have changed the inventory.

## How we know

From our live server's logs; the code is the same in 9.4.6.

## Error

```
java.lang.ArrayIndexOutOfBoundsException: Index 39 out of bounds for length 36
	at com.pixelmonmod.pixelmon.comm.packetHandlers.npc.ShopTransactionPacket.sellItem(ShopTransactionPacket.java:178)
	at com.pixelmonmod.pixelmon.comm.packetHandlers.npc.ShopTransactionPacket.handlePacket(ShopTransactionPacket.java:78)
	at com.pixelmonmod.pixelmon.comm.data.AbstractPixelmonPacket.lambda$handle$0(AbstractPixelmonPacket.java:27)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/comm/packetHandlers/npc/ShopTransactionPacket.java
+++ b/com/pixelmonmod/pixelmon/comm/packetHandlers/npc/ShopTransactionPacket.java
@@ private void sellItem(ServerPlayer player, ShopBuilder shop, ShopItem item) { @@
             ItemStack sellStack = item.itemStack().copy();
             sellStack.setCount(this.amount);
             ShopEvent.Sell.Pre pre = new ShopEvent.Sell.Pre(player, shop, sellStack);
-            if (!Pixelmon.EVENT_BUS.post(pre).isCanceled()) {
+            if (!Pixelmon.EVENT_BUS.post(pre).isCanceled() && this.countItems(player, item) >= this.amount) {
                BankAccount bank = BankAccountProxy.getBankAccountNow(player);
                BigDecimal total = BigDecimal.valueOf((long)this.amount).multiply(BigDecimal.valueOf(item.sellPrice()));
                if (total.compareTo(BigDecimal.valueOf(Double.MAX_VALUE)) >= 0) {
@@ private void sellItem(ServerPlayer player, ShopBuilder shop, ShopItem item) { @@
                   bank.add(item.sellPrice() * this.amount);
                   Inventory playerInv = player.getInventory();
 
-                  for (int i = 0; i < playerInv.getContainerSize(); i++) {
+                  for (int i = 0; i < playerInv.items.size(); i++) {
                      ItemStack inventoryItem = playerInv.getItem(i);
                      if (item.canSell(inventoryItem)) {
                         if (inventoryItem.getCount() >= remainingToTaken) {
@@ private void sellItem(ServerPlayer player, ShopBuilder shop, ShopItem item) { @@
    private int countItems(ServerPlayer player, ShopItem shopItem) {
       int count = 0;
 
-      for (ItemStack inventoryItem : player.inventoryMenu.getItems()) {
+      for (ItemStack inventoryItem : player.getInventory().items) {
          if (shopItem.canSell(inventoryItem)) {
             count += inventoryItem.getCount();
          }
```
