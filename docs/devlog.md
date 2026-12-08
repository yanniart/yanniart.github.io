# 개발 기록

## ▶ 다음 세션 시작점 (2026-12-08 기준)
현재 상태: 운영 = main(GitHub Pages, Work PC·태블릿 카드 두 줄 + 한 줄 설명 + 사진 위 태그, 웹 카드 11장 Gnothi·GrantBell 포함, 시니톡 실제 화면 이미지 + 링크, GrantBell AI 요약 태그)
배포 끝 (2026-12-08, feat/sinitalk-link 병합) — 다음 할 일 없음, 새 작업은 사용자 요청으로
로컬 실행: `python -m http.server 5500` → `http://localhost:5500/` (Claude 미리보기: `C:\vibe\.claude\launch.json`의 `yanniart-site`)

남은 일 (우선순위 순)
- 없음 (계획된 할 일 모두 끝남 — 새 작업은 사용자 요청으로)
- 작업 계획 없음으로 정리(2026-12-02): 빈 화면 캡처 재촬영(비밀 일기장·스마트가계부·하루 칼로리), VISUAL Netlify 링크 수정, 375px 태그 4개 카드 두 줄 넘침
- 작업 방식: 새 작업은 브랜치에서, main 반영·푸시는 요청 시에만
- 카드 추가 규칙: 설명은 약 20자 한 줄(PC 카드 폭 300에서 넘치면 …로 잘림), 태그는 3~4개

## 2026-12-08 · 시니톡 카드에 링크 추가 (브랜치 `feat/sinitalk-link`)
- `index.html` 시니톡 카드: "개발중" 배지를 링크 `https://senitalk.duckdns.org/`로 교체 (배지와 링크가 같은 자리에 겹쳐서 배지 제거)
- 확인: 로컬 미리보기(5500) — 첫 카드 시니톡에 링크 있음, 배지 없음, 링크 위치 absolute(다른 카드와 같음)
- 추가: GrantBell 태그에 "AI 요약" 추가 (Next.js · 공고 자동 수집 · AI 요약 · Vercel, 처음 "AI 정리"에서 이름 변경). 확인: 태블릿 폭·375px 모두 태그 한 줄, 카드 안에 들어감, 가로 넘침 없음
- 배포: 2026-12-08 main 병합(feat/sinitalk-link)

## 2026-12-08 · Work에 GrantBell 카드 추가 + VISUAL·ClassBoardKit 순서 변경 (브랜치 `feat/work-grantbell`)
- 웹·모바일 앱 탭에 GrantBell 추가 (탭 숫자 10 → 11). 링크 `https://grant-bell.vercel.app/`, 설명 "중장년 창업 지원사업 소식 모음", 태그 Next.js · 공고 자동 수집 · Vercel (사이트 화면 기준 추정)
- 이미지 `images/work/grantbell.webp`: 헤드리스 Chrome(새 프로필) `--window-size=1280,800`으로 첫 화면 캡처 → PIL WebP(q80, 50KB)
- 순서: HTML에서 해봄 뒤에 GrantBell, 그다음 사용자 요청으로 VISUAL·ClassBoardKit 자리 교환. PC 결과 — 위 줄 시니톡·시니어놀이터·해봄·BookReRa·VISUAL·MyTask / 아래 줄 Gnothi·AiCopyWriting·GrantBell·ClassBoardKit·Digit Recognizer
- 확인: 로컬 미리보기(5500) — 카드 11장·탭 11, 이미지 1280×800 로드, 위 두 줄 순서 측정 / 375px — 설명 잘림 없음, 태그 한 줄, 가로 넘침 없음
- 남은 것: 설명·태그는 추정이라 사용자 확인 필요
- 배포: 2026-12-08 main 병합(feat/work-grantbell)

## 2026-12-06 · 시니톡 카드 이미지를 실제 화면으로 교체 (브랜치 `fix/tablet-skill-deco`)
- `images/work/sinitalk.webp` (1280×800, 68KB): 사용자 캡처 2장(어르신 대화 화면 · 보호자 안부 확인 화면, 각 약 953×2000 폰 프레임)을 PIL로 합성 — 크림색 배경 + 옅은 청록 번짐, 두 폰을 ±5° 기울여 나란히, 그림자. 원본 캡처는 저장소에 넣지 않음
- `index.html` 시니톡 img 경로·크기(640×400 → 1280×800)·alt 변경, 임시 `images/work/sinitalk.svg` 삭제
- 확인: 로컬 미리보기(5500) — 이미지 1280×800 로드, 카드에 정상 표시
- 남은 것: 375px 화면 미확인 / "개발중" 배지가 보호자 화면 아래 끝을 조금 가림
- 배포: 2026-12-06 main 병합(fix/tablet-skill-deco)

