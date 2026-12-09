## ChronoUIServices

> `/System/Library/PrivateFrameworks/ChronoUIServices.framework/ChronoUIServices`

```diff

-664.3.5.0.0
-  __TEXT.__text: 0x96460
-  __TEXT.__auth_stubs: 0x2d60
+664.3.5.100.0
+  __TEXT.__text: 0x96558
+  __TEXT.__auth_stubs: 0x2d50
   __TEXT.__objc_methlist: 0x30ac
   __TEXT.__const: 0x43e8
   __TEXT.__gcc_except_tab: 0x407c
   __TEXT.__cstring: 0x371e
-  __TEXT.__oslogstring: 0x2c95
+  __TEXT.__oslogstring: 0x2cc5
   __TEXT.__dlopen_cstrs: 0x68
   __TEXT.__constg_swiftt: 0x25c4
   __TEXT.__swift5_typeref: 0x33b6

   __TEXT.__unwind_info: 0x3300
   __TEXT.__eh_frame: 0x1c18
   __TEXT.__objc_classname: 0x827
-  __TEXT.__objc_methname: 0x71a6
+  __TEXT.__objc_methname: 0x71c6
   __TEXT.__objc_methtype: 0xf19
   __TEXT.__objc_stubs: 0x4840
   __DATA_CONST.__got: 0xc10

   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x120
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x16c0
+  __AUTH_CONST.__auth_got: 0x16b8
   __AUTH_CONST.__const: 0x25f8
   __AUTH_CONST.__cfstring: 0x19a0
   __AUTH_CONST.__objc_const: 0x9490

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3728
+  Functions: 3730
   Symbols:   3508
-  CStrings:  2012
+  CStrings:  2013
 
Symbols:
+ _OUTLINED_FUNCTION_10
+ _objc_msgSend$initWithContentsOfURL:options:error:
- _CGImageSourceCreateWithFile
- _objc_msgSend$path
Functions:
~ -[CHUISWidgetHostViewController _snapshotImageFromURL:] : 560 -> 672
~ _OUTLINED_FUNCTION_7 : 24 -> 16
~ _OUTLINED_FUNCTION_8 : 28 -> 24
~ _OUTLINED_FUNCTION_9 : 12 -> 28
+ -[CHUISWatchComplicationsWidgetSceneSpecification uiSceneMinimumClass]
+ -[CHUISWidgetHostViewController _snapshotImageFromURL:].cold.1
~ -[CHUISWidgetHostViewController _scheduleEvaluationOfDetachedSceneTimerForReason:].cold.1 : 128 -> 120
~ ___82-[CHUISWidgetHostViewController _scheduleEvaluationOfDetachedSceneTimerForReason:]_block_invoke.cold.1 : 128 -> 120
CStrings:
+ "[%p-%{public}@] Failed to create image NSData: %@"
+ "initWithContentsOfURL:options:error:"
- "path"
```
