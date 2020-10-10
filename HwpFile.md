# HwpFile

``` swift
public struct HwpFile: HwpPrimitive
```

## Inheritance

`HwpPrimitive`

## Initializers

### `init()`

``` swift
public init()
```

### `init(filePath:)`

``` swift
public init(filePath: String) throws
```

## Properties

### `fileHeader`

``` swift
let fileHeader: HwpFileHeader
```

### `docInfo`

``` swift
let docInfo: HwpDocInfo
```

### `sectionArray`

``` swift
let sectionArray: [HwpSection]
```

### `previewText`

``` swift
let previewText: HwpPreviewText
```