## 2026-12-02 · 남은 일 정리 (브랜치 `fix/tablet-skill-deco`)
- 사용자 확인: 태블릿 Skill 점선 장식 겹침 없음(수정 불필요), About 반짝이·Work 물결선 위치 확인 완료
- 작업 계획 없음으로 정리: 빈 화면 캡처 재촬영, VISUAL 링크 수정, 375px 태그 4개 카드 두 줄 넘침
- 남은 것: 시니톡 실제 화면 교체(차후)

## 2026-12-02 · Work에 Gnothi 카드 추가 + 웹 카드 순서 변경 (브랜치 `feat/work-gnothi`)
- 웹·모바일 앱 탭에 Gnothi 추가 (탭 숫자 9 → 10). 링크 `https://gnothi.vercel.app/`, 설명 "AI가 묻고 내가 답하는 철학 문답록", 태그 Next.js · Supabase · AI 문답 (`C:\vibe\gnothi` PRD·TRD 기준)
- 이미지 `images/work/gnothi.webp`: 사용자 캡처(1920×1080)에서 윗부분 768×480(16:10) 잘라 1280×800 확대 → PIL WebP(q82, 36KB). 해봄과 같은 확대 구도
- 순서(사용자 지정): PC 위 줄 시니톡·시니어놀이터·해봄·VISUAL·Digit Recognizer / 아래 줄 Gnothi·AiCopyWriting·BookReRa·ClassBoardKit·MyTask. grid가 위→아래→다음 열로 채우므로 HTML은 위·아래 번갈아 배치
- 확인: 로컬 미리보기 1366×768 — 위·아래 줄 카드 이름이 지정 순서와 일치, 이미지 1280px, 탭 10 / 375px — 설명·태그 한 줄, 가로 넘침 없음
- 남은 것: 휴대폰(한 줄)에서는 번갈아 순서(시니톡→Gnothi→시니어놀이터→…)로 보임 — 휴대폰 순서를 따로 원하면 CSS `order` 필요
- 배포: 2026-12-02 main 병합(feat/work-gnothi)

## 2026-11-30 · Work PC·태블릿 카드 두 줄 + 옆 스크롤 (브랜치 `feat/work-two-rows`)
- 768px 이상: `.work-track`을 grid(`grid-auto-flow: column`, 2행)로, 카드 폭 360→300. 순서는 위→아래→다음 열(HTML 순서 그대로). 휴대폰은 한 줄 그대로
- 높이 확보: 탭 줄 y 168→136, 카드 영역 y 228→190 (슬라이드 1366×768 좌표)
- 설명: 12개 카드 문구를 약 20자 한 줄로 줄임(휴대폰도 같은 문구). PC 글자 .85em, 넘치면 …
- 기술 태그: PC·태블릿에서 사진 왼쪽 위에 겹쳐 한 줄(.55em = 1366 기준 11px, 굵게, 흰 배경, 넘치면 오른쪽 자름)
- ◀▶ 버튼: 카드 두 줄의 세로 가운데 (JS는 그대로 — 한 번에 한 열씩 이동)
- 검토 후 버린 안: Work만 슬라이드보다 길게(한 화면 한 장 규칙 깨짐), 설명 두 줄 + 사진 16:9(문구 줄이기로 대체)
- 확인: 로컬 Chrome(iframe 크기 지정)으로 1366×768·1024·900·768·375 측정 — 두 줄이 화면 안(1366에서 카드 끝 756/768), 설명 잘림 0, 태그 한 줄·잘림 0(17장), 가로 넘침 없음, 375는 기존과 같음
- 남은 것: 실제 손 확인(◀▶·트랙패드 스크롤) / 768 세로 태블릿에서 태그 글자 약 6px로 작음 / 1366×768에서 아래 여백 12px로 빠듯함 / 버튼이 가운데보다 5px 아래(스크롤 막대 자리)
- 배포: 2026-11-30 main 병합(feat/work-two-rows)

