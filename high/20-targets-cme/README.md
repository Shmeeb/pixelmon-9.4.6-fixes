# Multi-hit moves can end the battle with a ConcurrentModificationException

**Severity:** High | **Effect:** Battle ends with an error

## What happens

Moves like Dual Chop or Pin Missile can force-end the battle when an ability, item or status removes the target between hits.

## Cause

Each hit runs `Attack.use` again from inside `useAttackEffects`' loops over `user.targets`, and that inner call changes the list.

## Fix

Loop over a copy, as `Attack.use` already does.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.util.ConcurrentModificationException: null
	at com.pixelmonmod.pixelmon.battles.attacks.Attack.useAttackEffects(Attack.java:978)
	at com.pixelmonmod.pixelmon.battles.attacks.Attack.use(Attack.java:651)
	at com.pixelmonmod.pixelmon.battles.controller.participants.PixelmonWrapper.useAttackAndSaveMoveResults(PixelmonWrapper.java:1406)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/battles/attacks/Attack.java
+++ b/com/pixelmonmod/pixelmon/battles/attacks/Attack.java
@@ private void useAttackEffects(PixelmonWrapper user, Ability userAbility) { @@
-         for (PixelmonWrapper target : user.targets) {
+         for (PixelmonWrapper target : List.copyOf(user.targets)) {
@@ private void useAttackEffects(PixelmonWrapper user, Ability userAbility) { @@
-      for (PixelmonWrapper target : user.targets) {
+      for (PixelmonWrapper target : List.copyOf(user.targets)) {
@@ private void useAttackEffects(PixelmonWrapper user, Ability userAbility) { @@
-         for (PixelmonWrapper targetx : user.targets) {
+         for (PixelmonWrapper targetx : List.copyOf(user.targets)) {
@@ private void useAttackEffects(PixelmonWrapper user, Ability userAbility) { @@
-         for (PixelmonWrapper targetx : user.targets) {
+         for (PixelmonWrapper targetx : List.copyOf(user.targets)) {
@@ private void useAttackEffects(PixelmonWrapper user, Ability userAbility) { @@
-            for (PixelmonWrapper targetxx : user.targets) {
+            for (PixelmonWrapper targetxx : List.copyOf(user.targets)) {
@@ private void useAttackEffects(PixelmonWrapper user, Ability userAbility) { @@
-         for (PixelmonWrapper targetxxx : user.targets) {
+         for (PixelmonWrapper targetxxx : List.copyOf(user.targets)) {
@@ private void useAttackEffects(PixelmonWrapper user, Ability userAbility) { @@
-         for (PixelmonWrapper targetxxx : user.targets) {
+         for (PixelmonWrapper targetxxx : List.copyOf(user.targets)) {
@@ private void useAttackEffects(PixelmonWrapper user, Ability userAbility) { @@
-         for (PixelmonWrapper targetxxx : user.targets) {
+         for (PixelmonWrapper targetxxx : List.copyOf(user.targets)) {
@@ private void useAttackEffects(PixelmonWrapper user, Ability userAbility) { @@
-         for (PixelmonWrapper targetxxx : user.targets) {
+         for (PixelmonWrapper targetxxx : List.copyOf(user.targets)) {
@@ private void useAttackEffects(PixelmonWrapper user, Ability userAbility) { @@
-            for (PixelmonWrapper targetxxx : user.targets) {
+            for (PixelmonWrapper targetxxx : List.copyOf(user.targets)) {
```
