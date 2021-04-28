# HwpListHeader

문단 리스트 헤더

``` swift
public struct HwpListHeader: HwpFromData 
```

Tag ID : HWPTAG\_LIST\_HEADER

## Inheritance

[`HwpFromData`](./HwpFromData)

## Properties

### `paragraphCount`

문단 수

``` swift
public let paragraphCount: Int32
```

한글문서에선 Int16으로 되어있으나 대부분의 경우 Int32 으로 읽어야 문제가 없다

### `property`

``` swift
public let property: UInt32
```
