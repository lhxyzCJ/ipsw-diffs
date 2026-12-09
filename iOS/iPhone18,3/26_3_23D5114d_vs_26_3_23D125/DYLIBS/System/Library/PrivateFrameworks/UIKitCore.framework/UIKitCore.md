## UIKitCore

> `/System/Library/PrivateFrameworks/UIKitCore.framework/UIKitCore`

```diff

-9126.3.6.1.902
-  __TEXT.__text: 0x1a84510
-  __TEXT.__auth_stubs: 0xda50
+9126.3.6.1.104
+  __TEXT.__text: 0x1a82db8
+  __TEXT.__auth_stubs: 0xda40
   __TEXT.__delay_helper: 0x1bc
   __TEXT.__init_offsets: 0x4
   __TEXT.__objc_methlist: 0x194078
   __TEXT.__const: 0x407a8
   __TEXT.__dlopen_cstrs: 0x48ff
-  __TEXT.__cstring: 0x10be23
+  __TEXT.__cstring: 0x10bde6
   __TEXT.__swift5_typeref: 0x13c9c
   __TEXT.__swift5_capture: 0xdde4
   __TEXT.__swift5_reflstr: 0x13537

   __TEXT.__swift5_protos: 0x1fc
   __TEXT.__swift5_proto: 0x1e80
   __TEXT.__swift5_types: 0x1760
-  __TEXT.__oslogstring: 0x4c2a3
+  __TEXT.__oslogstring: 0x4c202
   __TEXT.__swift_as_entry: 0x188
   __TEXT.__swift_as_ret: 0x12c
   __TEXT.__swift5_mpenum: 0x21c
   __TEXT.__swift5_types2: 0x4
-  __TEXT.__gcc_except_tab: 0x2779c
+  __TEXT.__gcc_except_tab: 0x27770
   __TEXT.__ustring: 0x2786
-  __TEXT.__unwind_info: 0x6a610
+  __TEXT.__unwind_info: 0x6a600
   __TEXT.__eh_frame: 0x7590
   __TEXT.__objc_classname: 0x35ef7
-  __TEXT.__objc_methname: 0x30dad2
+  __TEXT.__objc_methname: 0x30dae3
   __TEXT.__objc_methtype: 0x755bb
-  __TEXT.__objc_stubs: 0x1db620
-  __DATA_CONST.__got: 0x7928
-  __DATA_CONST.__const: 0x3c618
+  __TEXT.__objc_stubs: 0x1db660
+  __DATA_CONST.__got: 0x7930
+  __DATA_CONST.__const: 0x3c640
   __DATA_CONST.__objc_classlist: 0xae20
   __DATA_CONST.__objc_catlist: 0x328
   __DATA_CONST.__objc_protolist: 0x31b8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x92540
+  __DATA_CONST.__objc_selrefs: 0x92548
   __DATA_CONST.__objc_protorefs: 0xc38
   __DATA_CONST.__objc_superrefs: 0x73e8
-  __DATA_CONST.__objc_arraydata: 0x4618
-  __AUTH_CONST.__auth_got: 0x6d40
-  __AUTH_CONST.__const: 0x5d798
-  __AUTH_CONST.__cfstring: 0xb07c0
+  __DATA_CONST.__objc_arraydata: 0x45f0
+  __AUTH_CONST.__auth_got: 0x6d38
+  __AUTH_CONST.__const: 0x5d7b8
+  __AUTH_CONST.__cfstring: 0xb0760
   __AUTH_CONST.__objc_const: 0x267648
-  __AUTH_CONST.__objc_arrayobj: 0x2f28
+  __AUTH_CONST.__objc_arrayobj: 0x2f10
   __AUTH_CONST.__objc_doubleobj: 0x1000
   __AUTH_CONST.__objc_intobj: 0x4fe0
   __AUTH_CONST.__objc_dictobj: 0xb40

   __DATA.__data: 0x2fbf0
   __DATA.__uikit_ip: 0x8b8
   __DATA.__uikit_ipl: 0x18
-  __DATA.__bss: 0x36388
+  __DATA.__bss: 0x36338
   __DATA.__common: 0x2970
   __DATA_DIRTY.__objc_ivar: 0x9684
   __DATA_DIRTY.__objc_data: 0x28ca8

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 173471
-  Symbols:   282809
-  CStrings:  155817
+  Functions: 173472
+  Symbols:   282796
+  CStrings:  155814
 
Symbols:
+ _OBJC_CLASS_$_FBSDeviceEmulationConfiguration
+ ___67-[_UIScreenComplexBoundingPathUtilities _loadBitmapForScreen:type:]_block_invoke
+ ____alwaysIgnoreHIDEdgeFlags_block_invoke
+ ___block_descriptor_56_e8_32s_e28_B24?0{_UIIntegralPoint=qq}8ls32l8
+ _activeKeyboard
+ _objc_msgSend$initWithSize:containsPoint:
+ _objc_msgSend$isEmulatedDevice
- __UIKBHTVerifyFrameworkDepth
- __verifyClient.didReport
- _acceptAutocorrection._UIKBHT_hit
- _activeKeyboardSceneDelegate._UIKBHT_hit
- _addSubview:._UIKBHT_hit
- _autocorrectionController._UIKBHT_hit
- _candidateController._UIKBHT_hit
- _candidateViewController._UIKBHT_hit
- _compatibilityViewController._UIKBHT_hit
- _hitTest:withEvent:.onceToken
- _inlineTextCompletionController._UIKBHT_hit
- _inputManager._UIKBHT_hit
- _predictionViewController._UIKBHT_hit
- _predictiveViewController._UIKBHT_hit
- _remoteKeyboardWindowForScreen:create:._UIKBHT_hit
- _remoteTextInputPartner._UIKBHT_hit
- _rootViewController._UIKBHT_hit
- _sharedInstance._UIKBHT_hit
- _thread_stack_pcs
- _window._UIKBHT_hit
Functions:
~ +[UIKeyboardImpl activeInstance] : 292 -> 12
~ +[_UIRemoteKeyboards sharedRemoteKeyboards] : 428 -> 192
~ -[_UIKeyboardStateManager autocorrectionController] : 292 -> 8
~ -[_UIKeyboardStateManager remoteTextInputPartner] : 424 -> 192
~ +[UIKeyboardSceneDelegate activeKeyboardSceneDelegate] : 324 -> 84
~ -[_UIKeyboardStateManager inlineTextCompletionController] : 292 -> 8
~ -[UIKeyboardImpl window] : 320 -> 76
~ +[UIKeyboard activeKeyboard] : 292 -> 12
~ -[UITextEffectsWindow rootViewController] : 320 -> 76
~ __commonInit : 304 -> 376
~ -[UIKeyboard window] : 320 -> 76
~ -[UIKeyboardImpl candidateController] : 300 -> 16
~ -[UIKeyboardImpl autocorrectionController] : 308 -> 16
~ +[UIKeyboardImpl sharedInstance] : 304 -> 8
~ +[_UIKeyboardArbiterClient automaticSharedArbiterClient] : 332 -> 84
~ -[UIKeyboardImpl inlineTextCompletionController] : 308 -> 16
~ -[UISystemInputAssistantViewController predictiveViewController] : 300 -> 16
~ -[_UIKeyboardStateManager inputManager] : 320 -> 80
~ -[UISystemInputAssistantViewController predictionViewController] : 416 -> 180
~ -[_UIKeyboardStateManager setSuggestions:] : 536 -> 304
~ -[UISystemInputAssistantViewController candidateViewController] : 360 -> 124
~ -[UISystemInputAssistantViewController compatibilityViewController] : 360 -> 124
~ +[UIKeyboardViewController _verifyClient] : 352 -> 4
~ -[_UISystemGestureWindow hitTest:withEvent:] : 220 -> 272
~ ___44-[_UISystemGestureWindow hitTest:withEvent:]_block_invoke : 4 -> 60
+ ____alwaysIgnoreHIDEdgeFlags_block_invoke
~ -[_UIScreenComplexBoundingPathUtilities _loadBitmapForScreen:type:] : 1272 -> 1688
+ ___67-[_UIScreenComplexBoundingPathUtilities _loadBitmapForScreen:type:]_block_invoke
~ -[UIInputSetContainerView addSubview:] : 324 -> 56
~ -[UIKeyboard acceptAutocorrection] : 372 -> 148
~ +[UIRemoteKeyboardWindow remoteKeyboardWindowForScreen:create:] : 684 -> 452
~ +[_UISmartReplyFeedbackManager showReportConcernUI] : 8 -> 80
~ -[UITrackingWindowView addSubview:] : 324 -> 56
- __UIKBHTVerifyFrameworkDepth
~ -[UITextEffectsWindow addSubview:] : 452 -> 228
~ +[_UITextServiceSession showServiceForType:withContext:] : 3528 -> 3576
CStrings:
+ "B24@?0{_UIIntegralPoint=qq}8"
+ "FeedbackFCSBehavior"
+ "isEmulatedDevice"
- "%{public}@ Called into an unapproved SPI."
- "Unknown UIKeyboardViewController client (bundleID=%@)"
- "Verify UIKeyboardViewController client (bundleID=%@, isKnown=%s)"
- "com.apple.ContactsUI.MonogramPosterExtension"
- "com.apple.QuickboardViewService"
- "keyboard_spi_caller_verification"
```
