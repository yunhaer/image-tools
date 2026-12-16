# 🖼 이미지 용량 압축 · 리사이즈 · 포맷 변환기 (웹도구 3호)

**배포 주소: <https://yunhaer.github.io/image-tools/>** (GitHub Pages, `main` 브랜치 루트 · 2026-12-16 배포 완료)
`canonical`·`og:url`·`og:image`·`robots.txt`·`sitemap.xml`이 모두 이 주소 기준으로 맞춰져 있습니다.

"JPG 500KB 이하", "가로 800px", "WebP로 변환" 같은 조건을 맞추는 **순수 정적 웹사이트**입니다.
사진을 서버에 올리지 않고 브라우저의 Canvas API로만 처리합니다. 서버·빌드·데이터베이스·외부 라이브러리가 0개라
파일을 그대로 올리면 바로 동작합니다.

```
web-tools/image-tools/
├── index.html      ← 도구 본체 (HTML + CSS + JS 한 파일, 외부 라이브러리 0개)
├── privacy.html    ← 개인정보처리방침 (애드센스 승인에 필요)
├── og-image.png    ← SNS 공유 썸네일 (1200×630)
├── robots.txt      ← 크롤링 허용 + sitemap 위치
├── sitemap.xml     ← 색인용 사이트맵 (index + privacy)
└── README.md       ← 이 문서
```

## 1. 무엇을 하나

| 기능 | 동작 |
|---|---|
| 사진 넣기 | 드래그 앤 드롭 · 파일 선택 · 모바일 카메라 촬영 / 여러 장 동시 선택 |
| 용량 압축 | 포맷별 재인코딩 (WebP·JPEG은 품질 10~100%, PNG는 무손실) |
| 리사이즈 | 원본 유지 / 가로(긴 변) px / 비율 % · 비율 고정 또는 가로·세로 직접 지정 |
| 목표 용량 자동 맞춤 | "300KB 이하" 체크 → 품질 이진 탐색(필요하면 해상도 85%씩 축소) |
| 포맷 변환 | WebP / JPEG / PNG. JPEG 변환 시 투명 영역은 흰색으로 채움 |
| 개인정보 | 원본의 EXIF·GPS·기기 정보를 결과에서 제거하고, 결과 파일을 다시 검사해 표시 |
| 비교 | 원본 vs 변환 후 해상도·용량·절감률 + 슬라이더/나란히 비교 |
| 저장 | 개별 저장 · 순차 저장 · ZIP 일괄 저장(ZIP도 브라우저에서 직접 생성) |

### 프리셋 4종

| 프리셋 | 긴 변 상한 | 포맷 | 품질 | 목표 용량 |
|---|---|---|---|---|
| 네이버 블로그·카페 | 1200px | WebP | 82% | — |
| 스마트스토어·쇼핑몰 | 1000px | JPEG | 85% | — |
| 서류·증명사진 제출 | 800px | JPEG | 85% | 300KB 이하 자동 |
| 초경량 웹용 | 1600px | WebP | 75% | — |

- **가로(긴 변)**: 가로 사진은 가로가, 세로 사진은 세로가 기준입니다(3024×4032 → 900×1200). 원본보다 크게 늘리지 않습니다.
- 프리셋 값은 흔히 쓰이는 기준이며, 접수처가 정한 조건이 있으면 세부 설정에서 직접 맞추면 됩니다.

## 2. 목표 용량(KB) 자동 맞춤 방식

```
1) 현재 해상도에서 품질 10 → 100 사이를 이진 탐색 (보통 7~8회 인코딩)
   · 목표 이하가 되는 "가장 높은 품질"을 고른다
2) 품질 10에서도 목표를 넘으면 해상도를 85%씩 줄이고 다시 탐색 (최대 8회, 긴 변 200px까지)
3) 그래도 안 되면 "목표 미달 · 최소 XXXkb"로 사실대로 표시한다
```

- PNG는 품질 개념이 없어 2)만 수행합니다(해상도로 맞춤).
- 인코딩 결과는 매번 `blob.size`로 실제 바이트를 재므로, 브라우저 이미지 엔진이 달라도 목표를 넘지 않습니다.

## 3. EXIF·GPS 제거

