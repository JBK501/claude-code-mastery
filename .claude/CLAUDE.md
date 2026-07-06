# CLAUDE.md

이 파일은 Claude Code(claude.ai/code)가 이 저장소에서 작업할 때 따를 지침을 제공합니다.

---

# 추가 지침

- git 워크플로우 @docs/git-instructions.md
- 프로젝트 개요 /README.md

## 언어 및 커뮤니케이션 규칙

이 프로젝트에서의 모든 커뮤니케이션과 개발 표준:

- **기본 응답 언어**: 한국어
- **코드 주석**: 한국어로 작성
- **커밋 메시지**: 한국어로 작성
- **문서화**: 한국어로 작성
- **변수명/함수명**: 영어 (코드 표준 준수)

**예시:**

```javascript
// 사용자 정보를 저장하는 함수
function saveUserProfile(userData) {
  localStorage.setItem("userProfile", JSON.stringify(userData));
}
```

---

## 프로젝트 개요

HTML5, CSS3, JavaScript, TailwindCSS를 사용하여 개발자 포트폴리오 웹 이력서를 구축하는 프로젝트입니다. 빌드 단계가 필요 없는 순수 정적 웹 애플리케이션으로, 부드러운 애니메이션, 다크모드 지원, 모바일 반응형 디자인을 특징으로 합니다.

전체 개발 계획은 `ROADMAP.md`를 참조하세요.

---

## 빠른 시작

**빌드 단계 없음** — 이것은 TailwindCSS CDN을 사용하는 순수 HTML/CSS/JS 애플리케이션입니다.

### 로컬 실행:

```bash
# 방법 1: 브라우저에서 직접 열기
# index.html을 브라우저로 열기

# 방법 2: 로컬 서버 실행
python -m http.server 8000
# http://localhost:8000 방문

# 방법 3: VS Code Live Server 사용 (추천)
# VS Code 확장: Live Server 설치 후 index.html에서 우클릭 > "Open with Live Server"
```

### 개발 환경:

- HTML, CSS, JavaScript 파일 직접 편집
- 브라우저 DevTools (F12)에서 JavaScript 디버깅
- TailwindCSS 클래스는 즉시 적용 (CDN으로 로드)

---

## 프로젝트 구조

```
web-resume/
├── index.html              # 시맨틱 HTML 섹션들이 포함된 메인 파일
├── styles/
│   ├── style.css           # TailwindCSS 지시어 + 커스텀 유틸리티
│   └── animations.css      # 커스텀 애니메이션 및 트랜지션
├── js/
│   ├── main.js             # 초기화 및 이벤트 리스너
│   ├── scroll.js           # 스크롤 애니메이션 및 네비게이션
│   └── theme.js            # 라이트/다크모드 토글
├── assets/
│   ├── images/
│   │   ├── profile.jpg     # 히어로 섹션 프로필 사진
│   │   └── project-*.jpg   # 프로젝트 썸네일
│   └── icons/              # SVG 또는 아이콘 파일
├── README.md               # 프로젝트 문서
└── ROADMAP.md              # 개발 단계 및 체크리스트
```

---

## 아키텍처 및 디자인 패턴

### 핵심 섹션 (HTML 기반)

이력서는 시맨틱 HTML 섹션으로 구성됩니다:

1. **네비게이션** — 고정/스티키 헤더 및 부드러운 스크롤 링크
2. **히어로** — 프로필 이미지 및 행동 유도 버튼이 포함된 전체 너비 소개
3. **자기소개** — 경력 요약 및 주요 성과
4. **기술** — 카테고리별 기술 스택 및 시각적 표시
5. **프로젝트** — 프로젝트 카드 (설명, 링크, 기술 태그)
6. **경력** — 직무 경력 (타임라인 또는 카드 형식)
7. **학력** — 학위 및 자격증
8. **연락처** — 이메일, 소셜 링크, 선택적 문의 양식

### 스타일링 전략

- **TailwindCSS (CDN)** — 레이아웃, 간격, 색상, 반응형 브레이크포인트용 유틸리티 클래스
- **커스텀 CSS** — 애니메이션, 호버 효과, 트랜지션, 다크모드 오버라이드
- **모바일 우선 접근법** — 기본 스타일은 모바일, `sm:`, `md:`, `lg:`, `xl:` 브레이크포인트로 확장
- **CSS 변수** — `:root`에서 테마 색상 정의하여 라이트/다크 전환 용이

### JavaScript 모듈

1. **main.js** — DOM 준비, 모듈 초기화
2. **scroll.js** — 부드러운 네비게이션, 페이드인 애니메이션용 스크롤 이벤트 리스너
3. **theme.js** — 다크모드 토글, 사용자 선호도의 localStorage 저장

### 데이터 흐름

