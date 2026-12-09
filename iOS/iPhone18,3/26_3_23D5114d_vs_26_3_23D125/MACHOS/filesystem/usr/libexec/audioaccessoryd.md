## audioaccessoryd

> `/usr/libexec/audioaccessoryd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 33.1.0.0.0
-  __TEXT.__text: 0x1fcf38
+  __TEXT.__text: 0x1fd5f4
   __TEXT.__auth_stubs: 0x2b00
-  __TEXT.__objc_stubs: 0x18420
+  __TEXT.__objc_stubs: 0x18440
   __TEXT.__objc_methlist: 0xbc44
   __TEXT.__const: 0x3f60
   __TEXT.__gcc_except_tab: 0x4dc8
-  __TEXT.__cstring: 0x43843
+  __TEXT.__cstring: 0x43a13
   __TEXT.__objc_classname: 0xa27
   __TEXT.__objc_methname: 0x245ba
   __TEXT.__objc_methtype: 0x333a

   __TEXT.__swift5_capture: 0x1960
   __TEXT.__swift5_protos: 0x14
   __TEXT.__swift5_mpenum: 0x14
-  __TEXT.__unwind_info: 0x57e0
+  __TEXT.__unwind_info: 0x57f0
   __TEXT.__eh_frame: 0x20a8
   __DATA_CONST.__auth_got: 0x1590
   __DATA_CONST.__got: 0xca8
   __DATA_CONST.__auth_ptr: 0x570
-  __DATA_CONST.__const: 0xab68
-  __DATA_CONST.__cfstring: 0x9c20
+  __DATA_CONST.__const: 0xab90
+  __DATA_CONST.__cfstring: 0x9ce0
   __DATA_CONST.__objc_classlist: 0x2f0
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x140

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 9347
+  Functions: 9354
   Symbols:   1242
-  CStrings:  13255
+  CStrings:  13269
 
CStrings:
+ "-[BTServicesDaemon _audioQualityShowBanner:title:deviceAddressString:messageKey:messageArgs:timeoutSeconds:]_block_invoke"
+ "-[BTServicesDaemon openRadarforAudioQuality]"
+ "1551854"
+ "815886"
+ "Bluetooth Audio Quality Feedback"
+ "CoreBluetooth - HFP Audio | iOS"
+ "Keywords"
+ "Performance"
+ "audioQuality - File Radar"
+ "audioQuality banner timeout"
+ "audioQuality user click, openradar"
+ "audioQuality user dismiss"
+ "audioQuality: banner action: %s, %{error}"
+ "audioQuality: banner error for device %@"
```
