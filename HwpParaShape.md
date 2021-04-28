# HwpParaShape

문단 모양

``` swift
public struct HwpParaShape 
```

Tag ID : HWPTAG\_PARA\_SHAPE

## Inheritance

[`HwpFromDataWithVersion`](./HwpFromDataWithVersion)

## Properties

### `property1`

속성 1

``` swift
public let property1: UInt32
```

### `marginLeft`

왼쪽 여백

``` swift
public let marginLeft: Int32
```

### `marginRight`

오른쪽 여백

``` swift
public let marginRight: Int32
```

### `indent`

들여 쓰기/내어 쓰기

``` swift
public let indent: Int32
```

### `paragraphSpacingTop`

문단 간격 위

``` swift
public let paragraphSpacingTop: Int32
```

### `paragraphSpacingBottom`

문단 간격 아래

``` swift
public let paragraphSpacingBottom: Int32
```

### `lineSpacing`

줄 간격. 한글 2007 이하 버전(5.0.2.5 버전 미만)에서 사용.

``` swift
public let lineSpacing: Int32
```

### `tabDefId`

탭 정의 아이디(TabDef ID) 참조 값

``` swift
public let tabDefId: UInt16
```

### `numberingOrBulletId`

번호 문단 ID(Numbering ID) 또는 글머리표 문단 모양 ID(Bullet ID) 참조 값

``` swift
public let numberingOrBulletId: UInt16
```

### `borderFillId`

테두리/배경 모양 ID(BorderFill ID) 참조 값

``` swift
public let borderFillId: UInt16
```

### `borderSpacingLeft`

문단 테두리 왼쪽 간격

``` swift
public let borderSpacingLeft: Int16
```

### `borderSpacingRight`

문단 테두리 오른쪽 간격

``` swift
public let borderSpacingRight: Int16
```

### `borderSpacingTop`

문단 테두리 위쪽 간격

``` swift
public let borderSpacingTop: Int16
```

### `borderSpacingBottom`

문단 테두리 아래쪽 간격

``` swift
public let borderSpacingBottom: Int16
```

### `property2`

속성 2(표 40 참조) (5.0.1.7 버전 이상)

``` swift
public var property2: UInt32?
```

### `property3`

속성 3(표 41 참조) (5.0.2.5 버전 이상)

``` swift
public var property3: UInt32?
```

### `lineSpacing2`

줄 간격(5.0.2.5 버전 이상)

``` swift
public var lineSpacing2: UInt32?
```

### `unknown`

Unknown

``` swift
public var unknown: UInt32?
```
