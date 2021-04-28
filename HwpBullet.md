# HwpBullet

글머리표

``` swift
public struct HwpBullet 
```

Tag ID : HWPTAG\_BULLET

  - TODO 추가 조사 필요 : 문서 외에 남는 바이트 존재

## Inheritance

[`HwpFromData`](./HwpFromData)

## Properties

### `info`

문단 머리의 정보 8바이트

``` swift
public let info: [BYTE]
```

### `char`

글머리표 문자

``` swift
public let char: String
```

### `imageId`

이미지 글머리표 여부 (글머리표 :​0, 이미지글머리표 :​ ID)

``` swift
public let imageId: Int32
```

### `imageProperty`

이미지 글머리 (대비, 밝기 ,효과, ID) 4바이트

``` swift
public let imageProperty: [BYTE]
```

### `checkChar`

체크 글머리표 문자

``` swift
public let checkChar: String
```
