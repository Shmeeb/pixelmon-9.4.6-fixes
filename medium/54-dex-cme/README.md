# Saving a Pokédex can fail while the player catches something

**Severity:** Medium | **Effect:** Save delayed

## What happens

The save fails with a `ConcurrentModificationException`, and that dex is only written on the next pass.

## Cause

The async save loops over plain `HashMap`s that the server thread is changing.

## Fix

Use `ConcurrentHashMap` for both.

## How we know

From crash reports on our live server; the code is the same in 9.4.6.

## Error

```
java.util.ConcurrentModificationException: null
	at com.pixelmonmod.pixelmon.api.pokedex.data.DexData.save(DexData.java:288)
	at com.pixelmonmod.pixelmon.api.pokedex.StoredPokedex.save(StoredPokedex.java:211)
	at com.pixelmonmod.pixelmon.api.pokedex.storage.save.impl.NBTStorageSaveAdapter.save(NBTStorageSaveAdapter.java:27)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/api/pokedex/data/DexData.java
+++ b/com/pixelmonmod/pixelmon/api/pokedex/data/DexData.java
@@ @@
 import java.util.Map;
 import java.util.Objects;
 import java.util.Map.Entry;
+import java.util.concurrent.ConcurrentHashMap;
 import java.util.function.Predicate;
 import java.util.function.UnaryOperator;
 import net.minecraft.core.Registry;
@@ @@
 
 public abstract class DexData implements PokedexStorage {
    protected final ResourceKey<Pokedex> pokedexType;
-   protected Map<PokemonBase, PokedexState> status = new HashMap<>();
+   protected Map<PokemonBase, PokedexState> status = new ConcurrentHashMap<>();
    protected int seenCount;
    protected int caughtCount;
 
--- a/com/pixelmonmod/pixelmon/api/pokedex/StoredPokedex.java
+++ b/com/pixelmonmod/pixelmon/api/pokedex/StoredPokedex.java
@@ @@
 import java.util.List;
 import java.util.Map;
 import java.util.Map.Entry;
+import java.util.concurrent.ConcurrentHashMap;
 import net.minecraft.core.RegistryAccess;
 import net.minecraft.core.Holder.Reference;
 import net.minecraft.nbt.CompoundTag;
@@ @@
 
 public abstract class StoredPokedex implements PokedexStorage {
    protected final ResourceKey<Pokedex> defaultPokedexKey;
-   protected final Map<ResourceKey<Pokedex>, PokedexStorage> pokedexes = new HashMap<>();
+   protected final Map<ResourceKey<Pokedex>, PokedexStorage> pokedexes = new ConcurrentHashMap<>();
 
    protected StoredPokedex(ResourceKey<Pokedex> defaultPokedexKey) {
       this.defaultPokedexKey = defaultPokedexKey;
```
