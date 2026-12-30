# The Flabébé line, Vivillon and Alcremie can't be shiny, and `palette:shiny` crashes on them

**Severity:** High | **Effect:** Shinies impossible

## What happens

These species never spawn shiny, and the `shiny` spec has no effect on them, because `setShiny()` does nothing. A `palette:shiny` spec throws.

## Cause

`getShinyVariant` looks for a shiny palette tagged with the base palette's name, but in the species files `redshiny`, `elegant_shiny`, `ribbon_shiny` and the rest are only tagged `shiny`. The fallback palette `shiny` doesn't exist on these species. `PaletteRequirement` then falls back to `none`, which doesn't exist either, and passes null on.

## Fix

Match by name as well as by tag, and let `palette:shiny` use the shiny variant of the current color. Adding the base palette names as tags in the species files would work too. In that case only the `PaletteRequirement` part is needed.

## How we know

Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.api.pokemon.species.palette.PaletteProperties.getName()" because "paletteProperties" is null
	at com.pixelmonmod.pixelmon.api.pokemon.Pokemon.setPalette(Pokemon.java:1569)
	at com.pixelmonmod.api.pokemon.requirement.impl.PaletteRequirement.applyData(PaletteRequirement.java:63)
	at com.pixelmonmod.api.pokemon.requirement.impl.PaletteRequirement.applyData(PaletteRequirement.java:16)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokemon/species/gender/GenderProperties.java
+++ b/com/pixelmonmod/pixelmon/api/pokemon/species/gender/GenderProperties.java
@@ @@
 import com.pixelmonmod.pixelmon.api.pokemon.species.palette.PaletteProperties;
 import com.pixelmonmod.pixelmon.api.util.helpers.RandomHelper;
 import java.util.List;
+import java.util.Locale;
 import java.util.Objects;
 import java.util.function.Predicate;
 
@@ public PaletteProperties getPalette(String name) { @@
       return null;
    }
 
+   private static boolean isShinyOf(PaletteProperties shiny, PaletteProperties base) {
+      String shinyName = shiny.getName().toLowerCase(Locale.ROOT);
+      String baseName = base.getName().toLowerCase(Locale.ROOT);
+      return shiny.hasTag(base.getName())
+         || shinyName.equals(baseName + "shiny") // Flabébé line: redshiny
+         || shinyName.equals(baseName + "_shiny") // Vivillon: elegant_shiny
+         || shinyName.equals(baseName.split("_")[0] + "_shiny"); // Alcremie: ribbon_ruby_cream -> ribbon_shiny
+   }
+
    public PaletteProperties getShinyVariant(PaletteProperties palette) {
       if (palette.isShiny()) {
          return null;
       } else {
          for (PaletteProperties candidate : this.palettes) {
-            if (candidate.isShiny() && candidate.hasTag(palette.getName())) {
+            if (candidate.isShiny() && isShinyOf(candidate, palette)) {
                return candidate;
             }
          }
@@ public PaletteProperties getNonShinyVariant(PaletteProperties palette) { @@
          return null;
       } else {
          for (PaletteProperties candidate : this.palettes) {
-            if (!candidate.isShiny() && palette.hasTag(candidate.getName())) {
+            if (!candidate.isShiny() && isShinyOf(palette, candidate)) {
                return candidate;
             }
          }
--- a/com/pixelmonmod/api/pokemon/requirement/impl/PaletteRequirement.java
+++ b/com/pixelmonmod/api/pokemon/requirement/impl/PaletteRequirement.java
@@ public void applyData(Pokemon pixelmon) { @@
 
       GenderProperties genderProperties = form.getGenderProperties(gender);
       PaletteProperties palette = genderProperties.getPalette(this.value);
+      if (palette == null && this.value.equalsIgnoreCase("shiny")) {
+         pixelmon.setShiny(); // picks the shiny variant of the current color
+         return;
+      }
+
       if (palette == null) {
-         palette = genderProperties.getPalette(this.defaultValue);
+         palette = genderProperties.getDefaultPalette();
       }
 
       pixelmon.setPalette(palette);
```
