# Reflect Type and Gravity throw on a Terastallized Pokémon

**Severity:** High | **Effect:** Battle ends with an error

## What happens

Using Reflect Type, or a Ground move under Gravity, with a Terastallized Pokémon can force-end the battle.

## Cause

`getTypes` returns an immutable list when Terastallized and a normal one otherwise, and those effects remove types from it.

## Fix

Always return an editable list.

## How we know

From crash reports on our live server. Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.UnsupportedOperationException: null
	at com.pixelmonmod.pixelmon.battles.attacks.specialAttacks.basic.ReflectType.setTypes(ReflectType.java:30)
	at com.pixelmonmod.pixelmon.battles.attacks.specialAttacks.basic.ReflectType.applyEffectDuring(ReflectType.java:19)
	at com.pixelmonmod.pixelmon.battles.attacks.Attack.useAttackEffects(Attack.java:991)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
@@ public List<Holder<Type>> getTypes() { @@
    public List<Holder<Type>> getTypes(boolean excludeAdded) {
       List<Holder<Type>> types = new ArrayList<>(this.type);
       if (this.terastallized) {
-         return Collections.singletonList(this.getTeraType());
+         types.clear();
+         types.add(this.getTeraType());
+         return types;
       } else {
          types.removeIf(element -> this.suppressedTypes.contains(element.getKey()));
          if (types.isEmpty()) {
```
