# stewardcopilot.com

Steward Copilot LLC 회사 홈페이지. 빌드 과정 없는 정적 사이트.

목적: Apple Developer 조직 계정 전환(STEWARD COPILOT LLC, D-U-N-S 확인) 등
외부 심사자가 bk.jeon@stewardcopilot.com 도메인을 방문했을 때 법인과 7개
프로덕트(TeeSentry·SayMorrow·My Personality Hub·CogniPlan·WonderKids·Silver
Connect·Snugvine)를 확인할 수 있게 하는 것. 내용은 전부 사실만 담는다 — 가짜 고객사·지표·팀 금지.

구성: `index.html`(회사 소개 + 프로덕트 카드 7개) · `privacy.html` · `terms.html`
· `assets/site.css`(세 페이지 공용) · `assets/icons/`(앱 아이콘 — App Store 3종은
아트워크, TeeSentry는 teesniper 레포 `web/icons`, WonderKids는 사이트 `icon.svg`,
Silver Connect는 임시 모노그램).

## 배포 (GitHub Pages — 최초 1회 설정)

1. 이 레포 **Settings → Pages** → Source: *Deploy from a branch* →
   Branch `main` / `/ (root)` → Save.
2. 같은 화면 Custom domain에 `stewardcopilot.com` 입력 → Save
   (`CNAME` 파일이 이미 있으므로 유지됨). "Enforce HTTPS" 체크.
3. 도메인 등록기관 DNS에서:
   - A 레코드 4개: `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153`
   - `www` → CNAME `byungkwonjeon.github.io`
4. 전파 후(수 분~수 시간) https://stewardcopilot.com 확인:
   라이트/다크 모드, 폰 화면 폭, `mailto:` 링크, 제품 링크 7개.

이후 수정은 main에 push하면 `.github/workflows`의 Pages 워크플로가 자동 배포한다.

## 수정 시 주의

- **제품 상태 라벨은 정직하게** — "On the App Store"는 스토어 링크가 살아 있는
  것만, 출시 전은 beta/preview. 깨진 링크보다 낮은 라벨이 낫다.
- **TeeSentry 문구 금지어**: sniper·bot·grab·instant·real-time. GolfNow 로고·상표 사용 금지.
- 회사 주소는 싣지 않는다(오너 결정, 2026-11-12). Sayvine은 별도 회사라 싣지 않는다.
- 링크 점검: `index.html`의 모든 외부 링크가 200인지 curl로 확인 후 push.
- 과장 금지: 지표·고객·파트너 로고는 실제로 생기기 전까지 싣지 않는다.
