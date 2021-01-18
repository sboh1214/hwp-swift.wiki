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

### `init(fromPath:)`

``` swift
public init(fromPath filePath: String) throws
```

### `init(fromWrapper:)`

<dl>
<dt><code>os(iOS) || os(watchOS) || os(tvOS) || os(macOS)</code></dt>
<dd>

``` swift
public init(fromWrapper fileWrapper: FileWrapper) throws
```

</dd>
</dl>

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
