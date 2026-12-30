# Spewpa can only evolve into a Shield Dust Vivillon

**Severity:** Low | **Effect:** Wrong ability

## What happens

The second ability slot, Compound Eyes, is lost.

## Cause

Spewpa lists Shed Skin in both slots, and `findNewAbilitySlot` always finds the first.

## Fix

Keep the current slot if it already has that ability.

## How we know

Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

Nothing is logged. On an unmodified 9.4.6 server a Spewpa in ability slot 1 is moved to slot 0. With the patch it stays in slot 1.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokemon/Pokemon.java
+++ b/com/pixelmonmod/pixelmon/api/pokemon/Pokemon.java
@@ public void overrideAbilitySlot() { @@
 
    private void findNewAbilitySlot(Ability ability) {
       Abilities normalAbilities = this.getForm().getAbilities();
+      Ability[] abilities = normalAbilities.getAbilities();
+      if (!this.ha && this.slot >= 0 && this.slot < abilities.length && abilities[this.slot].equals(ability)) {
+         return;
+      }
+
       this.slot = normalAbilities.getAbilitySlot(ability);
       this.ha = false;
       if (this.slot == -1) {
```
