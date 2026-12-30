# Poké Balls and lids swap icons after a resource reload

**Severity:** Low | **Effect:** Visual

## What happens

After F3+T or a resource pack change, some balls show as lids and the other way around.

## Cause

The cached models keep their old atlas positions. The lid cache is never cleared, and the ball cache is cleared before the new atlas is ready.

## Fix

Keep the cache on the override list instead of in a static field, since every reload creates a new list.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/models/items/PokeBallItemModel.java
+++ b/com/pixelmonmod/pixelmon/client/models/items/PokeBallItemModel.java
@@ public ItemOverrides getOverrides() { @@
    }
 
    public static class OverrideList extends ItemOverrides {
-      public static final Map<PokeBall, BakedModel> MODELS = Maps.newHashMap();
+      private final Map<PokeBall, BakedModel> models = Maps.newHashMap(); // one per reload
 
       @Nullable
       @Override
@@ public BakedModel resolve(BakedModel originalModel, ItemStack stack, @Nullable C @@
          Optional<PokeBall> optionalPokeBall = PokeBallPart.getPokeBall(stack);
          if (optionalPokeBall.isPresent()) {
             PokeBall pokeBall = optionalPokeBall.get();
-            BakedModel model = MODELS.get(pokeBall);
+            BakedModel model = this.models.get(pokeBall);
             if (model != null) {
                return model;
             } else {
@@ public BakedModel resolve(BakedModel originalModel, ItemStack stack, @Nullable C @@
                      newModel = new GuiOnlyBakedItemModel(newModel);
                   }
 
-                  MODELS.put(pokeBall, newModel);
+                  this.models.put(pokeBall, newModel);
                   return newModel;
                } catch (IndexOutOfBoundsException | IllegalStateException var16) {
                   return originalModel;
--- a/com/pixelmonmod/pixelmon/client/models/items/PokeBallLidItemModel.java
+++ b/com/pixelmonmod/pixelmon/client/models/items/PokeBallLidItemModel.java
@@ public ItemOverrides getOverrides() { @@
    }
 
    static class OverrideList extends ItemOverrides {
-      private static final Map<PokeBall, BakedModel> MODELS = Maps.newHashMap();
+      private final Map<PokeBall, BakedModel> models = Maps.newHashMap(); // one per reload
 
       public OverrideList() {
       }
@@ public BakedModel resolve(BakedModel originalModel, ItemStack stack, ClientLevel @@
          Optional<PokeBall> optionalPokeBall = PokeBallPart.getPokeBall(stack);
          if (optionalPokeBall.isPresent()) {
             PokeBall pokeBall = optionalPokeBall.get();
-            BakedModel model = MODELS.get(pokeBall);
+            BakedModel model = this.models.get(pokeBall);
             if (model != null) {
                return model;
             } else {
@@ public BakedModel resolve(BakedModel originalModel, ItemStack stack, ClientLevel @@
                   );
                   UnbakedGeometryHelper.bakeElements(newModelBuilder, elements, material -> sprite, modelState);
                   BakedModel newModel = newModelBuilder.build();
-                  MODELS.put(pokeBall, newModel);
+                  this.models.put(pokeBall, newModel);
                   return newModel;
                } catch (IllegalStateException var16) {
                   return originalModel;
--- a/com/pixelmonmod/pixelmon/client/models/ResourceLoader.java
+++ b/com/pixelmonmod/pixelmon/client/models/ResourceLoader.java
@@ public class ResourceLoader implements ResourceManagerReloadListener { @@
    @Override
    public void onResourceManagerReload(ResourceManager resourceManager) {
       ModelHolder.loadedHolders.forEach(ModelHolder::clear);
-      PokeBallItemModel.OverrideList.MODELS.clear();
       SpriteItemModel.clearTextureModels();
       ResourceWithFallback.lastResourceReload = System.currentTimeMillis();
       if (PixelmonRegistry.getModelLoaderRegistry() != null) {
```
