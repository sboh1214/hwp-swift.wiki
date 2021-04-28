# HwpIdMappings

아이디 매핑 헤더

``` swift
public struct HwpIdMappings 
```

Tag ID : HWPTAG\_ID\_MAPPINGS

## Inheritance

[`HwpFromRecordWithVersion`](./HwpFromRecordWithVersion)

## Properties

### `memoShapeCount`

메모 모양 (5.0.2.1 이상)

``` swift
public var memoShapeCount: Int32?
```

### `changeTraceCount`

변경추적 (5.0.3.2 이상)

``` swift
public var changeTraceCount: Int32?
```

### `changeTraceUserCount`

변경추적 사용자 (5.0.3.2 이상)

``` swift
public var changeTraceUserCount: Int32?
```

### `binDataArray`

바이너리 데이터

``` swift
public var binDataArray: [HwpBinData]
```

### `faceNameKoreanArray`

한글 글꼴

``` swift
public var faceNameKoreanArray: [HwpFaceName]
```

### `faceNameEnglishArray`

영어 글꼴

``` swift
public var faceNameEnglishArray: [HwpFaceName]
```

### `faceNameChineseArray`

한자 글꼴

``` swift
public var faceNameChineseArray: [HwpFaceName]
```

### `faceNameJapaneseArray`

일어 글꼴

``` swift
public var faceNameJapaneseArray: [HwpFaceName]
```

### `faceNameEtcArray`

기타 글꼴

``` swift
public var faceNameEtcArray: [HwpFaceName]
```

### `faceNameSymbolArray`

기호 글꼴

``` swift
public var faceNameSymbolArray: [HwpFaceName]
```

### `faceNameUserArray`

사용자 글꼴

``` swift
public var faceNameUserArray: [HwpFaceName]
```

### `borderFillArray`

테두리/배경

``` swift
public var borderFillArray: [HwpBorderFill]
```

### `charShapeArray`

글자 모양

``` swift
public var charShapeArray: [HwpCharShape]
```

### `tabDefArray`

탭 정의

``` swift
public var tabDefArray: [HwpTabDef]
```

### `numberingArray`

문단 번호

``` swift
public var numberingArray: [HwpNumbering]
```

### `bulletArray`

글머리표

``` swift
public var bulletArray: [HwpBullet]
```

### `paraShapeArray`

문단 모양

``` swift
public var paraShapeArray: [HwpParaShape]
```

### `styleArray`

스타일

``` swift
public var styleArray: [HwpStyle]
```

### `forbiddenCharArray`

금칙처리문자

``` swift
public var forbiddenCharArray: [HwpForbiddenChar]
```

NOTE : 문서화되어있지 않음
