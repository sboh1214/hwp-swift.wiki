# HwpBinData

그림, OLE 등의 바이너리 데이터 아이템에 대한 정보

``` swift
public struct HwpBinData: HwpFromData
```

Tag ID : HWPTAG\_BIN\_DATA

## Inheritance

`HwpFromData`

## Properties

### `type`

속성 -\> type

``` swift
let type: HwpBinDataType
```

### `absolutePath`

Type이 "LINK"일 때, 연결 파일의 절대 경로

``` swift
var absolutePath: [WCHAR]?
```

### `relativePath`

Type이 "LINK"일 때, 연결 파일의 상대 경로

``` swift
var relativePath: [WCHAR]?
```

### `streamId`

Type이 "EMBEDDING"이거나 "STORAGE"일 때, BINDATASTORAGE에 저장된 바이너리 데이터의 아이디

``` swift
var streamId: UInt16?
```

### `extensionLength`

Type이 "EMBEDDING"일 때, 바이너리 데이터의 형식 이름의 길이

``` swift
var extensionLength: WORD?
```

### `extensionName`

Type이 "EMBEDDING"일 때 extension("." 제외)

``` swift
var extensionName: [WCHAR]?
```

그림의 경우 jpg, bmp, gif
OLE의 경우 ole
