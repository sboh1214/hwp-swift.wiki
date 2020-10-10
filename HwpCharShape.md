# HwpCharShape

``` swift
public struct HwpCharShape: HwpFromDataWithVersion
```

## Inheritance

`HwpFromDataWithVersion`

## Properties

### `faceId`

언어별 글꼴 ID(FaceID) 참조 값

``` swift
let faceId: [WORD]
```

### `faceScaleX`

언어별 장평, 50%~200%(

``` swift
let faceScaleX: [UInt8]
```

### `faceSpacing`

언어별 자간, -50%~50%

``` swift
let faceSpacing: [Int8]
```

### `faceRelativeSize`

언어별 상대 크기, 10%~250%

``` swift
let faceRelativeSize: [UInt8]
```

### `faceLocation`

언어별 글자 위치, -100%~100%

``` swift
let faceLocation: [Int8]
```

### `baseSize`

기준 크기, 0pt~4096pt

``` swift
let baseSize: Int32
```

### `property`

속성

``` swift
let property: UInt32
```

### `shadowInterval`

그림자 간격, -100%~100%

``` swift
let shadowInterval: Int8
```

### `shadowInterval2`

그림자 간격, -100%~100%

``` swift
let shadowInterval2: Int8
```

### `faceColor`

글자 색

``` swift
let faceColor: HwpColor
```

### `underlineColor`

밑줄 색

``` swift
let underlineColor: HwpColor
```

### `shadeColor`

음영 색

``` swift
let shadeColor: HwpColor
```

### `shadowColor`

그림자 색

``` swift
let shadowColor: HwpColor
```

### `borderFillId`

글자 테두리/배경 ID(CharShapeBorderFill ID) 참조 값 (5.0.2.1 이상)

``` swift
var borderFillId: UInt16?
```

### `strikethroughColor`

취소선 색 (5.0.3.0 이상)

``` swift
var strikethroughColor: HwpColor?
```
