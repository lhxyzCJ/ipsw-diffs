## BuddyMigrator

> `/System/Library/DataClassMigrators/BuddyMigrator.migrator/BuddyMigrator`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_proto`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 5381.3.1.0.0
-  __TEXT.__text: 0x17c0c
+  __TEXT.__text: 0x17bfc
   __TEXT.__auth_stubs: 0xb80
   __TEXT.__objc_stubs: 0x20e0
   __TEXT.__objc_methlist: 0x11e0

   __TEXT.__gcc_except_tab: 0x30c
   __TEXT.__objc_methname: 0x2f23
   __TEXT.__cstring: 0x1441
-  __TEXT.__oslogstring: 0x2228
+  __TEXT.__oslogstring: 0x2218
   __TEXT.__objc_classname: 0x25d
   __TEXT.__objc_methtype: 0x45c
   __TEXT.__dlopen_cstrs: 0x260
Functions:
~ sub_23f0 : 9012 -> 8996
CStrings:
+ "BuddyMigrator: Queueing Diagnostics & Usage mini-buddy for re-opt-in"
- "BuddyMigrator: Queueing Diagnostics & Usage mini-buddy for auto-opt-in"
```