```
사용자 상호작용 (네비게이션 클릭, 테마 토글)
    ↓
이벤트 핸들러 (scroll.js 또는 theme.js)
    ↓
DOM 업데이트 (클래스 추가/제거, HTML 수정)
    ↓
CSS 애니메이션/트랜지션 트리거
    ↓
사용자에게 시각적 피드백
```

---

## 일반적인 개발 작업

### 새로운 프로젝트 카드 추가

1. 프로젝트 섹션에 HTML 구조 추가 (기존 카드 복사)
2. 프로젝트 제목, 설명, 이미지, 기술 태그 업데이트
3. 깃허브/라이브 데모 `href` 링크 업데이트
4. 스타일링은 기존 Tailwind 클래스로 처리됨

### 스크롤 애니메이션 구현

1. 요소에 애니메이션 클래스 추가 (예: `.fade-in-up`)
2. `animations.css`에서 키프레임 정의
3. `scroll.js`에서 요소 가시성 감지 및 애니메이션 트리거
4. Intersection Observer API를 사용하여 효율적인 스크롤 감지

### 색상 체계 변경

1. `styles.css` `:root` 선택자에서 CSS 변수 수정
2. `@media (prefers-color-scheme: dark)` 블록에서 다크모드 색상 업데이트
3. TailwindCSS 유틸리티 색상 (text-blue-500, bg-gray-800 등)이 필요하면 커스텀 클래스로 오버라이드

### 다크모드 토글 UI 추가

1. HTML의 네비게이션에 토글 버튼 추가
2. `theme.js`에서 버튼 클릭 리스너 추가, `<html>` 또는 `<body>`에 `dark` 클래스 토글
3. localStorage에 사용자 선호도 저장
4. 페이지 로드 시 localStorage에서 선호도 복원
5. CSS 미디어 쿼리가 폴백으로 시스템 선호도 처리

---

## 핵심 컨벤션

- **파일명**: 케밥케이스 (kebab-case) — `profile.jpg`, `scroll.js`
- **모듈명**: 주석에는 파스칼케이스 (PascalCase) 사용
- **CSS 클래스명**: BEM 스타일 사용 (`.section-title`, `.project-card__image`)
- **ID**: 네비게이션 앵커에만 사용 (id="projects", id="contact")
- **이미지 최적화**: 커밋 전 이미지 압축, 지원하는 경우 WebP 사용
- **접근성**: 이미지에 `alt` 텍스트 포함, 적절한 제목 계층 구조, 키보드 네비게이션 지원

---

## 브라우저 지원

다음 지원 포함 최신 브라우저 (Chrome, Firefox, Safari, Edge 15+):

- ES6 JavaScript 지원 (트랜스파일링 불필요)
- CSS Grid 및 Flexbox
- LocalStorage
- IntersectionObserver API (폴백 선택)

---

## 테스트 및 검증

브라우저 수동 테스트:

- 데스크톱 뷰 (1920px+)
- 태블릿 뷰 (768px)
- 모바일 뷰 (375px) — DevTools 디바이스 에뮬레이션 사용
- 모바일에서 터치 상호작용
- 다크모드 토글 및 지속성
- 네비게이션 부드러움 및 스크롤 애니메이션
- 링크 기능 (깃허브, 링크드인, 연락처)
- 폼 제출 (적용 가능한 경우)

---

## 배포

**정적 호스팅 옵션:**

- GitHub Pages: `gh-pages` 브랜치에 푸시
- Netlify: GitHub 저장소 연결로 자동 배포
- Vercel: 드래그앤드롭 또는 Git 통합
- 모든 HTTP 서버: `index.html` 및 자산 제공

빌드 단계, 시크릿, 환경 변수 필요 없음.

---

## 개발 팁

- **라이브 리로드**: VS Code "Live Server" 확장 설치 (`ritwickdey.LiveServer`)
- **CSS 디버깅**: DevTools로 TailwindCSS 유틸리티 클래스 검사
- **JavaScript 디버깅**: DevTools 소스 탭에서 `js/` 파일에 중단점 설정
- **반응형 테스트**: DevTools 디바이스 에뮬레이션이 대부분의 경우 충분
- **성능**: 이미지가 주요 병목 — 배포 전 최적화

---

## ROADMAP에서의 향후 확장

- 다국어 지원 (i18n)
- PDF 이력서 다운로드
- 블로그 또는 기사 섹션
- 더 인터랙티브한 프로젝트 쇼케이스 (갤러리, 비디오 임베드)
- 의견 시스템 또는 추천글
- 분석 추적

대부분 HTML 확장, 새로운 JavaScript 모듈 추가, TailwindCSS + 커스텀 CSS 스타일링으로 추가 가능합니다.

---

## 유지보수 노트

- **의존성 없음** — 그대로 커밋 및 배포
- **단일 HTML 파일 옵션** — 필요시 CSS/JS를 인라인으로 처리하여 배포 단순화 가능
- **데이터 지속성** — 연락처 폼 추가 시 백엔드 필요
- **모바일 우선 철학** — 모바일에서 테스트 후 기능 완료 선언
