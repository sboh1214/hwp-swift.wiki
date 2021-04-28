# HwpCharShape

글자 모양

``` swift
public struct HwpCharShape 
```

Tag ID : HWPTAG\_CHAR\_SHAPE

## Inheritance

[`HwpFromDataWithVersion`](./HwpFromDataWithVersion)

## Properties

### `faceId`

언어별 글꼴 ID(FaceID) 참조 값

``` swift
public let faceId: [WORD]
```

### `faceScaleX`

언어별 장평, 50%~200%(

``` swift
public let faceScaleX: [UInt8]
```

### `faceSpacing`

언어별 자간, -50%~50%

``` swift
public let faceSpacing: [Int8]
```

### `faceRelativeSize`

언어별 상대 크기, 10%~250%

``` swift
public let faceRelativeSize: [UInt8]
```

### `faceLocation`

언어별 글자 위치, -100%~100%

``` swift
public let faceLocation: [Int8]
```

### `baseSize`

기준 크기, 0pt~4096pt

``` swift
public let baseSize: Int32
```

### `property`

속성

``` swift
public let property: HwpCharShapeProperty
```

### `shadowIntervalX`

그림자 간격 X, -100%~100%

``` swift
public let shadowIntervalX: Int8
```

### `shadowIntervalY`

그림자 간격 Y, -100%~100%

``` swift
public let shadowIntervalY: Int8
```

### `faceColor`

글자 색

``` swift
public let faceColor: HwpColor
```

### `underlineColor`

밑줄 색

``` swift
public let underlineColor: HwpColor
```

### `shadeColor`

음영 색

``` swift
public let shadeColor: HwpColor
```

### `shadowColor`

그림자 색

``` swift
public let shadowColor: HwpColor
```

### `borderFillId`

글자 테두리/배경 ID(CharShapeBorderFill ID) 참조 값 (5.0.2.1 이상)

``` swift
public var borderFillId: UInt16?
```

### `strikethroughColor`

취소선 색 (5.0.3.0 이상)

``` swift
public var strikethroughColor: HwpColor?
```
