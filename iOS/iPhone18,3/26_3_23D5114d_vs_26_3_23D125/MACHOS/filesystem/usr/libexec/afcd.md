## afcd

> `/usr/libexec/afcd`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__got`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

-283.0.0.0.1
-  __TEXT.__text: 0x1eb0
-  __TEXT.__auth_stubs: 0x4c0
-  __TEXT.__const: 0x70
+284.82.1.0.0
+  __TEXT.__text: 0x1e10
+  __TEXT.__auth_stubs: 0x4b0
+  __TEXT.__const: 0x68
   __TEXT.__cstring: 0x158
-  __TEXT.__oslogstring: 0x56b
+  __TEXT.__oslogstring: 0x523
   __TEXT.__unwind_info: 0xc8
-  __DATA_CONST.__auth_got: 0x260
+  __DATA_CONST.__auth_got: 0x258
   __DATA_CONST.__got: 0x88
   __DATA_CONST.__const: 0x60
   __DATA.__data: 0x40

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libafc.dylib
   - /usr/lib/liblockdown.dylib
-  Functions: 44
-  Symbols:   95
-  CStrings:  62
+  Functions: 43
+  Symbols:   94
+  CStrings:  60
 
Symbols:
- ___AFCInitializeActivationMonitor
Functions:
~ sub_1000008f0 : 1692 -> 1592
- sub_100001b8c
CStrings:
- "Initializing activation monitor"
- "failed to initialize activation monitor"
```
