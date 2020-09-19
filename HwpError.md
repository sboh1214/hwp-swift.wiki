# HwpError

``` swift
public enum HwpError
```

## Inheritance

`CustomStringConvertible`, `Error`

## Enumeration Cases

### `invalidReport`

``` swift
case invalidReport(report:​ HwpReportable)
```

### `invalidFilePath`

``` swift
case invalidFilePath(path:​ String)
```

### `streamDoesNotExist`

``` swift
case streamDoesNotExist(name:​ HwpStreamName)
```

## Properties

### `description`

``` swift
var description:​ String
```
