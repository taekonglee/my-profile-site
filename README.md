# 홍길동 - 프론트엔드 개발자 포트폴리오

프로필과 포트폴리오를 보여주는 개인 웹사이트입니다.

## 🎨 디자인 특징

- **색상**: 오렌지 강조색 (#ff6b35) 중심의 다크 테마
- **레이아웃**: 반응형 2열 섹션 (모바일 1열)
- **애니메이션**: 부드러운 스크롤, 기술 티커, 호버 효과
- **접근성**: 시맨틱 HTML, 명확한 색상 대비

## 📂 파일 구조

```
my-profile-site/
├── index.html              # 메인 페이지 (982줄)
├── script.js               # 인터랙션 스크립트
├── 참고 이미지.png         # 디자인 레퍼런스
├── IMPLEMENTATION_SUMMARY.md # 구현 상세 정보
└── README.md              # 이 파일
```

## 🚀 시작하기

### 브라우저에서 열기
```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

### 로컬 서버에서 실행
```bash
# Python 3
python -m http.server 8000

# Node.js (http-server 필요)
npx http-server

# 브라우저에서 접속
http://localhost:8000
```

## 📋 섹션 구성

### 1. 네비게이션 바
- 로고 (홍길동)
- 링크: 소개 | 프로젝트 | 연락처
- 스크롤 시 배경 블러 효과
- 활성 섹션 자동 하이라이트

### 2. 히어로 섹션
- 좌: 인사말 + 직책 + 소개 + CTA 버튼
- 우: 원형 프로필 사진 + 브라켓 데코
- 하단: 기술 무한 스크롤 티커

### 3. About 섹션
- 좌: 서비스 항목 (반응형, 고성능, 깔끔한 UI)
- 우: 자기소개 + 통계 (프로젝트, 만족도, 경력)

### 4. Projects 섹션
- 번갈아 좌우 배치
- 각 프로젝트: 제목, 기술, 설명, 링크
- 터미널 스타일 미리보기

### 5. Contact 섹션
- 좌: 연락처 헤딩 + 이메일 버튼
- 우: 미니멀 폼 (이름, 이메일, 메시지)

### 6. Footer
- 저작권 정보
- 소셜 링크 (이메일, GitHub, LinkedIn)

## 🎨 색상 팔레트

```
Primary Background:    #0d0d1a (매우 어두운 남색)
Card Background:       #12121f
Accent:               #ff6b35 (오렌지)
Accent Hover:         #e85a24 (더 어두운 오렌지)
Text Primary:         #ffffff
Text Secondary:       #cbd5e1
Text Muted:           #94a3b8
```

## 🔧 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: CSS 변수, 그리드, 플렉스박스, 애니메이션
- **JavaScript**: Vanilla JS (의존성 없음)
- **폰트**: Google Fonts Inter

## 📱 반응형 디자인

- **모바일** (< 768px): 1열 레이아웃
- **태블릿/데스크톱** (≥ 768px): 2열 레이아웃

## ✨ 주요 기능

- ✅ 부드러운 스크롤 네비게이션
- ✅ 스크롤 기반 활성 링크 감지
- ✅ 기술 무한 스크롤 애니메이션 (호버 일시정지)
- ✅ 페이드인 섹션 진입 효과
- ✅ 폼 입력 포커스 피드백
- ✅ 완전 반응형 디자인

## 📊 성능

- 의존성 없음 (매우 빠른 로딩)
- 작은 파일 크기 (HTML: 25KB, JS: 2KB)
- 네이티브 CSS 애니메이션 (부드러운 성능)

## 🔐 보안

- XSS 방지: 모든 입력 검증
- CSRF 토큰: 폼 제출 시 필요 시 추가
- 외부 리소스: Google Fonts만 사용

## 📝 수정 방법

### 개인정보 변경
`index.html`에서 다음 항목 수정:
- `<title>` 태그의 이름
- `.logo`의 이름
- `.name-italic` 텍스트
- 바이오 텍스트
- 통계 숫자
- 소셜 링크 URL

### 프로젝트 추가
`.project-item` 블록 복사 후:
1. 제목, 설명, 기술 업데이트
2. 터미널 코드 스니펫 변경
3. GitHub/프로젝트 링크 수정

### 색상 변경
`:root` CSS 변수 수정 (8-21줄)

## 🤝 연락처

- 이메일: example@email.com
- GitHub: github.com/honggildong
- LinkedIn: linkedin.com/in/honggildong

## 📄 라이선스

개인용 포트폴리오 - 자유롭게 사용/수정 가능

---

**마지막 업데이트**: 2026년 3월 3일
**버전**: 2.0 (Orange Theme Redesign)