## 2026-11-30 · Work에 해봄 카드 추가 (브랜치 `feat/work-haebom`)
- 웹·모바일 앱 탭, 시니어놀이터와 ClassBoardKit 사이에 추가 (시니어 서비스끼리 모음). 탭 숫자 8 → 9
- 링크 `https://haebom-sage.vercel.app/`, 설명·태그는 `C:\vibe\senior-haebom` README·PRD·TRD 기준
- 이미지 `images/work/haebom.webp`: 사용자가 찍은 PC 화면(1920×1080, 도장 1개 상태)에서 가운데 960×600(16:10) 잘라 1280×800으로 확대 → PIL WebP(q82, 26KB). 원본 PNG는 저장소에 넣지 않음
- 태그: Vanilla JS · 시나리오 엔진 · localStorage (Vercel까지 4개면 375px에서 두 줄로 넘쳐 제외)
- 확인: 로컬 1366×768·375px 헤드리스 Chrome — 카드 순서·이미지(1280px)·탭 숫자 9 정상, 태그 한 줄(전 카드 높이 동일), 가로 넘침 없음
- 남은 것: 실제 브라우저 손 확인(◀▶·스와이프)은 위 남은 일 1번에 포함 / 레이아웃 두 줄 변경은 남은 일 7번
- 배포: 2026-11-30 main 병합(feat/work-haebom)

## 2026-11-25 · Work에 AiCopyWriting 카드 추가 (브랜치 `feat/work-copywriting`)
- 웹·모바일 앱 탭, BookReRa와 VISUAL 사이에 추가. 탭 숫자 7 → 8
- 링크 `https://copywriting-gilt.vercel.app/generate` (로그인 필요 화면 → 비로그인 방문자는 랜딩으로 이동)
- 이미지 `images/work/copywriting.webp`: 헤드리스 Chrome(새 프로필=비로그인)으로 랜딩 화면 1280×800 캡처 → PIL WebP(q80, 48KB)
- 태그: Next.js · Supabase · Gemini API · 토스페이먼츠
- 확인: PC·375px 카드 순서·이미지·설명 정상, 가로 넘침 없음

## 2026-11-22 · Work에 BookReRa 카드 추가 (브랜치 `feature/work-bookrera` → main 반영·푸시, 브랜치 삭제)
- 웹·모바일 앱 탭, ClassBoardKit과 VISUAL 사이에 추가. 탭 숫자 6 → 7
- 이미지 `images/work/bookrera.webp`: 헤드리스 Chrome `--screenshot --window-size=1280,800`으로 메인 화면 캡처 → PIL WebP(q80, 35KB)
- 설명 끝 "공감순 정렬"은 사용자 요청으로 뺌
- 태그: Next.js · Supabase · 카카오 도서 API · Vercel. "개발중" 배지 없음
- 확인: PC 1366×768 · 375px 모두 카드 순서·이미지·태그 정상, 가로 넘침 없음
- 참고: BookReRa는 아직 검색엔진 노출 차단 상태(robots). 링크로 들어가는 데는 문제 없음

## 2026-11-19 · Work 구역 전면 교체: 작품 카드 + 좌우 스크롤 (브랜치 `feature/work-projects` → main 반영·푸시 완료, 724fe19)

### 결정 사항
- Work & Experience = 경력 카드 3개 → **만든 작품 카드 14개** (노션 「작업웹앱 정리」 기반)
  - 탭 2개: `웹·모바일 앱 6` / `앱스크립트 8`, 탭마다 카드 한 줄을 좌우로 스크롤 (`scroll-snap`, 라이브러리 없음)
  - 카드 = 대표사진(16:10) · 제목 · 한 줄 설명 · 기술 태그 3~4개
  - 사진 오른쪽 아래에 `링크`(배포 웹앱, 흰 바탕) 또는 `개발중`(빨간 바탕) 배지를 겹쳐 표시 (`.work-thumb`)
  - 링크는 배포 웹앱 5개만 (`링크`, 새 창). 시니톡은 `개발중` 배지(첫 번째 카드). 앱스크립트 8개는 링크 없음
    (깨진 URL·일기장 개인정보·Gemini 사용 비용 문제를 피하려고)
  - PC: 카드 폭 360(슬라이드 기준) → 3장 + 4번째가 살짝 보임, ◀▶ 버튼으로 한 장씩. 휴대폰: 카드 폭 80%
  - ◀▶ 버튼은 카드 줄 좌우 끝(사진 높이 가운데)에 걸쳐 두고, 마우스를 올리거나 키보드로 들어왔을 때만 보임.
    맨 앞/끝이면 그쪽 버튼 숨김, 터치 화면(`hover: none`)은 버튼 없이 손가락으로 넘김
  - 탭은 `role="tab"` + ←/→ 키 이동, 카드 줄은 `tabindex="0"`로 키보드 스크롤 가능 (`js/main.js` 아래쪽)
