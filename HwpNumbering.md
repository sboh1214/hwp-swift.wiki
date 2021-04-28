# HwpNumbering

문단 번호

``` swift
public struct HwpNumbering 
```

Tag ID : HWPTAG\_NUMBERING

  - 잘못된 문서화

## Inheritance

[`HwpFromDataWithVersion`](./HwpFromDataWithVersion)

## Properties

### `formatArray`

7회 반복 수준(1~7)

``` swift
public var formatArray: [HwpNumberingFormat]
```

각 레벨에 해당하는 숫자 또는 문자 또는 기호를 표시

### `startingIndex`

시작 번호

``` swift
public let startingIndex: UInt16
```

### `startingIndexArray`

수준별 시작번호 (5.0.2.5 이상)

``` swift
public var startingIndexArray: [UInt32]?
```

### `extendedFormatArray`

3회 반복 수준(8~10)

``` swift
public var extendedFormatArray: [HwpNumberingFormat]?
```

각 레벨에 해당하는 숫자 또는 문자 또는 기호를 표시

### `extendedStartingIndexArray`

확장 수준별 시작번호 (5.1.0.0 이상)

``` swift
public var extendedStartingIndexArray: [UInt32]?
```
