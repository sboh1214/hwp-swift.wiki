# HwpBorderFill

테두리/배경

``` swift
public struct HwpBorderFill 
```

Tag ID : HWPTAG\_BORDER\_FILL

## Inheritance

[`HwpFromData`](./HwpFromData)

## Properties

### `property`

속성

``` swift
public let property: UInt16
```

### `borderType`

4방향 테두리선 종류

``` swift
public let borderType: [UInt8]
```

### `borderThickness`

4방향 테두리선 굵기

``` swift
public let borderThickness: [UInt8]
```

### `borderColor`

4방향 테두리선 색상

``` swift
public let borderColor: [HwpColor]
```

### `diagonalType`

대각선 종류

``` swift
public let diagonalType: UInt8
```

### `diagonalThickness`

대각선 굵기

``` swift
public let diagonalThickness: UInt8
```

### `diagonalColor`

대각선 색깔

``` swift
public let diagonalColor: HwpColor
```

### `fillInfo`

채우기 정보

``` swift
public let fillInfo: [BYTE]
```
