# HwpBinDataType

``` swift
public enum HwpBinDataType: Int, HwpPrimitive 
```

## Inheritance

`HwpPrimitive`, `Int`

## Enumeration Cases

### `link`

LINK. 그림 외부 파일 참조

``` swift
case link = 0x0
```

### `embedding`

EMBEDDING. 그림 파일 포함

``` swift
case embedding = 0x1
```

### `storage`

STORAGE. OLE 포함

``` swift
case storage = 0x2
```
