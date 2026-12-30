# A catch or knockout with two players on one side crashes the server

**Severity:** Critical | **Effect:** Server crash

## What happens

In a battle with two players on the same side (Ultra Space nests, for example), catching a Pokémon or knocking it out crashes the server.

## Cause

`awardExp` looks up every attacker in each player's own party. An ally's Pokémon isn't in there, so the lookup returns null.

## Fix

Skip the null. The ally's Pokémon gets its Exp. on the ally's own pass through the loop.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.getParticipant()" because "pw" is null
	at com.pixelmonmod.pixelmon.battles.controller.Experience.awardExp(Experience.java:68)
	at com.pixelmonmod.pixelmon.entities.pokeballs.EmptyPokeBallEntity.catchPokemon(EmptyPokeBallEntity.java:553)
	at com.pixelmonmod.pixelmon.entities.pokeballs.EmptyPokeBallEntity.tick(EmptyPokeBallEntity.java:456)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/Experience.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/Experience.java
@@ public static void awardExp(List<BattleParticipant> participants, BattleParticip @@
 
                for (UUID uuid : attackers) {
                   PixelmonWrapper pw = teamOwner.getPartyPokemonFromUUID(uuid);
-                  if (pw.getParticipant() == teamOwner) {
+                  if (pw != null && pw.getParticipant() == teamOwner) {
                      calcExp(faintedPokemon, pw, 1.0);
                   }
                }
```
