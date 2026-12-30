# A raid den can empty just as a player reaches it

**Severity:** Low | **Effect:** Lost raid

## What happens

A player sees an active den from far away, and it's empty when they arrive.

## Cause

Far dens don't tick, so the daily reroll happens on the first tick, right as the player gets close.

## Fix

Keep an overdue raid for five more minutes. This one is more of a suggestion.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/entities/DenEntity.java
+++ b/com/pixelmonmod/pixelmon/entities/DenEntity.java
@@ @@
 public class DenEntity extends LivingEntity implements RenderableEntity {
    public static final int MAX_PLAYER_RANGE = 30;
    private static final int ACTIVE_LIGHT_REFRESH_TICKS = 20;
+   private RaidData expiringRaid;
+   private long expireAt;
    private static final Rotations DEFAULT_ROTATION = new Rotations(0.0F, 0.0F, 0.0F);
    private static final Color DEFAULT_COLOR_RGBA = new Color(255, 36, 134, 255);
    private static final Color DEFAULT_COLOR_UI_A = new Color(255, 108, 92);
@@ public void tick() { @@
             long now = this.level.getDayTime();
             int day = (int)(now / 24000L);
             if (this.getRaidType().value().spawnStrategy().canSpawn(this)) {
-               this.roll(day);
+               this.rollWithGrace(day);
             }
 
             if (this.getServerData() != null && this.getServerData().getStars() != -1 && now % 40L == 0L) {
@@ private void applyConduitEffect() { @@
       }
    }
 
+   private void rollWithGrace(int day) {
+      long now = this.level.getGameTime();
+      RaidData current = this.getServerData();
+      if (this.expiringRaid == null && this.getData().isPresent() && !current.hasPlayers()) {
+         this.expiringRaid = current;
+         this.expireAt = now + 6000L;
+      } else if (this.expiringRaid != null && this.expiringRaid != current) {
+         this.expiringRaid = null; // started or replaced meanwhile
+         this.setLastRollDay(day);
+      } else if (this.expiringRaid == null || now >= this.expireAt) {
+         this.expiringRaid = null;
+         this.roll(day);
+      }
+   }
+
    public void roll(int day) {
       this.setLastRollDay(day);
       if (this.getData().isPresent()) {
```
