# The Cloning Machine preview crashes with Iris

**Severity:** Low | **Effect:** Client crash with Iris

## What happens

Looking at a machine with a growing clone crashes the game.

## Cause

The buffer is cast to `BufferSource`, and Iris can pass its own type.

## Fix

Use a separate buffer when it isn't a `BufferSource`.

## How we know

From a player report with Iris installed.

## Error

```
java.lang.ClassCastException: class net.irisshaders.iris.layer.BufferSourceWrapper cannot be cast to class net.minecraft.client.renderer.MultiBufferSource$BufferSource (net.irisshaders.iris.layer.BufferSourceWrapper is in module iris@1.8.14-beta.1+mc1.21.1 of loader 'TRANSFORMER' @2c16677c; net.minecraft.client.renderer.MultiBufferSource$BufferSource is in module minecraft@1.21.1 of loader 'TRANSFORMER' @2c16677c)
	at com.pixelmonmod.pixelmon.client.render.tileEntities.RenderTileEntityCloningMachine.render(RenderTileEntityCloningMachine.java:126)
	at com.pixelmonmod.pixelmon.client.render.tileEntities.RenderTileEntityCloningMachine.render(RenderTileEntityCloningMachine.java:33)
	at com.pixelmonmod.pixelmon.client.render.tileEntities.TileEntityRenderer.render(TileEntityRenderer.java:49)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/render/tileEntities/RenderTileEntityCloningMachine.java
+++ b/com/pixelmonmod/pixelmon/client/render/tileEntities/RenderTileEntityCloningMachine.java
@@ @@
 package com.pixelmonmod.pixelmon.client.render.tileEntities;
 
+import com.mojang.blaze3d.vertex.ByteBufferBuilder;
 import com.mojang.blaze3d.vertex.PoseStack;
 import com.mojang.blaze3d.vertex.VertexConsumer;
 import com.pixelmonmod.api.pokemon.PokemonSpecificationProxy;
@@ public class RenderTileEntityCloningMachine extends TileEntityRenderer<CloningMa @@
    private static final ResourceLocation CLONING_MACHINE_BLOCKS = ResourceLocationHelper.of("pixelmon:textures/gui/clonerblocks.png");
    private static final GenericModelHolder<ModelCloningMachine> model = new GenericModelHolder<>(ModelCloningMachine.class);
    private static final GenericModelHolder<ModelBrokenCloningMachine> brokenModel = new GenericModelHolder<>(ModelBrokenCloningMachine.class);
+   private static final BufferSource PREVIEW_BUFFER = MultiBufferSource.immediate(new ByteBufferBuilder(256));
    private PixelmonEntity pokemon;
 
    public RenderTileEntityCloningMachine(Context dispatcher) {
@@ public void render( @@
             machine.pixelmon.setLevel(machine.getLevel());
             matrix.mulPose(QuaternionHelper.fromEuler(rotation, 0.0F, 1.0F, 0.0F));
             matrix.scale(0.0F + machine.pokemonProgress / 200.0F, 0.0F + machine.pokemonProgress / 200.0F, 0.0F + machine.pokemonProgress / 200.0F);
-            PixelmonRendering.renderEntity(new GuiGraphics(Minecraft.getInstance(), matrix, (BufferSource)buffer), machine.pixelmon, false, partialTicks);
+            BufferSource previewBuffer = buffer instanceof BufferSource source ? source : PREVIEW_BUFFER;
+            PixelmonRendering.renderEntity(new GuiGraphics(Minecraft.getInstance(), matrix, previewBuffer), machine.pixelmon, false, partialTicks);
             matrix.popPose();
          }
       }
```
