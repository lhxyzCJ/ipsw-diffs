## dyld

> `/System/ExclaveKit/usr/lib/dyld`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

-1340.0.0.0.0
+1340.1.0.0.0
   __TEXT.__text: 0x539b8
   __TEXT.__const: 0x1bb39
-  __TEXT.__cstring: 0xcfc2
+  __TEXT.__cstring: 0xcfc4
   __TEXT.__unwind_info: 0x7e0
   __DATA_CONST.__auth_ptr: 0x48
   __DATA_CONST.__const: 0x4718
CStrings:
+ "1340.1"
- "1340"
```
