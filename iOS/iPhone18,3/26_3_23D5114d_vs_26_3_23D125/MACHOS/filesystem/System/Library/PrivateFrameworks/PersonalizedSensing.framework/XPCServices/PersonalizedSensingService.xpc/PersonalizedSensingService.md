## PersonalizedSensingService

> `/System/Library/PrivateFrameworks/PersonalizedSensing.framework/XPCServices/PersonalizedSensingService.xpc/PersonalizedSensingService`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_floatobj`
- `__DATA_CONST.__objc_doubleobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 306.0.5.0.0
-  __TEXT.__text: 0x733dc
+  __TEXT.__text: 0x727d4
   __TEXT.__auth_stubs: 0x8c0
-  __TEXT.__objc_stubs: 0xb640
+  __TEXT.__objc_stubs: 0xb600
   __TEXT.__objc_methlist: 0x72ac
   __TEXT.__objc_classname: 0x849
   __TEXT.__objc_methtype: 0x1116
-  __TEXT.__cstring: 0xbff2
-  __TEXT.__objc_methname: 0x12f4c
+  __TEXT.__cstring: 0xbaad
+  __TEXT.__objc_methname: 0x12f3f
   __TEXT.__const: 0x510
   __TEXT.__gcc_except_tab: 0xe80
   __TEXT.__oslogstring: 0x76be
   __TEXT.__ustring: 0x10c
-  __TEXT.__unwind_info: 0x12d0
+  __TEXT.__unwind_info: 0x12c0
   __DATA_CONST.__auth_got: 0x478
-  __DATA_CONST.__got: 0x538
+  __DATA_CONST.__got: 0x530
   __DATA_CONST.__auth_ptr: 0x10
   __DATA_CONST.__const: 0x32f0
-  __DATA_CONST.__cfstring: 0xfb80
+  __DATA_CONST.__cfstring: 0xf860
   __DATA_CONST.__objc_classlist: 0x2f0
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x30

   __DATA_CONST.__objc_floatobj: 0x1c0
   __DATA_CONST.__objc_doubleobj: 0x10
   __DATA.__objc_const: 0xc1f8
-  __DATA.__objc_selrefs: 0x3b50
+  __DATA.__objc_selrefs: 0x3b40
   __DATA.__objc_ivar: 0x9a8
   __DATA.__objc_data: 0x1d60
   __DATA.__data: 0x4e0

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libperfcheck.dylib
   Functions: 2651
-  Symbols:   7082
-  CStrings:  5423
+  Symbols:   7079
+  CStrings:  5425
 
