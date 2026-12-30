# Tera raid lanes get stuck with one side empty

**Severity:** High | **Effect:** Raid stuck or ended

## What happens

A raider's lane can lose its copy of the boss, or its raider, for good. Every move there then has "no targets" until an AI finds no move at all and the raid crashes.

## Cause

- Each lane rolls the boss tier again, so a lane copy can have less max HP than the real boss. A big hit knocks out the copy while the boss lives, and the copy is dropped from the lane.
- The revive timer only starts from `onOpponentKO`. A raider that faints from recoil, Life Orb, poison, weather or Struggle never gets one.
- `asWrapper()` calls `getFirst()` on the empty list, which breaks the crash log as well.

## Fix

Keep the lane copy at 1 HP while the boss lives, put a dropped copy back, and start the revive timer for any fainted raider. Our mixin also ends the raid if a lane is still stuck after 10 seconds, as a last resort.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.util.NoSuchElementException: null
	at com.pixelmonmod.pixelmon.battles.controller.participants.ProxyBattleParticipant.asWrapper(ProxyBattleParticipant.java:64)
	at com.pixelmonmod.pixelmon.battles.controller.participants.ProxyBattleParticipant.getName(ProxyBattleParticipant.java:117)
	at com.pixelmonmod.pixelmon.battles.controller.log.BattleLog.exportLogFile(BattleLog.java:270)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/participants/ProxyBattleParticipant.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/participants/ProxyBattleParticipant.java
@@ @@
 
 import com.pixelmonmod.pixelmon.api.battles.BattleEndCause;
 import com.pixelmonmod.pixelmon.api.battles.action.BattleAction;
+import com.pixelmonmod.pixelmon.api.context.ContextKeys;
 import com.pixelmonmod.pixelmon.api.context.StoredContext;
 import com.pixelmonmod.pixelmon.api.pokemon.Pokemon;
 import com.pixelmonmod.pixelmon.battles.attacks.Attack;
@@ public MultiLaneBattleController raidController() { @@
    }
 
    public PixelmonWrapper asWrapper() {
-      return this.controlledPokemon.getFirst();
+      return this.controlledPokemon == null || this.controlledPokemon.isEmpty() ? this.allPokemon[0] : this.controlledPokemon.getFirst();
    }
 
    @Override
@@ public void onSwitchIn(BattleController bc, PixelmonWrapper pw) { @@
    @Override
    public void tick() {
       super.tick();
+      this.repairLane();
       this.syncWrapperWithRaidBoss();
    }
 
+   private void repairLane() {
+      if (this.bc == null
+         || this.bc.battleEnded()
+         || this.bc.simulateMode()
+         || this.bc.isSimulatedBattle()
+         || this.allPokemon == null
+         || this.raidController.raidBossState().isDefeated()) {
+         return;
+      }
+
+      if (this.controlledPokemon.isEmpty()) {
+         PixelmonWrapper laneBoss = this.allPokemon[0];
+         laneBoss.battlePosition = 0;
+         laneBoss.onBattlefield = true;
+         laneBoss.wait = false;
+         this.controlledPokemon.add(laneBoss);
+         this.raidController.raidBossState().syncToLane(this, laneBoss);
+         this.bc.participants().forEach(BattleParticipant::updateBattlingPokemon);
+      }
+
+      // a raider that fainted to recoil, poison, weather etc. never went through onOpponentKO, so its revive timer was never started
+      for (BattleParticipant raider : this.getOpponents()) {
+         if (!raider.has(ContextKeys.RAID_REVIVE_TIMER) && raider.controlledPokemon.stream().noneMatch(PixelmonWrapper::isAlive)) {
+            PixelmonWrapper fainted = raider.getFaintedPokemon();
+            if (fainted != null) {
+               this.parent.onOpponentKO(this.raidController, fainted);
+            }
+         }
+      }
+   }
+
    @Override
    public void onEndTurn(BattleController bc) {
       this.parent.onEndTurn(this.raidController);
@@ public float onHit(PixelmonWrapper source, float damage, DamageTypeEnum damageTy @@
          return modifiedDamage;
       } else {
          this.syncWrapperWithRaidBoss();
-         return this.raidController.raidBossState().applyDamage(modifiedDamage);
+         float applied = this.raidController.raidBossState().applyDamage(modifiedDamage);
+         return this.raidController.raidBossState().isDefeated()
+            ? applied
+            : Math.max(0.0F, Math.min(applied, (float)(this.asWrapper().getHealth() - 1)));
       }
    }
 
```
