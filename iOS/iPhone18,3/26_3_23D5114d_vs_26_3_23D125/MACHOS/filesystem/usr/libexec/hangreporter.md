## hangreporter

> `/usr/libexec/hangreporter`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 385.0.0.0.0
-  __TEXT.__text: 0x3f0dc
+  __TEXT.__text: 0x3f110
   __TEXT.__auth_stubs: 0xf10
-  __TEXT.__objc_stubs: 0x2d40
+  __TEXT.__objc_stubs: 0x2d60
   __TEXT.__objc_methlist: 0xf84
   __TEXT.__const: 0x1a0
   __TEXT.__cstring: 0x2fbcc
   __TEXT.__oslogstring: 0x4b03
   __TEXT.__objc_classname: 0x147
-  __TEXT.__objc_methname: 0x51e5
+  __TEXT.__objc_methname: 0x51fd
   __TEXT.__objc_methtype: 0x87b
-  __TEXT.__gcc_except_tab: 0xc60
+  __TEXT.__gcc_except_tab: 0xc78
   __TEXT.__unwind_info: 0x510
   __DATA_CONST.__auth_got: 0x798
   __DATA_CONST.__got: 0x280

   __DATA_CONST.__objc_intobj: 0x90
   __DATA_CONST.__objc_doubleobj: 0x20
   __DATA.__objc_const: 0x2670
-  __DATA.__objc_selrefs: 0x1068
+  __DATA.__objc_selrefs: 0x1070
   __DATA.__objc_ivar: 0x25c
   __DATA.__objc_data: 0x410
   __DATA.__data: 0x638

   - /usr/lib/libz.1.dylib
   Functions: 676
   Symbols:   332
-  CStrings:  4999
+  CStrings:  5000
 
Functions:
~ sub_10000170c : 12176 -> 12224
~ sub_10001c2c8 -> sub_10001c2f8 : 6688 -> 6692
CStrings:
+ "setDisplayKernelFrames:"
```
