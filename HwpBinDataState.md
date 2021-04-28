# HwpBinDataState

``` swift
public enum HwpBinDataState: Int, HwpPrimitive 
```

## Inheritance

`HwpPrimitive`, `Int`

## Enumeration Cases

### `never`

아직 access 된 적이 없는 상태

``` swift
case never = 0x0
```

### `successed`

access에 성공하여 파일을 찾은 상태

``` swift
case successed = 0x1
```

### `failed`

access가 실패한 에러 상태

``` swift
case failed = 0x2
```

### `ignored`

링크 access가 실패했으나 무시된 상태

``` swift
case ignored = 0x3
```
