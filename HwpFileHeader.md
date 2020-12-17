# HwpFileHeader

3.2.1. 파일 인식 정보

``` swift
public struct HwpFileHeader: HwpFromData
```

한글의 문서 파일이라는 것을 나타내기 위해 ‘파일 인식 정보’가 저장된다.

## Inheritance

`HwpFromData`

## Properties

### `signature`

signature

``` swift
var signature: String
```

문서 파일은 "HWP Document File"

### `version`

``` swift
var version: HwpVersion
```

### `fileProperty`

``` swift
var fileProperty: HwpFileProperty
```

### `fileLicense`

``` swift
var fileLicense: HwpFileLicense
```

### `encryptVersion`

EncryptVersion

``` swift
var encryptVersion: UInt32
```

  - 0 : None

  - 1 : (한글 2.5 버전 이하)

  - 2 : (한글 3.0 버전 Enhanced)

  - 3 : (한글 3.0 버전 Old)

  - 4 : (한글 7.0 버전 이후)

### `koreaOpenLicense`

공공누리 Korea Open Government License

``` swift
var koreaOpenLicense: UInt8
```
