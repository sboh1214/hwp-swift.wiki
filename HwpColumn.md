# HwpColumn

``` swift
public struct HwpColumn 
```

## Inheritance

[`HwpFromData`](./HwpFromData)

## Properties

### `otherCtrlId`

ctrl id

``` swift
public var otherCtrlId: HwpOtherCtrlId
```

### `property`

속성의 bit 0-15

``` swift
public var property: HwpColumnProperty
```

### `spacing`

단 사이 간격

``` swift
public var spacing: HWPUNIT16?
```

### `widthArray`

단 너비가 동일하지 않으면, 단의 개수만큼 단의 폭

``` swift
public var widthArray: [WORD]?
```

### `property2`

속성의 bit 16-32

``` swift
public var property2: UInt16?
```

### `dividerType`

단 구분선 종류

``` swift
public var dividerType: UInt8
```

### `dividerThickness`

단 구분선 굵기

``` swift
public var dividerThickness: UInt8
```

### `dividerColor`

단 구분선 색상

``` swift
public var dividerColor: HwpColor
```

### `unknown`

Unknown 6 bytes

``` swift
public var unknown: Data?
```
