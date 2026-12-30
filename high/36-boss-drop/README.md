# One wrong item id in the boss drops kicks every player

**Severity:** High | **Effect:** Kicks

## What happens

A typo, or an item from a mod that was removed, in a boss tier's drops disconnects everyone the boss tiers are sent to.

## Cause

An unknown id gives `minecraft:air` without an error, and `ItemStack.CODEC` can't encode an empty stack.

## Fix

Use `ItemStack.OPTIONAL_CODEC` on both sides and log the bad id.

## How we know

Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
io.netty.handler.codec.EncoderException: Failed to encode: Value must be within range [1;99]: 0; Item must not be minecraft:air 0 minecraft:air
	at com.pixelmonmod.pixelmon.api.pokemon.boss.DropSet$Drop.toBuffer(DropSet.java:164)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokemon/boss/DropSet.java
+++ b/com/pixelmonmod/pixelmon/api/pokemon/boss/DropSet.java
@@ public Drop(JsonObject json, JsonDeserializationContext ctx) { @@
             }
          }
 
+         if (item.isEmpty()) {
+            Pixelmon.LOGGER.error("Unknown item in boss drop: {}", itemString);
+         }
+
          this.item = item;
          JsonArray commands = json.getAsJsonArray("commands");
          this.commands = new String[commands.size()];
@@ public Drop(JsonObject json, JsonDeserializationContext ctx) { @@
       public Drop(FriendlyByteBuf buf) {
          this.weight = buf.readInt();
          this.name = buf.readUtf();
-         this.item = buf.readJsonWithCodec(ItemStack.CODEC);
-         if (!this.name.isEmpty()) {
+         this.item = buf.readJsonWithCodec(ItemStack.OPTIONAL_CODEC);
+         if (!this.name.isEmpty() && !this.item.isEmpty()) {
             this.item.set(DataComponents.CUSTOM_NAME, Component.literal(this.name));
          }
 
@@ public Drop(FriendlyByteBuf buf) { @@
       public void toBuffer(FriendlyByteBuf buf) {
          buf.writeInt(this.weight);
          buf.writeUtf(this.name);
-         buf.writeJsonWithCodec(ItemStack.CODEC, this.item);
+         buf.writeJsonWithCodec(ItemStack.OPTIONAL_CODEC, this.item);
          buf.writeInt(this.commands.length);
 
          for (String command : this.commands) {
@@ public String getName() { @@
 
       public ItemStack getDisplayItem() {
          ItemStack stack = this.item.copy();
-         if (!this.name.isEmpty()) {
+         if (!this.name.isEmpty() && !stack.isEmpty()) {
             stack.set(DataComponents.CUSTOM_NAME, Component.literal(this.getName()));
          }
 
```
