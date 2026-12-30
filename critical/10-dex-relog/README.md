# Logging out and back in quickly loses Pokédex progress

**Severity:** Critical | **Effect:** Lost progress

## What happens

A player who logs out and is back before the next save gets an older Pokédex, which then overwrites the newer one.

## Cause

On logout the dex is only queued for the next async save (up to 60 seconds with the default `async-interval`), but it's removed from memory right away. A login before that save reads the old file.

## Fix

Keep it in memory until it's saved, as parties, PCs and research already do. `flush()` already drops the dex of an offline player after saving it.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokedex/storage/impl/SimplePokeDexStorageManager.java
+++ b/com/pixelmonmod/pixelmon/api/pokedex/storage/impl/SimplePokeDexStorageManager.java
@@ public void onPlayerLogout(PlayerLoggedOutEvent event) { @@
          future.future().cancel(true);
       }
 
-      PokedexStorage party = this.storages.remove(event.getEntity().getUUID());
+      PokedexStorage party = this.storages.get(event.getEntity().getUUID());
       if (party != null) {
          PokeDexStorageProxy.getSaveScheduler().save(party);
       }
```
