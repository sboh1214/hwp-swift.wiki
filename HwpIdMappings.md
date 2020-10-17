# HwpIdMappings

아이디 매핑 헤더

``` swift
public struct HwpIdMappings
```

Tag ID : HWPTAG\_ID\_MAPPINGS

## Properties

### `binaryDataCount`

바이너리 데이터

``` swift
let binaryDataCount: Int32
```

### `faceNameKoreanCount`

한글 글꼴

``` swift
let faceNameKoreanCount: Int32
```

### `faceNameEnglishCount`

영어 글꼴

``` swift
let faceNameEnglishCount: Int32
```

### `faceNameChineseCount`

한자 글꼴

``` swift
let faceNameChineseCount: Int32
```

### `faceNameJapaneseCount`

일어 글꼴

``` swift
let faceNameJapaneseCount: Int32
```

### `faceNameEtcCount`

기타 글꼴

``` swift
let faceNameEtcCount: Int32
```

### `faceNameSymbolCount`

기호 글꼴

``` swift
let faceNameSymbolCount: Int32
```

### `faceNameUserCount`

사용자 글꼴

``` swift
let faceNameUserCount: Int32
```

### `borderFillCount`

테두리/배경

``` swift
let borderFillCount: Int32
```

### `charShapeCount`

글자 모양

``` swift
let charShapeCount: Int32
```

### `tabDefCount`

탭 정의

``` swift
let tabDefCount: Int32
```

### `numberingCount`

문단 번호

``` swift
let numberingCount: Int32
```

### `bulletCount`

글머리표

``` swift
let bulletCount: Int32
```

### `paraShapeCount`

문단 모양

``` swift
let paraShapeCount: Int32
```

### `styleCount`

스타일

``` swift
let styleCount: Int32
```

### `memoShapeCount`

메모 모양 (5.0.2.1 이상)

``` swift
var memoShapeCount: Int32?
```

### `changeTraceCount`

변경추적 (5.0.3.2 이상)

``` swift
var changeTraceCount: Int32?
```

### `changeTraceUserCount`

변경추적 사용자 (5.0.3.2 이상)

``` swift
var changeTraceUserCount: Int32?
```

### `binDataArray`

``` swift
var binDataArray: [HwpBinData]
```

### `faceNameKoreanArray`

``` swift
var faceNameKoreanArray: [HwpFaceName]
```

### `faceNameEnglishArray`

``` swift
var faceNameEnglishArray: [HwpFaceName]
```

### `faceNameChineseArray`

``` swift
var faceNameChineseArray: [HwpFaceName]
```

### `faceNameJapaneseArray`

``` swift
var faceNameJapaneseArray: [HwpFaceName]
```

### `faceNameEtcArray`

``` swift
var faceNameEtcArray: [HwpFaceName]
```

### `faceNameSymbolArray`

``` swift
var faceNameSymbolArray: [HwpFaceName]
```

### `faceNameUserArray`

``` swift
var faceNameUserArray: [HwpFaceName]
```

### `borderFillArray`

``` swift
var borderFillArray: [HwpBorderFill]
```

### `charShapeArray`

``` swift
var charShapeArray: [HwpCharShape]
```

### `tabDefArray`

``` swift
var tabDefArray: [HwpTabDef]
```

### `numberingArray`

``` swift
var numberingArray: [HwpNumbering]
```

### `bulletArray`

``` swift
var bulletArray: [HwpBullet]
```

### `paraShapeArray`

``` swift
var paraShapeArray: [HwpParaShape]
```

### `styleArray`

``` swift
var styleArray: [HwpStyle]
```

### `forbiddenCharArray`

금칙처리문자

``` swift
var forbiddenCharArray: [HwpForbiddenChar]
```

NOTE : 문서화되어있지 않음
