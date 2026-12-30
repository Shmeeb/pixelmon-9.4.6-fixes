# Four number conditions in the NPC editor save the wrong values

**Severity:** Medium | **Effect:** Editor loses data

## What happens

Saving an "equal", "not equal", "greater than" or "in range" condition without touching the second field overwrites it with the first. In "greater than", editing the value changes the minimum instead.

## Cause

The second editor field is built from the first operand, and `GreaterThanInteractionCondition`'s second callback writes to `min`.

## Fix

Use the matching operand in each.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/npc/interaction/condition/type/math/EqualInteractionCondition.java
+++ b/com/pixelmonmod/pixelmon/api/npc/interaction/condition/type/math/EqualInteractionCondition.java
@@ protected EqualInteractionCondition(DataProvider<Number> first, DataProvider<Num @@
          o -> this.first = o
       );
       this.variable(
-         DataProviderInputType.of(Number.class, Component.translatable("pixelmon.dataprovider.int").append(Component.translatable("second")), this.first),
+         DataProviderInputType.of(Number.class, Component.translatable("pixelmon.dataprovider.int").append(Component.translatable("second")), this.second),
          o -> this.second = o
       );
    }
--- a/com/pixelmonmod/pixelmon/api/npc/interaction/condition/type/math/NotEqualInteractionCondition.java
+++ b/com/pixelmonmod/pixelmon/api/npc/interaction/condition/type/math/NotEqualInteractionCondition.java
@@ protected NotEqualInteractionCondition(DataProvider<Number> first, DataProvider< @@
          o -> this.first = o
       );
       this.variable(
-         DataProviderInputType.of(Number.class, Component.translatable("pixelmon.dataprovider.int").append(Component.translatable("second")), this.first),
+         DataProviderInputType.of(Number.class, Component.translatable("pixelmon.dataprovider.int").append(Component.translatable("second")), this.second),
          o -> this.second = o
       );
    }
--- a/com/pixelmonmod/pixelmon/api/npc/interaction/condition/type/math/InRangeExclusiveInteractionCondition.java
+++ b/com/pixelmonmod/pixelmon/api/npc/interaction/condition/type/math/InRangeExclusiveInteractionCondition.java
@@ protected InRangeExclusiveInteractionCondition(DataProvider<Number> min, DataPro @@
          o -> this.min = o
       );
       this.variable(
-         DataProviderInputType.of(Number.class, Component.translatable("pixelmon.dataprovider.int").append(Component.translatable("max.value")), this.min),
+         DataProviderInputType.of(Number.class, Component.translatable("pixelmon.dataprovider.int").append(Component.translatable("max.value")), this.max),
          o -> this.max = o
       );
       this.variable(
--- a/com/pixelmonmod/pixelmon/api/npc/interaction/condition/type/math/GreaterThanInteractionCondition.java
+++ b/com/pixelmonmod/pixelmon/api/npc/interaction/condition/type/math/GreaterThanInteractionCondition.java
@@ protected GreaterThanInteractionCondition(DataProvider<Number> min, DataProvider @@
          o -> this.min = o
       );
       this.variable(
-         DataProviderInputType.of(Number.class, Component.translatable("pixelmon.dataprovider.int").append(Component.translatable("value")), this.min),
-         o -> this.min = o
+         DataProviderInputType.of(Number.class, Component.translatable("pixelmon.dataprovider.int").append(Component.translatable("value")), this.value),
+         o -> this.value = o
       );
    }
 
```
