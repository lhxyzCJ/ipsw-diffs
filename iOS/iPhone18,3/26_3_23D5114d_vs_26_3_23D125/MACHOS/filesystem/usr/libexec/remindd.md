## remindd

> `/usr/libexec/remindd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 3900.1.0.0.0
-  __TEXT.__text: 0x774bc0
+  __TEXT.__text: 0x774c64
   __TEXT.__auth_stubs: 0x8470
   __TEXT.__objc_stubs: 0x10080
   __TEXT.__objc_methlist: 0xa8a0
   __TEXT.__const: 0x27eb8
-  __TEXT.__objc_methname: 0x23207
+  __TEXT.__objc_methname: 0x23223
   __TEXT.__objc_classname: 0x159f
   __TEXT.__objc_methtype: 0x3882
   __TEXT.__gcc_except_tab: 0x26cc
   __TEXT.__cstring: 0x2067a
-  __TEXT.__oslogstring: 0x5dc90
+  __TEXT.__oslogstring: 0x5dcd0
   __TEXT.__swift5_entry: 0x8
   __TEXT.__swift5_typeref: 0x13ca6
   __TEXT.__swift5_fieldmd: 0xa354

   __DATA_CONST.__objc_dictobj: 0x140
   __DATA_CONST.__objc_doubleobj: 0x30
   __DATA.__objc_const: 0x1d248
-  __DATA.__objc_selrefs: 0x7aa8
+  __DATA.__objc_selrefs: 0x7ab0
   __DATA.__objc_ivar: 0x480
   __DATA.__objc_data: 0x8448
   __DATA.__data: 0x1e2f0

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 22356
   Symbols:   4075
-  CStrings:  11483
+  CStrings:  11485
 
Functions:
~ sub_10012c690 : 852 -> 1016
CStrings:
+ "RDFeedbackProvider: Survey is not enabled for non-seed builds."
+ "enableGroceryFeedbackSurvey"
```
