## Setup

> `/Applications/Setup.app/Setup`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__cstring`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_doubleobj`
- `__DATA_CONST.__objc_floatobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 5381.3.1.0.0
-  __TEXT.__text: 0x251680
+  __TEXT.__text: 0x251708
   __TEXT.__auth_stubs: 0x2680
-  __TEXT.__objc_stubs: 0x28300
+  __TEXT.__objc_stubs: 0x28320
   __TEXT.__objc_methlist: 0x1d4f0
   __TEXT.__dlopen_cstrs: 0x1410
   __TEXT.__const: 0x27d8
   __TEXT.__cstring: 0x1229a
-  __TEXT.__objc_methname: 0x3d5f9
+  __TEXT.__objc_methname: 0x3d625
   __TEXT.__constg_swiftt: 0x2da8
   __TEXT.__swift5_typeref: 0x1dfa
   __TEXT.__swift5_reflstr: 0x17cc

   __TEXT.__swift5_builtin: 0x140
   __TEXT.__swift5_assocty: 0x168
   __TEXT.__swift5_capture: 0x1018
-  __TEXT.__oslogstring: 0x12907
+  __TEXT.__oslogstring: 0x128dd
   __TEXT.__swift5_proto: 0xcc
   __TEXT.__swift5_types: 0x14c
   __TEXT.__objc_classname: 0x407b

   __TEXT.__swift5_mpenum: 0x10
   __TEXT.__gcc_except_tab: 0x574c
   __TEXT.__ustring: 0x90
-  __TEXT.__unwind_info: 0x9570
+  __TEXT.__unwind_info: 0x9578
   __TEXT.__eh_frame: 0x3100
   __DATA_CONST.__auth_got: 0x1358
-  __DATA_CONST.__got: 0x1f18
+  __DATA_CONST.__got: 0x1f28
   __DATA_CONST.__auth_ptr: 0x490
   __DATA_CONST.__const: 0x8338
   __DATA_CONST.__cfstring: 0xb540

   __DATA_CONST.__objc_doubleobj: 0x10
   __DATA_CONST.__objc_floatobj: 0x10
   __DATA.__objc_const: 0x46ce8
-  __DATA.__objc_selrefs: 0xcc88
+  __DATA.__objc_selrefs: 0xcc90
   __DATA.__objc_ivar: 0x1db0
   __DATA.__objc_data: 0xb218
   __DATA.__data: 0x6568

   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 11820
-  Symbols:   1515
+  Symbols:   1517
   CStrings:  14576
 
Symbols:
+ _BYPrivacySubscriptionBundleIdentifier
+ _OBJC_CLASS_$_AMSAcknowledgePrivacyTask
Functions:
~ sub_10006c62c : 24 -> 328
~ sub_100188064 -> sub_100188194 : 824 -> 664
~ sub_1001dfcb0 -> sub_1001dfd40 : 364 -> 356
CStrings:
+ "Jan 20 2026"
+ "acknowledgementNeededForPrivacyIdentifier:account:"
+ "ams_isBundleOwner"
- "Enabling D&U submission for seed build..."
- "Jan 21 2026"
- "setBoolValue:forSetting:"
```
