# The Cloning Machine can lose Mew, the clone and the machine itself

**Severity:** Critical | **Effect:** Lost Pokémon and items

## What happens

- After a restart or chunk reload while the clone is growing, the clone is gone. Mew's attempt is still used up, and a Mewtwo result breaks the machine without giving a Mewtwo.
- Mew is lost if the party and PC are full when it's returned.
- Breaking the machine in survival drops nothing and logs an error.

## Cause

Only the clone's name is saved, not the Pokémon. The result of `storage.add(mew)` is ignored. `MultiBlock` asks for drops without `THIS_ENTITY`, so `getParameter` throws, and even with a player, `getDrops` looks for the machine at the player's feet after it has been removed.

## Fix

Save the rolled Pokémon, finish only when the owner is online with room for Mew, keep the machine when Mew can't be returned, and work out the drop before the structure is removed. Our mixin also cancels the clone if another mod blocks the Mewtwo spawn; that part isn't in the patch.

## How we know

From our live server's logs; the code is the same in 9.4.6.

## Error

```
java.util.NoSuchElementException: minecraft:this_entity
	at com.pixelmonmod.pixelmon.blocks.machines.CloningMachineBlock.getDrops(CloningMachineBlock.java:110)
	at com.pixelmonmod.pixelmon.blocks.MultiBlock.onDestroyedByPlayer(MultiBlock.java:183)
	at com.pixelmonmod.pixelmon.blocks.machines.CloningMachineBlock.onDestroyedByPlayer(CloningMachineBlock.java:145)
```

Shortened. Full trace: [error.log](error.log)

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/blocks/machines/CloningMachineBlock.java
+++ b/com/pixelmonmod/pixelmon/blocks/machines/CloningMachineBlock.java
@@ @@
 import com.pixelmonmod.pixelmon.init.registry.BlockRegistration;
 import com.pixelmonmod.pixelmon.init.registry.ItemRegistration;
 import com.pixelmonmod.pixelmon.init.registry.TileEntityRegistration;
+import java.util.ArrayList;
 import java.util.List;
 import java.util.Optional;
 import net.minecraft.core.BlockPos;
