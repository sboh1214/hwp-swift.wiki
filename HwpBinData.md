# HwpBinData

그림, OLE 등의 바이너리 데이터 아이템에 대한 정보

``` swift
public struct HwpBinData: HwpFromData 
```

Tag ID : HWPTAG\_BIN\_DATA

## Inheritance

[`HwpFromData`](./HwpFromData)

## Properties

### `property`

``` swift
public var property: HwpBinDataProperty
```

### `absolutePath`

Type이 "LINK"일 때, 연결 파일의 절대 경로

``` swift
public var absolutePath: String?
```

### `relativePath`

Type이 "LINK"일 때, 연결 파일의 상대 경로

``` swift
public var relativePath: String?
```

### `streamId`

Type이 "EMBEDDING"이거나 "STORAGE"일 때, BINDATASTORAGE에 저장된 바이너리 데이터의 아이디

``` swift
public var streamId: UInt16?
```

### `extensionName`

Type이 "EMBEDDING"일 때 extension("." 제외)

``` swift
public var extensionName: String?
```

그림의 경우 jpg, bmp, gif
OLE의 경우 ole
