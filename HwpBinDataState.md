# HwpBinDataState

``` swift
public enum HwpBinDataState
```

## Inheritance

`HwpPrimitive`, `Int`

## Enumeration Cases

### `never`

아직 access 된 적이 없는 상태

``` swift
case never
```

### `successed`

access에 성공하여 파일을 찾은 상태

``` swift
case successed
```

### `failed`

access가 실패한 에러 상태

``` swift
case failed
```

### `ignored`

링크 access가 실패했으나 무시된 상태

``` swift
case ignored
```
