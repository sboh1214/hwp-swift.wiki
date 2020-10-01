# HwpDocInfo

문서 정보

``` swift
public struct HwpDocInfo: HwpDataWithVersion
```

본문에 사용 중인 글꼴, 글자 속성, 문단 속성, 탭, 스타일 등에 문서 내 공통으로 사용되는 세부 정보를 담고 있다.

## Inheritance

`HwpDataWithVersion`

## Properties

### `documentProperties`

``` swift
let documentProperties: HwpDocumentProperties
```

### `binDataArray`

``` swift
var binDataArray: [HwpBinData]
```

### `faceNameArray`

``` swift
var faceNameArray: [HwpFaceName]
```

### `borderFillArray`

``` swift
var borderFillArray: [HwpBorderFill]
```

### `charShapeArray`

``` swift
var charShapeArray: [HwpCharShape]
```

### `paraShapeArray`

``` swift
var paraShapeArray: [HwpParaShape]
```