@@ public float getDestroyProgress(BlockState state, Player player, BlockGetter wor @@
 
    @Override
    public List<ItemStack> getDrops(BlockState state, Builder context) {
-      Entity entity = context.getParameter(LootContextParams.THIS_ENTITY);
-      List<ItemStack> drops = super.getDrops(state, context);
-      if (entity instanceof ServerPlayer player && !player.isCreative()) {
-         CloningMachineTileEntity te = BlockHelper.getTileEntity(CloningMachineTileEntity.class, player.getCommandSenderWorld(), player.blockPosition());
-         if (te != null) {
-            if (te.isBroken) {
-               drops.add(new ItemStack(ItemRegistration.ALUMINUM_INGOT.value().asItem(), 1));
-            } else {
-               drops.add(new ItemStack(BlockRegistration.CLONING_MACHINE.value().asItem(), 1));
-            }
-         }
-      }
-
-      return drops;
+      return new ArrayList<>(); // dropped by onDestroyedByPlayer, while the machine still exists
    }
 
    @Override
    public boolean onDestroyedByPlayer(BlockState state, Level world, BlockPos pos, Player player, boolean willHarvest, FluidState fluid) {
-      if (world.isClientSide) {
-         super.onDestroyedByPlayer(state, world, pos, player, willHarvest, fluid);
+      BlockPos base = this.findBaseBlock(world, pos.mutable(), state);
+      if (world.isClientSide || !(world.getBlockEntity(base) instanceof CloningMachineTileEntity machine)) {
+         return super.onDestroyedByPlayer(state, world, pos, player, willHarvest, fluid);
       }
 
-      BlockPos base = this.findBaseBlock(world, pos.mutable(), world.getBlockState(pos));
-      if (world.getBlockEntity(base) instanceof CloningMachineTileEntity cloningMachineTileEntity && cloningMachineTileEntity.hasMew()) {
-         PlayerPartyStorage storage = StorageProxy.getPartyNow(cloningMachineTileEntity.owner);
-         if (storage != null) {
-            storage.add(cloningMachineTileEntity.mew);
+      if (machine.hasMew()) {
+         PlayerPartyStorage storage = StorageProxy.getPartyNow(machine.owner);
+         if (storage == null || !storage.add(machine.mew)) {
+            return false;
          }
+
+         machine.mew = null;
+      }
+
+      ItemStack drop = new ItemStack(machine.isBroken ? ItemRegistration.ALUMINUM_INGOT.value() : BlockRegistration.CLONING_MACHINE.value());
+      boolean removed = super.onDestroyedByPlayer(state, world, pos, player, willHarvest, fluid);
+      if (!player.isCreative()) {
+         popResource(world, pos, drop);
       }
 
-      return super.onDestroyedByPlayer(state, world, pos, player, willHarvest, fluid);
+      return removed;
    }
 }
--- a/com/pixelmonmod/pixelmon/blocks/tileentity/CloningMachineTileEntity.java
+++ b/com/pixelmonmod/pixelmon/blocks/tileentity/CloningMachineTileEntity.java
@@ public class CloningMachineTileEntity extends DecorativeBaseTileEntity { @@
    boolean boostSet = false;
    boolean travDown = true;
    int baseCount = 0;
+   private CompoundTag savedClone = null;
 
    public CloningMachineTileEntity(BlockPos pos, BlockState state) {
       super(TileEntityRegistration.CLONING_MACHINE.get(), pos, state);
@@ private void resetMachine() { @@
       this.updateBlock();
    }
 
+   private void restoreClone() {
+      if (this.pixelmon == null && (this.growingPokemon || this.isFinished)) {
+         Pokemon clone = this.savedClone != null
+            ? PokemonFactory.create(this.savedClone, this.level.registryAccess())
+            : PokemonFactory.create((this.pokemonName.equals("Mewtwo") ? PixelmonSpecies.MEWTWO : PixelmonSpecies.DITTO).getValueUnsafe());
+         this.pixelmon = new PixelmonEntity(this.level, clone);
+         this.savedClone = null;
+      }
+   }
+
+   private boolean canReturnMew() {
+      ServerPlayer player = this.level.getServer().getPlayerList().getPlayer(this.owner);
+      PlayerPartyStorage party = player == null ? null : StorageProxy.getPartyNow(player);
+      return party != null
+         && !party.inTemporaryMode()
+         && (party.getFirstEmptyPosition() != null || StorageProxy.getPCForPlayerNow(player).getFirstEmptyPosition() != null);
+   }
+
    public static void tick(Level level, BlockPos pos, BlockState state, CloningMachineTileEntity blockEntity) {
       if (!blockEntity.boostSet) {
          Direction direction = blockEntity.getBlockState().getValue(CloningMachineBlock.FACING);
@@ public static void tick(Level level, BlockPos pos, BlockState state, CloningMach @@
       }
 
       if (!level.isClientSide) {
+         blockEntity.restoreClone();
          if (!blockEntity.processingClone && blockEntity.boostCount == 3 && blockEntity.hasMew()) {
             if (blockEntity.baseCount < 30) {
                blockEntity.baseCount++;
@@ public static void tick(Level level, BlockPos pos, BlockState state, CloningMach @@
          if (blockEntity.growingPokemon) {
             if (blockEntity.pokemonProgress < 200) {
                blockEntity.pokemonProgress++;
+            } else if (blockEntity.owner != null && !blockEntity.canReturnMew()) {
+               return; // finish once the owner is online and has room for Mew
             } else if (!Pixelmon.EVENT_BUS
                .post(
                   new CloningCompleteEvent(
@@ public void loadAdditional(CompoundTag nbt, Provider registryAccess) { @@
       }
 
       this.owner = nbt.hasUUID("Owner") ? nbt.getUUID("Owner") : null;
+      this.savedClone = nbt.contains("Clone") ? nbt.getCompound("Clone") : null;
    }
 
    @Override
@@ public void saveAdditional(CompoundTag nbt, Provider registryAccess) { @@
       }
 
       nbt.putInt("PokemonProgress", this.pokemonProgress);
+      if (this.pixelmon != null && (this.growingPokemon || this.isFinished)) {
+         nbt.put("Clone", this.pixelmon.getPokemon().writeToNBT(new CompoundTag(), registryAccess));
+      } else if (this.savedClone != null) {
+         nbt.put("Clone", this.savedClone);
+      }
    }
 
    @Override
    public CompoundTag getUpdateTag(Provider lookup) {
-      return this.saveWithFullMetadata(lookup);
+      CompoundTag tag = this.saveWithFullMetadata(lookup);
+      tag.remove("Clone");
+      return tag;
    }
 
    public boolean hasMew() {
@@ public void activate(Player player, ItemStack heldItem) { @@
       } else if (this.isBroken) {
          ChatHandler.sendChat(player, "pixelmon.blocks.clone.broken");
       } else {
+         this.restoreClone();
          if (this.isFinished) {
             PlayerPartyStorage storage = player.getPartyNow();
             if (storage.countAblePokemon() < 1) {
@@ public void activate(Player player, ItemStack heldItem) { @@
                ChatHandler.sendChat(player, "pixelmon.blocks.lastpoke");
             }
          } else if (this.hasMew() && player.isShiftKeyDown() && !this.growingPokemon && !this.processingClone) {
-            if (this.owner != null) {
-               StorageProxy.getPartyNow(this.owner).add(this.mew);
+            if (this.owner != null && StorageProxy.getPartyNow(this.owner).add(this.mew)) {
                this.resetMachine();
             }
          } else if (this.boostCount < 3 && heldItem != null && heldItem.getItem() instanceof BlockItem) {
```
