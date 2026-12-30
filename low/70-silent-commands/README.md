# A command that fails says nothing

**Severity:** Low | **Effect:** Text

## What happens

With a typo in a spec, such as `/compsearch ai:1`, the sender gets no answer at all.

## Cause

`PixelCommand.handleExecution` only logs other exceptions.

## Fix

Tell the sender that the command failed. Our mixin shows the spec error itself, which would be nicer.

## How we know

From our live server's logs; the code is the same in 9.4.6.

## Error

```
java.util.NoSuchElementException: No value present as spec failed to parse No valid specs found in : exotic
	at com.pixelmonmod.api.parsing.ParseAttempt.get(ParseAttempt.java:53)
	at com.pixelmonmod.pixelmon.command.impl.CompSearchCommand.searchComputerPokemon(CompSearchCommand.java:81)
	at com.pixelmonmod.pixelmon.command.impl.CompSearchCommand.execute(CompSearchCommand.java:57)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/command/PixelCommand.java
+++ b/com/pixelmonmod/pixelmon/command/PixelCommand.java
@@ private int handleExecution(CommandContext<CommandSourceStack> context, String[] @@
          return 0;
       } catch (Exception var5) {
          Pixelmon.LOGGER.error("Error executing command: " + this.getName(), var5);
+         context.getSource().sendFailure(Component.translatable("command.failed"));
          return 0;
       }
    }
```