- 경력은 About 제목 밑 한 줄로 옮김: `IT 개발 11년 · 컴퓨터 교육 2년 · 바리스타 7년` (`.about-career`)
- 사진: 처음엔 임시 SVG → 시니톡 빼고 13개 모두 실제 화면(WebP)으로 교체 완료 (아래 참고)
- `css/base.css`에 `.sr-only`(화면낭독기 전용 글자) 추가
- 같은 브랜치에 함께 들어간 미커밋 수정: About 항목 10개로 줄이고 창 85%, Skill AIX 항목 5개 추가·박스 높이 조정

### 확인 결과
- HTML 태그 짝·중복 id·이미지 경로·JS 문법 자동 점검 통과
- 브라우저 화면 확인은 아직 (헤드리스 스크린샷 권한 막힘)

### 다음 작업
- [ ] 브라우저에서 직접 확인: `python -m http.server 5500` → `http://localhost:5500/#work`
  - PC 1366×768: 카드 아래가 슬라이드 밖으로 넘치지 않는지 (카드 줄 y 228, 넘치면 `page-work.css`의 `--y`·카드 폭 360 줄이기)
  - 375px: 탭 2개가 한 줄에 들어가는지, 손가락으로 카드 넘기기
  - PC: 카드 줄에 마우스 올리면 ◀▶가 좌우 끝에 나타나는지, 버튼 높이가 사진 가운데인지
  - About 경력 한 줄 위치(`page-about.css` `.about-career` y 380)
- [x] 배포 웹앱 5개 진짜 화면으로 교체 (2026-11-19): `images/work/{senior-play,classboardkit,visual,mytask,digit}.webp`
  - 규격: 1280×800(16:10) WebP, 장당 20~60KB. `index.html`은 `width="1280" height="800"`, alt에서 "(임시 이미지)" 제거
  - 캡처: 헤드리스 Chrome + CDP(Node 내장 WebSocket, 라이브러리 없음). ClassBoardKit은 「퀴즈·게임」 템플릿,
    MyTask는 예시 할 일 6개(2개 완료), Digit은 숫자 7을 그린 상태, VISUAL은 Netlify 배지 제거 후 캡처
- [x] 앱스크립트 8개 교체 (2026-11-19): 사용자 전체화면 캡처(1920×1080) → 브라우저 상단·작업표시줄 잘라
  16:10(원본 x224 y122 폭1456) → `images/work/<이름>.webp` 1280×800. 날씨는 API 키 칸 흐림 처리
- 시니어놀이터(모임 찾기 화면)·ClassBoardKit(모둠 활동 템플릿)은 사용자 캡처로 다시 교체. ClassBoardKit은 화면 전체 폭을 써서
  자르지 않고 폭 맞춤 + 위아래를 앱 배경색으로 채움
- 시니톡은 임시 SVG 유지 (사용자 결정)
- [ ] 다시 찍으면 좋은 것 (빈 화면): 비밀 일기장(분석 탭 전부 "기록 없음"), 스마트가계부(차트 "내역 없음"·잔액 마이너스),
  하루 칼로리(목표 비어 있음). 새로 찍은 PNG를 `images/` 에 넣으면 같은 방식으로 교체
- [x] 안 쓰는 파일 삭제: 임시 SVG 13개(시니톡 제외), 원본 PNG 10개(커밋 전이라 저장소엔 없음), `images/work-{it,edu,cafe}.jpg`
- [ ] VISUAL 주소(`cute-daffodil-76cbcb.netlify.app`) 사이트 이름 바꾸면 링크 수정
- [x] main 반영·푸시 완료 (2026-11-19, 724fe19)

## 2026-11-19 · 한 페이지 스크롤 구조로 변경 (브랜치 `feature/one-page-scroll` → main 반영)

### 결정 사항
- 5개 페이지를 `index.html` 한 장에 섹션으로 합침: `#home` → `#about` → `#work` → `#skill` → `#contact`
  - 섹션 = `<section class="screen" id="...">` 안에 기존 Canva 슬라이드 `<div class="slide">`
  - PC(768px 이상)는 섹션마다 화면 한 장 높이, 슬라이드를 가운데 배치
