## linkd

> `/usr/libexec/linkd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

-300.3.2.0.0
-  __TEXT.__text: 0x146234
-  __TEXT.__auth_stubs: 0x2dc0
+300.3.3.1.0
+  __TEXT.__text: 0x1477d8
+  __TEXT.__auth_stubs: 0x2e40
   __TEXT.__objc_stubs: 0xa0
   __TEXT.__objc_methlist: 0x10ec
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__const: 0x84b8
-  __TEXT.__cstring: 0x5791
+  __TEXT.__const: 0x84c8
+  __TEXT.__cstring: 0x5771
   __TEXT.__constg_swiftt: 0x26bc
-  __TEXT.__swift5_typeref: 0x3f32
+  __TEXT.__swift5_typeref: 0x3f46
   __TEXT.__swift5_builtin: 0x1cc
   __TEXT.__swift5_reflstr: 0x1e71
   __TEXT.__swift5_fieldmd: 0x2158

   __TEXT.__swift_as_ret: 0x44c
   __TEXT.__swift5_protos: 0x8c
   __TEXT.__swift5_mpenum: 0x20
-  __TEXT.__unwind_info: 0x5b48
+  __TEXT.__unwind_info: 0x5b60
   __TEXT.__eh_frame: 0xf498
-  __DATA_CONST.__auth_got: 0x16e8
-  __DATA_CONST.__got: 0xc00
-  __DATA_CONST.__auth_ptr: 0xe90
+  __DATA_CONST.__auth_got: 0x1728
+  __DATA_CONST.__got: 0xc10
+  __DATA_CONST.__auth_ptr: 0xea0
   __DATA_CONST.__const: 0x71d8
   __DATA_CONST.__cfstring: 0x20
   __DATA_CONST.__objc_classlist: 0xf0

   __DATA.__objc_const: 0x28a8
   __DATA.__objc_selrefs: 0xe80
   __DATA.__objc_data: 0x948
-  __DATA.__data: 0x5698
+  __DATA.__data: 0x56b8
   __DATA.__common: 0xed8
   __DATA.__bss: 0x6ff0
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 7542
-  Symbols:   1437
-  CStrings:  1420
+  Functions: 7549
+  Symbols:   1449
+  CStrings:  1419
 
Symbols:
+ _$s12RegexBuilder011AlternationB0V15buildExpressionyxx17_StringProcessing0A9ComponentRzlFZ
+ _$s12RegexBuilder011AlternationB0V17buildPartialBlock5firstAA8ChoiceOfVy0A6OutputQzGx_t17_StringProcessing0A9ComponentRzlFZ
+ _$s12RegexBuilder6RepeatVMn
+ _$s12RegexBuilder6RepeatVyACyxG17_StringProcessing0A0VyxGcfC
+ _$s12RegexBuilder6RepeatVyxG17_StringProcessing0A9ComponentAAMc
+ _$s12RegexBuilder8ChoiceOfVMn
+ _$s12RegexBuilder8ChoiceOfVyACyxG17_StringProcessing0A0VyxGcfC
+ _$s12RegexBuilder8ChoiceOfVyACyxGADyXEcfC
+ _$s12RegexBuilder8ChoiceOfVyxG17_StringProcessing0A9ComponentAAMc
+ _$s17_StringProcessing13_RegexFactoryV21accumulateAlternationyAA0C0VyxGq__q0_tAA0C9ComponentR_AaHR0_r1_lF
+ _$s17_StringProcessing13_RegexFactoryV9repeatingyAA0C0VyxGSnySiG_AA0C18RepetitionBehaviorVSgq_tAA0C9ComponentR_r0_lF
+ _$s17_StringProcessing5RegexV11ignoresCaseyACyxGSbF
CStrings:
+ "LinkProgrammaticInterface-300.3.3.1"
- "/(\\\\|\\/|\\.{2,}|^System$)/"
- "LinkProgrammaticInterface-300.3.2"
```
