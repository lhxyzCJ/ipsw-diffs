## libquic.dylib

> `/usr/lib/libquic.dylib`

```diff

-5569.80.53.0.2
-  __TEXT.__text: 0xcfbe4
+5569.82.5.0.0
+  __TEXT.__text: 0xd02f0
   __TEXT.__auth_stubs: 0x1ac0
   __TEXT.__objc_methlist: 0x244
-  __TEXT.__const: 0x3ad
+  __TEXT.__const: 0x3bd
   __TEXT.__cstring: 0x8fb2
-  __TEXT.__oslogstring: 0x11881
+  __TEXT.__oslogstring: 0x119bc
   __TEXT.__unwind_info: 0xe20
   __TEXT.__objc_classname: 0xa
   __TEXT.__objc_methname: 0x7e6

   - /usr/lib/libobjc.A.dylib
   Functions: 1150
   Symbols:   1694
-  CStrings:  2767
+  CStrings:  2769
 
Functions:
~ _quic_recovery_inner_state : 488 -> 1332
~ _quic_recovery_find_sent_packet : 964 -> 1924
CStrings:
+ "%{public}s %{public}s [%{public}s-%{public}s] outstanding packet queue corruptionpn=%llu, pn_space=%hhu, conn_state=%hhu, is_server=%d, path_state=%d, path=%p, inner_state_largest_sent_pn=%llu, inner_state_largest_acked_pn=%llu"
+ "%{public}s %{public}s [%{public}s-%{public}s] using path inner state without multipath"
```
