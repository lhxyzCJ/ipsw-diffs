## com.apple.driver.AppleM2ScalerCSCDriver

> `com.apple.driver.AppleM2ScalerCSCDriver`

```diff

-200.75.0.0.0
+200.80.0.0.0
   __TEXT.__const: 0xc31d0
-  __TEXT.__cstring: 0x2595b
-  __TEXT_EXEC.__text: 0x142870
+  __TEXT.__cstring: 0x259f3
+  __TEXT_EXEC.__text: 0x142cc8
   __TEXT_EXEC.__auth_stubs: 0xbf0
   __DATA.__data: 0x22388
   __DATA.__common: 0x2738
   __DATA.__bss: 0x2134
   __DATA_CONST.__mod_init_func: 0x698
   __DATA_CONST.__mod_term_func: 0x670
-  __DATA_CONST.__const: 0x2ad60
+  __DATA_CONST.__const: 0x2ae30
   __DATA_CONST.__kalloc_type: 0x4e80
   __DATA_CONST.__kalloc_var: 0x13b0
   __DATA_CONST.__auth_got: 0x5f8
   __DATA_CONST.__got: 0xb8
   __DATA_CONST.__auth_ptr: 0x88
-  Functions: 10311
+  Functions: 10338
   Symbols:   0
-  CStrings:  3739
+  CStrings:  3742
 
Functions:
+ sub_fffffe0009190e88
+ sub_fffffe0009195990
+ sub_fffffe0009197028
+ sub_fffffe00091a7768
+ sub_fffffe00091bc710
~ __ZN23AppleM2ScalerCSCHalMSR824validateAddressingFormatEP18M2ScalerCSCRequest : 2124 -> 2668
+ sub_fffffe00091becec
+ sub_fffffe00091c22a8
+ sub_fffffe00091cc060
+ sub_fffffe00091d6694
+ sub_fffffe00091e3ea8
+ sub_fffffe00091e6718
+ sub_fffffe00091f3cd4
+ sub_fffffe00091fa4f0
+ sub_fffffe00091ff168
~ __ZNK19AppleM2ScalerCSCHal18validateDimensionsE19DestinationOrSourceP18M2ScalerCSCRequest : 936 -> 1124
+ sub_fffffe00092074e8
+ sub_fffffe000920a108
+ sub_fffffe000920fd94
+ sub_fffffe000923c01c
+ sub_fffffe00092430f4
+ sub_fffffe0009249b24
+ sub_fffffe0009264408
+ sub_fffffe0009274e68
+ sub_fffffe000927bc18
+ sub_fffffe00092895cc
+ sub_fffffe0009292380
+ sub_fffffe0009292bb4
+ __ZN23AppleM2ScalerCSCHalMSR824validateAddressingFormatEP18M2ScalerCSCRequest.cold.1
CStrings:
+ "%s %s DMA stride %llu exceeds %u\n"
+ "%s pitch exceeds the %u byte DMA stride register: luma=%u chroma=%u alpha=%u\n"
+ "Pix Format %s not supported for tiling\n"
```
