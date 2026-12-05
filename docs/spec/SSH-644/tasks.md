# SSH-644: 작업 목록 (웹 아이콘을 Vite 기본 로고에서 앱 아이콘으로 교체)

`spec.md`를 커밋 단위로 쪼갠 것. 번호는 spec의 절과 맞췄다. Vite 로고를 가리키는 곳을 먼저 옮기고, 파일은 마지막에 지운다.

## 0. 문서, 브랜치 `fix/SSH-644` (base: `dev`)
- [x] spec.md, tasks.md
- [x] **커밋** `docs: SSH-644 spec, tasks 작성`
- [x] **Draft PR 생성** `웹 아이콘을 Vite 기본 로고에서 앱 아이콘으로 교체(SSH-644)`, base `dev` → PR #44

## 1. 구조화 데이터 로고, spec 1절
- [ ] `Project/public/logo.png` 추가
- [ ] `Project/index.html` JSON-LD `logo`를 `/logo.png`로
- [ ] **커밋** `fix: 구조화 데이터 로고를 Vite 로고에서 앱 아이콘으로 교체`

## 2. 탭과 홈 화면 아이콘, spec 2절
- [ ] `Project/public/favicon.ico`, `icon-192.png`, `apple-touch-icon.png` 추가
- [ ] `Project/index.html` 아이콘 `<link>`를 세 줄로 교체
- [ ] `Project/public/favicon.svg` 삭제
- [ ] **커밋** `fix: 탭과 홈 화면 아이콘을 앱 아이콘으로 교체하고 Vite 로고 삭제`

## 3. 검증, spec 「검증」
- [ ] `npm run build`, `npm run lint`, `npm test`
- [ ] `vite preview`에서 네 주소 curl, `dist/index.html` 확인
- [ ] 탭 미리보기 `docs/spec/SSH-644/tab-preview.png`
- [ ] Vercel 프리뷰에서 네 주소 curl
- [ ] 배포 후 프로덕션 확인. 사람이 dev에서 main으로 올린 뒤

## 4. 마무리
- [ ] PR 본문 갱신(`/pr`) → `/pr-review` 별도 서브에이전트 → P1, P2 반영
- [ ] Ready 전환, Jira 검토 중 이동은 사람이 한다. 남았다고 보고

## 하지 않는 것
- `icons.svg` 삭제. 범위 밖 정리라 별도 티켓
- `site.webmanifest`. PWA가 아니다
- `og.png` 교체
