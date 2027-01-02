# AI 노출 무료 진단기 (AEO·GEO 체커)

홈페이지 주소 하나만 넣으면 **AI가 우리 홈페이지를 읽을 수 있는지** 6가지를 ✅/❌로 바로 알려 주고, 같은 페이지를 **👀 사람 눈**과 **🤖 AI 눈**으로 나란히 비교해 보여 주는 진단 도구입니다. **기본 검색(SEO) 기초 7가지**(페이지 제목·설명·H1·canonical·viewport·OG 태그·이미지 alt)도 함께 점검합니다. `instagram.com/아이디` 주소는 **인스타그램 전용 진단**으로, `blog.naver.com/아이디` 주소는 **네이버 공식 RSS 기반 블로그 진단**으로 안내합니다. 무료 체험 ~2027-01-07 · 가입 없음 · 입력한 주소 저장 없음.

- 라이브: https://apoco211.github.io/geo-check/
- 브랜드: 빌더스튜디오랩
- GitHub Pages (정적 파일만으로 동작)

## 파일 구조

| 경로 | 설명 |
| --- | --- |
| `index.html` | 진단기 화면(얇은 클라이언트). 주소를 진단 서버(v2 엔진)로 보내 받은 결과를 그립니다. **6가지 신호 진단 규칙·점수 계산은 이 파일에 없습니다.** 블로그 RSS 진단 규칙·수치 계산도 비공개 백엔드에만 있습니다. **기본 진입점** |
| `geo-check.html` | 옛 주소(`…/geo-check.html`)로 들어와도 첫 화면(`./`)으로 넘겨주는 리다이렉트 |
| `manifest.json` | 홈 화면 추가(PWA) 매니페스트 — `id: "./"`, `start_url: "./index.html"`, `scope: "./"` |
| `assets/geo-check-apple-touch-180.png` | iOS 홈 화면 아이콘 (180×180) |
| `assets/geo-check-icon-192.png` · `geo-check-icon-512.png` | PWA 아이콘 (192×192 / 512×512, 모서리 풀블리드) |
| `assets/favicon*` · `logo-mark-128.webp` · `og-image.png` | 파비콘·헤더 로고·공유 미리보기 이미지 |
| `samples/geo-twin/` | Before/After 비교 예시 페이지 (`before.html`, `after.html`, `twin.css`, `cafe-hero.svg`, robots/llms 텍스트) |
| `docs/evidence/` | 참고·근거 문서. `2027-01-02-geo-twotrack-sources.md` — 홈페이지(ChatGPT) + 네이버 블로그(네이버 AI 브리핑) 투트랙 실측 3건 정리(외부 공개 자료 수치·한계·출처) |
| `apps-script/geo-check.gs` | 구버전 v1 조회 중계 소스 (호환용 기록). 진단 엔진 v2(`Code.gs`)는 비공개로 두며 이 공개 레포에 넣지 않습니다 |

## 진단 동작 방식

1. `index.html` 상단 `CONFIG.API_ENDPOINT`(Google Apps Script 웹 앱)로 `?v=2&url=<대상 주소>`를 요청합니다. CORS가 막히면 같은 주소에 `callback=…`을 붙여 JSONP로 한 번 더 시도합니다. 저장된 라이선스 키가 있으면 `license_key`·`device_id`도 함께 보냅니다.
2. 비공개 진단 백엔드(v2 엔진)가 대상 페이지의 HTML · `robots.txt` · `llms.txt`를 가져와 6가지 신호와 AI 눈 데이터, 그리고 **기본 검색(SEO) 기초 점검 7가지**(`seo` 객체)를 계산해 JSON으로 돌려줍니다.
3. 화면은 받은 결과를 표시만 합니다. 완전히 같은 계산이 방화벽 등으로 주소로 안 열리면, 화면 아래 「화면 소스 직접 붙여넣기」에 넣은 HTML · robots · llms를 같은 백엔드로 POST(`?v=2`)해 진단합니다.
4. 입력한 주소는 저장하지 않습니다(같은 주소 8분 캐시만).
5. `blog.naver.com/<아이디>`(또는 `m.blog.naver.com/<아이디>`) 주소는 화면이 감지해 같은 백엔드에 `?v=2&mode=blog_rss&blog_id=<아이디>`로 요청합니다. 백엔드는 **네이버 공식 RSS `https://rss.blog.naver.com/<아이디>.xml` 하나만** 받아 최근 최대 50편을 파싱해 4가지 신호(`kind: "blog_rss"`)를 돌려주고, 화면은 받은 숫자·최근 글·한계 문구를 그대로 표시만 합니다. 봇 차단 우회나 다른 주소 조회는 하지 않습니다.

## 무료 체험 기간과 라이선스 키

