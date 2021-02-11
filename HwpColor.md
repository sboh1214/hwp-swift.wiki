# HwpColor

``` swift
public struct HwpColor: HwpPrimitive
```

## Inheritance

`HwpPrimitive`

## Initializers

### `init()`

``` swift
internal init()
```

### `init(_:)`

``` swift
init(_ data: COLORREF)
```

### `init(_:_:_:)`

``` swift
init(_ red: Int, _ green: Int, _ blue: Int)
```

## Properties

### `red`

``` swift
let red: Int
```

### `green`

``` swift
let green: Int
```

### `blue`

``` swift
let blue: Int
```

### `cgColor`

<dl>
<dt><code>os(iOS) || os(watchOS) || os(tvOS) || os(macOS)</code></dt>
<dd>

``` swift
var cgColor: CGColor
```

</dd>
</dl>

### `uiColor`

<dl>
<dt><code>canImport(UIKit)</code></dt>
<dd>

``` swift
var uiColor: UIColor
```

</dd>
</dl>

### `nsColor`

<dl>
<dt><code>canImport(AppKit)</code></dt>
<dd>

``` swift
var nsColor: NSColor
```

</dd>
</dl>

## Methods

### `color(colorSpace:)`

<dl>
<dt><code>canImport(SwiftUI)</code></dt>
<dd>

``` swift
@available(iOS 13.0, OSX 10.15, *) func color(colorSpace: Color.RGBColorSpace = .sRGB) -> Color
```

</dd>
</dl>
