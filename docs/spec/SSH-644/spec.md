# SSH-644: 웹 아이콘을 Vite 기본 로고에서 앱 아이콘으로 교체

브라우저 탭, 검색 결과, iPhone 홈 화면, 구조화 데이터에 쓰이는 아이콘을 앱 아이콘 「코랄 멍 우체통」으로 바꾼다.
페이지 본문과 공유 미리보기 이미지 `og.png`는 건드리지 않는다.

> **이 PR이 남기는 것 한 문장**: 배포된 사이트에서 `/favicon.ico`, `/icon-192.png`, `/apple-touch-icon.png`, `/logo.png`가
> 모두 앱 아이콘 이미지를 돌려주고, 브라우저 탭에 Vite 로고 대신 앱 아이콘이 보인다.

## 배경

- **Jira** SSH-644. 상위 에픽 SSH-487 「[E14] MVP 웹사이트」의 형제 티켓 SSH-473, 484~486, 542~553 가운데 아이콘을 다룬 것은 없다
- **위키** 팀 위키를 2026-12-06에 최신으로 받아 `favicon`, `아이콘`, `로고`로 찾았지만 웹 아이콘을 정한 문서는 없다.
  그래서 이미 정해진 브랜드 이미지인 앱 아이콘을 쓴다
- **앱 아이콘 원본** `ASMSSH/Boheomgaenyang`의 `Client/ios/Runner/Assets.xcassets/AppIcon.appiconset/Icon-App-1024x1024@1x.png`,
  1024px 정사각형. SSH-567, 앱 레포 PR #146에서 「코랄 멍 우체통」으로 바뀌었다

### 지금 레포 상태

- `Project/public/favicon.svg`는 7/12 프로젝트 세팅 PR #2 때 들어온 Vite 기본 로고다. `index.html` 5행이 이 파일을 탭 아이콘으로 쓴다
- 구조화 데이터 `Organization.logo`도 이 파일을 가리킨다. 8/12 SEO 세팅 PR #25에서 들어갔다.
  검색엔진에 Vite 로고를 보험찾개냥 로고로 알려 주고 있다
- `/favicon.ico` 파일이 없다. 브라우저와 검색 로봇은 `<link>`와 별개로 이 주소를 따로 요청하는데,
  `vercel.json` 재작성 규칙이 `api/` 밖의 모든 경로를 `index.html`로 보내서 HTML이 돌아온다. iPhone 홈 화면 아이콘도 같다

2026-12-06 프로덕션 응답:

| 주소 | 지금 응답 |
| --- | --- |
| `/favicon.ico` | 200 `text/html` |
| `/apple-touch-icon.png` | 200 `text/html` |
| `/favicon.svg` | 200 `image/svg+xml`, Vite 로고 |
| `/og.png` | 200 `image/png` |

- Vercel은 정적 파일이 있으면 재작성보다 파일을 먼저 준다. `og.png`와 `robots.txt`가 지금 그렇게 나간다.
  그래서 `vercel.json`은 고치지 않고 `Project/public/`에 파일만 넣으면 된다

### 왜 SVG 하나가 아니라 ICO와 PNG 여러 장인가

원본이 PNG 비트맵이다. SVG로 옮기면 벡터가 아니라 PNG를 품은 SVG가 될 뿐이라 이점이 없다. 쓰는 곳마다 크기를 맞춘 비트맵을 둔다.

| 파일 | 크기 | 쓰는 곳 |
| --- | --- | --- |
| `favicon.ico` | 16, 32, 48px 세 장을 한 파일에 | 탭, `/favicon.ico`를 직접 요청하는 브라우저와 검색 로봇 |
| `icon-192.png` | 192px | 고해상도 탭과 북마크, 검색 결과. Google 검색은 48px의 배수를 요구한다 |
| `apple-touch-icon.png` | 180px | iPhone 홈 화면에 추가 |
| `logo.png` | 512px | 구조화 데이터 `Organization.logo`. Google 기준 112px 이상 |

