# HwpTabInfo

탭 정보 (count 개수)

``` swift
public struct HwpTabInfo
```

## Properties

### `location`

탭의 위치

``` swift
let location: HWPUNIT
```

### `type`

탭의 종류

``` swift
let type: UInt8
```

값 설명
0 왼쪽
1 오른쪽
2 가운데
3 소수점

### `fillType`

채움 종류

``` swift
let fillType: UInt8
```

### `reserved`

8 바이트를 맞추기 위한 예약

``` swift
let reserved: UInt16
```
