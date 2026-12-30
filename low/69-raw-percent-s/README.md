# Commands with missing arguments show "Invalid spec provided, %s!"

**Severity:** Low | **Effect:** Text

## What happens

Players see a raw `%s` when they leave out an argument.

## Cause

45 of the 54 uses of `pixelmon.command.general.invalid` don't pass anything for the `%s`.

## Fix

Use a separate message when there is no argument. It needs a new line in the language file, for example `"pixelmon.command.general.invalidarguments": "Wrong arguments for this command."`

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/command/PixelmonCommandUtils.java
+++ b/com/pixelmonmod/pixelmon/api/command/PixelmonCommandUtils.java
@@ public static MutableComponent format(ChatFormatting color, String lang, Consume @@
    }
 
    public static MutableComponent format(TextColor color, String lang, Object... args) {
+      if (args.length == 0 && lang.equals("pixelmon.command.general.invalid")) {
+         lang = "pixelmon.command.general.invalidarguments"; // "Wrong arguments for this command."
+      }
+
       MutableComponent message = Component.translatable(lang, args);
       message.setStyle(message.getStyle().withColor(color));
       return message;
```
