# KingfisherAI ends most double battles with an error

**Severity:** High | **Effect:** Battle ends with an error

## What happens

Most double battles with a Kingfisher trainer end with an error, and the look-ahead can freeze the server for seconds. When a battle does go on, every Pokémon on the AI's side gets the choice that was worked out for the first one.

## Cause

`getNextMove(pw)` searches with only the team id, and `findFirstActiveUnfaintedTeamMember` always returns the first active Pokémon. The simulated battle then runs into `EvaluationBattleRandomness.getRandomTarget` with an empty list, or never gets back to choosing a move.

## Fix

A stopgap: use AdvancedAI in doubles and triples until Kingfisher supports them.

## How we know

Reproduced on an unmodified 9.4.6 server: of 20 double battles between a Kingfisher and a random AI, 18 ended with a battle error, and the server stalled for 20 seconds. With the patch, 19 finished normally, one was still going when we stopped, and there were no errors.

## Error

```
java.lang.ArrayIndexOutOfBoundsException: Index 0 out of bounds for length 0
	at com.pixelmonmod.pixelmon.battles.controller.random.policy.EvaluationBattleRandomness.getRandomTarget(EvaluationBattleRandomness.java:176)
	at com.pixelmonmod.pixelmon.battles.attacks.specialAttacks.basic.Struggle.modifyTargets(Struggle.java:20)
	at com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.manageTargeting(PixelmonWrapper.java:1618)
```

Shortened. Full traces: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/controller/ai/type/kingfisher/KingfisherAI.java
+++ b/com/pixelmonmod/pixelmon/battles/controller/ai/type/kingfisher/KingfisherAI.java
@@ @@
 import com.mojang.serialization.codecs.RecordCodecBuilder;
 import com.pixelmonmod.pixelmon.api.battles.AttackCategory;
 import com.pixelmonmod.pixelmon.api.battles.BattleEndCause;
+import com.pixelmonmod.pixelmon.api.battles.BattleType;
 import com.pixelmonmod.pixelmon.api.battles.attack.AttackRegistry;
 import com.pixelmonmod.pixelmon.api.pokemon.stats.BattleStatsType;
 import com.pixelmonmod.pixelmon.api.pokemon.type.Type;
@@ @@
 import com.pixelmonmod.pixelmon.battles.controller.ai.evaluation.settings.KingfisherSettings;
 import com.pixelmonmod.pixelmon.battles.controller.ai.evaluation.settings.RolloutSettings;
 import com.pixelmonmod.pixelmon.battles.controller.ai.evaluation.settings.SearchSettings;
+import com.pixelmonmod.pixelmon.battles.controller.ai.type.AdvancedAI;
 import com.pixelmonmod.pixelmon.battles.controller.damage.AttackDamageCalculator;
 import com.pixelmonmod.pixelmon.battles.controller.log.AttackResult;
 import com.pixelmonmod.pixelmon.battles.controller.participants.BattleParticipant;
@@ private String describeEvaluation(ChoiceEvaluation e, double rationality) { @@
       );
    }
 
+   private static boolean isMultiBattle(PixelmonWrapper pw) {
+      BattleType type = pw.getBattleController().getBattleType();
+      return type == BattleType.DOUBLE || type == BattleType.TRIPLE;
+   }
+
    @Override
    public MoveChoice getNextMove(PixelmonWrapper pw) {
+      if (isMultiBattle(pw)) {
+         return new AdvancedAI().getNextMove(pw);
+      }
+
       KingfisherDebugContext debugContext = new KingfisherDebugContext(pw.getBattleController(), this.settings);
       debugContext.pushDepth();
       KingfisherAI.DecisionState decision = this.decision.get();
@@ private BattleController getCopiedController(BattleController controller) { @@
 
    @Override
    public UUID getNextSwitch(PixelmonWrapper pw) {
+      if (isMultiBattle(pw)) {
+         return new AdvancedAI().getNextSwitch(pw);
+      }
+
       List<MoveChoice> switchOptions = pw.getLegalSwitches();
       if (switchOptions.isEmpty()) {
          return null;
```
