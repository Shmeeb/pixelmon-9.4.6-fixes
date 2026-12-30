# .bmd models with more than 32,767 triangles load empty

**Severity:** Low | **Effect:** Custom models

## What happens

Only custom models are affected; none of yours are that large.

## Cause

The triangle count is an unsigned 16-bit number that is read as signed.

## Fix

Read it as unsigned.

## How we know

From a player report or from reading the code; still the same in 9.4.6.

## Error

Nothing is logged for this one. It just gives the wrong result.

## Patch

The full version, with imports and line numbers, is [fix.patch](fix.patch).

```diff
--- a/com/pixelmonmod/pixelmon/client/render/entity/renderers/smd/SMDModelLoader.java
+++ b/com/pixelmonmod/pixelmon/client/render/entity/renderers/smd/SMDModelLoader.java
@@ private Model readBmdModel(ResourceLocation location, DataInputStream dataInputS @@
          material.add(this.readNullTerm(dataInputStream));
       }
 
-      int numTriangles = dataInputStream.readShort();
+      int numTriangles = dataInputStream.readUnsignedShort();
 
       for (int k = 0; k < numTriangles; k++) {
          String mat = material.get(dataInputStream.readByte());
```
