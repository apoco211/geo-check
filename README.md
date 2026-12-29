# AI 노출 무료 진단기 (AEO·GEO 체커)

홈페이지 주소 하나만 넣으면 **AI가 우리 홈페이지를 읽을 수 있는지** 6가지를 ✅/❌로 바로 알려 주고, 같은 페이지를 **👀 사람 눈**과 **🤖 AI 눈**으로 나란히 비교해 보여 주는 무료 진단 도구입니다. 무료 · 가입 없음 · 입력한 주소 저장 없음.

- 라이브: https://apoco211.github.io/geo-check/
- 브랜드: 빌더스튜디오랩
- GitHub Pages (정적 파일만으로 동작)

## 파일 구조

| 경로 | 설명 |
| --- | --- |
| `index.html` | 진단기 본체 (화면 + 진단 엔진 + Apps Script 호출). **기본 진입점** |
| `geo-check.html` | 옛 주소(`…/geo-check.html`)로 들어와도 첫 화면(`./`)으로 넘겨주는 리다이렉트 |
| `manifest.json` | 홈 화면 추가(PWA) 매니페스트 — `id: "./"`, `start_url: "./index.html"`, `scope: "./"` |
| `assets/geo-check-apple-touch-180.png` | iOS 홈 화면 아이콘 (180×180) |
| `assets/geo-check-icon-192.png` · `geo-check-icon-512.png` | PWA 아이콘 (192×192 / 512×512, 모서리 풀블리드) |
| `assets/favicon*` · `logo-mark-128.webp` · `og-image.png` | 파비콘·헤더 로고·공유 미리보기 이미지 |
| `samples/geo-twin/` | Before/After 비교 예시 페이지 (`before.html`, `after.html`, `twin.css`, `cafe-hero.svg`, robots/llms 텍스트) |
| `apps-script/geo-check.gs` | 무료 조회용 Google Apps Script 웹 앱 소스 (참고용) |

## 진단 동작 방식

1. `index.html` 상단 `CONFIG.APPS_SCRIPT_ENDPOINT`에 연결된 Apps Script 웹 앱으로 대상 페이지의 HTML · `robots.txt` · `llms.txt`를 가져옵니다.
2. Apps Script 응답이 없거나 실패하면 브라우저 직접 조회 → 무료 CORS 우회로 순으로 자동 전환합니다.
3. 모든 계산은 브라우저 안에서 이뤄지며 입력한 주소를 저장하지 않습니다.

### Apps Script 백엔드

`apps-script/geo-check.gs` 머리말의 안내대로 새 Apps Script 프로젝트에 붙여넣고 **웹 앱(실행: 나 / 액세스: 모든 사용자)** 으로 배포한 뒤, 나온 `/exec` 주소를 `index.html`의 `CONFIG.APPS_SCRIPT_ENDPOINT`에 넣으면 됩니다. 주소 끝에 `?endpoint=https://script.google.com/macros/s/.../exec` 를 붙여 임시로 바꿔 열 수도 있습니다.

## 로컬에서 확인

```bash
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ 열기
```

## 관련

- 빌더스튜디오랩 홈페이지의 `geo-check.html`(https://apoco211.github.io/builder-studio-lab/geo-check.html)도 기존 링크를 위해 그대로 남아 있습니다.
