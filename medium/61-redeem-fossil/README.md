# /redeemfossil changes the party from another thread

**Severity:** Medium | **Effect:** Lost fossils

## What happens

With a full party and PC the fossils are used up for nothing. On Arclight, `/redeemfossil all` stops after the first Pokémon because events can't be posted off the main thread, and the rest of the stack is lost. Redeeming one fossil from a stack also reports the whole stack as recovered.

## Cause

The Pokémon are created and added on `THREAD_POOL`, and the items are taken without checking whether anything was added.

## Fix

Do it on the server thread and take one fossil per Pokémon added.

## How we know

From our live server's logs; the code is the same in 9.4.6.

## Error

```
java.lang.IllegalStateException: PlayerStatisticIncrementEvent cannot be triggered asynchronously from another thread.
	at com.pixelmonmod.pixelmon.listener.PixelmonStatisticsPixelmonListener.onFossilRevived(PixelmonStatisticsPixelmonListener.java:1177)
	at com.pixelmonmod.pixelmon.command.impl.RedeemFossilCommand.lambda$execute$1(RedeemFossilCommand.java:81)
```

Shortened. Full trace: [error.log](error.log)

The exception itself is a thread check that Arclight adds. On plain NeoForge the party is still changed from the wrong thread, just without an error.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/command/impl/RedeemFossilCommand.java
+++ b/com/pixelmonmod/pixelmon/command/impl/RedeemFossilCommand.java
@@ public void execute(CommandSourceStack sender, String[] args) throws CommandSynt @@
                decreaseCount = isGen8Fossil ? Math.min(held.getCount(), heldOffHand.getCount()) : held.getCount();
             }
 
-            int finalDecreaseCount = decreaseCount;
             PlayerPartyStorage pps = StorageProxy.getPartyNow(player);
-            PixelmonCommandUtils.THREAD_POOL.submit(() -> {
-               for (int i = 0; i < finalDecreaseCount; i++) {
-                  Pokemon pokemon = PokemonFactory.create(species);
-                  pokemon.setLevel(1);
-                  pokemon.setBall(PokeBallRegistry.POKE_BALL.getValueUnsafe());
-                  pps.add(pokemon);
-                  Pixelmon.EVENT_BUS.post(new PokemonReceivedEvent(player, pokemon, "Fossil"));
+            int recovered = 0;
+
+            for (int i = 0; i < decreaseCount; i++) {
+               Pokemon pokemon = PokemonFactory.create(species);
+               pokemon.setLevel(1);
+               pokemon.setBall(PokeBallRegistry.POKE_BALL.getValueUnsafe());
+               if (!pps.add(pokemon)) {
+                  break;
+               }
+
+               held.shrink(1);
+               if (isGen8Fossil) {
+                  heldOffHand.shrink(1);
                }
-            });
+
+               recovered++;
+               Pixelmon.EVENT_BUS.post(new PokemonReceivedEvent(player, pokemon, "Fossil"));
+            }
+
+            int total = recovered;
             sender.sendSuccess(
-               () -> PixelmonCommandUtils.format(
-                  ChatFormatting.GREEN, "pixelmon.command.redeemfossil.recoveredall", held.getCount(), species.getLocalizedName()
-               ),
-               false
+               () -> PixelmonCommandUtils.format(ChatFormatting.GREEN, "pixelmon.command.redeemfossil.recoveredall", total, species.getLocalizedName()), false
             );
-            held.shrink(decreaseCount);
-            if (isGen8Fossil) {
-               heldOffHand.shrink(decreaseCount);
-            }
          }
       } else {
          sender.sendSuccess(() -> PixelmonCommandUtils.format(ChatFormatting.RED, "pixelmon.command.general.invalid"), false);
```
