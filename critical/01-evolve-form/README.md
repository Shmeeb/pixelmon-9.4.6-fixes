# A Pokémon that evolves during a battle crashes the server

**Severity:** Critical | **Effect:** Server crash

## What happens

Galarian Yamask's evolution is checked every 100 ticks while it is sent out, in battle too. If it evolves mid-battle, the end of the battle crashes the server. On 9.4.5 the server then crashed again on every restart; your new form fallback in `PokemonBase.fromNBT` should stop that loop, but not the first crash.

## Cause

`writeChangesToOriginalPokemon` compares form names but not species. It writes the battle copy's `galarian` form onto what is now a Runerigus, which has no such form, so `getForm()` returns null from then on.

## Fix

Leave the form alone when the stored Pokémon is no longer the same species. This covers every evolution whose result doesn't have the old form.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "com.pixelmonmod.pixelmon.api.pokemon.species.Stats.getName()" because the return value of "com.pixelmonmod.pixelmon.api.pokemon.Pokemon.getForm()" is null
	at com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.isOriginalForm(PixelmonWrapper.java:644)
	at com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.writeChangesToOriginalPokemon(PixelmonWrapper.java:5542)
	at com.pixelmonmod.pixelmon.battles.controller.participants.PlayerParticipant.endBattle(PlayerParticipant.java:261)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/PixelmonWrapper.java
@@ public void writeChangesToOriginalPokemon() { @@
          float healthPercentage = this.getHealthPercentage();
          this.getOriginalPokemon().setFriendship(friendship);
          boolean fullHeal = this.bc != null && this.getBattleController().getOrDefault(ContextKeys.FULL_HEAL, false);
-         if (!this.getForm().isTemporary() && !this.isOriginalForm() && !(this.getStatus(StatusType.Transformed) instanceof Transformed)) {
+         boolean evolvedMidBattle = !this.getOriginalPokemon().getSpecies().equals(this.getActualSpecies());
+         if (!evolvedMidBattle && !this.getForm().isTemporary() && !this.isOriginalForm() && !(this.getStatus(StatusType.Transformed) instanceof Transformed)) {
             this.getOriginalPokemon().setForm(this.getForm());
          }
 
```
