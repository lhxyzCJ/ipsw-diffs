## feedbackd

> `/usr/libexec/feedbackd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift5_entry`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

 191.13.0.0.0
-  __TEXT.__text: 0x6623c
-  __TEXT.__auth_stubs: 0x1cc0
+  __TEXT.__text: 0x66688
+  __TEXT.__auth_stubs: 0x1cd0
   __TEXT.__objc_methlist: 0x4f4
   __TEXT.__const: 0x1cd0
   __TEXT.__cstring: 0x36b9
   __TEXT.__objc_methname: 0x14f4
-  __TEXT.__oslogstring: 0x26c8
+  __TEXT.__oslogstring: 0x26e8
   __TEXT.__swift5_typeref: 0xcd3
   __TEXT.__constg_swiftt: 0xb68
   __TEXT.__swift5_reflstr: 0x9de

   __TEXT.__swift5_entry: 0x8
   __TEXT.__unwind_info: 0x1470
   __TEXT.__eh_frame: 0x3dc8
-  __DATA_CONST.__auth_got: 0xe60
-  __DATA_CONST.__got: 0x7a0
+  __DATA_CONST.__auth_got: 0xe68
+  __DATA_CONST.__got: 0x7b8
   __DATA_CONST.__auth_ptr: 0x3b8
   __DATA_CONST.__const: 0x1980
   __DATA_CONST.__objc_classlist: 0x70

   __DATA.__objc_const: 0x17e0
   __DATA.__objc_selrefs: 0x660
   __DATA.__objc_data: 0x770
-  __DATA.__data: 0x19c8
+  __DATA.__data: 0x19d8
   __DATA.__bss: 0x2010
   __DATA.__common: 0xb0
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1347
-  Symbols:   815
-  CStrings:  733
+  Functions: 1348
+  Symbols:   818
+  CStrings:  734
 
Symbols:
+ _$s15FeedbackService12FBKSDonationC13DonationErrorO11unsupportedyA2EmFWC
+ _$s15FeedbackService12FBKSDonationC13DonationErrorOMa
+ _$s15FeedbackService12FBKSDonationC13DonationErrorOs0E0AAMc
Functions:
~ sub_10004b3e8 : 456 -> 428
+ sub_1000591b4
- sub_10005a340
+ sub_10005aa30
CStrings:
+ "Donation not enabled"
```
