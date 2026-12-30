# Normal NPC battles log "Missing context for key" as an error

**Severity:** Low | **Effect:** Log spam

## What happens

A condition that asks for context an NPC doesn't have logs an error each time, although the answer is simply no.

## Cause

`StringContextDataProvider.get` logs at error level.

## Fix

Log it at debug level. (Our mixin only silences the one key we ran into.)

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

The log line is `Missing context for key`, once for every check. There is no stack trace.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/npc/interaction/provider/type/text/StringContextDataProvider.java
+++ b/com/pixelmonmod/pixelmon/api/npc/interaction/provider/type/text/StringContextDataProvider.java
@@ public static StringContextDataProvider of(ResourceLocation key) { @@
    @Nullable
    public String get(StoredContext context) {
       if (!context.hasContext(this.key)) {
-         Pixelmon.LOGGER.error("Missing context for key: {}", this.key);
+         Pixelmon.LOGGER.debug("Missing context for key: {}", this.key);
          return null;
       } else {
          return context.getNullableContext(this.key).toString();
```