- **무료 체험**: **2027-01-07 23:59:59 KST** 까지 — 라이선스 키 없이 누구나 진단할 수 있습니다.
- **2027-01-08 00:00:00 KST 부터**: 비공개 진단 서버가 **유효한 라이선스 키**(사용 기간 내 · 활성 · 등록 기기 수 이내)를 확인한 요청에만 진단 결과를 돌려줍니다. 기간 판단과 키 검증은 전부 서버에서 하며, 이 화면에는 날짜를 비교해 막는 잠금 로직이 없습니다.
- 화면의 **「🔑 라이선스 키 입력」** 칸에 키를 저장하면 이 브라우저(localStorage)에만 보관되고, 진단 요청에 기기 식별용 임의 ID(`device_id`)와 함께 전달됩니다. 발급·문의는 [카카오 채널](https://pf.kakao.com/_NuxbDX/chat)로 주세요.
- 차단되면 결과 대신 안내 카드(사유·라이선스 키 입력·카카오 채널 버튼)를 보여 줍니다.

### 진단 백엔드(비공개)

- 공개 레포에는 진단 규칙(6가지 신호 임계값·robots/JSON-LD/FAQ 판별식 등)을 두지 않습니다. 서버 쪽 진단 엔진 `Code.gs`는 **비공개**로 보관하고, Google Apps Script 웹 앱(실행: 나 / 액세스: 모든 사용자)의 같은 `/exec` 주소에 배포합니다.
- **배포 순서(라이브 주소 안 깨지게)**: ① Apps Script 기존 프로젝트에 비공개 `Code.gs`를 붙여넣고 새 버전 배포 → ② 이 화면(`index.html`) 배포. `v` 파라미터가 없으면 백엔드가 기존 v1 응답을 그대로 돌려주므로, ①만 먼저 해도 기존 라이브 페이지는 그대로 동작합니다.
- 백엔드가 아직 v2 스키마를 돌려주지 않으면 화면은 계산을 흉내 내지 않고 「진단 엔진 업데이트 준비 중」 안내만 보여 줍니다.
- 주소 끝에 `?endpoint=https://script.google.com/macros/s/.../exec` 를 붙여 임시로 다른 백엔드를 쓸 수도 있습니다.

## 네이버 블로그 RSS 진단 (`blog.naver.com/<아이디>`)

입력한 주소가 네이버 블로그이면 공식 RSS만으로 최근 글(최대 50편)을 진단합니다.

- **요청**: `GET <API_ENDPOINT>?v=2&mode=blog_rss&blog_id=<아이디>&url=https://blog.naver.com/<아이디>` (+ `license_key`·`device_id`·`callback` 은 기존과 동일)
- **진단 항목(4가지 신호)**: ① 발행 주기 / 공백일 ② 질문형 제목·결론 먼저 구조·숫자/비교·FAQ 포함 비율 ③ 핵심 키워드 일관성 ④ 짧은 글·중복 패턴 비중
- **한계 문구(고정)**: `공식 RSS(최대 50편) 기반이라 실제 검색 순위·스마트블록 노출 여부는 포함되지 않습니다.`
- **응답(JSON)**: `{ ok, v:2, kind:"blog_rss", url, blog_id, rss_url, cached, okCount, signals:[{ key, no, label, ok, desc, found[], metrics[[라벨,값],…] } × 4], blog:{ blog_id, title, analyzed, max_posts, recent30, recent90, days_since_last, first_date, last_date, recent_posts[{title,date,category,len}], limitation, verdict_line }, error }`
- **실패 응답**: `error` = `blog_id_invalid` · `blog_not_found` · `blog_rss_empty` · `blog_rss_fetch_failed` 와 `message`
- **진단 규칙·임계값은 공개 레포에 두지 않습니다**(보안 제1원칙). 비공개 Apps Script 진단 엔진에 블로그 RSS 블록을 넣고, `doGet(e)`의 기존 무료 체험·라이선스 게이트를 통과한 뒤 `if (String((e.parameter || {}).mode || '') === 'blog_rss') return blogRssDoGet_(e);`로 분기합니다. 응답 스키마와 같은 `/exec` 주소를 그대로 씁니다.
- **배포 순서**: ① 비공개 백엔드에 블로그 RSS 블록 반영 → 새 버전 배포 → `curl "…/exec?v=2&mode=blog_rss&blog_id=apoco21"`로 `kind:"blog_rss"` 확인 → ② 이 화면(`index.html`) 배포. 블로그 블록이 아직 배포되지 않은 백엔드는 화면이 일반 홈페이지 결과로 오인해 그리지 않고 「네이버 블로그 RSS 진단 엔진 업데이트 준비 중」 안내만 보여 줍니다.
- 이 블록으로 홈페이지·인스타그램 진단 동작은 바뀌지 않습니다(기존 응답·UI 그대로).

## 로컬에서 확인

```bash
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ 열기
```

## 관련

- 빌더스튜디오랩 홈페이지의 `geo-check.html`(https://apoco211.github.io/builder-studio-lab/geo-check.html)도 기존 링크를 위해 그대로 남아 있습니다.
