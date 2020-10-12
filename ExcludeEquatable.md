# ExcludeEquatable

``` swift
@propertyWrapper public struct ExcludeEquatable<Value: HwpPrimitive>: HwpPrimitive
```

## Inheritance

`HwpPrimitive`

## Initializers

### `init(wrappedValue:)`

``` swift
public init(wrappedValue: Value)
```

## Properties

### `wrappedValue`

``` swift
var wrappedValue: Value
```

## Methods

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: ExcludeEquatable<Value>, rhs: ExcludeEquatable<Value>) -> Bool
```
