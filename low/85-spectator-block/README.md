# Players can see through the ground around the TCG spectator block

**Severity:** Low | **Effect:** Visual

## What happens

The sides of the blocks around it aren't drawn.

## Cause

The block doesn't fill its space, but isn't marked `noOcclusion()`.

## Fix

Mark it.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/tcg/init/registry/BlockRegistration.java
+++ b/com/pixelmonmod/tcg/init/registry/BlockRegistration.java
@@ public class BlockRegistration { @@
       "large_battle_controller", () -> new BattleControllerBlock(Properties.of().strength(1.5F, 10.0F), 4.0F)
    );
    public static final Supplier<Block> BATTLE_SPECTATOR = registerBlock(
-      "battle_spectator", () -> new BattleSpectatorBlock(Properties.of().strength(1.5F, 10.0F))
+      "battle_spectator", () -> new BattleSpectatorBlock(Properties.of().noOcclusion().strength(1.5F, 10.0F))
    );
    public static final Supplier<Block> ESSENCE_JAR = registerBlockWithISTER(
       "essence_jar",
```
