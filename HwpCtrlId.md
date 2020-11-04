# HwpCtrlId

``` swift
public enum HwpCtrlId
```

## Inheritance

`HwpPrimitive`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Enumeration Cases

### `table`

``` swift
case table(: HwpTable)
```

### `genShapeObject`

``` swift
case genShapeObject(: HwpGenShapeObject)
```

### `column`

``` swift
case column(: HwpColumn)
```

### `notImplemented`

``` swift
case notImplemented(: HwpCtrlHeader)
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