1. 원본 바이트를 직접 파싱해 **EXIF(제조사·모델·촬영일시·GPS 좌표)** 를 먼저 읽어 화면에 알려 줍니다 (`probeImage` → `readExif`).
2. 원본을 그대로 전달하지 않고 **캔버스에 다시 그려 새 파일을 만듭니다.** 새 파일에는 픽셀만 들어가므로 EXIF·GPS·XMP 블록이 남지 않습니다.
3. 만들어진 파일을 **다시 스캔**(`scanForMetadata`)해 `EXIF`/`XMP`/`IPTC` 문자열이 없으면 `메타데이터 없음`, 있으면 `메타데이터 잔존(EXIF)` 경고를 표시합니다.

> 원본 파일은 읽기만 하고 수정하지 않습니다. 결과 파일명은 `원본이름 + 접미사(기본 -min) + 확장자`입니다.

## 4. 로컬에서 확인하기

```bash
cd web-tools/image-tools
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/index.html
```

`index.html`을 더블클릭해도 동작합니다(외부 요청 없음). 서버 없이 `file://`로 열어도 Canvas·다운로드·ZIP이 모두 로컬에서 동작합니다.

## 5. 배포하기 (1·2호와 같은 방식)

1. `yunhaer` 계정에 `image-tools` 저장소를 만들고 이 폴더의 파일을 `main` 루트에 올립니다.
   ```bash
   git clone https://github.com/yunhaer/image-tools.git
   cp web-tools/image-tools/{index.html,privacy.html,og-image.png,robots.txt,sitemap.xml,README.md} image-tools/
   cd image-tools && git add . && git commit -m "feat: 이미지 용량·리사이즈·포맷 변환기" && git push origin main
   ```
2. 저장소 **Settings → Pages** → Source: `Deploy from a branch` / `main` / `/ (root)` → Save
   (또는 `gh api -X POST repos/yunhaer/image-tools/pages -f source[branch]=main -f source[path]=/`)
3. 1~2분 뒤 <https://yunhaer.github.io/image-tools/> 접속 확인.

- 저장소 이름을 `image-tools`가 아닌 다른 이름으로 만들면 **주소 5곳**(`index.html`의 `canonical`·`og:url`·`og:image`·`twitter:image`, `privacy.html`의 `canonical`, `robots.txt`의 `Sitemap`, `sitemap.xml`의 `loc`, JSON-LD의 `url`·`@id`)을 함께 바꿔야 합니다.
- 배포 후 1호(`stock-calc`)·2호(`dilution-sim`) 하단에 3호 링크를 추가하면 내부 링크가 완성됩니다(3호는 이미 두 곳을 링크하고 있습니다).

## 6. 애드센스 넣는 위치

`index.html`에서 `class="ad-slot"`을 찾으면 3곳입니다. ① 프리셋 아래 ② 비교 카드 아래(인라인 250px) ③ FAQ 아래.

```html
<!-- 자리 표시를 아래로 교체 -->
<div class="ad-slot" style="min-height:auto;border:0;background:transparent;">
  <ins class="adsbygoogle"
       style="display:block"
       data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
       data-ad-slot="1234567890"
       data-ad-format="auto"
       data-full-width-responsive="true"></ins>
  <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
</div>
```

**승인 전에는 광고 코드를 넣지 마세요.** 심사에서는 `privacy.html`(개인정보처리방침)과 본문 분량을 확인합니다.

## 7. 검증

```bash
# 1) 동작 검증 — 실제 index.html을 파싱해 미니 DOM을 만들고 페이지 스크립트를 그대로 실행
node web-tools/image-tools-tests/run_tests.js
node web-tools/image-tools-tests/run_tests.js --dump        # 초기 화면 텍스트만 출력

# 0) 전체 한 번에 (동작 → ZIP → 정적)
sh web-tools/image-tools-tests/run_all.sh

# 2) 정적 검증 — 마크업/SEO/외부 의존성/파일 구성/스크립트-id 연결
python3 web-tools/image-tools-tests/check_static.py

# 3) ZIP 검증 — 페이지가 만든 ZIP을 표준 zipfile로 열어 CRC·이름·크기 확인
python3 web-tools/image-tools-tests/verify_zip.py

# 픽스처·썸네일 재생성 (PIL 필요)
python3 web-tools/image-tools-tests/make_fixtures.py
python3 web-tools/image-tools-tests/make_og.py
```

