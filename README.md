# 바코드 · QR 생성기

텍스트로 QR 코드·바코드를 만들고, 스마트폰 카메라로 찍은 코드를 읽어 텍스트로 보여주는 단일 HTML 웹앱입니다.
빌드 과정 없이 `index.html` 하나로 동작합니다.

**▶ 바로 사용하기: https://free8o0ter.github.io/barcode-qr-app/** (스마트폰에서도 열 수 있습니다)

## 기능

### 만들기
- 텍스트를 입력하면 코드를 즉시 생성
- 형식: QR 코드, CODE128, CODE39, EAN-13, UPC-A, ITF-14
- 형식별 입력 조건 안내, 조건에 맞지 않으면 오류 표시
- 생성된 코드를 PNG 이미지로 클립보드에 복사
- **분류** 입력칸 + **이미지 저장**: `(분류)_(내용).png` 이름으로 저장
  - 파일 이름에 쓸 수 없는 문자(`\ / : * ? " < > |`)는 `_`로 바뀜 (예: `비품_https_example.com.png`)
  - 분류가 비어 있으면 `(내용).png`
- **여러 개 만들기 (쉼표로 구분)**: 쉼표나 줄바꿈으로 구분한 코드들을 한 번에 생성 (최대 300개)
  - 미리보기에서 형식에 맞지 않는 항목은 빨간 카드로 표시되고 저장에서 제외
  - **ZIP으로 모두 저장** → `(분류)_(개수)개.zip` 안에 `(분류)_(내용).png` 파일들 (같은 이름은 ` (2)` 등이 붙음)

### 읽기
- **카메라로 촬영** (스마트폰 후면 카메라) 또는 **사진에서 선택**
- 형식을 지정하지 않아도 자동 판별 (QR, CODE128, CODE39, EAN-13/8, UPC, ITF, Data Matrix, PDF417 등)
- 결과 텍스트 복사, URL이면 링크 열기, 읽은 내용으로 바로 코드 만들기
- 읽은 목록을 시간과 함께 최대 1,000건 보관 (브라우저 localStorage, 기기마다 따로 저장)
  - 900건부터 경고, 1,000건이 차면 새 결과는 목록에 추가하지 않음 (기존 기록은 지우지 않음)
  - 브라우저 저장 공간이 부족해 저장에 실패해도 경고
- 읽은 목록을 **엑셀(.xlsx)** 로 저장 — 번호 · 읽은 시각 · 형식 · 내용 (내용은 텍스트로 저장되어 앞자리 0 유지)

## 사용한 라이브러리 (CDN)

| 용도 | 라이브러리 |
| --- | --- |
| QR 생성 | [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 |
| 바코드 생성 | [JsBarcode](https://github.com/lindell/JsBarcode) 3.11.6 |
| 코드 판독 | [ZXing (@zxing/library)](https://github.com/zxing-js/library) 0.21.3 — 브라우저 내장 `BarcodeDetector`가 있으면 먼저 사용 |
| 엑셀 저장 | [SheetJS (xlsx)](https://sheetjs.com/) 0.18.5 |
| ZIP 묶기 | [JSZip](https://stuk.github.io/jszip/) 3.10.1 |

## 실행

`index.html`을 웹 서버로 열면 됩니다. (예: GitHub Pages, 또는 로컬에서 `npx serve .`)

> 참고: 이 페이지는 원래 claude.ai 아티팩트로 만들어졌습니다. claude.ai 안에서는 파일 저장(이미지·ZIP·엑셀)이 claude.ai의 다운로드 기능(`window.claude.use("downloads")`)을 쓰고,
> 그 밖의 곳에서는 브라우저 기본 다운로드로 저장됩니다.
>
> 카메라 촬영은 `<input type="file" capture>` 방식이라 HTTPS(또는 localhost)가 아니어도 동작하지만, 스마트폰에서 쓰려면 GitHub Pages처럼 HTTPS 주소로 여는 것이 좋습니다.
