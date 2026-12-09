## tailspind

> `/usr/libexec/tailspind`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`

```diff

 241.0.0.0.0
-  __TEXT.__text: 0xd454
+  __TEXT.__text: 0xd368
   __TEXT.__auth_stubs: 0xbc0
   __TEXT.__objc_stubs: 0x960
   __TEXT.__objc_methlist: 0x1f4
   __TEXT.__const: 0x12c
-  __TEXT.__cstring: 0xff9
+  __TEXT.__cstring: 0xfed
   __TEXT.__objc_methname: 0xc42
-  __TEXT.__oslogstring: 0x25eb
+  __TEXT.__oslogstring: 0x259e
   __TEXT.__objc_classname: 0x18
   __TEXT.__objc_methtype: 0xfb
   __TEXT.__gcc_except_tab: 0x238
-  __TEXT.__unwind_info: 0x398
+  __TEXT.__unwind_info: 0x3a0
   __DATA_CONST.__auth_got: 0x5f0
   __DATA_CONST.__got: 0x160
   __DATA_CONST.__auth_ptr: 0x8

   - /usr/lib/libdscsym.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libtailspin.dylib
-  Functions: 244
+  Functions: 243
   Symbols:   242
-  CStrings:  430
+  CStrings:  428
 
CStrings:
- "client %s [%d] requested for tailspin data but was rejected by the allowlist"
- "hangtracerd"
```
