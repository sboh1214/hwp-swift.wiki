# HwpColumn

``` swift
public struct HwpColumn
```

## Properties

### `otherCtrlId`

ctrl id

``` swift
var otherCtrlId: HwpOtherCtrlId
```

### `property`

속성의 bit 0-15

``` swift
var property: HwpColumnProperty
```

### `spacing`

단 사이 간격

``` swift
var spacing: HWPUNIT16?
```

### `widthArray`

단 너비가 동일하지 않으면, 단의 개수만큼 단의 폭

``` swift
var widthArray: [WORD]?
```

### `property2`

속성의 bit 16-32

``` swift
var property2: UInt16?
```

### `dividerType`

단 구분선 종류

``` swift
var dividerType: UInt8
```

### `dividerThickness`

단 구분선 굵기

``` swift
var dividerThickness: UInt8
```

### `dividerColor`

단 구분선 색상

``` swift
var dividerColor: HwpColor
```

### `unknown`

Unknown 6 bytes

``` swift
var unknown: Data?
```
