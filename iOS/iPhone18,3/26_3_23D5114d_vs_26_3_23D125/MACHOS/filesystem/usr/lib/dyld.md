## dyld

> `/usr/lib/dyld`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

-1340.0.0.0.0
+1340.1.0.0.0
   __TEXT.__text: 0x8b740
   __TEXT.__const: 0x23e0
-  __TEXT.__cstring: 0xfe42
+  __TEXT.__cstring: 0xfe44
   __TEXT.__unwind_info: 0x4f8
   __DATA_CONST.__auth_ptr: 0x90
   __DATA_CONST.__const: 0x6e80
CStrings:
+ "1340.1"
+ "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Mon Jan 26 20:47:15 PST 2026; root:libignition-58~35450/libignition_core/RELEASE_ARM64E"
+ "Darwin Ignition Sequence Version 1.0.0: Mon Jan 26 20:47:15 PST 2026; root:libignition-58~35450/libignition_core/RELEASE_ARM64E"
- "1340"
- "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Thu Jan 22 20:34:02 PST 2026; root:libignition-58~35304/libignition_core/RELEASE_ARM64E"
- "Darwin Ignition Sequence Version 1.0.0: Thu Jan 22 20:34:02 PST 2026; root:libignition-58~35304/libignition_core/RELEASE_ARM64E"
```
