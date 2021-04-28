# HwpCommonCtrlProperty

개체 공통 속성

``` swift
public struct HwpCommonCtrlProperty: HwpPrimitive 
```

## Inheritance

`HwpPrimitive`

## Properties

### `commonCtrlId`

ctrl ID

``` swift
public var commonCtrlId: HwpCommonCtrlId
```

### `property`

속성

``` swift
public var property: UInt32
```

### `verticalOffset`

세로 오프셋 값

``` swift
public var verticalOffset: HWPUNIT
```

### `horizontalOffset`

가로 오프셋 값

``` swift
public var horizontalOffset: HWPUNIT
```

### `width`

width 오브젝트의 폭

``` swift
public var width: HWPUNIT
```

### `height`

height 오브젝트의 높이

``` swift
public var height: HWPUNIT
```

### `zOrder`

z-order

``` swift
public var zOrder: Int32
```

### `marginArray`

오브젝트의 바깥 4방향 여백

``` swift
public var marginArray: [HWPUNIT16]
```

### `instanceId`

문서 내 각 개체에 대한 고유 아이디(instance ID)

``` swift
public var instanceId: UInt32
```

### `isDividablePage`

쪽나눔 방지 on(1) / off(0)

``` swift
public var isDividablePage: Bool
```

### `objectDescription`

개체 설명문 글자

``` swift
public var objectDescription: String
```
