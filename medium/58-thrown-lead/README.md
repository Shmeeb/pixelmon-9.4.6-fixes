# Throwing a Pokémon at a trainer sends out a different one

**Severity:** Medium | **Effect:** Wrong Pokémon

## What happens

The battle starts with the first Pokémon in the party, not the one that was thrown.

## Cause

`HitWithPokeBallInteractionEventLogic` passes on only the player and the NPC, and `NPC.battle` always uses party order.

## Fix

Put the thrown Pokémon in the context and use it as the lead.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/context/ContextKeys.java
+++ b/com/pixelmonmod/pixelmon/api/context/ContextKeys.java
@@ public class ContextKeys { @@
    public static final ContextKey<ItemStack> ITEM = ContextKey.mutable(ResourceLocationHelper.pixelmon("item"), ItemStack.class);
    public static final ContextKey<Structure> STRUCTURE = ContextKey.mutable(ResourceLocationHelper.pixelmon("structure"), Structure.class);
    public static final ContextKey<Pokemon> POKEMON = ContextKey.mutable(ResourceLocationHelper.pixelmon("pokemon"), Pokemon.class);
+   public static final ContextKey<Pokemon> THROWN_POKEMON = ContextKey.mutable(ResourceLocationHelper.pixelmon("thrown_pokemon"), Pokemon.class);
    public static final ContextKey<Pokemon> SHEDINJA = ContextKey.mutable(ResourceLocationHelper.pixelmon("shedinja"), Pokemon.class);
    public static final ContextKey<Pokemon> NINJASK = ContextKey.mutable(ResourceLocationHelper.pixelmon("ninjask"), Pokemon.class);
    public static final ContextKey<List<Pokemon>> POKEMON_LIST = ContextKey.mutable(ResourceLocationHelper.pixelmon("pokemon_list"), listOf(Pokemon.class));
--- a/com/pixelmonmod/pixelmon/api/npc/interaction/event/type/HitWithPokeBallInteractionEventLogic.java
+++ b/com/pixelmonmod/pixelmon/api/npc/interaction/event/type/HitWithPokeBallInteractionEventLogic.java
@@ @@
 
 import com.mojang.serialization.MapCodec;
 import com.pixelmonmod.pixelmon.Pixelmon;
+import com.pixelmonmod.pixelmon.api.context.ContextKeys;
 import com.pixelmonmod.pixelmon.api.context.StoredContext;
 import com.pixelmonmod.pixelmon.api.events.PokeBallImpactEvent;
 import com.pixelmonmod.pixelmon.api.npc.interaction.event.InteractionEventLogic;
@@ @@
 import com.pixelmonmod.pixelmon.api.npc.interaction.event.ListeningEventLogic;
 import com.pixelmonmod.pixelmon.api.npc.interaction.event.PixelmonInteractionEventTypes;
 import com.pixelmonmod.pixelmon.entities.pokeballs.EmptyPokeBallEntity;
+import com.pixelmonmod.pixelmon.entities.pokeballs.OccupiedPokeBallEntity;
 import net.minecraft.server.level.ServerPlayer;
 import net.minecraft.world.entity.Entity;
 import net.minecraft.world.entity.LivingEntity;
@@ public void onRightClick(PokeBallImpactEvent event) { @@
             LivingEntity thrower = event.getPokeBall().getThrower();
             if (thrower instanceof ServerPlayer) {
                StoredContext context = this.createContext(entity).withPlayer((ServerPlayer)thrower);
+               if (event.getPokeBall() instanceof OccupiedPokeBallEntity occupied) {
+                  context.setContext(ContextKeys.THROWN_POKEMON, ((ServerPlayer)thrower).getPartyNow().find(occupied.getPokeUUID()));
+               }
+
                if (this.triggerInteraction(context)) {
                   event.setCanceled(true);
                   event.getPokeBall().remove(RemovalReason.DISCARDED);
--- a/com/pixelmonmod/pixelmon/api/npc/interaction/result/type/PlayerStartNPCBattleInteractionResult.java
+++ b/com/pixelmonmod/pixelmon/api/npc/interaction/result/type/PlayerStartNPCBattleInteractionResult.java
@@ public void handle(StoredContext context) { @@
       if (player != null) {
          NPC npc = context.getNullableContext(ContextKeys.NPC);
          if (npc != null) {
-            npc.battle(player, this.getBattleRules(), this.aiMode, this.canMega, this.canDynamax, this.canTerastallize, this.levelScaling().orElse(null));
+            npc.battle(
+               player,
+               this.getBattleRules(),
+               this.aiMode,
+               this.canMega,
+               this.canDynamax,
+               this.canTerastallize,
+               this.levelScaling().orElse(null),
+               context.getNullableContext(ContextKeys.THROWN_POKEMON)
+            );
          }
       }
    }
--- a/com/pixelmonmod/pixelmon/entities/npcs/NPC.java
+++ b/com/pixelmonmod/pixelmon/entities/npcs/NPC.java
@@ @@
 import com.pixelmonmod.pixelmon.api.npc.entity.EntityProperties;
 import com.pixelmonmod.pixelmon.api.npc.interaction.InteractionSet;
 import com.pixelmonmod.pixelmon.api.npc.interaction.event.InteractionEvent;
+import com.pixelmonmod.pixelmon.api.pokemon.Pokemon;
 import com.pixelmonmod.pixelmon.api.pokemon.PokemonFactory;
 import com.pixelmonmod.pixelmon.api.pokemon.species.Species;
 import com.pixelmonmod.pixelmon.api.pokemon.species.Stats;
@@ public void battle( @@
       boolean canDynamax,
       boolean canTerastallize,
       @Nullable LevelScaling levelScaling
+   ) {
+      this.battle(player, battleRules, aiMode, canMega, canDynamax, canTerastallize, levelScaling, null);
+   }
+
+   public void battle(
+      ServerPlayer player,
+      Holder<BattleRuleSet> battleRules,
+      ResourceKey<BattleAI> aiMode,
+      boolean canMega,
+      boolean canDynamax,
+      boolean canTerastallize,
+      @Nullable LevelScaling levelScaling,
+      @Nullable Pokemon lead
    ) {
       int required = getPokemonPerSide(battleRules);
       if (player.getPartyNow().getTeam().size() < required) {
@@ public void battle( @@
          this.getParty().heal();
          BattleBuilder.builder()
             .registryAccess(this.level().registryAccess())
-            .teamOne(new PlayerParticipant(player))
+            .teamOne(lead != null && lead.canBattle() ? new PlayerParticipant(player, lead) : new PlayerParticipant(player))
             .teamTwo(
                EntityParticipant.builder()
                   .entity(this)
```
