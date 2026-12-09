## libcryptex.dylib

> `/usr/lib/libcryptex.dylib`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

-589.80.10.0.0
-  __TEXT.__text: 0x25c00
+589.82.1.0.0
+  __TEXT.__text: 0x25d34
   __TEXT.__auth_stubs: 0x13d0
   __TEXT.__objc_methlist: 0x490
   __TEXT.__const: 0x7c0
   __TEXT.__gcc_except_tab: 0xf8c
   __TEXT.__cstring: 0x1cde
-  __TEXT.__oslogstring: 0x3ffa
-  __TEXT.__unwind_info: 0x5c0
+  __TEXT.__oslogstring: 0x402c
+  __TEXT.__unwind_info: 0x5c8
   __TEXT.__objc_classname: 0x140
   __TEXT.__objc_methname: 0x9e0
   __TEXT.__objc_methtype: 0x360

   - /usr/lib/libcryptex_interface.dylib
   - /usr/lib/libimage4.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 489
-  Symbols:   1067
-  CStrings:  839
+  Functions: 490
+  Symbols:   1068
+  CStrings:  841
 
Symbols:
+ _cryptex_attr_set_jetsam_properties_variant
Functions:
~ __cryptex_install_core : 1548 -> 1544
~ _cryptex_install2 : 3888 -> 3892
~ __cryptex_attr_dealloc : 68 -> 76
+ _cryptex_attr_set_jetsam_properties_variant
~ _cryptex_attr_set_tss_url.cold.1 : 176 -> 164
CStrings:
+ "%{public}s: setting jetsam properties variant: %s"
+ "(null)"
+ "589.82.1"
+ "@(#)VERSION:Darwin Cryptex Interface Version 2.0.0: Wed Jan 21 22:40:50 PST 2026; root:libcryptex-589.82.1~2/libcryptex/RELEASE_ARM64E"
+ "Darwin Cryptex Interface Version 2.0.0: Wed Jan 21 22:40:50 PST 2026; root:libcryptex-589.82.1~2/libcryptex/RELEASE_ARM64E"
- "589.80.10"
- "@(#)VERSION:Darwin Cryptex Interface Version 2.0.0: Wed Jan 14 07:08:43 PST 2026; root:libcryptex-589.80.10~204/libcryptex/RELEASE_ARM64E"
- "Darwin Cryptex Interface Version 2.0.0: Wed Jan 14 07:08:43 PST 2026; root:libcryptex-589.80.10~204/libcryptex/RELEASE_ARM64E"
```
