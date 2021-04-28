# HwpTableProperty

``` swift
public struct HwpTableProperty 
```

## Inheritance

[`HwpFromDataWithVersion`](./HwpFromDataWithVersion)

## Properties

### `property`

속성

``` swift
public var property: UInt32
```

### `rowCount`

RowCount

``` swift
public var rowCount: UInt16
```

### `columnCount`

nCols

``` swift
public var columnCount: UInt16
```

### `cellSpacing`

CellSpacing

``` swift
public var cellSpacing: HWPUNIT16
```

### `leftInnerMargin`

왼쪽 여백

``` swift
public var leftInnerMargin: HWPUNIT16
```

### `rightInnerMargin`

오른쪽 여백

``` swift
public var rightInnerMargin: HWPUNIT16
```

### `topInnerMargin`

위쪽 여백

``` swift
public var topInnerMargin: HWPUNIT16
```

### `bottomInnerMargin`

아래쪽 여백

``` swift
public var bottomInnerMargin: HWPUNIT16
```

### `rowSize`

Row Size

``` swift
public var rowSize: [BYTE]
```

### `borderFillId`

Border Fill ID

``` swift
public var borderFillId: UInt16
```

### `validZoneInfoSize`

Valid Zone Info Size

``` swift
public var validZoneInfoSize: UInt16?
```

(5.0.1.0 이상)

### `zonePropertyArray`

영역 속성

``` swift
public var zonePropertyArray: [HwpZoneProperty]?
```

(5.0.1.0 이상)
