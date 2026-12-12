# 🎬 SAMFLIX — Team 3 Movie & Drama Archive

> **FIVE PEOPLE, TEN STORIES**
> 다섯 명의 취향이 모인, 열 편의 영화와 드라마

🔗 **웹사이트:** https://samflix-team3.github.io/
📦 **저장소:** https://github.com/samflix-team3/samflix-team3.github.io

---

## 1. 프로젝트 소개

SAMFLIX는 3조 팀원 5명이 각자 좋아하는 영화·드라마를 **두 편씩, 총 10편** 소개하는 웹사이트입니다.
이름은 3조의 ‘삼(SAM)’과 영상 서비스를 뜻하는 ‘FLIX’를 합쳐 지었습니다.
극장에 들어선 듯한 분위기(커튼, 좌석, 스포트라이트)를 콘셉트로 디자인했고,
팀원들이 서로의 추천작에 코멘트를 남기며 취향을 나누는 공간으로 만들었습니다.

## 2. 페이지 구성

| 영역 | 설명 |
|---|---|
| **인트로** | 접속하면 빨간 커튼이 양옆으로 열리며 시작 (클릭하면 건너뛰기) |
| **HOME** | 가운데 카드가 강조되는 캐러셀 · 전체/영화/드라마/팀원별 필터 · 검색 |
| **작품 상세 창** | 카드를 누르면 열림 — 왼쪽 포스터 / 오른쪽 작품 소개·마음에 든 점 / 아래 팀원 코멘트 |
| **PICKS** | 10편 전체를 포스터 그리드로 한눈에 보기 (필터·검색 결과 연동) |
| **TEAM** | 팀원 5명의 역할·한 줄 소개와 각자의 추천작 2편 |
| **ABOUT** | 프로젝트 소개와 통계(인원, 작품 수, 평균 별점) |

모바일 화면(가로 390px)에서도 메뉴·캐러셀·상세 창이 세로 배치로 바뀌어 동작합니다.

## 3. 사용 기술

| 구분 | 내용 |
|---|---|
| 마크업 | HTML5 (시맨틱 태그, `aria-*` 접근성 속성) |
| 스타일 | CSS3 — Flexbox · Grid · CSS 변수 · `@keyframes` 애니메이션 · 반응형 미디어 쿼리 |
| 동작 | JavaScript (ES6, 라이브러리 없이 직접 구현) — 캐러셀, 필터·검색, 모달, 커튼 인트로 |
| 배포 | GitHub Pages (`main` 브랜치 / root) |

### 사용한 오픈소스

