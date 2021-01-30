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

### `==(_:_:)`

``` swift
public static func ==(_: ExcludeEquatable<Value>, _: ExcludeEquatable<Value>) -> Bool
```
