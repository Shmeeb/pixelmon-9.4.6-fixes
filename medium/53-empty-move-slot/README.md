# The Prison Bottle fails on a Hoopa with fewer than four moves

**Severity:** Medium | **Effect:** Item doesn't work

## What happens

The particles play, then an error stops the change to Hoopa Unbound. Changing back does the same move swap.

## Cause

`Moveset.getMove(RegistryValue)` doesn't skip empty slots. The version that takes an `ImmutableAttack` does since 9.4.6.

## Fix

Add the same check.

## How we know

From crash reports on our live server. Reproduced on an unmodified 9.4.6 server; passes with the patch.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.battles.attacks.Attack.isAttack(com.pixelmonmod.api.registry.RegistryValue[])" because "attack" is null
	at com.pixelmonmod.pixelmon.api.pokemon.stats.Moveset.getMove(Moveset.java:650)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokemon/stats/Moveset.java
+++ b/com/pixelmonmod/pixelmon/api/pokemon/stats/Moveset.java
@@ public boolean replaceMove(RegistryValue<ImmutableAttack> oldMove, RegistryValue @@
 
    public Attack getMove(RegistryValue<ImmutableAttack> move) {
       for (Attack attack : this.attacks) {
-         if (attack.isAttack(move)) {
+         if (attack != null && attack.isAttack(move)) {
             return attack;
          }
       }
```
