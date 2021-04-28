# HwpBinDataCompressType

``` swift
public enum HwpBinDataCompressType: Int, HwpPrimitive 
```

## Inheritance

`HwpPrimitive`, `Int`

## Enumeration Cases

### `followStorage`

스토리지의 디폴트 모드 따라감

``` swift
case followStorage = 0x0
```

### `always`

무조건 압축

``` swift
case always = 0x1
```

### `never`

무조건 압축하지 않음

``` swift
case never = 0x2
```