`run_tests.js`는 외부 패키지 없이 Node 내장 모듈(fs·vm)만 씁니다. 브라우저가 없으므로 캔버스는
"품질이 낮을수록 용량이 작아지는 결정적 인코더"로 대체하고, **이미지 바이트는 `make_fixtures.py`가 PIL로 만든 실제
JPEG/PNG/WebP/GIF 파일**을 씁니다. 해상도 기대값도 PIL이 알려준 값(`fixtures/expected.json`)과 대조합니다.

| 검증 | 내용 |
|---|---|
| 동작 224개 항목 | 실제 픽스처 판독(JPEG SOF·PNG IHDR·WebP VP8/VP8L/VP8X·GIF·HEIC), EXIF 제조사/모델/촬영일시/GPS 좌표, 메타데이터 스캔(JPEG·PNG eXIf), 해상도 계산 5모드·캔버스 한도, 파일명 정리, CRC32, ZIP 구조, 품질 이진 탐색, 목표 달성/불가 판정, 프리셋 4종, 품질·포맷·리사이즈·목표용량 컨트롤, 4장 일괄 처리, 비교 슬라이더, 개별/순차/ZIP 저장, 행·전체 삭제, 오류 방어(이미지 아님·HEIC), 메타데이터 잔존 경고 |
| 정적 88개 항목 | 태그 짝, id 중복, 외부 리소스 0개, 스크립트가 참조하는 id 존재, JSON-LD(WebApplication+FAQPage 7문항)와 화면 FAQ 개수 일치, title/description 길이, canonical/OG/twitter, 애드센스 자리 3곳, 프리셋 값, 동적 클래스 CSS 정의, 반응형·다크모드, privacy/robots/sitemap/og-image 파일과 크기, README 링크 |
| ZIP 25개 항목 | CRC, 항목 수, 이름(한글 포함) 왕복, store 방식, UTF-8 플래그, 항목 크기 |

최근 실행 결과: `RUN PASS 224 / FAIL 0` · `ZIP PASS 25 / FAIL 0` · `STATIC PASS 88 / FAIL 0` (합계 337개).

실행 결과는 각 스크립트 마지막 줄(`RUN PASS / FAIL`, `STATIC PASS / FAIL`, `ZIP PASS / FAIL`)로 확인합니다.
**2026-12-16 라이브 배포 후 실제 브라우저(Windows Chrome)에서 검증했습니다.** 픽스처 `photo-gps.jpg`(EXIF GPS 포함)를 1200px WebP 82%로 변환해 699KB → 148KB(−79%), 내려받은 파일을 다시 열어 확인한 결과 WebP 1200×900·EXIF 블록 0, ZIP 3장 풀림·CRC 정상, 서류 프리셋(800px·300KB 자동)은 3장 모두 300KB 이하(266/267/51KB)로 확인했습니다. 다만 모바일 폭·다크모드는 CSS 분기만 확인하고 실제 기기 화면에서는 아직 보지 못했습니다.

## 8. 주의

- **HEIC**: 브라우저가 열 수 있을 때만 변환됩니다(최신 iOS 사파리 가능, 크롬·엣지 대개 불가). 열리지 않으면 안내 문구로 JPG 촬영을 권합니다.
- **PNG**: 사진에는 권하지 않습니다(용량이 커질 수 있음). 투명 배경이 필요한 그래픽용입니다.
- **작은 사진**: 원본보다 늘리지 않으므로 결과가 원본보다 커질 수 있고, 그때는 절감률을 `+N%`(빨강)로 표시합니다.
- **캔버스 한도**: 긴 변 12,000px·면적 6,000만 픽셀을 넘으면 자동으로 줄이고 `캔버스 한도로 축소` 배지를 답니다.
- 변환 품질·용량은 기기·브라우저의 이미지 엔진에 따라 조금씩 다릅니다. 제출 전 접수처 조건을 확인하도록 안내 문구를 유지해 주세요.