- 16px에서 앱 아이콘 전체를 줄이면 강아지가 점이 된다. 그래서 `favicon.ico`와 `icon-192.png`는 1024px 원본에서
  가로 192~832, 세로 247~887픽셀인 640px 정사각형, 강아지와 우체통 부분만 잘라 줄였다
- `apple-touch-icon.png`와 `logo.png`는 자르지 않고 원본 전체를 줄였다. iOS가 모서리를 둥글게 깎는 것을 전제로 그린
  앱 아이콘이라, 홈 화면에서 설치된 앱과 같은 모양이 된다
- 줄이는 방법은 Pillow의 LANCZOS다. 원본이 바뀌면 같은 영역과 크기로 다시 만든다

## 범위

### 1. 구조화 데이터 로고

- `Project/public/logo.png` 추가, 512px
- `Project/index.html` JSON-LD `Organization.logo`를 `https://www.boheomgaenyang.com/logo.png`로

### 2. 탭과 홈 화면 아이콘

- `Project/public/`에 `favicon.ico`, `icon-192.png`, `apple-touch-icon.png` 추가
- `Project/index.html` 5행 `<link rel="icon" type="image/svg+xml" href="/favicon.svg" />`를 아래 세 줄로 바꾼다

```html
<link rel="icon" href="/favicon.ico" sizes="16x16 32x32 48x48" />
<link rel="icon" type="image/png" sizes="192x192" href="/icon-192.png" />
<link rel="apple-touch-icon" href="/apple-touch-icon.png" />
```

- `Project/public/favicon.svg` 삭제. 1절과 2절이 끝나면 이 파일을 가리키는 곳이 없다

### 3. 파일 목록

| 파일 | 변경 |
| --- | --- |
| `Project/public/logo.png` | 신규, 512px |
| `Project/public/favicon.ico` | 신규, 16, 32, 48px |
| `Project/public/icon-192.png` | 신규, 192px |
| `Project/public/apple-touch-icon.png` | 신규, 180px |
| `Project/public/favicon.svg` | 삭제 |
| `Project/index.html` | 아이콘 `<link>` 교체, JSON-LD `logo` 교체 |
| `docs/spec/SSH-644/` | spec, tasks, 탭 미리보기 |

## 범위 밖

| 안 하는 것 | 어디서 |
| --- | --- |
| `Project/public/icons.svg` 삭제. Vite 템플릿에 딸려 온 소셜 아이콘 모음으로, 쓰는 곳이 없다 | 별도 티켓. 아이콘 교체와 상관없는 정리라 섞지 않는다 |
| `site.webmanifest`와 홈 화면 앱 설치 | 계획 없음. PWA가 아니다 |
| 공유 미리보기 `og.png` 교체 | 필요해지면 별도 티켓 |
| 검색 결과 아이콘 갱신 요청 | 배포 후 Search Console에서 홈페이지 색인 생성을 요청한다. 코드 작업이 아니다 |

## 검증

- [ ] `npm run build`, `npm run lint`, `npm test`
- [ ] `vite preview`에서 네 주소가 이미지 타입으로 오는지 curl로 확인. 빌드된 `dist/index.html`의 `<link>`와 `logo` 확인
- [ ] Vercel 프리뷰에서 같은 네 주소가 HTML이 아니라 이미지로 오는지 curl로 확인. 재작성 규칙까지 거치는 확인이다
- [ ] 배포 후 프로덕션에서 같은 확인, 탭에 앱 아이콘이 보이는지 눈으로 확인

1440, 768, 390 스크린샷은 찍지 않는다. 탭 아이콘은 페이지 밖 브라우저 화면에 있어 페이지 스크린샷에 나오지 않는다.
대신 탭 모양 미리보기 한 장을 둔다.

## 1차 리뷰 결정 (2026-12-06)

- 담당자가 티켓 초안에서 범위를 확인했고, Draft PR에서 멈추지 않고 같은 PR에서 구현까지 잇기로 했다.
  되돌릴 때도 `public/` 파일 다섯 개와 `index.html` 몇 줄이다
