# ExcludeEquatable

``` swift
@propertyWrapper
public struct ExcludeEquatable<Value: HwpPrimitive>: HwpPrimitive 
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
public var wrappedValue: Value
```

## Operators

### `==`

``` swift
public static func == (_: ExcludeEquatable<Value>, _: ExcludeEquatable<Value>) -> Bool 
```