Symbols:
+ -[MOEventBundleRankingInput peopleCountMaxNormalized]
+ -[MOEventBundleRankingInput peopleCountWeightedAverageNormalized]
+ -[MOEventBundleRankingInput peopleCountWeightedSumNormalized]
+ -[MOEventBundleRankingInput setPeopleCountMaxNormalized:]
+ -[MOEventBundleRankingInput setPeopleCountWeightedAverageNormalized:]
+ -[MOEventBundleRankingInput setPeopleCountWeightedSumNormalized:]
+ _OBJC_IVAR_$_MOEventBundleRankingInput._peopleCountMaxNormalized
+ _OBJC_IVAR_$_MOEventBundleRankingInput._peopleCountWeightedAverageNormalized
+ _OBJC_IVAR_$_MOEventBundleRankingInput._peopleCountWeightedSumNormalized
+ _objc_msgSend$peopleCountMaxNormalized
+ _objc_msgSend$peopleCountWeightedAverageNormalized
+ _objc_msgSend$peopleCountWeightedSumNormalized
+ _objc_msgSend$setPeopleCountMaxNormalized:
+ _objc_msgSend$setPeopleCountWeightedAverageNormalized:
+ _objc_msgSend$setPeopleCountWeightedSumNormalized:
- -[MOEventBundleRankingInput pCountMaxNormalized]
- -[MOEventBundleRankingInput pCountWeightedAverageNormalized]
- -[MOEventBundleRankingInput pCountWeightedSumNormalized]
- -[MOEventBundleRankingInput setPCountMaxNormalized:]
- -[MOEventBundleRankingInput setPCountWeightedAverageNormalized:]
- -[MOEventBundleRankingInput setPCountWeightedSumNormalized:]
- _OBJC_CLASS_$_NSAssertionHandler
- _OBJC_IVAR_$_MOEventBundleRankingInput._pCountMaxNormalized
- _OBJC_IVAR_$_MOEventBundleRankingInput._pCountWeightedAverageNormalized
- _OBJC_IVAR_$_MOEventBundleRankingInput._pCountWeightedSumNormalized
- _objc_msgSend$currentHandler
- _objc_msgSend$handleFailureInMethod:object:file:lineNumber:description:
- _objc_msgSend$pCountMaxNormalized
- _objc_msgSend$pCountWeightedAverageNormalized
- _objc_msgSend$pCountWeightedSumNormalized
- _objc_msgSend$setPCountMaxNormalized:
- _objc_msgSend$setPCountWeightedAverageNormalized:
- _objc_msgSend$setPCountWeightedSumNormalized:
Functions:
~ -[MODefaultsManager objectForKey:] : 332 -> 248
~ -[MODefaultsManager objectForKeyWithoutLog:] : 260 -> 164
~ -[MODefaultsManager deleteObjectForKey:] : 356 -> 280
~ -[MODefaultsManager setObject:forKey:] : 392 -> 308
~ -[MODefaultsManager setObjectWithoutLog:forKey:] : 216 -> 100
~ -[MOEventBundleLabelFormat initWithFormat:capitalizationType:] : 268 -> 200
~ +[MODictionaryEncoder encodeDictionary:] : 408 -> 320
~ +[MODictionaryEncoder decodeToDictionary:] : 408 -> 320
~ -[MOResource initWithIdentifier:] : 248 -> 172
~ +[MOPlatformInfo isSeedBuild] : 8 -> 112
~ -[MOEvent initWithEventIdentifier:startDate:endDate:creationDate:provider:category:] : 716 -> 480
~ -[MOEvent formatAddressWithFormatOption:] : 212 -> 116
~ -[MOEvent formatLocalityWithFormatOption:] : 212 -> 116
~ -[MOEvent formatAdministrativeAreaWithFormatOption:] : 212 -> 116
~ -[MOEvent formatCountryWithFormatOption:] : 212 -> 116
~ -[MOAction initWithIdentifier:] : 240 -> 156
~ -[MOEventBundleLabelTemplate initWithConditionStrings:labels:context:] : 336 -> 276
~ -[MOEventBundleLabelTemplate initWithConditions:labels:context:] : 520 -> 460
~ -[MOEventBundleLabelTemplate initWithConditions:formats:context:] : 324 -> 264
~ -[MOEventBundle initWithBundleIdentifier:suggestionID:startDate:endDate:creationDate:] : 816 -> 524
~ -[MOEventBundle dateInterval] : 548 -> 452
~ +[MOEventBundleLabelLocalizer _Moments_LocalizedStringForKey:withTable:] : 712 -> 648
~ +[MOEventBundleLabelLocalizer _Moments_LocalizedStringWithFormat:arguments:] : 952 -> 884
~ -[MOTime initWithIdentifier:] : 256 -> 172
~ -[MOPlace initWithIdentifier:] : 268 -> 192
~ -[MOEventBundleRanking initWithUniverse:] : 232 -> 164
~ -[MOEventBundleRanking initWithConfigurationManager:] : 16560 -> 16500
~ -[MOEventBundleRanking _calculateRankingScore:withMinRecommendedBundleCountRequirement:] : 30916 -> 30788
~ -[MOEventBundleRanking _mergeScoresToBundles:usingScore:] : 1752 -> 1648
~ -[MOEventBundleRanking _submitEventBundleRankingAnalytics:withRankingInput:andSubmissionDate:] : 9000 -> 8872
~ -[MOEventBundleRanking updateTripMetaDataForRank:] : 1200 -> 1036
~ -[MOStringArrayTransformer transformedValue:] : 380 -> 284
~ -[MOStringArrayTransformer reverseTransformedValue:] : 352 -> 256
CStrings:
+ "PlatformInfoOverrideIsSeedBuild"
+ "Tf,N,V_peopleCountMaxNormalized"
+ "Tf,N,V_peopleCountWeightedAverageNormalized"
+ "Tf,N,V_peopleCountWeightedSumNormalized"
+ "_peopleCountMaxNormalized"
+ "_peopleCountWeightedAverageNormalized"
+ "_peopleCountWeightedSumNormalized"
+ "peopleCountMaxNormalized"
+ "peopleCountWeightedAverageNormalized"
+ "peopleCountWeightedSumNormalized"
+ "setPeopleCountMaxNormalized:"
+ "setPeopleCountWeightedAverageNormalized:"
+ "setPeopleCountWeightedSumNormalized:"
- "Tf,N,V_pCountMaxNormalized"
- "Tf,N,V_pCountWeightedAverageNormalized"
- "Tf,N,V_pCountWeightedSumNormalized"
- "_pCountMaxNormalized"
- "_pCountWeightedAverageNormalized"
- "_pCountWeightedSumNormalized"
- "currentHandler"
- "handleFailureInMethod:object:file:lineNumber:description:"
- "setPCountMaxNormalized:"
- "setPCountWeightedAverageNormalized:"
- "setPCountWeightedSumNormalized:"
```