- 상단 메뉴: `Home / About / Work / Skill / Contact`를 (Home은 2026-11-19 추가) 오른쪽 위에 고정(`.site-header`, `position: fixed`)
  - 지금 보고 있는 섹션 메뉴는 포인트 색 (`js/main.js`, IntersectionObserver)
  - 기존 가운데 메뉴(.top-nav)와 H/A/W/S/C 미니 메뉴(.mini-nav)는 삭제
- 섹션별 CSS 파일(`css/page-*.css`)은 그대로 두고 선택자 앞에 `:where(#섹션id)`를 붙임
  - `:where()`는 점수(우선순위)를 0으로 만들어서, 예전 페이지별 CSS와 같은 우선순위로 동작해요.
    `#about .x`처럼 쓰면 휴대폰용 `width`가 PC 배치를 덮어써서 화면이 깨져요.
- 제목 단계: 페이지 전체에 h1은 Home 제목 하나, 섹션 제목은 h2, 카드/박스 제목은 h3
- ~~`about.html` 등 예전 주소 4개는 `index.html#섹션`으로 자동 이동하는 파일로 남김~~
  → 2026-11-19 변경: 사이트 안에서 쓰이지 않아 삭제하기로 함 (사용자가 직접 삭제)
- About 제목의 반짝이를 제목 글자 왼쪽 위에 붙임, About 물결선은 삭제 (2026-11-19, 좌표는 글자 폭 추정값 → 화면 보고 미세 조정 필요)
- Work 제목 밑 장식을 물결선(`wave-line.svg`)으로 바꿔 제목 끝 "ENCE" 바로 밑에 글자와 안 겹치게 배치(원래 크기, PC x 753.4, y 94, 폭 273.2), `wave-underline.svg`는 삭제 (2026-11-19)
- Skill 섹션의 빨간 점선 장식은 고정 메뉴와 겹쳐서 왼쪽으로 조금 옮김 (x 1013.9→985, y 19.1→24)

### 확인 결과
- PC 1366×768, 모바일 375×812에서 섹션 5개 모두 표시, 가로 스크롤 없음, 메뉴 강조 정상

### 다음 작업
현재 상태: main에 반영·푸시 완료 (GitHub Pages로 배포됨). 남은 건 화면 확인과 미세 조정.

- [ ] 실제 브라우저에서 메뉴 클릭 → 부드러운 스크롤 직접 확인
  - 실행: `python -m http.server 5500` → `http://localhost:5500/` (`.claude/launch.json`에 설정 있음)
  - 부드러운 스크롤은 `css/base.css`의 `html { scroll-behavior: smooth; scroll-padding-top: var(--header-h); }`
- [ ] 태블릿 폭(768 / 900 / 1024px)에서 Skill 섹션 점선 장식이 메뉴와 겹치는지 확인
  - Home 메뉴 추가로 메뉴가 왼쪽으로 더 길어져서 겹칠 가능성 커짐
  - 겹치면 `css/page-skill.css`의 `.deco-dashes` `--x`(지금 985)를 더 줄이기
- [ ] About 반짝이, Work 물결선 위치를 화면 보고 미세 조정 (좌표가 글자 폭 추정값)
- 참고: 헤드리스 Chrome 자동 스크린샷은 Claude Code 권한 설정에서 막혀 있음 → 직접 확인하거나 권한 허용 필요
- 작업 방식: 새 작업은 브랜치에서 하고, main 반영·푸시는 요청 시에만

### 완료
- 예전 주소 HTML 4개 삭제, 브랜치 커밋, main 반영·푸시 (2026-11-19)
- 원격 main에 있던 "경력 10년 → 11년" 수정(`work.html`)은 파일이 삭제돼서 `index.html` Work 카드에 옮겨 반영

## 2026-11-19 · 안 쓰는 파일 검토

### 결과
- 지울 것: 예전 주소용 HTML 4개뿐 (위 결정 참고)
- 그대로 둘 것 (모두 사용 중): CSS 클래스·변수, 글꼴 3개, `images/deco/` 장식 11개, 사진 3개
  - `box-frame.svg`는 HTML이 아니라 `css/page-skill.css`에서 씀 → 지우면 안 됨
- 섹션별 CSS 5개(`page-*.css`)는 합치지 않고 유지 (섹션별로 찾아 고치기 편함)
