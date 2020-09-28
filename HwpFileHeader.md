# HwpFileHeader

파일 인식 정보

``` swift
public struct HwpFileHeader:​ HwpData
```

한글의 문서 파일이라는 것을 나타내기 위해 ‘파일 인식 정보’가 저장된다.

## Inheritance

`HwpData`

## Properties

### `signature`

signature. 문서 파일은 "HWP Document File"

``` swift
let signature:​ String
```

### `version`

``` swift
let version:​ HwpVersion
```

### `isCompressed`

압축 여부

``` swift
let isCompressed:​ Bool
```

### `isEncrypted`

암호 설정 여부

``` swift
let isEncrypted:​ Bool
```

### `isHavekoreaOpenLicense`

CCL, 공공누리 라이선스 정보

``` swift
let isHavekoreaOpenLicense:​ Bool
```

### `encryptVersion`

EncryptVersion

``` swift
let encryptVersion:​ UInt32
```

  - 0 :​ None

  - 1 :​ (한글 2.5 버전 이하)

  - 2 :​ (한글 3.0 버전 Enhanced)

  - 3 :​ (한글 3.0 버전 Old)

  - 4 :​ (한글 7.0 버전 이후)

### `koreaOpenLicense`

``` swift
let koreaOpenLicense:​ UInt8
```
