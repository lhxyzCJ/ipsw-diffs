## adc-silenus-v57.im4p

> `Firmware/isp_bni/adc-silenus-v57.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__eh_frame`
- `__DATA.__const`
- `__DATA.__data`
- `__DATA.__data_copy`
- `__DATA._rtk_mtab`
- `__DATA.__mod_init_func`

```diff

-  __TEXT.__text: 0xae39ec
-  __TEXT.__const: 0x8b330c
-  __TEXT.__cstring: 0xa02b4
+  __TEXT.__text: 0xae4320
+  __TEXT.__const: 0x8b3398
+  __TEXT.__cstring: 0xa04f0
   __TEXT.__constructor: 0x0
   __TEXT.__init_offsets: 0x0
   __TEXT.__eh_frame: 0x1bc

   __DATA.__mod_init_func: 0x8
   __DATA._rtk_threads: 0x0
   __DATA.__zerofill: 0x646af8
-  Functions: 9555
+  Functions: 9559
   Symbols:   0
-  CStrings:  17409
+  CStrings:  17417
 
CStrings:
+ "%s %s GMC inject 0x%08x ignored: no Pearl calibration on this device"
+ "19:51:03"
+ "CRT: CPCECalibManagerIR.cpp:%d [DSI] GMC inject: calibration restored\n"
+ "CRT: CPCECalibManagerIR.cpp:%d [DSI] GMC inject: projector rot%c %+d urad\n"
+ "Ch[%lu]: VIO INPUTDUMP section [offset %u size %u] exceeds cvdBufOut size %lu; dropping frame"
+ "Ch[%lu]: blobOutSize %u exceeds max %u, rejecting"
+ "Ch[%lu]: reserveOutSize %u / inputDumpSize %u exceeds max %u, rejecting"
+ "[DSI] GMC inject 0x%08x: unknown field %u, ignored"
+ "[DSI] GMC inject: distortion-center injection needs GMC-DC, not in this firmware, ignored"
- "21:50:44"
```
