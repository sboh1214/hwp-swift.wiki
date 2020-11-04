# HwpTableProperty

``` swift
public struct HwpTableProperty
```

## Properties

### `property`

속성

``` swift
var property: UInt32
```

### `rowCount`

RowCount

``` swift
var rowCount: UInt16
```

### `columnCount`

nCols

``` swift
var columnCount: UInt16
```

### `cellSpacing`

CellSpacing

``` swift
var cellSpacing: HWPUNIT16
```

### `leftInnerMargin`

왼쪽 여백

``` swift
var leftInnerMargin: HWPUNIT16
```

### `rightInnerMargin`

오른쪽 여백

``` swift
var rightInnerMargin: HWPUNIT16
```

### `topInnerMargin`

위쪽 여백

``` swift
var topInnerMargin: HWPUNIT16
```

### `bottomInnerMargin`

아래쪽 여백

``` swift
var bottomInnerMargin: HWPUNIT16
```

### `rowSize`

Row Size

``` swift
var rowSize: [BYTE]
```

### `borderFillId`

Border Fill ID

``` swift
var borderFillId: UInt16
```

### `validZoneInfoSize`

Valid Zone Info Size

``` swift
var validZoneInfoSize: UInt16?
```

(5.0.1.0 이상)

### `zonePropertyArray`

영역 속성

``` swift
var zonePropertyArray: [HwpZoneProperty]?
```

(5.0.1.0 이상)
