# Types

  - [HwpCommonCtrlId](./HwpCommonCtrlId)
  - [HwpCtrlId](./HwpCtrlId)
  - [HwpOtherCtrlId](./HwpOtherCtrlId)
  - [HwpBorderType](./HwpBorderType):
    테두리선 종류
  - [HwpStreamName](./HwpStreamName)
  - [HwpError](./HwpError)
  - [HwpBinDataType](./HwpBinDataType)
  - [HwpBinDataCompressType](./HwpBinDataCompressType)
  - [HwpBinDataState](./HwpBinDataState)
  - [HwpUnderlineType](./HwpUnderlineType)
  - [HwpBorderLineType](./HwpBorderLineType)
  - [HwpShadowType](./HwpShadowType)
  - [HwpEmphasisType](./HwpEmphasisType)
  - [HwpColumnType](./HwpColumnType)
  - [HwpColumnDirection](./HwpColumnDirection)
  - [HwpCharType](./HwpCharType)
  - [HwpFile](./HwpFile)
  - [HwpCompatibleDocument](./HwpCompatibleDocument):
    호환 문서
  - [HwpLayoutCompatibility](./HwpLayoutCompatibility):
    레이아웃 호환성
  - [HwpIdMappings](./HwpIdMappings):
    아이디 매핑 헤더
  - [HwpBinData](./HwpBinData):
    그림, OLE 등의 바이너리 데이터 아이템에 대한 정보
  - [HwpBinDataProperty](./HwpBinDataProperty)
  - [HwpCharShape](./HwpCharShape):
    글자 모양
  - [HwpCharShapeProperty](./HwpCharShapeProperty)
  - [HwpBorderFill](./HwpBorderFill):
    테두리/배경
  - [HwpBullet](./HwpBullet):
    글머리표
  - [HwpFaceName](./HwpFaceName)
  - [HwpForbiddenChar](./HwpForbiddenChar)
  - [HwpNumbering](./HwpNumbering):
    문단 번호
  - [HwpNumberingFormat](./HwpNumberingFormat)
  - [HwpParaShape](./HwpParaShape):
    문단 모양
  - [HwpStyle](./HwpStyle):
    스타일(문단 스타일)
  - [HwpTabDef](./HwpTabDef):
    탭 정의
  - [HwpTabInfo](./HwpTabInfo):
    탭 정보 (count 개수)
  - [HwpCaratLocation](./HwpCaratLocation):
    문서 내 캐럿의 위치 정보
  - [HwpDocumentProperties](./HwpDocumentProperties):
    문서 속성
  - [HwpStartingIndex](./HwpStartingIndex)
  - [HwpFileLicense](./HwpFileLicense)
  - [HwpFileProperty](./HwpFileProperty)
  - [HwpVersion](./HwpVersion):
    파일 버전. 0xMMnnPPrr의 형태(예 5.0.3.0)
  - [HwpColumn](./HwpColumn)
  - [HwpColumnProperty](./HwpColumnProperty)
  - [HwpCommonCtrlProperty](./HwpCommonCtrlProperty):
    개체 공통 속성
  - [HwpGenShapeObject](./HwpGenShapeObject)
  - [HwpPageNumberPosition](./HwpPageNumberPosition):
    4.3.10.9. 쪽 번호 위치
  - [HwpFootnoteShape](./HwpFootnoteShape):
    4.3.10.1.2. 각주/미주 모양
  - [HwpPageBorderFill](./HwpPageBorderFill):
    4.3.10.1.3. 쪽 테두리/배경
  - [HwpPageDef](./HwpPageDef):
    4.3.10.1.1. 용지 설정
  - [HwpSectionDef](./HwpSectionDef):
    구역 정의
  - [HwpTable](./HwpTable)
  - [HwpTableProperty](./HwpTableProperty)
  - [HwpZoneProperty](./HwpZoneProperty)
  - [HwpChar](./HwpChar)
  - [HwpCtrlHeader](./HwpCtrlHeader)
  - [HwpListHeader](./HwpListHeader):
    문단 리스트 헤더
  - [HwpParaCharShape](./HwpParaCharShape):
    문단의 글자 모양
  - [HwpParaHeader](./HwpParaHeader):
    문단 헤더
  - [HwpParaLineSeg](./HwpParaLineSeg):
    문단의 레이아웃
  - [HwpParaLineSegInternal](./HwpParaLineSegInternal)
  - [HwpParaRangeTag](./HwpParaRangeTag):
    문단의 영역 태그
  - [HwpParaText](./HwpParaText):
    문단의 텍스트
  - [HwpParagraph](./HwpParagraph)
  - [HwpBinaryData](./HwpBinaryData):
    바이너리 데이터
  - [HwpDocInfo](./HwpDocInfo):
    문서 정보
  - [HwpFileHeader](./HwpFileHeader):
    3.2.1. 파일 인식 정보
  - [HwpPreviewText](./HwpPreviewText):
    미리보기 텍스트
  - [HwpSection](./HwpSection):
    본문
  - [ExcludeEquatable](./ExcludeEquatable)
  - [HwpColor](./HwpColor)

# Global Typealiases

  - [HwpPrimitive](./HwpPrimitive)
  - [BYTE](./BYTE):
    부호 없는 한 바이트(0~255)
  - [WORD](./WORD):
    16비트 컴파일러에서 ‘unsigned int’에 해당
  - [DWORD](./DWORD):
    16비트 컴파일러에서 ‘unsigned long’에 해당
  - [WCHAR](./WCHAR):
    한글의 내부 코드로 표현된 문자 한 글자를 표현하는 자료형
  - [HWPUNIT](./HWPUNIT):
    HWPUNIT과 SHWPUNIT는 문자의 크기, 그림의 크기, 용지 여백 등, 문서를 구성하는 요소들의 크기를 표현하기 위한 자료형이다.
  - [SHWPUNIT](./SHWPUNIT):
    1/7200인치로 표현된 한글 내부 단위
  - [HWPUNIT16](./HWPUNIT16):
    INT16 과 같다.
  - [COLORREF](./COLORREF):
    RGB값(0x00bbggrr)을 십진수로 표시

# Operators

  - [^^](./%5E%5E)

# Extensions

  - [Array](./Array)
  - [Character](./Character)
