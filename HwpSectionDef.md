# HwpSectionDef

구역 정의

``` swift
public struct HwpSectionDef 
```

## Inheritance

[`HwpFromRecordWithVersion`](./HwpFromRecordWithVersion)

## Properties

### `pageDef`

``` swift
public var pageDef: HwpPageDef
```

### `footNoteShape`

각주 모양 정보

``` swift
public var footNoteShape: HwpFootnoteShape
```

### `endNoteShape`

미주 모양 정보

``` swift
public var endNoteShape: HwpFootnoteShape
```

### `pageBorderFillBoth`

양쪽 테두리/배경 정보

``` swift
public var pageBorderFillBoth: HwpPageBorderFill
```

### `pageBorderFillEven`

짝수쪽 테두리/배경 정보

``` swift
public var pageBorderFillEven: HwpPageBorderFill
```

### `pageBorderFillOdd`

홀수쪽 테두리/배경 정보

``` swift
public var pageBorderFillOdd: HwpPageBorderFill
```

### `property`

속성

``` swift
public var property: UInt32
```

### `columnSpacing`

동일한 페이지에서 서로 다른 단 사이의 간격

``` swift
public var columnSpacing: HWPUNIT16
```

### `verticalLineAlign`

세로로 줄맞춤을 할지 여부

``` swift
public var verticalLineAlign: HWPUNIT16
```

0 = off, 1 - n = 간격을 HWPUNIT 단위로 지정

### `horizontalLineAlign`

가로로 줄맞춤을 할지 여부

``` swift
public var horizontalLineAlign: HWPUNIT16
```

0 = off, 1 - n = 간격을 HWPUNIT 단위로 지정

### `defaultTabSpacing`

기본 탭 간격

``` swift
public var defaultTabSpacing: HWPUNIT
```

hwpunit 또는 relative characters

### `numberParaShapeId`

번호 문단 모양 ID

``` swift
public var numberParaShapeId: UInt16
```

### `pageStartNumber`

쪽 번호

``` swift
public var pageStartNumber: UInt16
```

(0 = 앞 구역에 이어, n = 임의의 번호로 시작)

### `pictureStartNumber`

그림 번호

``` swift
public var pictureStartNumber: UInt16
```

(0 = 앞 구역에 이어, n = 임의의 번호로 시작)

### `tableStartNumber`

표 번호

``` swift
public var tableStartNumber: UInt16
```

(0 = 앞 구역에 이어, n = 임의의 번호로 시작)

### `equationNumber`

수식 번호

``` swift
public var equationNumber: UInt16
```

(0 = 앞 구역에 이어, n = 임의의 번호로 시작)

### `defaultLanguage`

대표Language

``` swift
public var defaultLanguage: UInt16?
```

(Language값이 없으면(==0), Application에 지정된 Language)
5.0.1.5 이상

### `unknown`

unknown 12, 21bytes

``` swift
public var unknown: Data
```
