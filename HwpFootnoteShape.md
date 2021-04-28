# HwpFootnoteShape

4.3.10.1.2. 각주/미주 모양

``` swift
public struct HwpFootnoteShape 
```

Tag ID : HWPTAG\_FOOTNOTE\_SHAPE

## Inheritance

[`HwpFromData`](./HwpFromData)

## Properties

### `property`

속성

``` swift
public var property: UInt32
```

### `userSymbol`

사용자 기호

``` swift
public var userSymbol: Character
```

### `decorationHead`

앞 장식 문자

``` swift
public var decorationHead: Character
```

### `decorationTail`

뒤 장식 문자

``` swift
public var decorationTail: Character
```

### `startingNumber`

시작 번호

``` swift
public var startingNumber: UInt16
```

### `dividerLength`

구분선 길이

``` swift
public var dividerLength: HWPUNIT16
```

### `dividerMarginTop`

구분선 위 여백

``` swift
public var dividerMarginTop: HWPUNIT16
```

### `dividerMarginBottom`

구분선 아래 여백

``` swift
public var dividerMarginBottom: HWPUNIT16
```

### `marginComment`

주석 사이 여백

``` swift
public var marginComment: HWPUNIT16
```

### `dividerType`

구분선 종류

``` swift
public var dividerType: UInt8
```

(테두리/배경의 테두리 선 종류 참조)

### `dividerThickness`

구분선 굵기

``` swift
public var dividerThickness: UInt8
```

(테두리/배경의 테두리 선 굵기 참조)

### `dividerColor`

구분선 색상

``` swift
public var dividerColor: HwpColor
```

(테두리/배경의 테두리 선 색상 참조)

### `unknown`

unknown 2bytes

``` swift
public var unknown: Data
```
