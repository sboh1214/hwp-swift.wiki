# HwpBorderFill

테두리/배경

``` swift
public struct HwpBorderFill
```

Tag ID : HWPTAG\_BORDER\_FILL

## Properties

### `property`

속성

``` swift
let property: UInt16
```

### `borderType`

4방향 테두리선 종류

``` swift
let borderType: [UInt8]
```

### `borderThickness`

4방향 테두리선 굵기

``` swift
let borderThickness: [UInt8]
```

### `borderColor`

4방향 테두리선 색상

``` swift
let borderColor: [HwpColor]
```

### `diagonalType`

대각선 종류

``` swift
let diagonalType: UInt8
```

### `diagonalThickness`

대각선 굵기

``` swift
let diagonalThickness: UInt8
```

### `diagonalColor`

대각선 색깔

``` swift
let diagonalColor: HwpColor
```

### `fillInfo`

채우기 정보

``` swift
let fillInfo: [BYTE]
```
