# HwpVersion

파일 버전. 0xMMnnPPrr의 형태(예 5.0.3.0)

``` swift
public struct HwpVersion: HwpFromData
```

  - MM: 문서 형식의 구조가 완전히 바뀌는 것을 나타냄. 숫
    자가 다르면 구 버전과 호환 불가능.

  - nn: 큰 구조는 동일하나, 큰 변화가 있는 것을 나타냄. 숫
    자가 다르면 구 버전과 호환 불가능.

  - PP: 구조는 동일, Record가 추가되었거나, 하위 버전에서
    호환되지 않는 정보가 추가된 것을 나타냄. 숫자가 달라도
    구 버전과 호환 가능.

  - rr: Record에 정보들이 추가된 것을 나타냄. 숫자가 달라
    도 구 버전과 호환 가능.

## Inheritance

`Comparable`, `HwpFromData`

## Initializers

### `init(_:_:_:_:)`

``` swift
public init(_ major: Int, _ minor: Int, _ build: Int, _ revision: Int)
```

## Properties

### `major`

``` swift
let major: UInt8
```

### `minor`

``` swift
let minor: UInt8
```

### `build`

``` swift
let build: UInt8
```

### `revision`

``` swift
let revision: UInt8
```

## Methods

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: HwpVersion, rhs: HwpVersion) -> Bool
```
