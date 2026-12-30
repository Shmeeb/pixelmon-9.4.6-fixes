# The Dynamax ball animation crashes the server when its Pokémon is gone

**Severity:** Critical | **Effect:** Server crash

## What happens

A Pokémon's entity can disappear while the Dynamax ball is charging. The next step of the animation then crashes the whole server, not just the battle.

## Cause

`ModelBattleAnimationAction.play` only checks that the source (the trainer) has an entity. The transform then reads the missing Pokémon. `StandardBattleController.update` calls `tickAnimations()` before its `try` block, so nothing catches it.

## Fix

Skip the first transform when `isContextAlive()` is false. The timeline already removes such animations on its next pass.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.lang.NullPointerException: Cannot invoke "net.minecraft.world.entity.Entity.position()" because "entity" is null
	at com.pixelmonmod.pixelmon.api.battles.attack.animation.transform.TargetPosition.apply(TargetPosition.java:60)
	at com.pixelmonmod.pixelmon.api.battles.attack.animation.transform.type.MoveBetweenAnimationTransform.tick(MoveBetweenAnimationTransform.java:70)
	at com.pixelmonmod.pixelmon.api.battles.animation.action.type.model.ModelBattleAnimationAction.play(ModelBattleAnimationAction.java:109)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/battles/animation/action/type/model/ModelBattleAnimationAction.java
+++ b/com/pixelmonmod/pixelmon/api/battles/animation/action/type/model/ModelBattleAnimationAction.java
@@ public ActiveBattleAnimation play(BattleAnimationContext context) { @@
             animationEntity.setBaseScale(new Vector3f(animationEntity.getScale()));
             this.applyCurves(animationEntity, 0);
             animation.set(ContextKeys.MODELLED_ATTACK_ANIMATION_ENTITY, animationEntity);
-            this.transform().tick(animation);
+            if (animation.isContextAlive()) {
+               this.transform().tick(animation);
+            }
+
             sourceEntity.level().addFreshEntity(animationEntity);
             return animation;
          }
```
