## KeychainCircle

> `/System/Library/PrivateFrameworks/KeychainCircle.framework/KeychainCircle`

```diff

-61901.80.24.0.0
-  __TEXT.__text: 0x28bf8
+61901.80.25.0.0
+  __TEXT.__text: 0x28c84
   __TEXT.__auth_stubs: 0x1050
   __TEXT.__delay_helper: 0x1bc
   __TEXT.__objc_methlist: 0x1ddc
   __TEXT.__const: 0xd8
   __TEXT.__dlopen_cstrs: 0xae
-  __TEXT.__gcc_except_tab: 0x1634
-  __TEXT.__cstring: 0x3315
+  __TEXT.__gcc_except_tab: 0x1640
+  __TEXT.__cstring: 0x330e
   __TEXT.__oslogstring: 0x397e
   __TEXT.__ustring: 0x32
   __TEXT.__unwind_info: 0x810
   __TEXT.__objc_classname: 0x2e6
-  __TEXT.__objc_methname: 0x4235
+  __TEXT.__objc_methname: 0x4219
   __TEXT.__objc_methtype: 0xf65
   __TEXT.__objc_stubs: 0x3040
   __DATA_CONST.__got: 0x2f8

   - /usr/lib/libobjc.A.dylib
   Functions: 772
   Symbols:   2197
-  CStrings:  1650
+  CStrings:  1649
 
Symbols:
+ -[KCPairingChannelContext accountIsDBR]
+ -[KCPairingChannelContext setAccountIsDBR:]
+ _OBJC_IVAR_$_KCPairingChannelContext._accountIsDBR
+ ___getSecureBackupIsDBREnabledSymbolLoc_block_invoke
+ _getSecureBackupIsDBREnabledSymbolLoc
+ _getSecureBackupIsDBREnabledSymbolLoc.ptr
+ _objc_msgSend$accountIsDBR
+ _soft_SecureBackupIsDBREnabled
- -[KCPairingChannelContext accountIsGuitarfish]
- -[KCPairingChannelContext setAccountIsGuitarfish:]
- _OBJC_IVAR_$_KCPairingChannelContext._accountIsGuitarfish
- ___getSecureBackupIsGuitarfishEnabledSymbolLoc_block_invoke
- _getSecureBackupIsGuitarfishEnabledSymbolLoc
- _getSecureBackupIsGuitarfishEnabledSymbolLoc.ptr
- _objc_msgSend$accountIsGuitarfish
- _soft_SecureBackupIsGuitarfishEnabled
Functions:
~ -[KCPairingChannel acceptorFirstPacket:complete:] : 4176 -> 4244
~ -[KCPairingChannel initiatorSecondPacket:complete:] : 2172 -> 2244
CStrings:
+ "SecureBackupIsDBREnabled"
+ "TB,N,V_accountIsDBR"
+ "_accountIsDBR"
+ "setAccountIsDBR:"
- "SecureBackupIsGuitarfishEnabled"
- "TB,N,V_accountIsGuitarfish"
- "_accountIsGuitarfish"
- "accountIsGuitarfish"
- "setAccountIsGuitarfish:"
```
