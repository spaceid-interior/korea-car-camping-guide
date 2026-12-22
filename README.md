# 전국 차박·캠핑 가이드

전국 노지·캠핑장 20곳과 주변 맛집·카페·편의점 83곳을 담은 무료 웹 가이드입니다.
(Korea Car Camping & Campgrounds Guide)

- 한국어: https://spaceid-interior.github.io/korea-car-camping-guide/
- English: https://spaceid-interior.github.io/korea-car-camping-guide/en/

## 수록 내용

- 차박 명소 **20곳** — 차박 허용 여부(가능·주의·금지·유료), 상태 기준일, 화장실·개수대·전기 시설, 메모
- 도장판 — 다녀온 차박지에 도장을 찍으면 진행률이 표시됩니다 (브라우저 `localStorage` 저장)
- 검색·권역 필터·특징 필터(바다뷰·강·산뷰·화장실·개수대·전기·무료)
- **한국어 원명·주소 복사** 버튼과 **네이버 지도·카카오맵·구글 지도** 링크
- 주변 맛집·카페·편의점·마트 **83곳** — 명소별 보기, 평점, 주소, 전화, 거리, 지도 링크
- 차박 준비물 체크리스트 **17개**와 차박 매너·안전 수칙
- 차박 추천 장비 **카테고리 12종** — 확인된 제휴 링크·가격이 없으면 구매 링크를 넣지 않습니다
- 한국어 기본 + 상단 `한국어 / EN` 전환 (`en/index.html`)

## 파일 구성

- `index.html` — 한국어 가이드 (단일 파일, 외부 의존성 없음)
- `en/index.html` — English guide (single file; Korean place names and addresses kept for map search)
- `favicon.svg`, `og-image.png`, `og-image-en.png`, `robots.txt`, `sitemap.xml`, `.nojekyll`
- `README.md`

## 데이터·수정 방법

명소·주변 장소 데이터는 `work/car_camping_data/data.json`에서 `work/car_camping_web_tools/build_site.py`로 생성합니다. 영문 번역은 `work/car_camping_web_tools/translations.py`에 있습니다.

도장·메모·체크리스트는 서버로 전송되지 않고 방문자의 브라우저(`localStorage`)에만 저장됩니다.

## 출처·주의

2026년 12월 기준 공개 자료와 지도 실측 정보입니다. 차박 허용 여부·요금·시설은 지자체와 현장 안내에 따라 달라질 수 있으니 출발 전에 확인하세요.
