# HwpError

``` swift
public enum HwpError: Error 
```

## Inheritance

`CustomStringConvertible`, `Error`

## Enumeration Cases

### `streamDoesNotExist`

``` swift
case streamDoesNotExist(name: HwpStreamName)
```

### `streamDecompressFailed`

``` swift
case streamDecompressFailed(name: HwpStreamName)
```

### `invalidDataForString`

``` swift
case invalidDataForString(data: Data, name: String)
```

### `recordDoesNotExist`

``` swift
case recordDoesNotExist(tag: UInt32)
```

### `invalidFileHeaderSignature`

``` swift
case invalidFileHeaderSignature(signature: String)
```

### `unidentifiedTag`

``` swift
case unidentifiedTag(tagId: UInt32)
```

### `invalidCtrlId`

``` swift
case invalidCtrlId(ctrlId: UInt32)
```

### `bytesAreNotEOF`

``` swift
case bytesAreNotEOF(model: Any, remain: Int)
```

### `bitsAreNotEOF`

``` swift
case bitsAreNotEOF(model: Any, remain: Int)
```

### `invalidRawValueForEnum`

``` swift
case invalidRawValueForEnum(model: Any, rawValue: Int)
```

## Properties

### `description`

``` swift
public var description: String 
```
