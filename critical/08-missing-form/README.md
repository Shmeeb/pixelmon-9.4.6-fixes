# A Pokémon with a palette or form that no longer exists kicks everyone who sees it

**Severity:** Critical | **Effect:** Kicks, crashes

## What happens

When a datapack removes or renames a palette, every client that sees a Pokémon or statue still using it is disconnected with "Network Protocol Error". A client-side Pokémon whose form name is still null crashes the PC screen.

## Cause

`getPalette()` and `getForm()` return null for names they don't know, and almost no caller expects that. There is also a race in both: the network thread encodes live Pokémon while the server thread clears the cached value between the null check and the return, which kicks the player the packet was for.

## Fix

Fall back to the default palette and the base form, but keep the stored name, so the Pokémon looks right again if the datapack restores it. Working on a local variable closes the race.

## How we know

From crash reports on our live server. Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.api.pokemon.species.Stats.getGenderProperties(com.pixelmonmod.pixelmon.api.pokemon.species.gender.Gender)" because the return value of "com.pixelmonmod.pixelmon.api.pokemon.PokemonBase.getForm()" is null
	at com.pixelmonmod.pixelmon.api.pokemon.PokemonBase.getGenderProperties(PokemonBase.java:344)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokemon/PokemonBase.java
+++ b/com/pixelmonmod/pixelmon/api/pokemon/PokemonBase.java
@@ public Species getSpecies() { @@
    }
 
    public Stats getForm() {
-      if (this.form == null) {
-         this.form = this.getSpecies().getForm(this.formName);
-         if (this.form == null && this.formName.equalsIgnoreCase("")) {
-            if (!this.getSpecies().hasForm("base")) {
-               this.setFormName(this.getSpecies().getFirstForm().getName());
-               this.form = this.getSpecies().getForm(this.formName);
-            } else {
-               this.setFormName("base");
-               this.form = this.getSpecies().getForm(this.formName);
+      Stats form = this.form;
+      if (form == null) {
+         Species species = this.getSpecies();
+         form = this.formName == null ? null : species.getForm(this.formName);
+         if (form == null) {
+            form = species.hasForm("base") ? species.getForm("base") : species.getFirstForm();
+            if (this.formName == null || this.formName.isEmpty()) {
+               this.setFormName(form.getName());
             }
          }
+
+         this.form = form;
       }
 
-      return this.form;
+      return form;
    }
 
    public List<Holder<Type>> getTypes() {
@@ public GenderProperties getGenderProperties() { @@
    }
 
    public PaletteProperties getPalette() {
-      if (this.palette == null) {
-         if (this.getGenderProperties() == null) {
+      PaletteProperties palette = this.palette;
+      if (palette == null) {
+         GenderProperties genderProperties = this.getGenderProperties();
+         if (genderProperties == null) {
             return null;
          }
 
-         this.palette = this.getGenderProperties().getPalette(this.paletteName);
+         palette = genderProperties.getPalette(this.paletteName);
+         if (palette == null) {
+            palette = genderProperties.getDefaultPalette();
+         }
+
+         this.palette = palette;
       }
 
-      return this.palette;
+      return palette;
    }
 
    public boolean hasPalette(String palette) {
```
