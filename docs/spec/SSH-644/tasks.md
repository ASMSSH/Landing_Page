# SSH-644: 작업 목록 (웹 아이콘을 Vite 기본 로고에서 앱 아이콘으로 교체)

`spec.md`를 커밋 단위로 쪼갠 것. 번호는 spec의 절과 맞췄다. Vite 로고를 가리키는 곳을 먼저 옮기고, 파일은 마지막에 지운다.

## 0. 문서, 브랜치 `fix/SSH-644` (base: `dev`)
- [x] spec.md, tasks.md
- [x] **커밋** `docs: SSH-644 spec, tasks 작성`
- [x] **Draft PR 생성** `웹 아이콘을 Vite 기본 로고에서 앱 아이콘으로 교체(SSH-644)`, base `dev` → PR #44

## 1. 구조화 데이터 로고, spec 1절
- [x] `Project/public/logo.png` 추가
- [x] `Project/index.html` JSON-LD `logo`를 `/logo.png`로
- [x] **커밋** `fix: 구조화 데이터 로고를 Vite 로고에서 앱 아이콘으로 교체`

## 2. 탭과 홈 화면 아이콘, spec 2절
- [x] `Project/public/favicon.ico`, `icon-192.png`, `apple-touch-icon.png` 추가
- [x] `Project/index.html` 아이콘 `<link>`를 세 줄로 교체
- [x] `Project/public/favicon.svg` 삭제
- [x] **커밋** `fix: 탭과 홈 화면 아이콘을 앱 아이콘으로 교체하고 Vite 로고 삭제`

## 3. 검증, spec 「검증」
- [x] `npm run build`, `npm run lint`, `npm test`. 테스트 97개 통과, lint 경고는 기존 `ApplyContext.tsx` 것 하나
- [x] `vite preview`에서 네 주소 curl. 모두 200 이미지 타입, 받은 `favicon.ico`가 커밋한 파일과 같다. 지운 `/favicon.svg`는 HTML. `dist/index.html`의 `<link>` 세 줄과 `logo` 확인
- [x] 탭 미리보기 `docs/spec/SSH-644/tab-preview.png`. 브라우저 캡처가 아니라 같은 크기로 그린 그림
- [x] Vercel 프리뷰에서 네 주소 curl. 모두 200 이미지 타입, 지운 `/favicon.svg`는 HTML
- [ ] 배포 후 프로덕션 확인. 사람이 dev에서 main으로 올린 뒤

## 4. 마무리
- [x] PR 본문 갱신(`/pr`) → `/pr-review` 별도 서브에이전트 → P1, P2 반영. P1, P2 없음. P4 1건과 P5 1건은 반영하지 않았다, PR 리뷰 코멘트 참고
- [ ] Ready 전환, Jira 검토 중 이동은 사람이 한다. 남았다고 보고

## 하지 않는 것
- `icons.svg` 삭제. 범위 밖 정리라 별도 티켓
- `site.webmanifest`. PWA가 아니다
- `og.png` 교체
