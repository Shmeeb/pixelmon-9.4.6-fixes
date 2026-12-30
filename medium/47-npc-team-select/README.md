# Team selection against an NPC can cancel the battle

**Severity:** Medium | **Effect:** Battle doesn't start

## What happens

With team selection, an NPC with fewer than six Pokémon can end up with an empty team, which cancels the battle. With a "pick 1" rule and one Pokémon that happens five times out of six.

## Cause

It draws `maxPokemonInclusive` random slots out of six, empty ones included. The NPC's picks aren't used either: the battle gets its whole party.

## Fix

Go through all six slots in random order until the team is full, and use that team. The NPC's AI, Mega, Dynamax and Tera settings from `NPC.battle` are still lost on this path; our server passes that builder along.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/api/rules/teamselection/TeamSelection.java
+++ b/com/pixelmonmod/pixelmon/battles/api/rules/teamselection/TeamSelection.java
@@ @@
 
 import com.pixelmonmod.pixelmon.api.pokemon.Pokemon;
 import com.pixelmonmod.pixelmon.api.pokemon.PokemonBase;
+import com.pixelmonmod.pixelmon.api.pokemon.PokemonFactory;
 import com.pixelmonmod.pixelmon.api.storage.PartyStorage;
 import com.pixelmonmod.pixelmon.api.storage.PlayerPartyStorage;
 import com.pixelmonmod.pixelmon.api.util.helpers.NetworkHelper;
@@ void startBattle(RegistryAccess registryAccess) { @@
             npc = px;
             int[] teamIndices;
             if (this.rules.value().minPokemonInclusive() < 6) {
-               teamIndices = RandomHelper.getRandomDistinctNumbersBetween(0, 5, this.rules.value().maxPokemonInclusive());
+               teamIndices = RandomHelper.getRandomDistinctNumbersBetween(0, 5, 6);
             } else {
                teamIndices = new int[]{0, 1, 2, 3, 4, 5};
             }
 
             for (int index : teamIndices) {
+               if (px.team.size() >= this.rules.value().maxPokemonInclusive()) {
+                  break;
+               }
+
                px.addTeamMember(index);
             }
 
@@ void startBattle(RegistryAccess registryAccess) { @@
             PartyStorage storage = npc.storage;
             ParticipantSelection other = this.getOther(npc);
             ServerPlayer player = ((PlayerPartyStorage)other.storage).getPlayer();
-            part1 = EntityParticipant.builder().entity(storage.getEntity()).storage(storage).build();
+            part1 = EntityParticipant.builder()
+               .entity(storage.getEntity())
+               .storage(storage)
+               .pokemon(npc.team.stream().map(PokemonFactory::copy).toArray(Pokemon[]::new))
+               .build();
             part2 = new PlayerParticipant(player, other.team);
          }
 
```
