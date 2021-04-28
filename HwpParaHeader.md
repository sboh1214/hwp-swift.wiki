# HwpParaHeader

문단 헤더

``` swift
public struct HwpParaHeader: HwpFromDataWithVersion 
```

Tag ID : HWPTAG\_PARA\_HEADER
텍스트의 수가 1 이상이면 문자 수만큼 텍스트를 로드하고 그렇지 않을 경우 PARA\_BREAK로 문단을 생성한다.

## Inheritance

[`HwpFromDataWithVersion`](./HwpFromDataWithVersion)

## Properties

### `isLastInList`

if (nchars & 0x80000000) { nchars &= 0x7fffffff;}

``` swift
public let isLastInList: Bool
```

### `charCount`

text(=chars)

``` swift
public let charCount: UInt32
```

### `controlMask`

control mask

``` swift
public let controlMask: UInt32
```

(UINT32)(1\<\<ctrlch) 조합
ctrlch는 HwpCtrlAPI.Hwp 2.1 CtrlCh 참고

### `paraShapeId`

문단 모양 아이디 참조값

``` swift
public let paraShapeId: UInt16
```

### `paraStyleId`

문단 스타일 아이디 참조값

``` swift
public let paraStyleId: UInt8
```

### `columnType`

단 나누기 종류

``` swift
public let columnType: UInt8
```

### `charShapeInfoCount`

글자 모양 정보 수

``` swift
public let charShapeInfoCount: UInt16
```

### `rangeTagInfoCount`

range tag 정보 수

``` swift
public let rangeTagInfoCount: UInt16
```

### `alignInfoCount`

각 줄에 대한 align에 대한 정보 수

``` swift
public let alignInfoCount: UInt16
```

### `paraId`

문단 Instance ID (unique ID)

``` swift
@ExcludeEquatable
    public var paraId: UInt32
```

### `isTraceChange`

변경추적 병합 문단여부. (5.0.3.2 버전 이상)

``` swift
public var isTraceChange: UInt16?
```
