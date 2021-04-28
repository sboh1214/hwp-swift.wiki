# HwpStyle

스타일(문단 스타일)

``` swift
public struct HwpStyle 
```

Tag ID : HWPTAG\_STYLE

TODO: 끝에 문서화되지 않은 2바이트가 붙어 있음

## Inheritance

[`HwpFromData`](./HwpFromData)

## Properties

### `length1`

길이 (len1)

``` swift
public let length1: WORD
```

### `styleLocalName`

로컬 스타일 이름. 한글 윈도우에서는 한글 스타일 이름

``` swift
public let styleLocalName: String
```

### `length2`

길이 (len2)

``` swift
public let length2: WORD
```

### `styelEnglishName`

영문 스타일 이름

``` swift
public let styelEnglishName: String
```

### `property`

속성

``` swift
public let property: BYTE
```

### `nextId`

다음 스타일 아이디 참조값

``` swift
public let nextId: BYTE
```

### `languageId`

언어 아이디

``` swift
public let languageId: Int16
```

### `paraShapeId`

문단 모양 아이디 참조값(문단 모양의 아이디 속성)

``` swift
public let paraShapeId: UInt16
```

스타일의 종류가 문단인 경우 반드시 지정해야 한다.

### `charShapeId`

글자 모양 아이디(글자 모양의 아이디 속성)

``` swift
public let charShapeId: UInt16
```

스타일의 종류가 글자인 경우 반드시 지정해야 한다.

### `unknown`

문서화되어있지 않음

``` swift
public let unknown: [BYTE]
```
