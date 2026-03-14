# 김홍자 프로필 사이트 - Claude Code 가이드

## 프로젝트 개요

풀스택 개발자 김홍자님의 개인 프로필 웹사이트.
빌드 도구 없이 브라우저에서 바로 실행되는 정적 사이트.

## 파일 구조

```
my-profile-site/
├── index.html    # 메인 페이지 (Tailwind CDN, 모든 섹션 포함)
├── style.css     # 커스텀 애니메이션, Tailwind 보완 스타일
└── script.js     # 모바일 메뉴, 스크롤 애니메이션, 폼 인터랙션
```

## 기술 스택

- **HTML5** - 시멘틱 마크업
- **Tailwind CSS v3** - CDN (`https://cdn.tailwindcss.com`)
- **Vanilla JavaScript** - 라이브러리 없음
- **아이콘** - SVG 인라인

## 개발 워크플로우

### 변경 후 확인 방법

```bash
# 브라우저에서 직접 열기
start index.html

# 또는 로컬 서버 (Python)
python -m http.server 8080

# 또는 Node.js
npx serve .
```

## 코딩 컨벤션

### HTML
- 시멘틱 태그 사용 (`<section>`, `<nav>`, `<header>`, `<footer>`)
- 섹션마다 `id` 속성 부여 (네비게이션 앵커 링크용)
- 스크롤 애니메이션 요소에 `fade-in` 클래스 추가

### CSS (`style.css`)
- Tailwind로 표현 불가능한 스타일만 작성
- 애니메이션 키프레임 정의
- CSS 변수로 색상 관리

### JavaScript (`script.js`)
- `const`, `let` 사용 (`var` 금지)
- Intersection Observer API로 스크롤 애니메이션
- 이벤트 위임 패턴 선호

## 색상 테마

- **Primary**: 파란색 계열 (`blue-400` ~ `blue-900`)
- **Accent**: 보라색 계열 (`purple-400` ~ `purple-700`)
- **Highlight**: 녹색 계열 (`green-400` ~ `green-600`)
- **Background**: 다크 네이비 (`gray-900`, `slate-900`)

## 섹션 구성

1. `#home` - Hero 섹션
2. `#about` - 소개
3. `#skills` - 기술 스택
4. `#projects` - 프로젝트 카드 3개
5. `#contact` - 연락처 및 폼

## 금지 사항

- ❌ `var` 사용 금지 → `const`, `let` 사용
- ❌ 외부 JS 라이브러리 추가 금지 (CDN 포함)
- ❌ `!important` 남용 금지
- ❌ 인라인 스타일 남용 금지 (Tailwind 클래스 활용)