| 이름 | 용도 | 라이선스 |
|---|---|---|
| [AOS (Animate On Scroll) 2.3.4](https://github.com/michalsnik/aos) | 스크롤할 때 섹션이 아래에서 부드럽게 나타나는 효과 | MIT |
| [Google Fonts](https://fonts.google.com/) — Montserrat, Noto Sans KR, Playfair Display, Nanum Pen Script | 로고·본문·제목·손글씨 포스터 제목 | SIL Open Font License |

### 데이터 구조

작품 정보는 모두 `js/data.js` 한 파일에 모여 있고, `js/main.js`가 이를 읽어 화면을 그립니다.
덕분에 팀원들은 HTML·CSS를 몰라도 `data.js`만 고쳐서 자기 작품을 추가할 수 있습니다.

```js
{
  title: "작품 제목", type: "movie",      // movie 또는 drama
  member: "minseok",                       // 추천한 팀원 id
  year: 2021, genre: "액션", rating: 4.8,
  poster: "images/posters/파일이름.jpg",
  oneLine: "한 줄 소개",
  review: "작품 소개",
  likes: ["마음에 든 점 1", "마음에 든 점 2"],
  comments: [
    { member: "jinwoo", text: "다른 팀원의 코멘트" },
  ],
},
```

## 4. 폴더 구조

```
samflix-team3.github.io/
├── index.html          # 페이지 뼈대 (인트로, 헤더, 섹션, 상세 창)
├── css/
│   └── style.css       # 전체 디자인
├── js/
│   ├── data.js         # 팀원·작품·코멘트 데이터
│   └── main.js         # 캐러셀, 필터, 검색, 모달, 인트로 동작
├── images/
│   └── posters/        # 작품 포스터 이미지
├── LICENSE             # MIT (포스터 이미지 제외)
├── .gitignore
└── README.md
```

## 5. 추천 작품 목록

| 팀원 | 작품 1 | 작품 2 |
|---|---|---|
| 민석 | 007 No Time to Die (영화, 2021) | Succession Season 2 (드라마, 2019) |
| 순표 | HOPE (영화, 2026) | 약한영웅 Class 1 (드라마, 2022) |
| 진우 | 그린 북 (영화, 2018) | 체르노빌 (드라마, 2019) |
| 영록 | 드골 (영화, 2026) | 오펜하이머 (영화, 2023) |
| 지원 | 모두가 자신의 무가치함과 싸우고 있다 (드라마, 2026) | 나는 내일, 어제의 너를 만난다 (영화, 2016) |

## 6. 팀원 및 기여 내역

<!-- ✏️ 제출 직전에 커밋 수를 Insights → Contributors 기준으로 다시 확인해 주세요 -->

| 이름 | GitHub | 역할 | 주요 기여 | 커밋 |
|---|---|---|---|---|
| 민석 | [happymskim-coder](https://github.com/happymskim-coder) | 웹 개발 총괄 | 웹사이트 기본 틀 제작, 디자인 및 핵심 기능 구현, 데이터 구조 설계, 배포 환경 구축, PR 검토 및 오류 복구, 추천작 2편 | 33 |
| 진우 | [jinooo12](https://github.com/jinooo12) | 기획 | 주제 선정, 웹페이지 초안 제작, 추천작 2편 및 코멘트 작성, 오픈소스 프로젝트 개선, readme 문서화 개선 | 10 |
| 순표 | [soonpyo6](https://github.com/soonpyo6) | 디자인 | 추천작 2편 소개 및 포스터 등록, 포스터 파일 정리, 코멘트 작성, PR #3 | 6 |
| 영록 | [rockt0419](https://github.com/rockt0419) | 구조 설계 | 추천작 2편 소개 및 포스터 등록, PR #4 · #5 | 5 |
| 지원 | [angjiwonk](https://github.com/angjiwonk) | 디자인 | 추천작 2편 소개 및 포스터 등록, 코멘트 작성, PR #1 · #2 | 4 |

> 지원은 `angjiwonk`, `angjiwonkkk` 두 계정으로 커밋하였으며, 위 커밋 수는 두 계정을 합산한 값입니다.

> 지원 님은 `angjiwonk`, `angjiwonkkk` 두 계정으로 커밋했으며, 위 커밋 수는 두 계정을 합친 값입니다.

## 7. GitHub 활동 요약

<!-- ✏️ 브랜치·이슈 작업을 마친 뒤 숫자를 채워 주세요 -->

| 항목 | 내용 |
|---|---|
| 커밋 | 총 OO개 (2026.11.24 ~ 2026.12.OO) |
| Pull Request | 총 OO개 — 팀원 PR을 리뷰 후 머지, 중복 PR은 닫음 |
| 브랜치 | `main` + 작업별 브랜치 OO개 (예: `docs/readme`, `chore/license-gitignore`, `feat/aos-animation`) |
| Issue | 총 OO개 — 할 일 관리, 버그 보고, 개선 요청 |
| 배포 | GitHub Pages 자동 배포 (Actions: pages build and deployment) |

### 협업 방식
- **역할 분리:** 사이트 코드는 웹 개발 담당이 관리하고, 팀원들은 `data.js`의 자기 작품 부분만 수정
- **PR 리뷰:** 저장소 권한이 없는 팀원은 Fork → PR로 수정을 제안하고, 관리자가 문법 오류를 확인한 뒤 머지
- **커밋 메시지 규칙:** `feat:` 기능 추가 / `fix:` 오류 수정 / `docs:` 문서 / `style:` 디자인 / `chore:` 설정

## 8. 트러블슈팅

| 문제 | 원인 | 해결 |
|---|---|---|
| 작품 목록이 통째로 사라짐 (2회) | 코멘트를 추가하며 윗줄 끝 쉼표(`,`) 누락 → `data.js` 문법 오류 | 오류 줄을 찾아 쉼표 추가, 이후 “모든 코멘트 줄 끝에 쉼표” 규칙 공지 |
| 사이트 디자인이 전부 깨짐 | `css/style.css`가 다른 내용으로 통째로 덮어써짐 | 커밋 기록에서 직전 정상 버전을 찾아 복구, “`data.js`만 수정” 규칙 추가 |
| 포스터가 안 보임 | `poster`에 폴더 경로(`images/posters/`) 누락, 확장자 불일치 | 경로·파일명(대소문자, `.jpg`/`.jpeg`) 통일 |
| 저장 시 “someone has committed” 오류 | 두 사람이 같은 파일을 동시에 편집 | 내 수정본을 백업 → 최신 파일에 내 부분만 다시 반영 |
| 팀원 수정이 바로 반영되지 않고 PR로 옴 | Organization 초대 미수락으로 쓰기 권한 없음 | PR을 리뷰 후 머지하는 방식으로 운영 |

## 9. 회고

### 팀 회고
<!-- ✏️ 팀이 함께 느낀 점으로 다듬어 주세요 -->
- `data.js` 한 파일로 데이터를 모으니 코딩 경험이 없는 팀원도 쉽게 참여할 수 있었다.
- 반대로 한 파일을 여럿이 고치다 보니 문법 오류·동시 편집 충돌이 생겼고, PR 리뷰와 커밋 기록이 문제를 찾고 되돌리는 데 큰 도움이 됐다.
- 다음에는 처음부터 작업별 브랜치와 Issue로 할 일을 나누고, 의미 있는 커밋 메시지를 쓰는 습관을 들이고 싶다.

### 개인 회고
<!-- ✏️ 각자 2~3문장씩 직접 작성해 주세요 -->
- **민석:**
- **순표:**
- **진우:**
- **영록:**
- **지원:**

## 10. 라이선스

코드는 [MIT License](./LICENSE)를 따릅니다.
`images/posters/`의 포스터 이미지는 각 제작·배급사에 저작권이 있으며, 비상업적 교육 목적으로만 사용했습니다.
