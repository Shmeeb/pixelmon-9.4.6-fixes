# Three Tera raid messages show "%s"

**Severity:** Low | **Effect:** Text

## What happens

"%s nullified Abilities affecting your side!", "%s reset the positive stat changes ..." and "%s stole some of your Tera Orb's charge!"

## Cause

Only the fourth message is given the boss's name.

## Fix

Pass the name to all of them.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/raids/tera/strategy/TeraBossActionRaidStrategy.java
+++ b/com/pixelmonmod/pixelmon/battles/raids/tera/strategy/TeraBossActionRaidStrategy.java
@@ public void run(BattleParticipant boss) { @@
                   }
                }
 
-               boss.getBattleController().sendToAll("raid.tera.reset_player_stats", new Object[0]);
+               boss.getBattleController().sendToAll("raid.tera.reset_player_stats", new Object[]{boss.getName()});
                break;
             case CLEAR_BOSS_STATUS:
                boss.controlledPokemon.getFirst().removePrimaryStatus(false);
@@ public void run(BattleParticipant boss) { @@
                   opponentPokemon.addStatus(new GastroAcid(), bossPokemon);
                }
 
-               boss.getBattleController().sendToAll("raid.tera.nullify_abilities", new Object[0]);
+               boss.getBattleController().sendToAll("raid.tera.nullify_abilities", new Object[]{boss.getName()});
                break;
             }
             case STEAL_TERA_CHARGE:
@@ public void run(BattleParticipant boss) { @@
                   opponent.set(ContextKeys.RAID_TERA_CHARGE, Math.max(0, opponent.getOrDefault(ContextKeys.RAID_TERA_CHARGE, 0) - Math.max(0, this.amount)));
                }
 
-               boss.getBattleController().sendToAll("raid.tera.steal_charge", new Object[0]);
+               boss.getBattleController().sendToAll("raid.tera.steal_charge", new Object[]{boss.getName()});
                break;
             case BOOST_BOSS_OFFENSE: {
                PixelmonWrapper bossPokemon = boss.controlledPokemon.getFirst();
```
