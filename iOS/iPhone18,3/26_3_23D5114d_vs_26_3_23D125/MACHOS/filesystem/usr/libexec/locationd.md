## locationd

> `/usr/libexec/locationd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__cstring`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift5_proto`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-3068.0.13.0.0
-  __TEXT.__text: 0x1c009e0
+3068.0.15.0.0
+  __TEXT.__text: 0x1c00a6c
   __TEXT.__auth_stubs: 0x6950
   __TEXT.__objc_stubs: 0x47d80
   __TEXT.__init_offsets: 0xa80

   __TEXT.__cstring: 0x1f6604
   __TEXT.__gcc_except_tab: 0xdb5e0
   __TEXT.__objc_methname: 0x69222
-  __TEXT.__oslogstring: 0x2903e6
+  __TEXT.__oslogstring: 0x290446
   __TEXT.__objc_classname: 0x83b4
   __TEXT.__objc_methtype: 0x385a1
   __TEXT.__constg_swiftt: 0x624

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 106785
   Symbols:   3358
-  CStrings:  86015
+  CStrings:  86016
 
Functions:
~ sub_1007991c8 : 864 -> 1004
CStrings:
+ "23:33:00"
+ "23:39:39"
+ "Jan 26 2026"
+ "Jan 26 2026 23:36:03"
+ "{\"msg%{public}.0s\":\"#AuthDatabaseMigration no existing authorization for weather, skipping this step\"}"
- "21:51:58"
- "21:59:54"
- "Jan 22 2026"
- "Jan 22 2026 21:55:48"
```
