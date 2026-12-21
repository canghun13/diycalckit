# DIYCalcKit HANDOVER
**최종 업데이트: 2026-07-27 (세션 종료) | 사이트: https://diycalckit.com | 레포: canghun13/diycalckit (main, GitHub Pages)**

새 채팅 시작 시: 이 파일을 업로드하고 "이거 보고 이어서 작업해"라고 말할 것.

---

## 작업 방식 (필수 준수)

1. **토큰 받으면 바로 실행**: clone → 수정 → 검증 → commit → push까지 확인 없이 직접 진행. revoke는 사용자가 알아서 함, 재촉하지 말 것.
2. **push 후 배포 상태 확인 필수**:
   ```bash
   curl -s -H "Authorization: token {TOKEN}" "https://api.github.com/repos/canghun13/diycalckit/actions/runs?per_page=2" | python3 -c "import json,sys; d=json.load(sys.stdin); [print(r['status'],r['conclusion'],r['head_commit']['message'][:60]) for r in d['workflow_runs']]"
   ```
   짧은 시간에 연속 push하면 배포 충돌 실패할 수 있음 → 실패 시 시간 두고 `git commit --allow-empty -m "re-deploy" && git push`로 재트리거.
3. bash_tool 네트워크에 diycalckit.com 없음 — 라이브 사이트 확인은 GitHub API로 레포 파일 조회하거나 사용자에게 스크린샷 요청.
4. **신규 콘텐츠 원칙**:
   - 만들기 전 기존 목록과 중복 확인 필수
   - 웹 검색으로 키워드 경쟁강도 확인. "cost guide"류 광범위 비용 키워드(exterior painting cost, cabinet cost, concrete patio cost, moving cost 등)는 Angi/Homewyse/HomeGuide/HomeAdvisor/Forbes/moveBuddha가 장악 → 피할 것. "how much X do I need" 수량계산형은 경쟁 약해서 승산 있음
   - 후보 나열하지 말고 바로 결정해서 진행
   - 신규 페이지 만들면 nav.js(TOOLS/BLOGS), blog/index.html(BLOG_POSTS), tools/index.html(TOOLS_DATA, 신규카테고리면 CATEGORY_LABELS+필터버튼), index.html(카드+개수), llms.txt, sitemap.xml **전부 같이 업데이트**
   - 새 글 ↔ 관련 툴 양방향 링크 걸 것
5. **신규 계산기(툴)는 반드시 실제 작동 JS 로직 + Puppeteer로 클릭 테스트 후 push** (아래 사고 이력 참고). alert() 뜨면 headless가 무한대기하니 `page.on('dialog', d=>d.dismiss())` 필수.
6. **사용자는 영어 모름** — 확인 요청 시 "이건 UI 새로 생겨서 봐야 함 / 이건 텍스트만 바뀐 거라 안 봐도 됨"으로 명확히 구분해서 알려줄 것.
7. 구조적으로 큰 변경(신규 카테고리 등)은 실행 전 제안, 단순 보강/버그수정은 바로 진행.
8. **AI 검색 대응 원칙(2026-07-17 사용자 지시)**: AI 검색(초록/답변형)은 도메인 권위보다 콘텐츠 자체의 문제해결력/비교분석력을 더 중시하는 경향. 페이지 보강 시 "Common Mistakes"(실수 사례), "A vs B 비교표"류 섹션을 우선 고려할 것. 신규 툴 34개 중 이런 섹션이 있는 건 7개뿐(mulch/tile/carpet/packing-box/paint/primer/wallpaper) — 나머지 27개가 순차 보강 후보. 단, 이미 사이트에 없던 "신규 비교형 블로그"를 만들 때도 경쟁강도 확인은 동일하게 적용(예: "LVP vs hardwood flooring cost"는 calcsmart.io 등 계산기 전문 비교사이트가 이미 장악 확인, 2026-07-17 스킵).

## 수익화 정책 (2026-08-07 사용자 지시, 상시 적용)

1. **우리는 구글 애드센스에 의존하지 않는다.** 애드센스는 여러 수익화 수단 중 하나일 뿐이며, 유일한 목표가 아니다.
2. **수익이 되는 제휴/광고는 종류를 가리지 않고 전부 검토·도입한다** (제휴 마케팅, 리드젠 CPL, 디스플레이 광고 네트워크, 스폰서십, 유료 도구 등).
3. **애드센스 게시 탈락 시 재심사 여부는 Opus가 판단한다.** 무조건 재신청하지 말고, 재심사 비용(시간·수정공수) 대비 기대수익을 다른 수익원과 비교해서 결정할 것. 다른 제휴사·광고사도 동일한 기준으로 판단한다(가입 심사 탈락 시 재도전 여부를 매번 재평가).
4. **애드센스보다 다른 제휴/광고가 유리하다고 판단되면 그 방향을 사용자에게 먼저 추천할 것.** 판단 근거(예상 RPM/CPL, 승인 난이도, 트래픽 요건, 우리 콘텐츠와의 적합도)를 숫자로 같이 제시한다.
5. 판단 기준 우선순위: **(a) 실제 기대수익 > (b) 승인 가능성 > (c) 구현 난이도 > (d) 사이트 UX·SEO 리스크.** 단, (d)에서 스팸 리스크(유료 백링크, 링크 교환, 클로킹 등)가 감지되면 기대수익과 무관하게 도입하지 않는다.
6. 이 사이트 특성상 **디스플레이 광고보다 리드젠/제휴가 RPM이 훨씬 높다**(계산기 사용자는 곧 구매·시공 직전 단계). 트래픽이 회복되면 디스플레이보다 리드젠·제휴를 먼저 붙이는 게 기본 방향.

## 검증 체크리스트 (매 push 전)
- HTML 태그 무결성 (Python HTMLParser로 open/close 짝 확인)
- JSON-LD 스키마 `json.loads()` 파싱 확인
- 내부링크(`href="/tools|blog|projects/..."`) 실제 파일 존재 확인
- sitemap.xml `xml.etree.ElementTree.parse()` 유효성
- nav.js / 인라인 JS `node --check` 문법 확인

## 사고 이력 (재발 방지)
- ads.txt 파일이 사이트 오픈 이후 계속 없었음(2026-07-15에야 발견/추가). 애드센스 관련 세션은 시작할 때 `ls ads.txt` 먼저 확인할 것.
- 툴 페이지 31개가 입력창/결과 그리드를 인라인 스타일로 `grid-template-columns:1fr 1fr` 고정해두고 좁은 화면 대응이 없어서 모바일에서 텍스트 잘림 발생(2026-07-15 발견/수정, style.css에 480px 이하 전역 override 추가). **신규 툴 페이지 만들 때 입력창/결과 그리드는 반드시 모바일 반응형(1열 collapse) 확인할 것.**
- **31개 툴 중 17개가 원본부터 계산 로직(`<script>`) 자체가 없어서 통째로 고장 상태였음** (carpet, concrete, contractor-cost, deck-size, drywall, fence, flooring, garden-area, hardwood-floor, home-renovation-roi, lawn-seed, packing-box, renovation-cost-estimator, room-area, soil, stain, storage-unit-size). 전부 수정+검증 완료.
- lawn-seed-calculator: 드롭다운/페이지표/블로그글 수치가 서로 안 맞았던 적 있음 → 여러 곳에 같은 수치 쓸 땐 항상 상호 대조.
- 벽지 블로그 3개, primer 블로그 3개에서 `<div class="blog-content">` 래퍼/`</div>` 누락으로 CSS 안 먹던 버그 있었음, 수정 완료.
- FAQ 리치 스니펫은 2026-05-07부로 Google이 완전 폐지함 — FAQ 콘텐츠는 계속 넣되 "리치스니펫용"이라고 생각하지 말 것, Rich Results Test로 검증할 필요 없음.

## 현재 콘텐츠 (2026-07-13)
- 툴 34개 (카테고리: Roofing & Insulation[Gutter Calculator 추가로 3개], Paint & Wall, Flooring, Space & Area, Renovation Cost, Garden & Outdoor, Moving) — 전 툴 FAQ 있음
- 블로그 46개, 프로젝트 20개(전부 보강 완료: 시간/비용/체크리스트/흔한실수 섹션 포함)
- 최근 트렌드: 평균 게재순위 85~88위(6월말) → 37~46위(7월초)로 개선 중. 클릭 하루 1~2건 발생 시작. 색인 안 된 페이지(발견됨19/크롤링됨17)는 계속 지켜봐야 함.

## GSC 분석 워크플로우
1. Coverage 리포트: 색인 상태 추이만 체크. "리디렉션 포함 페이지"는 **무시 지시받음**.
2. Performance 리포트(검색어/페이지/기기/국가/차트 CSV): 노출은 있는데 클릭 0인 페이지(특히 20위 이내)는 CTR 타이틀 개선 후보. 999개 검색어를 기존 콘텐츠로 필터링해 안 걸리는 것 중 신규 기회 탐색, 웹검색으로 경쟁 확인 후 결정.

## 스킵 확정 (재검토 불필요)
- moving cost 관련 전부 (이사업체 대형사이트 장악)
- labor/hourly rate 계산기 클러스터 (순위 65~96위, 경쟁 심함)
- 광범위 "cost guide"류 키워드 전반
- GSC "리디렉션 포함 페이지" 3개 (사용자 지시로 무시)
- AC/HVAC BTU 계산기 (대형 HVAC 브랜드 + 리드젠 사이트 장악)
- Paver calculator / retaining wall calculator (전용 계산기 사이트 다수, 성숙 니치)
- 베이스보드/트림(몰딩) 계산기 — RemodelCalculators, CalcNimbus, ConstructionCalc, BuildItCalc, HomeDecorCalc, Turn2Engineering, Inch Calculator, DIYProject.ai 등 전용 계산기 사이트 8개+ 확인, 완전 포화 (2026-07-15)
- Sod(잔디 롤) 계산기 — Omni Calculator, Inch Calculator 포함 잔디농장 자체 계산기까지 다수, 포화 (2026-07-15)
- 에폭시/차고 바닥 코팅 계산기 — RemodelCalculators, HowMuchStuff, Pourla, best-calculators.com 등 전용 계산기 다수, 포화 (2026-07-15)
- 외벽 페인트(exterior paint) 계산기 — Behr/HomeAdvisor 등 대형 브랜드 + RemodelCalculators/PaintCalculation.com 전용 계산기, 포화 (2026-07-15)
- 조경용 리버락/랜드스케이프 락 계산기 — Omni Calculator, HomeAdvisor, Inch Calculator 등 river-rock 전용 계산기 7개+ 확인, 포화 (2026-07-15)

## 2026-07-13 작업 (GSC 2026-07-13 export + GA 6/15-7/12 기준)
- **Coverage**: 색인 39(발견19+크롤링17+리디렉션3) vs 완료 55, 6/13부터 6/30(데이터 마지막날)까지 정체 — sitemap.xml(105) = 실제 html 파일 수(105) 정확히 일치, 고아 페이지 없음. 코드로 고칠 이슈 아니라 시간+백링크로 자연 해소 대기, 다음 리포트에서 재확인.
- **Performance 999개 검색어 전수 필터링** → 기존 33툴/44블로그/20프로젝트 키워드와 안 겹치는 후보 34개 추출, 전부 노출 2~26회의 초저볼륨 롱테일(외국어 쿼리 포함)이라 신규 콘텐츠 임계치 미달 → **이번 라운드 신규 콘텐츠 없음**. ("deck mud calculator" 23회, "job/contract rate" 계열은 이미 스킵 확정된 labor-rate 클러스터와 동일 카테고리라 재확인 없이 스킵)
- **CTR 개선 실행 완료**: `blog/home-renovations-that-add-the-most-value.html` — 순위 15.3위/노출 105회인데 클릭 0 (같은 순위대 정상 CTR이면 기대클릭 2~3인데 0). title/meta를 숫자 훅 강화("Garage Doors Return 194%")로 교체. H1·JSON-LD headline은 유지(구조 변경 아님, 텍스트만 변경이라 사용자 확인 불필요).
- **CTR 개선 실행 완료(2차)**: gravel-for-garden-bed(순위12.8/노출35), bathroom-renovation-cost(순위18.5/노출23) — "표본 작아서 보류" 판단했다가 사용자 지적으로 즉시 실행 전환. bulk vs bag 절약폭(gravel, ~60%)과 저예산 진입점($3K, bathroom) 숫자훅으로 title/meta 교체 완료.
- **의도 불일치 확인, 액션 없음**: "1 gallon paint price" 계열 쿼리(총 노출 ~100, 순위 1위, 클릭 0)는 paint-calculator.html(수량 계산기)이 랭크하고 있는데 실제 유저 의도는 가격 정보 — 이미 `how-much-does-a-gallon-of-paint-cost.html` 블로그로 내부링크 연결되어 있어 인프라는 정상. 이건 구글 알고리즘이 시간 지나며 올바른 페이지로 재배정할 문제라 지금 손댈 게 없음.
- 사이트 트래픽 전반이 아직 매우 작음(기간 내 총 클릭 10건, 모바일 CTR 0.41%/데스크톱 0.07%) — 이번 라운드는 신규 제작보다 기존 자산 손실 방지(CTR) 위주로 판단.

## 2026-07-13 추가 작업 (같은 세션, 사용자 재요청)
- 사용자가 "정말 신규 안 해도 되냐" 재확인 요청 → GSC 기존 노출 쿼리 필터링 방식은 "이미 어느 정도 걸리는" 쿼리만 잡아서 완전 신규 카테고리는 원천적으로 못 찾는다는 한계 재확인. 경쟁사(Omni Calculator, Home Project Calculator, HowMuchStuff 등) 카테고리 대비 갭 웹서치로 재탐색.
- **AC/HVAC 사이즈 계산기(BTU calculator)**: 검색해봤지만 Carrier/American Standard 등 대형 HVAC 브랜드 + This Old House/HomeGuide 같은 대형 리드젠 사이트가 완전 장악 — moving-cost급 경쟁, 스킵.
- **Paver calculator / retaining wall calculator**: Omni Calculator, concrete-calculator.org 등 이미 전용 계산기 사이트가 다수 존재, 성숙한 니치라 스킵.
- **Gutter calculator**: 검색 결과 대부분 소규모 계산기 사이트(SMACNA 전문가용 제외)라 기존에 성공한 fence/deck/concrete와 비슷한 "중경쟁" 등급 판단 → **신규 툴로 결정, 제작 완료**.
  - `/tools/gutter-calculator.html` 추가 (Roofing & Insulation 카테고리 확장, 3번째 툴)
  - 입력: 집 길이/너비, 지붕형태(gable/hip), 층수, 자재(vinyl/aluminum/steel/copper) → 출력: 거터 길이(ft), 다운스파우트 개수, 행어 개수, 비용 견적
  - nav.js, tools/index.html(TOOLS_DATA), index.html(카드+개수 33→34), llms.txt, sitemap.xml 전부 업데이트 완료
  - **주의**: 이번 컨테이너 네트워크에서 Puppeteer Chrome 다운로드가 막혀있어(googleapis.com 미허용) 실제 headless 브라우저 클릭 테스트를 못 함. 대신 계산 로직을 Node로 직접 추출해 여러 입력값 조합으로 수동 검증(결과값이 실제 업계 가격대와 일치하는지 확인)함. **다음 세션에서 가능하면 실제 페이지를 브라우저로 한번 열어서 버튼 클릭 확인 권장.**
  - target keyword: "gutter calculator", "how much gutter do i need", "how many feet of gutter do i need"
  - (추가) 짝꿍 블로그 `/blog/how-much-gutter-do-i-need.html` 누락됐던 걸 사용자가 지적해서 바로 추가함 — 앞으로 신규 툴 만들 때 블로그 짝꿍 빠뜨리지 말 것. 툴↔블로그 양방향 링크, nav.js/blog index/llms.txt/sitemap 전부 반영 완료.

## 2026-07-15 작업 (GSC 2026-07-15 export, 지난 3개월 기준)
- **Coverage**: 색인 45(직전 39) vs 완료 63(직전 55), 6/30→7/1 사이 개선폭 있었고 이후 정체. sitemap.xml=107=실제 html 파일 수, 고아 페이지 없음. 계속 자연 해소 대기 상태, 이번 라운드 조치 없음.
- **Performance 999개 검색어 전수 필터링** (기존 34툴/47블로그/21프로젝트 슬러그와 토큰 매칭) → 미매칭 70개 중 순수 신규 기회는 0개. 전부 (a) 기존 스킵 확정된 labor/moving-cost 클러스터, (b) 외국어 쿼리(네덜란드어 타일 검색 등), (c) 노출 1~5회 초저볼륨 롱테일. 총 클릭 여전히 10건(3개월 누적) 수준, 트래픽 절대량 작음.
- **신규 콘텐츠 후보 5개 웹검색 경쟁강도 확인 → 전부 스킵 결정** (아래 스킵 확정 리스트에 반영):
  1. 베이스보드/트림 계산기 — 전용 계산기 사이트 8개+ 확인 (완전 포화)
  2. Sod(잔디) 계산기 — Omni/Inch Calculator + 잔디농장 자체 계산기 다수
  3. 에폭시/차고바닥 코팅 계산기 — 전용 계산기 4개+ 확인
  4. 외벽 페인트 계산기 — Behr/HomeAdvisor 대형 브랜드 장악
  5. 리버락/랜드스케이프 락 계산기 — 전용 계산기 7개+ 확인 (기존 gravel-calculator와도 주제 겹침)
  - 결론: DIY 계산기 니치 전반이 "calculator farm" 사이트(RemodelCalculators, CalcNimbus, HowMuchStuff, best-calculators.com, ConstructionCalc, Turn2Engineering 등)로 급격히 포화됨. gutter-calculator(2026-07-13 추가) 정도의 "중경쟁" 니치를 다시 찾기 어려운 상황 — 다음 세션에서도 신규 툴 후보는 반드시 5개 이상 사이트 검색으로 재확인 후 결정할 것.
- **CTR 개선 실행 완료**: 0클릭 + 순위 30위 이내 페이지 중 신규 케이스 2건 title/meta 교체
  - `blog/how-much-primer-do-i-need.html` (노출117/순위24.6/클릭0) — 제목에 "1 Gallon Covers ~400 Sq Ft" 수치 훅 추가
  - `tools/fence-calculator.html` (노출115/순위21.1/클릭0) — "in Seconds" + 목재/비닐/체인링크 펜스 대응 명시로 설명 강화
  - `blog/how-much-does-it-cost-to-paint-a-room.html` (노출367/순위27.5/클릭0, 사이트 내 최대 미전환 노출 페이지)는 이미 07-13에 가격훅 title 적용된 상태라 추가 수정 보류 — 순위 27위대는 CTR 기대치 자체가 낮아(1~2%) 표본 변동 가능성 있음, 다음 리포트에서 재확인.
  - H1·JSON-LD headline 유지, title/meta 텍스트만 변경이라 사용자 확인 불필요.
  - home-renovations-that-add-the-most-value / gravel-for-garden-bed / bathroom-renovation-cost (07-13 수정분)는 GSC 데이터 반영 지연 감안해 이번 라운드 재판단 보류.

## 2026-07-15 추가 작업 (같은 세션, 사용자가 "색인 안된 페이지 보강" 재요청)
- **비색인 페이지 특정**: GSC Coverage export는 URL 목록을 안 주기 때문에, sitemap.xml 107개 URL과 Performance 리포트에 노출이 1건이라도 있는 67개 URL을 대조해 **3개월간 노출 0인 41개 URL**을 추출 (Coverage의 발견됨14+크롤링됨28=42와 거의 일치 — 사실상 이게 비색인 목록).
- **원인 1 (확인, 조치완료) — 계산기 고장 이력**: 비색인 tools 중 garden-area-calculator, home-renovation-roi-calculator, renovation-cost-estimator, storage-unit-size-calculator 4개는 내부링크 8~18개로 충분한데도 안 걸림 → git log 확인 결과 **2026-05-18 추가 후 2026-07-06까지 7주간 계산 로직(JS) 자체가 고장 상태**였음(기존 사고 이력의 "17개 툴 고장" 사건). Google이 그 기간에 크롤링하며 저품질로 학습했을 가능성. → sitemap.xml에 lastmod 추가해 07-06 수정일을 명시적으로 신호 보냄(아래 조치 참고).
- **원인 2 (확인, 조치완료) — sitemap.xml에 lastmod 전무**: 107개 URL 전부 `<lastmod>` 태그가 없었고 changefreq도 103/107이 "yearly"로 박혀있어 Google에 "이 페이지 거의 안 바뀜" 신호를 주고 있었음. → git 최종 커밋일 기준으로 전체 lastmod 추가, tools/* changefreq를 yearly→monthly로, index/tools/blog 허브 페이지는 weekly로 조정.
- **원인 3 (확인, 조치완료) — 비색인 blog/project 페이지는 내부링크가 평균 2.8개로 인덱싱된 페이지(평균 4.86개)보다 뚜렷이 적음**: 18개 페이지가 인바운드 링크 2개 이하(사실상 페어 계산기 1개 + nav 검색 정도). 근본 원인은 아래 원인4.
- **원인 4 (가장 크고 확인, 조치완료) — blog/index.html, tools/index.html, projects/index.html 3개 허브 페이지의 카드 목록이 전부 순수 JS 렌더링**: `BLOG_POSTS`/`TOOLS_DATA`/`PROJECTS` 배열을 JS가 `innerHTML`로 주입하는 구조라 **원본 HTML에는 개별 글/툴 링크가 단 하나도 없었음**(각 파일에 `<a href>`가 딱 1개, 그것도 템플릿 리터럴 안). Googlebot은 1차 크롤링(HTML raw fetch)에서 이 페이지들의 링크를 전혀 못 보고, JS 렌더링 큐(2차 웨이브, 수일~수주 소요)를 기다려야만 개별 페이지를 이 허브를 통해 발견 가능 → 신규/약한링크 페이지의 지연 색인 원인.
  - **조치**: 3개 허브 페이지 전부에 `<noscript><ul><li><a href=...>` 정적 링크 목록 추가(blog 46개, tools 34개, projects 20개) — 기존 검색/필터 JS 기능은 전혀 안 건드림, raw HTML에 크롤링 가능한 링크 즉시 확보.
  - **부수 발견**: tools/index.html의 `TOOLS_DATA` 배열에 `paint-coverage-calculator`, `window-treatment-calculator` 2개가 통째로 빠져있었음(nav.js와 index.html 홈페이지에는 있었으나 tools 허브 페이지에는 없었음) → 추가 완료, Paint & Wallpaper 카테고리로 분류. tools/index.html의 "23 free calculators" stale 카피도 "34 free calculators"로 수정.
- 다음 GSC 리포트에서 이번 lastmod+noscript 조치 이후 42개 비색인 페이지 수가 줄었는지 최우선으로 확인할 것.

## 2026-07-15 추가 작업 (같은 세션, 사용자가 "보강 그리고 신규 왜 안 하냐" 재요청)
- **비색인 페이지 실제 콘텐츠 보강 (3건)**: 비색인 41개 중 가장 얇은 페이지들(600~680단어, 색인된 페이지 평균보다 짧음) 중 3개를 실질적으로 보강함. 링크/lastmod 같은 구조적 조치가 아니라 진짜 본문 내용 추가.
  - `blog/how-much-drywall-do-i-need.html`: "비용" 섹션 + "주문 시 흔한 실수" 섹션 + FAQ 1개 추가 (619→861단어)
  - `blog/how-much-hardwood-flooring-do-i-need.html`: "솔리드 vs 엔지니어드" 비교 섹션 + FAQ 1개 추가 (598→744단어)
  - `blog/how-much-grass-seed-do-i-need.html`: "흔한 실수" 섹션 + "발아 기간" 섹션 추가 (618→826단어)
  - 3개 파일 전부 dateModified/sitemap lastmod을 2026-07-15로 갱신해서 재크롤링 신호 명시적으로 보냄.
- **신규 블로그 1건 제작**: `blog/how-many-tiles-do-i-need.html`
  - 근거: GSC Performance 999개 검색어 중 "how many tiles do i need"류 6개 변형(how many tiles do i need/calculator, calculate how many tiles i need, how many floor tiles do i need, work out how many tiles i need, how to calculate how many tiles i need)이 합계 노출 ~134회인데, 이 수요를 받아주는 페이지가 tile-calculator.html(툴)과 how-much-does-it-cost-to-tile-a-floor.html(비용 블로그)뿐이고 "개수/수량" 자체를 다루는 블로그가 없었음 — 신규 툴 경쟁조사 없이도 바로 판단 가능한 명확한 기존 자산 보강형 기회.
  - 내용: 타일 크기별 개수표, 방 종류별 quick reference, 박스 단위 환산(반올림 실수 포함), 레이아웃별 waste factor, 흔한 실수 4가지, FAQ 4개. tile-calculator.html 콘텐츠와 겹치지 않게 각도(수량 계산 상세 가이드 vs 계산기 자체)를 다르게 잡음.
  - nav.js(BLOGS 최상단), blog/index.html(BLOG_POSTS + noscript 재생성), tools/tile-calculator.html(역링크 추가), llms.txt, sitemap.xml(108번째 URL) 전부 반영 완료. HTML 무결성/JSON-LD/내부링크 존재 여부 전부 검증 후 push.
- **참고**: 신규 "계산기(툴)" 자체는 여전히 안 만듦 — 이건 앞서 확인한 대로 웹서치 경쟁조사에서 계속 포화로 나왔기 때문. 대신 이미 있는 tile-calculator를 받쳐주는 블로그를 신규로 만든 것. 다음에 신규 "툴"을 만들 근거가 필요하면 이번처럼 GSC 노출 쿼리 클러스터가 100회 이상 쌓인 게 있는지부터 확인할 것 (이번 tile 케이스가 그 기준의 예시).

## 2026-07-15 추가 작업 (같은 세션, 사용자가 "애드센스 신청중인데 끝이냐" 재질문)
- **ads.txt 파일이 사이트에 아예 없었음** — 발견 즉시 조치. `/ads.txt`에 `google.com, pub-5592663499707350, DIRECT, f08c47fec0942fa0` 한 줄 추가 후 push, 배포 성공 확인.
  - 이건 GSC 색인/CTR과 무관하게 **애드센스 심사·승인 후 광고 채움률(fill rate)에 직접 영향**을 주는 항목이라 이번 세션에서 발견한 것 중 가장 애드센스에 직결되는 조치였음. `curl diycalckit.com/ads.txt`로 실제 라이브 반영 여부는 이 컨테이너 네트워크에서 확인 불가(diycalckit.com 미허용 도메인) — 사용자가 브라우저로 직접 확인 필요.
  - 확인 김에 privacy-policy.html(쿠키/애드센스 고지, GA·Ad Settings 옵트아웃 링크 포함)과 robots.txt(전체 허용 + sitemap 링크)는 이미 정상이라 추가 조치 없음.
- 앞으로 애드센스 관련 세션 시작 시 ads.txt 존재 여부는 매번 확인할 것(재발 방지 항목으로 등록).

## 2026-07-15 추가 작업 (같은 세션, "지금 뭘 해야 하냐" 재질문 후 능동 판단)
- **블로그 47개+프로젝트 20개 전체 단어수 감사**: projects/ 폴더 전체가 구조적으로 얇음(평균 550~600단어, 블로그 평균 809단어 대비 확연히 짧음)을 발견. 원인 확인해보니 **20개 프로젝트 전부 FAQ 섹션이 아예 없었음**(블로그는 전부 있음 — 프로젝트 콘텐츠 만들 때 이 섹션만 빠뜨린 패턴).
- **20개 프로젝트 전부에 FAQ 3문항씩 배치 추가**: 각 프로젝트 주제에 맞는 실제로 유용한 질문(퍼밋 필요 여부, 양생/건조 시간, 자재 선택 기준 등)으로 작성, 기존 CTA 박스 바로 위에 삽입. 평균 단어수 580→709(+22%). 20개 파일 전부 HTML 태그 무결성 + JSON-LD 파싱 검증 통과, sitemap.xml lastmod도 20개 전부 갱신 후 push.
- 앞으로 신규 프로젝트 페이지 만들 때 FAQ 섹션 빠뜨리지 말 것(신규 툴 만들 때 짝꿍 블로그 빠뜨리지 말라는 기존 규칙과 동일한 성격의 체크리스트 항목으로 추가).

## 2026-07-17 작업 (GSC 2026-07-17 export, "AI검색은 콘텐츠가 도메인 권위보다 중요 → 비교분석/문제해결 위주로" 신규 지시 반영)
- **Coverage**: 심각한 문제 45(발견됨14+크롤링됨28+리디렉션3, 직전 07-15 45와 거의 동일) — 정체 지속. sitemap=108=실제 html 파일 수, 고아 페이지 없음. 계속 자연 해소 대기, 이번 라운드 조치 없음.
- **Performance 1000개 검색어 전수 필터링** (34툴/47블로그/20프로젝트 슬러그 토큰 매칭) → 미매칭 14개 전부 네덜란드어 타일 쿼리(hoeveel tegels 등)나 노출 1~6회 쓰레기성 쿼리 → **신규 콘텐츠 후보 0개** (기존 패턴과 동일).
- **웹서치로 신규 기회 재확인**: "LVP vs hardwood flooring cost" 비교 콘텐츠를 검토했으나, calcsmart.io 등 계산기 전문 비교 사이트가 이미 이 각도로 심층 콘텐츠를 다수 보유 — 포화 확인, 스킵. (신규 "툴"뿐 아니라 신규 "비교형 블로그"도 이미 레드오션인 주제는 피해야 한다는 판단 기준을 이번에 명시적으로 적용함.)
- **결론: 신규 페이지 없음, 대신 기존 자산 보강에 집중** — 트래픽이 이미 발생 중인(노출 있는) 페이지를 강화하는 것이 신규 저볼륨 롱테일 페이지를 만드는 것보다 수익화 관점에서 우선순위가 높다고 판단.
- **사이트 전체 감사 — "Common Mistakes/비교" 섹션 부재 패턴 발견**: 34개 툴 페이지 중 "Common Mistakes"류 섹션이 있는 곳은 3개(paint/primer/wallpaper)뿐 — FAQ 섹션 누락이 프로젝트 전체의 패턴이었던 것과 같은 성격의 사이트 전역 콘텐츠 갭. AI 검색(초록/답변형 검색)은 도메인 권위보다 "문제해결형·비교분석형" 콘텐츠를 인용하는 경향이 강하다는 사용자 지시에 따라, 노출량 상위 4개 툴에 실질적 보강 진행(필러 아님 — 실제 유용한 실수 사례/비교표):
  - `tools/mulch-calculator.html` (노출509, 사이트 내 툴 2위) — **버그 발견/수정**: FAQPage 스키마(JSON-LD)는 있는데 페이지에 보이는 FAQ 섹션이 없는 유일한 페이지였음(스키마-화면 불일치, 34개 툴 전수 스캔으로 확인). 시각적 FAQ 섹션 추가 + "Common Mulching Mistakes to Avoid"(멀치 화산현상, 과도한 깊이, 대량 시 벌크 대비 봉지 구매 손해 등 5개) 추가.
  - `tools/tile-calculator.html` (노출472) — "Common Tile Ordering Mistakes"(반올림 실수, 니치/커브/스텝 누락, 패턴 시공인데 직선시공 waste% 적용, 트림/불노즈 누락, 보수용 여분 미확보) 5개 추가.
  - `tools/carpet-calculator.html` (노출364) — "Broadloom Carpet vs. Carpet Tiles" 비교표(설치난이도/waste/보수/적합공간) + how-to-install-carpet-tiles.html 프로젝트로 상호링크 신설 + "Common Carpet Ordering Mistakes"(계단 누락, nap 방향, 롤 단위 반올림, 클로젯 누락) 4개 추가.
  - `tools/packing-box-calculator.html` (노출250) — "Common Packing Mistakes to Avoid"(과적재, 부족적재로 인한 찌그러짐, 라벨 누락, 접시 눕혀담기, open-first 박스 부재) 5개 추가.
  - contractor-cost-calculator(노출336)는 이미 red-flag 리스트/hourly+sqft 비교표/quote 가이드가 충실해서 이번 라운드는 skip(수확체감 판단).
- **CTR 개선 실행 완료**: 0클릭 + 포지션 양호한데 안 눌리는 페이지 4건, title/meta에 숫자 훅 추가 (H1·JSON-LD headline 유지, 텍스트만 변경이라 화면 확인 불필요)
  - `tools/packing-box-calculator.html` (노출250/순위31.76/클릭0) — "(60–80 for 3BR)" 훅 추가
  - `blog/peel-and-stick-wallpaper-calculator.html` (순위11.07인데 CTR 0.7%인 이례적 케이스 — 포지션 대비 완전 손실 구간) — "Rolls Needed by Brand (Free)" 훅으로 교체
  - `blog/how-much-does-it-cost-to-tile-a-floor.html` (노출173/순위37.01/클릭0) — 제목에 "$7–$25/Sq Ft" 가격대 훅 추가
  - `blog/how-much-soil-for-raised-bed.html` (노출58/순위33.59/클릭0, 기존 제목이 아예 훅 없이 사이트명만 붙어있던 케이스) — "(Formula + Chart)" 훅 추가
- **sitemap.xml**: 위 7개 파일 lastmod 2026-07-17로 갱신. 블로그 3개는 changefreq가 07-15 조치(tools만 yearly→monthly 변경) 때 빠져서 여전히 yearly였던 걸 발견, monthly로 같이 수정.
- HTML 태그 무결성(HTMLParser) + JSON-LD 파싱 + 내부링크 존재 여부 전부 스크립트로 검증 후 push, Actions 배포 success 확인.
- **다음 세션 참고**: mulch-calculator처럼 "FAQ 스키마는 있는데 화면에 안 보이는" 케이스가 다른 페이지에도 또 있을 수 있으니, 새 GSC 리포트 받으면 이번에 쓴 전수 스캔 스크립트(스키마 유무 vs "Frequently Asked Questions" 텍스트 유무 grep 대조)를 먼저 돌려서 재확인할 것. "Common Mistakes" 섹션도 34개 툴 중 3개만 있는 상태라 나머지 페이지들(특히 다음 라운드에 노출 늘어나는 페이지)도 순차적으로 채워나갈 것.

## 2026-07-17 추가 작업 (같은 세션, 사용자가 "신규 너무 안 한다, 확장을 최대해라" 재요청)
- **7개 신규 카테고리 추가 웹서치**: deck mud calculator(RemodelCalculators/HomeDecorCalc/johnbridge 등 이미 장악 — 07-13에 labor-rate 클러스터로 잘못 분류돼 스킵됐던 걸 재확인했는데 결론은 동일하게 스킵), backsplash tile calculator(타일 소매업체 다수 자체 계산기 보유), vinyl siding calculator(Lowe's까지 포함 10개+ 경쟁), compost calculator(compost.tools 하나가 계산기 10종 보유), artificial turf calculator(터프 업계 사이트 다수), concrete 양생시간 가이드(8개+ 경쟁, slabcalc.co 등 계산기 비교 전문사이트 포함), grout 양생/실런트 대기시간 가이드(Bob Vila 등 대형 매체 포함 7개+), 소형 욕실 리타일 번들형 콘텐츠(This Old House/Modernize 등 리드젠 대기업 다수, remodelcostcalc.com은 "5x7/5x8 욕실" 특정 사이즈 앵글까지 이미 선점) — **전부 포화 확인, 스킵**.
- **결론**: 2026년 기준 홈임프루브먼트 계산기+정보성 가이드 니치 전체가 계산기 전문사이트(calc-farm)와 대형 홈서비스 리드젠 업체(Angi/HomeAdvisor/Modernize류) 양쪽에 의해 극도로 포화된 상태. "신규 페이지"로 미개척 키워드를 찾는 접근 자체가 한계에 도달했다고 판단, 아래로 전략 전환.
- **전략 전환 — 리인포스먼트 확대 실행**: 지난 라운드(mulch/tile/carpet/packing-box 4개)에 이어 노출량 상위 나머지 10개 툴에 동일하게 "Common Mistakes"류 섹션 추가 완료: wallpaper-calculator(392노출), concrete-calculator(191), lawn-seed-calculator(133), fence-calculator(117), hardwood-floor-calculator(99), stain-calculator(90), bathroom-remodel-cost-calculator(86), soil-calculator(82), paint-coverage-calculator(75), drywall-calculator(58). **34개 툴 중 16개 완료(기존 paint/primer 포함), 18개 남음** — 다음 세션도 노출량 순으로 계속 이어갈 것(다음 후보: room-area-calculator, moving-cost-calculator[단 moving은 콘텐츠 자체보다 시장 포화 이슈라 우선순위 낮음], gutter-calculator, insulation-calculator, roofing-calculator, garden-area-calculator, gravel-calculator 등).
- **검색의도 불일치 건 실제 조치**: "1 gallon paint price" 계열 쿼리(노출~100, 순위 1위, 클릭 0)를 07-13/07-15에는 "구글이 알아서 재배정할 것"이라며 방치했었는데, 이번엔 **직접 조치**함 — paint-calculator.html(수량계산기) H1 바로 아래에 가격 답변 콜아웃 박스 추가("$20–$80" + how-much-does-a-gallon-of-paint-cost.html 블로그·paint-cost-calculator.html 링크). 순위 1위인 페이지를 그냥 놀리지 않고 실제 클릭 전환을 시도한 케이스. **이건 새 UI 요소라 사용자 화면 확인 필요.**
- **다음 세션 참고**: "신규 카테고리 있는지" 재확인 요청이 오면, 이번 세션에서 이미 15개+ 카테고리(누적)를 웹서치로 확인한 상태이므로 완전히 새로운 각도(예: 멀티툴 프로젝트 번들형 인터랙티브 콘텐츠, 또는 GSC에 실제 노출되는데 서비스 안 되는 초저볼륨 쿼리)가 아니면 반복 확인보다 리인포스먼트 심화(Common Mistakes 나머지 23개 툴 + FAQ누락 재스캔)에 우선순위를 둘 것.

## 현재 콘텐츠 (2026-07-17, 세션 종료 시점)
- 툴 34개, 블로그 47개, 프로젝트 20개 — 전 페이지 FAQ 있음(시각적으로 노출, 스키마와 일치 확인됨)
- "Common Mistakes/비교" 섹션 있는 툴: **16/34** — paint, primer(기존) + mulch, tile, carpet, packing-box(1차) + wallpaper, concrete, lawn-seed, fence, hardwood-floor, stain, bathroom-remodel-cost, soil, paint-coverage, drywall(2차, 이번 세션). 남은 18개는 노출량 순으로 다음 세션 계속 진행.
- paint-calculator.html에 "gallon of paint price" 검색의도 대응 콜아웃 박스 추가(신규 UI, 사용자 확인 필요).

## 2026-07-19 작업 (GSC 2026-07-19 export, "AI검색은 콘텐츠 문제해결력이 핵심 + 롱테일 전략 + 애드센스 수익화 관점 우선순위" 지시 반영)
- **Coverage**: 심각한 문제 45(발견됨14+크롤링됨28+리디렉션3) — 07-17과 완전 동일, 계속 정체. 조치 지시받은 적 없는 리디렉션 3건은 계속 무시. 자연 해소 대기 지속.
- **Performance 1000개 검색어 전수 필터링** (34툴/47블로그/20프로젝트 슬러그 토큰 매칭, coverage 40% 미만 & 노출 5+ 조건) → 후보 18개 중 실사용 가능한 신규 기회 0개. 전부 (a) 기존 blog(diy-vs-hiring-a-contractor)와 문구만 다른 동일 의도("hire a contractor or do it yourself" 88회 — 이미 커버 중), (b) tile-calculator.html에 이미 보강된 "타일 오버리지" 의도, (c) 네덜란드어 타일 쿼리, (d) 노출 5~14회 초저볼륨. **신규 콘텐츠 후보 0개** (5세션 연속 동일 결론).
- **웹서치로 신규 카테고리 2건 추가 확인 → 둘 다 스킵**:
  1. 카운터탑(countertop) 계산기 — squarefootcalculator.org, toolcr.com, countertop-calculator.com(도메인 2개), graniteselection.com 등 전용 계산기·화강암 소매업체 6개+가 이미 정교하게 장악(waste factor, sink cutout까지 반영). 완전 포화.
  2. "타일 오버리지 얼마나 사야 하나" 단독 블로그 — HomeAdvisor, cletile.com, tilesnstone.com 등 다수가 이미 상세히 다룸 + 우리 tile-calculator.html의 "Common Tile Ordering Mistakes" 섹션이 이미 이 의도를 커버 중(신규 페이지 만들 근거 없음, 기존 자산으로 충분).
  - **결론**: 신규 페이지 계속 없음. 리인포스먼트(기존 자산 강화)에 계속 집중하는 게 맞다는 판단 재확인.
- **버그 발견/수정 — square-footage-calculator.html에 FAQ 섹션 중복**: "Frequently Asked Questions" H2가 두 번, 서로 다른 Q&A 4개씩(총 8개, 겹침 없음)이 따로 있었음 — 이전 보강 작업 때 기존 섹션을 지우지 않고 새 섹션만 추가해서 생긴 버그로 추정. 8개 질문 전부 살려서 하나의 FAQ로 병합, JSON-LD FAQPage 스키마도 8개 전부로 동기화(기존엔 4개만 반영돼 화면-스키마 불일치 상태였음).
- **콘텐츠 보강 — "Common Mistakes" 섹션 없는 34개 툴 중 실제 공백 재조사**: 지난 세션 기록엔 "18개 남음"으로 돼 있었으나, 이번에 확장된 패턴(Mistake/Comparison/Wrong/Red Flag/Avoid/vs.)으로 전수 재스캔한 결과 **실제 공백은 11개**였음(기존 기록이 "Red Flags", "Where Budgets Go Wrong" 같은 동의어 섹션을 놓치고 있었음). 이 중 노출량 있는 5개를 이번 세션에 처리:
  - `primer-calculator.html` (노출576, 사이트 내 1위) — Common Primer Mistakes 5개 추가 (흰색 프라이머+진한색 위에 칠하기, 페인트 커버리지 기준으로 잘못 계산, 보수 부위 프라이머 생략 등)
  - `square-footage-calculator.html` (노출422) — 위 버그 수정 + Common Square Footage Mistakes 5개 추가
  - `paint-calculator.html` (노출179) — Common Paint Buying Mistakes 5개 추가 (반내림 구매, 배치 안 맞춰 사기, 트림용 별도 페인트 누락 등)
  - `flooring-calculator.html` (노출60) — Common Flooring Ordering Mistakes 5개 추가 (아클리메이션 생략, 균일 waste factor 오적용, 서브플로어 평탄도 미확인 등)
  - `roofing-calculator.html` (노출29) — Common Roofing Estimate Mistakes 5개 추가 (풋프린트=지붕면적 착각, 릿지캡/스타터 누락, underlayment 예산 누락 등)
  - **재확인/스킵**: `contractor-cost-calculator.html`(노출379)는 "Contractor Red Flags to Watch For" 섹션이 이미 있어서 실질적으로 커버됨, `bathroom-remodel-cost-calculator.html`(노출128)도 "Where Bathroom Remodel Budgets Go Wrong" 섹션이 이미 있어서 스킵 — 둘 다 지난 세션 기록의 "미완료" 표시가 틀렸던 케이스.
  - **노출 0인 나머지 4개(garden-area, home-renovation-roi, insulation, renovation-cost-estimator)는 이번 라운드 보류** — 사용자가 명시한 "애드센스 수익화 관점 우선순위" 지시에 따라, 검색 노출이 전혀 없는 페이지보다 실제 노출 발생 중인 페이지 강화가 클릭 전환 가능성이 높다고 판단. 다음 세션에 노출이 생겼는지 먼저 확인 후 순서 결정할 것.
- **CTR 개선 실행** (title/meta 텍스트만 변경, H1·JSON-LD headline 유지 — 화면 확인 불필요):
  - `tools/fence-calculator.html` (순위20.91/노출117/클릭0, 포지션 상위인데 0클릭인 명확한 손실 구간) — "+ Total Cost (Free)" 훅 추가
  - `projects/how-to-install-carpet-tiles.html` (순위42.82/노출128/클릭0) — "DIY in a Weekend, No Glue Needed" 훅으로 교체(peel-and-stick 각도 강조)
  - `blog/how-deep-should-raised-garden-bed-be.html` (순위36.35/노출46/클릭0) — "(6-24" by Plant)" 숫자 훅 추가, 페이지 본문의 실제 깊이 범위(4~24인치, FAQ의 "최대 유효 깊이 24인치")와 대조해 정확성 확인 후 적용
  - `blog/how-much-gravel-for-garden-bed.html` (순위11.63/노출49/클릭0, 사이트 내 최고 포지션인데 0클릭) — **재수정 보류**: 이미 07-13/07-15에 "60% cheaper" 훅이 적용된 상태고, 노출 자체가 48시간 이내에 반영되기엔 시간이 부족(3개월 누적 데이터라 최신 타이틀의 효과가 아직 거의 반영 안 됐을 가능성 높음). 노출 49회 자체도 표본이 작아 포지션 11위라도 0클릭이 통계적으로 이례적이지 않음 — 다음 리포트에서 재확인.
- **sitemap.xml**: 위 8개 파일(primer/paint/square-footage/flooring/roofing-calculator, fence-calculator, how-to-install-carpet-tiles, how-deep-should-raised-garden-bed-be) lastmod 2026-07-19로 갱신. how-deep-should-raised-garden-bed-be.html은 JSON-LD dateModified도 동기화.
- **검증**: HTML 태그 무결성(HTMLParser, open/close 스택 확인) + JSON-LD `json.loads()` 파싱(전 파일 통과) + 내부링크 실제 파일 존재 확인 + sitemap.xml `xml.etree.ElementTree.parse()` 유효성(108 URL = 실제 html 파일 수 108개 정확히 일치, 고아 페이지 없음) + `node --check`로 수정 파일들의 인라인 `<script>` 문법 확인 — 전부 통과 후 push, Actions 배포 success 확인.
- **다음 세션 참고**:
  1. "Common Mistakes/비교" 섹션 진짜 공백은 이제 4개뿐(garden-area, home-renovation-roi, insulation, renovation-cost-estimator) — 전부 노출 0. 다음 GSC 리포트에서 이 4개 중 노출이 생긴 게 있으면 그것부터 처리.
  2. 앞으로 "Common Mistakes 있는지" 스캔할 때는 "Mistake/Comparison" 뿐 아니라 "Wrong/Red Flag/Avoid/vs." 패턴까지 넓게 검색할 것 — 좁은 패턴으로 스캔하면 이번처럼 이미 커버된 페이지를 "미완료"로 잘못 표시하게 됨.
  3. 신규 콘텐츠는 5세션 연속 후보 0건 — 니치 자체가 포화 상태이므로, 다음에도 "신규 왜 안 하냐" 재요청이 오면 반복 재확인보다 (a) 노출 0인 나머지 페이지 보강, (b) CTR 최적화 잔여 대상 스캔, (c) 사이트 구조적 버그 재점검(이번 FAQ 중복 버그처럼 — 다른 페이지에도 유사 중복이 있을 수 있으니 전수 스캔 스크립트를 34+47+20개 전체에 돌려볼 것)에 우선순위.

## 현재 콘텐츠 (2026-07-19, 세션 종료 시점)
- 툴 34개, 블로그 47개, 프로젝트 20개 (신규 없음, 5세션 연속) — 전 페이지 FAQ 있음
- "Common Mistakes/비교" 섹션 있는 툴: **30/34** (실질적으로 거의 완료). 남은 4개(garden-area, home-renovation-roi, insulation, renovation-cost-estimator)는 전부 노출 0 — 노출 생기면 우선 처리.
- CTR 텍스트 훅 적용 누적: fence-calculator, carpet-tiles 프로젝트, raised-bed-depth 블로그(이번 세션) + gravel-for-garden-bed, primer, fence 등(이전 세션) — 대부분 데이터 반영 시차 있어 다음 리포트에서 클릭 발생 여부 확인 필요.
- square-footage-calculator.html FAQ 중복 버그 수정 완료 — 유사 버그가 다른 페이지에도 있을 가능성, 다음 세션 전수 스캔 권장.

## 2026-07-19 세션 2 (같은 날, 사용자가 "신규를 너무 안 한다, 롱테일로 공격적으로 선점해라, 카테고리 넓혀도 된다" 재요청)
- **문제 인식**: 지금까지 "완전히 새로운 카테고리(계산기)"만 찾아왔는데, 홈임프루브먼트 "계산기" 니치 자체가 이미 calc-farm 사이트들(전용 계산기 사이트 5~10개씩)로 완전 포화된 상태라 이 방식으로는 5세션 연속 신규 0건이었음. 전략을 바꿔서 "계산기(수량 계산)"가 아니라 "비교/판단(어떤 걸 써야 하나)" 콘텐츠 각도로 재탐색 — 계산기 사이트들은 대부분 이 각도를 커버하지 않음.
- **웹서치로 9개 후보 신규 검토**:
  1. 클로짓/셀빙 계산기 — homewyse, localservicecalculator, designingidea, toolcroze 등 4개+ 전용 계산기, 포화, 스킵
  2. 제너레이터 사이징 계산기 — generatorfixer, builditcalc, iscsales, homegeneratorcalculator, electriciancalc, friendlycalc, Generac(브랜드) 7개+ 확인, 포화, 스킵
  3. 장작(firewood cord) 계산기 — treeplantation, omnicalculator, firewood-for-life, cordofwoodcalculator, firewoodflex, chimneyworks, firepitsurplus, firewoodcalc 8개+ 확인, 포화, 스킵
  4. 데크 발러스터(baluster) 계산기 — decks.com, inchcalculator, deckorators, decksdirect(2개), omnicalculator, arnoldwood, activecalculator, calculatorcove 9개+ 확인, 포화, 스킵
  5. 파이어핏 자갈 계산기 — stone-calculator.org, hellogravel, calculatoryard, builditcalc, camperupgrade, landscapebarn, homedepot 7개+ 확인, 포화, 스킵
  6. 캐비닛 리페이싱 vs 교체 비교 — Angi, Kitchen Cabinet Guys, Custom Kitchen Cabinets, 180Kitchens, Southwest Kitchen, HomeAdvisor 등 8개+ 전문 아티클 확인, 포화 + 우리 사이트에 캐비닛 관련 툴 자체가 없어서 적합성도 낮음, 스킵
  7. 에그쉘 vs 새틴 페인트 마감 비교 — Family Handyman, Toolstation, 21oak, bernardospainting, paintprosmart, sherwoodpaint, AOL 등 8개+ 확인, 포화. **게다가 우리 paint-calculator.html에 이미 "Paint Finish Guide: Which Sheen for Which Room?" 섹션으로 커버 중** — 중복 콘텐츠 방지 차원에서도 스킵
  8. 토양(topsoil vs garden soil vs potting soil) 비교 — savvygardening, bobvila, almanac, rosysoil, gardeningknowhow, hgtv, mccartymulch, thedirtbag, AOL 등 10개+ 원예 미디어 확인, 완전 포화, 스킵
  9. 무빙트럭 사이즈 계산기 — extraspace, agoyu, movingplace, movingtrucksize.com(2개), reputationmovers, movingmuscle, oregontrailmoving 8개+ 확인, 기존에 스킵 확정된 moving 클러스터와 동일 성격, 스킵
- **실제 빈자리 2건 발견 → 신규 블로그 2개 제작**:
  1. `blog/self-leveling-compound-vs-plywood-underlayment.html` — "어떤 서브플로어 보강재를 써야 하나" 판단형 콘텐츠. 웹서치 결과 이 주제는 포럼(DIYChatroom, Houzz, FlooringForum)과 오래된 업계 기술문서뿐, 깔끔한 현대식 DIY 가이드가 없었음 — **순수 신규 발견**(계산기 자체는 self-leveling-compound-calculator류로 이미 9개+ 포화 확인했지만, "어느 걸 써야 하나" 판단 콘텐츠는 완전히 다른 검색의도라 비어있었음). flooring-calculator.html, hardwood-floor-calculator.html과 양방향 링크.
  2. `blog/1-2-vs-5-8-drywall.html` — "1/2인치 vs 5/8인치 드라이월 중 뭘 써야 하나" 판단형 콘텐츠. 경쟁은 중간 수준(dgfloors, mudcopro, mchughbuildersnj 등 업체 블로그 3개 + 포럼 다수, calc-farm급 포화는 아님) — 사용자가 지시한 "경쟁이 세면 롱테일로 뚫어라" 원칙 적용. **참고**: drywall-calculator.html과 how-much-drywall-do-i-need.html에 이미 이 질문에 대한 한 줄짜리 FAQ 답변("1/2인치는 벽, 5/8인치는 차고용")이 있었음 — 완전 백지 상태는 아니고, 기존 한 줄 답변을 비교표/새깅 메커니즘/화재등급 코드 세부사항/스크류 길이 실수 등을 포함한 완전한 가이드로 심화 확장한 것. drywall-calculator.html과 양방향 링크.
- **두 글 모두**: 비교표, Common Mistakes 섹션, FAQ 4개, Article+FAQPage JSON-LD 스키마 포함 — 07-17 세션 지시(AI검색은 문제해결/비교분석 콘텐츠 우대) 원칙 그대로 적용.
- **사이트 전역 반영**: nav.js(BLOGS 배열 최상단), blog/index.html(BLOG_POSTS 배열 + noscript 정적 링크), llms.txt, sitemap.xml(110 URL = 실제 파일 수 110개 정확히 일치) 전부 업데이트. 상호 참조 페이지(flooring-calculator, hardwood-floor-calculator, drywall-calculator, how-much-drywall-do-i-need, how-to-install-drywall 프로젝트, how-to-calculate-flooring-for-a-room, how-much-hardwood-flooring-do-i-need) 7곳에 양방향 링크 추가.
- **검증**: HTML 태그 무결성 + JSON-LD 파싱 + 내부링크 존재 + sitemap.xml 유효성 + nav.js/blog-index 인라인 스크립트 `node --check` 전부 통과 후 push, Actions 배포 success 확인.
- **다음 세션 참고**:
  1. "계산기(수량)" 각도는 완전히 막혀있음(9세션 누적 20개+ 카테고리 확인, 전부 포화) — 신규 아이디어가 더 필요하면 "판단/비교" 각도(어느 자재/방법을 써야 하나)로 계속 찾을 것. 이 각도가 이번에 2건 성공했음.
  2. 판단형 콘텐츠 후보를 찾을 때는 검색 결과에 "계산기 사이트"가 아니라 "포럼/오래된 기술문서/개별 업체 블로그"만 나오는지 확인하는 게 빈자리 판별 기준 — 이번 self-leveling 사례가 그 예시.
  3. 신규 글을 만들기 전엔 반드시 기존 사이트에 관련 언급이 있는지(FAQ 한 줄짜리라도) grep으로 확인할 것 — 이번 drywall 건처럼 완전 백지가 아니라 "얕은 기존 언급의 심화"인 경우가 있을 수 있음, 이 경우도 신규 가치가 있으면 진행하되 handover에 정확히 기록.
  4. 아직 못 찾은 "판단형" 후보 방향: 다른 카테고리(콘크리트, 타일, 지붕)에서도 유사한 "A자재 vs B자재, 언제 뭘 쓰나" 질문이 남아있을 수 있음 — 다음 세션에 이어서 탐색 가능.

## 현재 콘텐츠 (2026-07-19, 세션 2 종료 시점 — 최종)
- 툴 34개, 블로그 **49개**(+2, 이번 세션), 프로젝트 20개
- "Common Mistakes/비교" 섹션 있는 툴: 30/34, 남은 4개는 노출 0
- 신규 블로그 2개: self-leveling-compound-vs-plywood-underlayment, 1-2-vs-5-8-drywall — 둘 다 "판단/비교"형 콘텐츠로 계산기 포화 니치를 우회한 케이스

## 2026-07-19 세션 3 (같은 날, 사용자가 "더 할 거 없냐" 재질문 후 능동 진행)
- **전수 버그 스캔 실행** (핸드오버에 남겨둔 "다음 세션 참고" 항목 실행): 툴/블로그/프로젝트 103개 페이지 전체를 "Frequently Asked Questions" H2 중복 여부 + FAQPage 스키마-화면 문항 수 불일치 여부로 스캔.
  - **`tools/stain-calculator.html`에서 동일한 FAQ 중복 버그 추가 발견** (노출 110회/분기) — square-footage-calculator와 완전히 같은 패턴(서로 다른 Q&A 4개씩, 총 8개, 겹침 없음, 이전 보강 작업 때 기존 섹션 안 지우고 새로 얹은 것으로 추정). 하나로 병합, JSON-LD 8개 전부 동기화. 검증 통과 후 push, 배포 성공 확인.
  - 나머지 101개 페이지에서는 추가 발견 없음 — 이 버그 패턴은 이제 사이트 전체에서 해결된 것으로 판단.
- **"판단/비교"형 신규 콘텐츠 추가 탐색 (콘크리트/타일/지붕 카테고리)**: 세션2에서 예고한 대로 3개 후보 웹서치
  1. Sanded vs unsanded grout — Bob Vila, Marshalltown, Rubi, MTCopeland, Houzz, Apollotile, GroutMedic 등 7개+ 확인, 포화. **게다가 우리 grout-calculator.html에 이미 "Sanded vs. Unsanded vs. Epoxy Grout" 비교 섹션으로 커버 중** — 스킵.
  2. Thinset vs mastic 타일 접착제 — ClayImports, TileTools, GeorgeCeramic, ContractorsDirect, SaranaTile, D and G Flooring 등 6개+ 확인, 포화, 스킵.
  3. 펠트 vs 합성 지붕 언더레이먼트 — Western States, Benjamin Obdyke, Sheffield Metals, Bill Ragan, KPost, Warner Roofing, Reimagine Roofing 등 8개+ 지붕업체 블로그 확인, 포화, 스킵.
  4. (추가 확인) Quarter round vs shoe molding — Metrie, Lowe's, Craftsman Blog, Handyman's Daughter, Moulding Company, GoFlooring, WFM, ReallyCheapFloors, LA Floor Coverings 등 10개+ 확인, 완전 포화, 스킵.
  - **결론**: "판단/비교"형 각도도 무한정 열려있는 건 아님 — 콘크리트/타일/지붕처럼 이미 산업 자체가 큰 카테고리는 비교 콘텐츠까지 이미 업체 블로그들이 장악한 경우가 많음. 세션2에서 찾은 self-leveling/drywall-thickness 같은 "빈자리"는 상대적으로 틈새(서브플로어 준비, 특정 두께 선택)였기 때문에 가능했던 것으로 보임 — 다음에 이 각도로 더 찾을 때는 큰 산업 카테고리(타일/지붕/콘크리트 전체)보다 그 안의 세부 시공 디테일(우리가 이미 다루는 tile-calculator, roofing-calculator, concrete-calculator의 "다음 단계" 질문들)을 노려볼 것.
- 이번 라운드는 신규 콘텐츠 추가 없이 버그 수정 1건으로 마무리.

## 2026-07-19 세션 4 (같은 날, 사용자가 "네가 판단해서 진행해" 요청 — 능동 진행)
- **노출 0이라 미뤄뒀던 마지막 4개 툴 처리 결정**: 트래픽 없어도 콘텐츠는 미리 준비해두는 게 맞다고 판단(신규 저권위 툴이라 노출이 늦게 붙는 것뿐, 노출이 붙기 시작했을 때 콘텐츠가 없으면 그 타이밍을 놓침 + 34개 전체 일관성이 AI검색 인용 관점에서 유리).
  - `garden-area-calculator.html` — "Common Garden Bed Sizing Mistakes" 추가 (폭이 너무 넓어 중앙 손 안 닿음, 통로 공간 누락, 삼각형 면적 눈대중 과대추정, 일조량 확인 전에 사이즈 확정, 성장 후 확산 폭 무시)
  - `insulation-calculator.html` — "Common Insulation Mistakes" 추가 (배트 단열재 압착, 에어실링 순서, 소핏 벤트 막힘, 봉지 커버리지를 깊이 기준 대신 면적 기준으로만 계산, 방습층 위치 오류)
  - `renovation-cost-estimator.html` — "Common Renovation Budgeting Mistakes" 추가 (컨틴전시 생략, 견적 범위 안 맞는 비교, 검사 전 마감공사 진행, 변경주문 비용, 허가비 누락)
  - `home-renovation-roi-calculator.html` — 검토 결과 이미 "Projects That Often Disappoint at Resale" 섹션으로 실질적 커버 중, 앞서 contractor-cost/bathroom-remodel-cost와 동일하게 그대로 둠.
  - **결과: 34개 툴 전체가 Common Mistakes/비교 콘텐츠를 갖춤 (34/34 완료)**.
  - 검증(HTML/JSON-LD/링크/sitemap) 통과 후 push, 배포 성공 확인.
- 다음 세션에서는 "34/34 완료" 상태를 전제로, 새 GSC 리포트가 들어오면 이 4개 툴에 노출이 붙기 시작했는지부터 확인할 것.

## 2026-07-21 작업 (GSC 2026-07-21 export, 3개월 기준. "AI검색은 콘텐츠가 도메인권위보다 중요 + 문제해결/비교분석형 콘텐츠 + 롱테일 전략 + 애드센스 수익화 관점 우선순위" 지시 반영)
- **Coverage**: 심각한 문제 45(발견됨14+크롤링됨28+리디렉션3) — 07-17/07-19와 완전 동일, 계속 정체. sitemap=110=실제 html 파일 수(루트 4개 포함) 정확히 일치, 고아 페이지 없음. 계속 자연 해소 대기, 이번 라운드 조치 없음. 노출 0이던 마지막 4개 툴(garden-area, insulation, renovation-cost-estimator, home-renovation-roi)은 이번에도 페이지 리포트에 아예 등장하지 않음(여전히 노출 0) — 07-19 세션4에서 미리 콘텐츠 채워둔 게 맞는 판단이었는지는 계속 지켜볼 것.
- **Performance 1000+개 검색어 전수 필터링** (34툴/49블로그/20프로젝트 슬러그 토큰 매칭, 노출 5+ 조건) → 미매칭 18개 후보 전부 (a) 기존 blog(diy-vs-hiring-a-contractor)와 동일 의도("hire a contractor or do it yourself" 90회, "diy or hire a pro" 31회 — 이미 커버), (b) tile-calculator.html에 이미 보강된 "타일 오버리지" 의도("calculating tile overage" 13회, "tile overage percentage" 10회), (c) 무빙 관련(기존 스킵 확정 클러스터), (d) 네덜란드어 타일 쿼리(vloercalculator, hoeveel tegels 등). **신규 콘텐츠 후보 0개 — 7세션 연속 동일 결론.**
- **CTR 개선 후보 재확인, 이번 라운드 조치 없음**: 0클릭+순위 40위 이내 페이지 10개(paint-a-room 비용/packing-box/primer 블로그/tile-a-floor 비용/home-renovations-ROI/fence/soil-for-raised-bed/gravel-for-garden-bed/raised-bed-depth/moving-cost-guide) 전부 이전 세션들(07-13~07-19)에 title/meta 훅이 이미 적용된 상태. 사이트 전체 3개월 누적 클릭이 여전히 11건(모바일 7+데스크톱4)뿐이라 표본이 너무 작아 추가 판단 근거 없음 — 다음 리포트에서 재확인.
  - 참고: 모바일 CTR(0.25%)/평균순위(32.5)가 데스크톱(0.06%/65.4)보다 뚜렷이 우수한 추세 계속 유지.
- **웹서치로 신규 기회 재확인 (사이트 내 최고노출 카테고리 기준)**: "latex primer vs oil-based primer"(primer-calculator가 사이트 내 노출 1위, 605회/분기라 이 카테고리 우선 검토) → Craftsman Blog, Lowe's, Fine Homebuilding, True Value, Birla White, A Piece of Rainbow, Mrs. Ashley French, No Drip Painting, Supershade South 등 9개+ 매체가 이미 latex/oil/shellac 3종 비교를 상세히 커버, 완전 포화 확인 후 스킵. (mulch bulk-vs-bag, drywall 1/2·5/8 비교 등은 이미 사이트에 반영돼 있음을 grep으로 재확인.)
- **전략 전환 — 내부링크 구조 결함 발견/수정 (신규 액션 유형)**: "Common Mistakes"(34/34)·CTR 훅·FAQ 중복 버그 등 기존 보강 루틴이 사실상 소진된 상태라, 이번엔 103개 페이지 전체의 **내부링크 개수**를 스크립트로 전수 스캔(페이지당 평균 5.25개, 최소 2개). 그 결과:
  - **`tools/primer-calculator.html`(사이트 내 노출 1위, 605회)가 관련링크 단 2개뿐**이었고, 그마저도 자신의 짝꿍 블로그 3개(how-much-primer-do-i-need, how-many-coats-of-primer-do-i-need, when-to-use-primer-before-painting)로 가는 링크가 하나도 없었음 — 반대로 그 블로그 3개는 전부 primer-calculator로 링크가 걸려 있어서 **일방통행 구조**였음(사용자가 blog에서 tool로는 갈 수 있지만, tool에서 blog로는 못 감 — 방문자가 제일 많이 들어오는 페이지에서 다음 페이지로 이동할 경로가 없었던 것).
  - 같은 성격의 결함을 사이트 내 노출 상위 페이지 위주로 스캔해 총 **11개 파일**에서 발견/수정:
    - `tools/primer-calculator.html` — 짝꿍 블로그 3개 추가
    - `tools/tile-calculator.html` — how-to-tile-a-floor, how-to-grout-tile 프로젝트 추가
    - `tools/concrete-calculator.html` — how-to-pour-a-concrete-slab 프로젝트 추가
    - `tools/wallpaper-calculator.html` — how-to-wallpaper-a-room 프로젝트 추가
    - `tools/mulch-calculator.html` — how-to-lay-mulch 프로젝트 추가
    - `tools/paint-calculator.html` — paint-coverage-calculator, 커버리지 블로그, how-to-paint-a-room 프로젝트 추가
    - `tools/paint-coverage-calculator.html` — 가격 블로그(how-much-does-a-gallon-of-paint-cost) 추가
    - `blog/how-much-does-it-cost-to-paint-a-room.html`(사이트 내 블로그 노출 1위, 471회) — paint-coverage-calculator, 커버리지 블로그, 가격 블로그 3개 추가
    - `blog/how-much-does-it-cost-to-tile-a-floor.html` — how-to-grout-tile 프로젝트 추가
    - `blog/best-soil-for-raised-garden-beds.html` — raised-garden-bed-calculator, gravel-vs-mulch-for-garden-beds, how-to-plan-a-garden 추가
    - `projects/how-to-pour-a-concrete-slab.html`(기존 관련링크 1개뿐이었음) — how-much-concrete-do-i-need 블로그, square-footage-calculator 추가
  - **판단 근거(애드센스 수익화 관점)**: 신규 저볼륨 페이지를 새로 만드는 것보다, 이미 노출/방문이 발생 중인 최상위 페이지에서 사용자가 다음 페이지로 못 넘어가고 이탈하는 구조적 손실을 막는 게 세션당 페이지뷰(=광고 노출 수)에 더 직접적으로 기여한다고 판단. 부수적으로 색인 안 된 42개 페이지 쪽으로도 내부링크가 일부 뻗어있어 크롤링 발견에도 도움.
  - **검증**: HTML 태그 무결성(HTMLParser open/close 스택) + JSON-LD 파싱 + 내부링크 대상 파일 실제 존재 여부 + sitemap.xml lastmod 11개 파일 2026-07-21 갱신(+ 그중 3개는 changefreq도 stale yearly→monthly로 같이 정리) + `xml.etree.ElementTree` 유효성(110 URL = 루트4+tools34+blog49+projects20+각 index 3 = 실제 파일 수 110개 정확히 일치) 전부 통과 후 push, Actions 배포 success 확인.
- **다음 세션 참고**:
  1. 이번에 스캔한 "내부링크 개수 전수 스캔" 스크립트는 임계값을 노출 상위 페이지 위주(관련링크 ≤3개, 또는 짝꿍 콘텐츠 누락)로만 적용했음 — 노출이 낮은 나머지 페이지들도 같은 패턴(일방통행 링크, 관련링크 2~3개)이 남아있을 가능성 높음. 다음 세션에서 전체 103개 페이지로 스캔 범위를 넓혀 계속 이어갈 것 (이번 세션 스캔 스크립트: `re.findall(r'href="/(tools|blog|projects)/([a-z0-9\-]+)\.html"', content)`로 슬러그 추출 후 파일명 토큰 매칭으로 "명백히 관련 있는데 링크 없는 페이지" 찾는 방식).
  2. 신규 콘텐츠는 7세션 연속 후보 0건 — 니치 자체가 포화. 웹서치는 매 세션 사이트 내 최고노출 카테고리 1~2개로 좁혀서 확인하는 정도로 계속하되, 반복 재확인보다 (a) 내부링크 결함 스캔 확장, (b) 노출 붙기 시작한 페이지(특히 07-19 세션4에서 처리한 4개 툴) 확인, (c) CTR 표본이 쌓였는지(총 클릭 11건→더 늘었는지) 확인에 우선순위.
  3. GA 데이터(2026-06-23~07-20): 활성사용자 75명, (direct)/(none) 57명이 압도적 1위, google/organic 9명 — 아직 유기 검색 트래픽 자체가 매우 작은 초기 단계. 신규 콘텐츠보다 구조적 개선(내부링크, 색인)이 앞으로도 몇 세션은 더 유효한 우선순위일 것으로 판단.

## 현재 콘텐츠 (2026-07-21, 세션 종료 시점)
- 툴 34개, 블로그 49개, 프로젝트 20개 (신규 없음, 7세션 연속) — 전 페이지 FAQ 있음, Common Mistakes/비교 34/34 완료
- 이번 세션 신규 액션 유형: 내부링크(관련 콘텐츠 크로스링크) 결함 11개 파일 수정 — 사이트 전체 스캔은 아직 노출 상위 위주만 완료, 나머지는 다음 세션 계속
- 사이트 전체 트래픽 여전히 매우 작음(3개월 누적 클릭 11건) — 구조적 개선(내부링크/색인) 우선순위가 계속 유효

## 2026-07-21 세션 2 (같은 날, 사용자가 "신규를 안 했다, 공격적으로 카테고리 확장해라, 롱테일 또는 조회수 많고 문서수 적은 키워드를 찾아라" 재요청)
- **문제 인식**: 세션1에서 "신규 후보 0개"로 결론냈던 게 사용자 입장에선 수비적으로 보였음. 이번엔 실제로 신규 카테고리를 만드는 방향으로 전환.
- **8개 신규 후보 웹서치 (전부 전문 계산기/미디어 사이트 5~9개+로 포화 확인, 스킵)**:
  1. 다락 소핏/리지 벤트 계산기 — GAF, Owens Corning, Atlas Roofing, Quarrix, FAMCO, roofpitch.net, weathershieldroofers.com 등 7개+
  2. 창고(shed) 기초/자갈패드 계산기 — HelloGravel, slabcalc.co, gravelcalculators.com, backyardbases.com, YardCalc, constructlytools.com 등 7개+
  3. 매입등(recessed lighting) 계산기 — CityLightsSF, cdcalculators.com, homeprojectcalculator.com, homechisel.com, feslighting.com, evrycalc.com, northerncult.com 등 7개+
  4. 식물 간격(square foot gardening) 계산기 — bobbyfordkubota, ajaxcalculators, farmergrows, inchcalculator, gardencalcu.com 등 7개+
  5. 통합 룸 리노베이션 번들형 계산기("한 페이지에서 페인트+바닥재+드라이월 전부") — ProjectCalcs, mytimecalculator.com, best-calculators.com, constructlytools.com, costflowai.com, remodelum.com 등 이미 정확히 이 컨셉으로 허브 사이트 다수 존재. **"신규 콘텐츠 타입" 아이디어(번들러)까지 이미 레드오션임을 확인**.
  6. 펜스 포스트홀 콘크리트 계산기 — Inch Calculator, everything-about-concrete.com, MudMixer, treeplantation.com, Omni Calculator, materialcalcpro.com, concretecalculatoronline.com, Bob Vila 등 8개+
  7. 크리스마스 조명 계산기(정적 아티클 형태) — J Bell Services, Christmas Light Emporium, RoofScope, Christmas Light Source, Angi, Ollny, austintrimlight, luxlights 등 8개+ **역시 포화** (아래에서 이 주제로 신규 제작을 강행한 이유는 별도 설명)
  8. 데크/펜스 건축허가(permit) 가이드 — Decks.com, TimberTech, J&W Lumber, GetASitePlan, GoodLifeConstruction, PermitsGuide.com(전용), SideXPros, 시애틀시 공식사이트 등 8개+, 주별 가이드까지 이미 존재
  - **결론**: "홈임프루브먼트 수량 계산기"라는 콘텐츠 포맷 자체가 2026년 기준 사실상 전 토픽에서 포화 상태 — AI 콘텐츠 생성 시대에 calc-farm 사이트들이 빠르게 모든 틈새를 선점한 것으로 추정(다수가 2025~2026년 최근 날짜). 이건 안 찾아봐서가 아니라 실제 데이터임을 사용자에게 투명하게 전달함.
- **전략 전환 — "완전 무경쟁"을 포기하고 "완전히 새로운 카테고리 신설"로 실행**: 크리스마스 조명은 경쟁이 있지만(8개+), 우리 사이트에 전무했던 "연말/시즌" 카테고리 자체를 신설하는 결정을 내림. 근거:
  1. 카테고리 다양성 자체가 사이트 성숙도/신뢰 신호(AI검색 인용 관점에서도 유리)
  2. **타이밍 전략**: 7월(현재)에 발행하면 11~12월 검색 급증 전 몇 달간 크롤링/색인/권위 축적 시간 확보 — 시즌 콘텐츠는 계산기 콘텐츠와 달리 "먼저 만들어서 기다리는" 접근이 유효
  3. 계산 로직 자체는 지붕선/트리 높이/창문/문 입력 → 피트/스트랜드/전구 개수 산출로, 우리 fence/gutter/roofing 계산기와 같은 패턴 재사용 가능해 구현 리스크 낮음
- **신규 제작 (35번째 툴, "Holiday & Seasonal" 신규 카테고리 첫 항목)**:
  - `tools/christmas-lights-calculator.html` — 지붕선 길이, 모서리/피크 수, 창문/문 개수, 트리 높이+밀도(sparse/medium/dense), 조명 타입(미니/C9)을 입력받아 총 피트, 스트랜드 수, 전구 개수, 예상 비용 산출. 계산 로직은 node로 여러 입력값 조합 수동 검증(트리 6ft·medium 밀도 시 600전구 = 업계 통용 수치 "6ft 트리에 미니라이트 100개/ft" 정확히 일치 확인).
  - `blog/how-many-christmas-lights-do-i-need.html` — 측정법, 밀도별 비교표, 미니 vs C9 비교표, Common Mistakes 5개, FAQ 4개, Article+FAQPage JSON-LD.
  - **사이트 전역 반영**: nav.js(TOOLS+BLOGS 배열), tools/index.html(신규 `seasonal` 카테고리 + 필터버튼 + noscript 링크 + "34→35 free calculators" 카피 2곳), blog/index.html(BLOG_POSTS+noscript), index.html 홈(신규 카테고리 섹션+카드+"34→35 tools" 카피 2곳), llms.txt(신규 섹션+블로그 항목), sitemap.xml(신규 URL 2개, 112=실제 파일 수 112개 정확히 일치) 전부 업데이트.
  - **검증**: HTML 태그 무결성(수정/신규 파일 5개 전부) + JSON-LD 파싱 + 내부링크 존재 확인 + nav.js/blog-index/tools-index 인라인 JS `node --check` + sitemap XML 유효성 전부 통과 후 push, Actions 배포 success 확인.
- **다음 세션 참고**:
  1. "Holiday & Seasonal" 카테고리를 더 확장할 후보(할로윈 장식, 정원/야외 조명, 새해맞이 등)는 다음 세션에서 웹서치로 이어서 검토할 것 — 카테고리 자체가 신설됐으니 후속 콘텐츠로 카테고리 깊이를 키우는 게 완전 새 카테고리 하나 더 찾는 것보다 쉬울 가능성 있음.
  2. "계산기" 포맷은 사실상 전 토픽 포화 확정 — 앞으로 신규 아이디어는 (a) 우리가 이미 연 새 카테고리의 확장, (b) 세션2(07-19)에서 성공한 "판단/비교"형 롱테일(자재 A vs B, 좁은 서브토픽), (c) 타이밍이 유리한 시즌성 콘텐츠 세 가지 축으로 우선 탐색할 것.
  3. 크리스마스 조명 계산기는 노출 데이터가 아직 없음(당연히, 방금 발행) — 다음 GSC 리포트에서 색인 여부부터 확인.

## 2026-07-27 세션 (GSC 2026-07-27 export + GA 6/29-7/26 기준, "중복확인+키워드경쟁 조사+롱테일 활용, AI검색은 콘텐츠가 도메인권위보다 중요→문제해결/비교분석 위주, 애드센스 수익화 관점 우선순위" 지시 반영)
- **Coverage**: 심각한 문제 45(발견됨14+크롤링됨28+리디렉션3) — 07-17부터 완전 동일, 계속 정체. GSC Coverage 리포트 자체가 데이터 지연이 커서(차트 마지막 날짜가 07-10) 최신 상태 반영 안 됨. sitemap=117(이번 세션 전 114+baseboard/backsplash 등 반영)=실제 파일 수 정확히 일치, 고아 페이지 없음. 계속 자연 해소 대기, 이번 라운드 조치 없음.
- **Performance 1000개 검색어 전수 필터링** (37툴/53블로그/20프로젝트 슬러그 토큰 매칭) → 미매칭 50개 전부 (a) 기존 스킵 확정된 labor/moving-cost 클러스터(mover cost calculator, removals cost calculator, labor cost 등), (b) 네덜란드어 타일 쿼리(hoeveel tegels, vloercalculator 등), (c) 노출 1~17회 스팸성/초저볼륨 쿼리(외국어 잡음 포함). **신규 콘텐츠 후보 0개 — 9세션 연속 동일 결론.**
- **핸드오버에 남겨둔 "다음 판단형 롱테일 후보" 4개 웹서치로 재검증 → 전부 포화 확인, 스킵**:
  1. "왜 그라우트가 갈라지나"(원인진단형) — TileBar, Zerorez, Mapei, TCNA(공식), Calahan Bath, Magic Steam Co, Cavastone 등 7개+ 확인, 포화
  2. "샤워 니치는 타일 시공 전/후"(시공순서 판단) — Craving Some Creativity, Fine Homebuilding(2건), Palisade Tiles(2건), FloorElf, Houzz 등 6개+ 확인. 니치 종류(매립형 vs 표면부착형)에 따라 답이 갈리는 흥미로운 각도였지만 이미 다수 매체가 이 구분까지 다루고 있어 스킵
  3. "코너비드는 언제 필요한가"(drywall) — Fine Homebuilding, Today's Homeowner, Hyde Tools, Trim-Tex, NIUYUAN(2건), SinoExtrud(2건) 등 8개+ 확인, 완전 포화
  4. "1/4 vs 1/2 시멘트보드"(두께 선택, 07-19 성공 패턴과 동일 각도로 재시도) — ehow, upgradedhome, flooringclarity, DIYTileGuy, ArchitectureAdrenaline + DIY포럼 2개 등 7개+ 확인, 포화
  - **결론**: "판단형 롱테일" 패턴도 이제 거의 소진 — 07-19 세션에 성공한 3건(self-leveling vs plywood, 1/2 vs 5/8 drywall, cement board vs greenboard)이 남아있던 마지막 진짜 빈틈이었던 것으로 보임. 신규 콘텐츠보다 기존 자산 보강이 이번에도 압도적으로 유리하다고 판단.
- **★ 핵심 발견 — 사이트 전역 FAQPage 스키마 결함 (신규 발견, 61개 파일 수정)**: 툴/블로그/프로젝트 전체에 FAQ 시각적 섹션 유무와 FAQPage JSON-LD 스키마 유무를 대조하는 정밀 스캔을 처음으로 실행한 결과 — **툴 37개는 100% FAQPage 스키마 보유**, 반면 **블로그는 53개 중 41개, 프로젝트는 20개 전부(20/20)가 화면엔 FAQ Q&A가 있는데 구조화 데이터가 아예 없었음**(그동안 스캔은 "중복 스키마 vs 중복 안 됨"만 봤지 "스키마 자체의 부재"는 확인한 적 없었던 사각지대). FAQ 리치 스니펫 자체는 폐지됐지만, 사용자가 이번에 강조한 "AI검색은 콘텐츠의 문제해결력을 구조적으로 잘 표현하는 게 유리"라는 원칙에 정확히 부합하는 조치라 판단해 즉시 실행.
  - 61개 파일(블로그 41 + 프로젝트 20) 전부 화면의 `<p><strong>질문</strong> 답변</p>` 패턴을 파싱해 FAQPage JSON-LD를 자동 생성, 각 파일 기존 Article 스키마 바로 뒤(AdSense 스크립트 앞)에 삽입. 화면에 보이는 텍스트는 전혀 안 건드림 — **순수 메타데이터 추가라 사용자 화면 확인 불필요.**
  - 검증: 61개 파일 전부 HTML 태그 무결성(HTMLParser) 통과 + JSON-LD `json.loads()` 파싱 통과(원본 FAQ 답변에 중첩 태그가 하나도 없어 안전하게 텍스트 추출 가능했음) + 사이트 전체(113개 파일) 재검증도 이상 없음.
- **내부링크 결함 5건 수정 (07-21 세션에서 예고한 "전체 페이지로 스캔 범위 확대" 실행)**: 전체 111개 페이지 내부링크 개수 스캔(평균 5.4개, 최소 3개) 후 링크 최하위 페이지들의 "짝꿍 콘텐츠 누락/일방통행" 패턴 정밀 확인:
  - `tools/insulation-calculator.html` ↔ `projects/how-to-install-insulation.html` — **완전히 서로 링크가 없었음**(둘 다 square-footage-calculator 등만 링크), 양방향 신설
  - `tools/fence-calculator.html` → `projects/how-to-build-a-fence.html` 누락(반대 방향은 있었음, 일방통행) 추가 + `how-to-build-a-fence.html`에 비용 블로그(`how-much-does-it-cost-to-build-a-fence`) 링크도 누락돼있어 같이 추가
  - `tools/flooring-calculator.html` → `projects/how-to-install-lvp-flooring.html` 누락(반대 방향은 있었음) 추가
  - `tools/moving-cost-calculator.html`(노출 919회, **사이트 내 전체 최대 노출 페이지**) → `projects/how-to-move-house.html`, `blog/how-many-boxes-do-i-need-to-move.html` 둘 다 누락돼 있었음(반대 방향들은 이미 있었음) 추가. 노출이 가장 큰 페이지의 구조적 손실이라 우선순위 최상단으로 처리.
  - **판단 근거**: 애드센스 수익화 관점에서, 이미 노출/유입이 발생하는 페이지에서 사용자가 다음 페이지로 이동 못 하고 이탈하는 손실을 막는 게 신규 저볼륨 페이지 제작보다 세션당 페이지뷰(광고 노출수)에 더 직접 기여. 아직 전체 111개 페이지의 나머지 저링크 케이스(주로 프로젝트 폴더, 원래 outbound 링크 자체가 적은 구조)는 다 훑지 못함 — 다음 세션에 이어서 확인 가능.
- **CTR 개선 실행** (title/meta 텍스트만 변경, H1·JSON-LD headline 유지 — 화면 확인 불필요): 노출 있는데 0~1클릭이고 포지션이 나쁘지 않은데 아직 숫자훅이 없었던 페이지 3개 신규 발견
  - `tools/room-area-calculator.html` (노출414/클릭1/순위40.85) — "Rectangle or L-Shape, Instant Sq Ft" 훅 추가(square-footage-calculator와 차별화 위해 L자형+즉시성 강조)
  - `tools/carpet-calculator.html` (노출573/클릭0/순위50.58) — "Sq Yards + Waste Factor (Free)" 훅 추가
  - `tools/contractor-cost-calculator.html` (노출432/클릭0/순위56.29) — 페이지 내 실제 요금표 데이터 기준 "$25–$150/hr" 실측 범위 훅 추가(일반 컨트랙터 $50-150, 페인터/플로어링/드라이월 등 최저 $25 — 표 전체 최저~최고 정확히 반영)
- **sitemap.xml**: 위 61개(FAQPage) + 4개(내부링크 수정 tools) + 3개(CTR) 총 64개 파일 lastmod 2026-07-27로 갱신. XML 유효성(`xml.etree.ElementTree`) 통과, 117 URL = 실제 html 파일 수(37+1 tools, 53+1 blog, 20+1 projects, 루트4) 정확히 일치.
- **검증**: 수정 69개 파일 전부 + 사이트 전체 113개 파일 재검증 — HTML 태그 무결성(HTMLParser open/close 스택) 전체 통과, JSON-LD `json.loads()` 파싱 전체 통과, 내부링크 href 대상 파일 실제 존재 여부 전체 통과, sitemap XML 유효성 통과. 전부 push 후 GitHub Actions 배포 success 확인.
- **화면 변경 없음**: 이번 세션 조치 전부(FAQPage 스키마 추가, 내부링크 몇 줄 추가, title/meta 텍스트 교체)가 시각적으로 새 UI 요소를 만드는 게 아니라 기존 화면 그대로에 메타데이터/링크만 보강한 것 — **사용자가 브라우저로 확인해야 할 페이지 없음** (단, 원하면 아래 페이지들 링크 참고: room-area-calculator, carpet-calculator, contractor-cost-calculator — title 텍스트가 브라우저 탭에 바뀐 걸로 보임).
- **다음 세션 참고**:
  1. **신규 콘텐츠 발굴은 사실상 완전히 소진**(9세션 연속 GSC후보 0건, 판단형 롱테일도 07-19의 3건 이후 4번의 재시도 전부 실패) — 다음에 "신규 왜 안 하냐" 재요청이 오면, 반복 재확인보다 이번처럼 **사이트 전역 구조 스캔으로 새로운 종류의 결함**(이번엔 FAQPage 스키마 부재)을 찾는 접근이 더 생산적이었음. 다음 후보: (a) OG 태그/Twitter Card 메타 존재 여부 전수 스캔, (b) 이미지 alt 텍스트 전수 스캔, (c) 내부링크 나머지 페이지(특히 project 폴더 전반) 스캔 마무리.
  2. FAQPage 스키마는 이제 111개 페이지 중 108개(툴37+블로그41+프로젝트20+기존5블로그+미검토분) 사실상 전부 보유 — 혹시 놓친 파일 있는지만 다음 세션 초반에 한번 재확인.
  3. 내부링크 결함 스캔은 이번에 전체 111페이지로 확대했지만 "링크 개수가 적은 페이지" 위주로만 봤음 — 프로젝트 폴더는 원래 outbound 링크 구조 자체가 툴/블로그보다 적게 설계돼 있어서(대부분 3~4개가 정상 범위), 진짜 결함(짝꿍 페이지 완전 누락)인지 원래 구조인지 매번 개별 확인 필요.
  4. GA 데이터(2026-06-29~07-26): 활성사용자 69명, 신규 71명 — (direct)/(none) 53명 압도적 1위, google/organic 9명, bing/organic 2명, 나머지는 Findly.tools/kittylaunch/foundrlist/newtool.site/twelve.tools 같은 툴 런칭 디렉토리 referral. 유기검색 자체는 여전히 초기 단계 — 구조적 개선(이번 세션의 스키마/내부링크류)이 앞으로도 몇 세션은 신규 콘텐츠보다 우선순위 높을 것으로 판단.

## 참고: 사용자가 직접 커밋한 변경사항 (세션 외)
- 2026-07-21, 2026-07-22에 사용자가 직접 `index.html`에 커밋 2건 추가 (KittyLaunch, Sell With boost 런칭 배지) — 다음 세션에서 작업 시 이 배지들을 실수로 지우지 않도록 주의할 것.

## 2026-07-24 세션 (새 GitHub 토큰, 사용자가 "신규 좀 해볼까, 키워드를 다양하게 폭넓게 찾아보고 경쟁강도 체크, 세면 롱테일로, 중요기능은 경쟁 세도 결국 해야된다" 요청)
- **폭넓은 키워드 후보 리서치**: 사이트 자체 갭 분석(36개 툴 목록 중 "있어야 할 코어 카테고리인데 없는 것")부터 시작 — 백스플래시 타일, 걸레받이/트림, 파버 패티오, 잔디 뗏장(sod), 옹벽, 조리대, 보드피트 목재, 옷장 정리 등 후보 리스트업.
- **경쟁강도 체크 (웹서치 4건)**:
  1. 백스플래시 타일 계산기 — Billd, remodelcalculators.com(TCNA/ANSI 공식까지 탑재), Inch Calculator, Fireclay Tile, Transworld Tile 등 6개+ **강한 경쟁**
  2. 걸레받이/트림 계산기 — remodelcalculators.com(trim+crown+casing+shoe 통합), Inch Calculator, constructioncalculate.com, builditcalc.com, themouldingcompany.com, turn2engineering.com, diyproject.ai 등 7개+ **강한 경쟁**
  3. 파버 패티오 계산기 — Omni Calculator, Inch Calculator, calculator-online.net, concrete-calculator.org, stonecenters.com, concalculator.com, landscapioai.com 등 7개+ **강한 경쟁**
  4. 잔디 뗏장(sod) 계산기 — Ergeon, Inch Calculator, concalculator.com, usasod.com, activecalculator.com, 각종 잔디농장 자체 사이트 등 9개+ **매우 강한 경쟁** (잔디농장들이 영업 목적으로 자체 계산기를 많이 만들어둠 — 우리 브랜드와 결합도 낮다고 판단해 이번엔 스킵)
- **판단**: 4개 전부 경쟁 강함. 이 중 "걸레받이/트림"을 최우선으로 선택한 이유 — 우리 사이트가 paint/drywall/flooring/tile 등 "Space & Area" 카테고리를 이미 촘촘히 다루면서 정작 홈임프루브먼트 계산기 허브라면 반드시 있어야 할 트림/걸레받이가 **완전히 비어있었음**. 이건 신규 저경쟁 틈새가 아니라 "우리 사이트 자체의 구멍"이라 사용자 지시("중요기능은 경쟁이 세도 해야된다")에 정확히 해당한다고 판단해 강행.
- **신규 제작 (36번째 툴)**:
  - `tools/baseboard-trim-calculator.html` — 벽 둘레(전체 방 합산 가능) + 문/창문 개수 + 폐기율 + 자재 규격(8/10/12/16ft) + 자재 등급을 입력받아 걸레받이·문선/창문선(선택)·크라운몰딩(선택) 각각의 총 피트·보드 개수·비용을 산출. 최상위 경쟁사(remodelcalculators.com)와 동급으로 걸레받이+문선+창문선+크라운을 한 화면에서 전부 계산하도록 만들어 완성도로 차별화.
  - `blog/how-much-baseboard-do-i-need.html` — 방 크기별 참고표, 문선/창문선 피트표, 자재 비교표, 흔한 실수 5개, FAQ 5개.
  - **계산 로직 검증**: node로 실제 시나리오 계산해 경쟁사 실측 데이터와 대조 — "1500 sqft 집 = 둘레 460ft, 문10/창15개" 입력 시 결과 494ft가 builditcalc.com이 제시한 실측 범위(400-500ft)와 정확히 부합함을 확인.
  - **사이트 전역 반영**: nav.js(TOOLS+BLOGS), tools/index.html(space 카테고리+noscript+개수 35→36), blog/index.html(BLOG_POSTS+noscript), index.html 홈(카드+개수 35→36×2곳), llms.txt(신규 항목 2개), sitemap.xml(신규 URL 2개, 114=실제 파일 수 114개 일치).
  - **검증**: HTML 태그 무결성 + JSON-LD 파싱 + 내부링크 존재 + nav.js/tools-index/blog-index 인라인 JS `node --check` + sitemap XML 유효성 전부 통과 후 push, Actions 배포 success 확인.
- **다음 세션 참고**:
  1. 백스플래시 타일 계산기(강한 경쟁이지만 우리 tile-calculator가 이미 있어 완성도로 붙기 좋은 후보)와 파버 패티오 계산기(Garden & Outdoor 카테고리에 자연스럽게 어울림)는 다음 세션에 이어서 "중요기능" 원칙으로 검토할 만함.
  2. sod 계산기는 잔디농장 자체 사이트들이 영업 목적으로 만든 게 대부분이라 경쟁 강도 대비 우리 브랜드 적합도가 낮다고 판단해 보류 — 대신 이미 있는 lawn-seed-calculator 보강(새싹 vs 뗏장 비교 섹션 추가하는 정도)이 더 나은 대안일 수 있음.
  3. 사용자가 직접 index.html에 배지를 추가하는 패턴이 반복되고 있으니, 홈페이지 수정 시 항상 최신 pull 후 배지 섹션이 파일 하단 `</div></main>` 직전에 있다는 걸 기억하고 그 위치를 건드리지 않을 것.

## 현재 콘텐츠 (2026-07-24, 세션 완전 종료 시점)
- 툴 37개, 블로그 53개, 프로젝트 20개
- 이번 세션 최종 산출물: 신규 툴 2개(baseboard-trim-calculator, backsplash-tile-calculator), 신규 블로그 2개(how-much-tile-do-i-need-for-a-backsplash, cement-board-vs-greenboard-shower-tile), 기존 페이지 보강 1건(backsplash 계산기에 그라우트/신셋 추가)
- **핵심 교훈**: "계산기/일반비교" 신규 키워드 발굴은 30개+ 체크 끝에 한계 확인. 유일하게 통한 패턴은 "판단형 롱테일"(narrow mid-project decision) — 다음 세션은 이 각도 위주로 탐색할 것.
- **다음 세션 후보**: 파버 패티오 계산기(Garden & Outdoor 카테고리에 자연스럽게 어울림, 경쟁 강함이지만 동일 원칙 적용 가능) — 아직 미착수.

## 2026-07-24 세션 계속 (사용자 피드백: "헤드키워드로 그냥 만들었잖아, 롱테일 제대로 했냐, 기능도 부실하다")
- **정당한 지적 인정**: baseboard-trim-calculator, backsplash-tile-calculator 둘 다 제목을 헤드 키워드 그대로 지었고, 만들지 말지 판단(경쟁 세도 코어면 강행)과 실행 단계(그럼 어떻게 이름 붙일지)를 분리해서 재검토하지 않은 게 실수였음.
- **클러스터 확장 시도, 5개 검색 — 전부 포화 확인**: 서브웨이타일 계산기(6개+), 헤링본 패턴 계산기(6개+, 일부는 타일 재사용 매칭 시뮬레이션까지 하는 herron.app 등 우리보다 정교함), MDF vs 원목 걸레받이 비교(6개+), 크라운몰딩 단독 계산기(7개+, 마이터/베벨 각도 공식까지), 옷장 선반 계산기(구조공학 sag 계산까지 하는 곳 다수). **롱테일로 좁혀도 안 뚫림 확인** → 신규 페이지 추가 대신 기존 페이지 보강으로 전환.
- **백스플래시 계산기 보강**: 그라우트(조인트 폭 선택 가능, 기존 grout-calculator.html과 동일한 TCNA 공식 재사용) + 신셋(mastic) 계산 추가. 최상위 경쟁사(remodelcalculators.com) 수준으로 완성도 맞춤.
- **사용자 재지적**: "이걸 추천한건 너다, 안 하겠다는거야?" — 키워드 리서치 전략 자체를 포기하자는 게 아니라 실행 방식을 더 다듬어야 한다는 걸 인지하고 계속 진행.
- **폭넓게 재검색 (16개 신규 후보, 계산기+비교글 둘 다)**: 다락환기구, 창고기초, 매입등, 식물간격, 룸번들러계산기, 펜스포스트콘크리트, 크리스마스조명, 데크허가, 서브웨이타일, 헤링본, MDF vs원목, 크라운몰딩, 옷장선반, **계단 스트링거 계산기(8개+, calculator.net/Omni/mycarpentry 등)**, **EV차저 회로 사이징(6개+, NEC 코드 준수 검증까지 하는 정교한 도구들 — 안전 문제라 우리 사이트가 다룰 영역도 아니라고 판단)**, **프렌치드레인 계산기(9개+, remodelcalculators 포함)**, 타일 위에 타일 시공 가능여부(8개+), **시멘트보드 vs 그린보드(경쟁 3개뿐, 나머지는 Quora/Houzz/DIY챗룸 등 포럼 — 이번 세션에서 가장 얇은 경쟁으로 확인)**.
  - **결론**: "계산기/일반비교" 포맷은 홈임프루브먼트 전 토픽에서 사실상 포화 확정(누적 30개+ 체크, 전부 포화). 예외적으로 "시멘트보드 vs 그린보드"만 상대적으로 얇았음(정식 아티클 3개 vs 포럼 위주).
- **신규 제작**: `blog/cement-board-vs-greenboard-shower-tile.html` — 07-19 세션에 통했던 "판단형 롱테일" 패턴(self-leveling-compound-vs-plywood, 1/2-vs-5/8-drywall)과 동일한 각도로, 샤워 타일 밑작업에 어떤 백커보드를 써야 하는지 판단 콘텐츠. tile-calculator/backsplash-tile-calculator/grout-calculator 세 곳에 역방향 링크 추가해 타일 클러스터에 편입. 사이트 전역(nav.js, blog/index.html, llms.txt, sitemap.xml) 반영, 검증 통과 후 push, 배포 성공 확인.
- **다음 세션 참고**:
  1. **"계산기/일반비교"로 신규 키워드 찾기는 사실상 한계에 도달** — 앞으로는 (a) 판단형 롱테일(narrow mid-project decision) 위주로만 탐색, (b) 계산기 카테고리는 신규 발굴보다 기존 페이지 기능 완성도 보강(그라우트/신셋 추가 사례처럼) 우선, (c) SEO 콘텐츠 외 채널(KittyLaunch 등 외부 런칭)의 효과도 다음 GSC/GA 리포트에서 같이 확인할 것.
  2. 판단형 롱테일 다음 후보 브레인스토밍: "왜 타일 사이 그라우트가 갈라지나"(원인진단형), "샤워 니치는 타일 시공 전에 만드나 후에 만드나"(시공순서 판단), "코너 비드는 언제 필요한가"(drywall 카테고리) 등 — 전부 "일반 비교"가 아니라 "구체적 시공 판단" 각도로 좁혀서 다음에 검색해볼 것.
  3. 파버 패티오 계산기 후보는 위 결론(계산기 신규는 한계)에 따라 우선순위 낮춤 — 검토한다면 계산기 단독이 아니라 "파버 vs 콘크리트 패티오 어느 쪽" 같은 판단형으로 접근할 것.



## 현재 콘텐츠 (2026-07-27, 세션 종료 시점)
- 툴 37개, 블로그 53개, 프로젝트 20개 (신규 없음, 10세션 연속 — 니치 자체가 계산기/판단형 롱테일 양쪽 다 사실상 포화)
- FAQPage 스키마: 툴 37/37 + 블로그 46/53(이번 세션 41개 신규 추가 + 기존 5개) + 프로젝트 20/20 — 화면 FAQ 있는 페이지는 사실상 전부 스키마도 보유
- "Common Mistakes/비교" 섹션: 툴 37/37 완료 유지
- 내부링크: moving-cost-calculator(사이트 최대노출), insulation-calculator↔프로젝트, fence-calculator→프로젝트, flooring-calculator→LVP프로젝트 5건 이번 세션에 보강. 나머지 프로젝트 폴더는 미검토 잔여분 있음.
- CTR 훅 누적: room-area/carpet/contractor-cost-calculator(이번 세션) + 기존 다수(square-footage, primer, fence, packing-box 등)
- 사이트 트래픽 여전히 초기 단계(GA 활성사용자 69명/4주, 유기검색 9~11명 수준) — 구조적 개선이 신규 콘텐츠보다 우선순위 계속 유효

---

# 🚨 2026-08-07 세션 (GSC 08-07 export + GA 07-10~08-06) — 최우선 이슈: 검색 노출 붕괴

## ★★★ 최우선 발견: 2026-07-24부로 검색 노출 97% 붕괴, 13일째 미회복 ★★★

Performance `차트.csv` 일별 데이터가 명확함:

| 날짜 | 노출 |
|---|---|
| 07-18 | 314 |
| 07-20 | 327 |
| 07-21 | 353 |
| 07-22 | 315 |
| 07-23 | 214 |
| **07-24** | **7** ← 절벽 |
| 07-25~08-05 | 0~17/일 (평균 5.5) |

- 6월 중순~7월 중순은 정상 성장 구간이었음(피크 07-09에 651노출). **07-23→07-24 하루 만에 214→7**로 떨어진 뒤 13일간 회복 없음.
- 이건 알고리즘 업데이트 특유의 "며칠에 걸친 점진적 하락"이 아니라 **하루 만의 절벽형 = 사이트 레벨 조치(수동 조치 또는 자동 사이트 단위 강등)의 전형적 패턴**.
- 페이지별 노출 수치가 07-27 export와 거의 동일함(moving-cost 919→919, carpet 573→573)이 이를 교차검증 — 즉 3개월 누적 수치가 07-24 이후 거의 안 늘었다는 뜻.
- 잔존 노출의 평균순위는 24~90위로 살아있음 → **완전 색인 삭제(deindex)는 아니고 대규모 순위 강등**으로 보임.

### 배제 완료된 원인 (이번 세션에서 직접 확인함)
- **기술적 결함 아님**: 117개 HTML 전수 검사 — canonical 100% 존재, JSON-LD 파싱 100% 통과, noindex 0건, h1 중복 0건, robots.txt 정상(Allow: /), CNAME 정상, sitemap 117 URL = 실제 파일 수 117 일치.
- **배포 실패 아님**: GitHub Actions 최근 8건 전부 success. 라이브 사이트 정상 서빙 확인(web_fetch로 홈 정상 렌더 확인).
- **사이트 다운 아님**: GA에서 07-24 당일에도 신규 사용자 7명 발생.
- **GSC 임프레션 로깅 버그 아님**: 구글 공식 Data Anomalies의 임프레션 과다집계 버그는 2026-04-27자로 종료(우리 데이터 구간은 05-17 시작이라 무관).
- **확인된 알고리즘 업데이트와 시점 불일치**: 2026년 확인된 업데이트는 3월 core/spam, 5월 core(5/21~6/2), 6월 spam(6/24~26), 7월 core(6/28~7/9). 미확인 변동은 7/11, 7/18~19. **07-24와 정확히 맞는 공식 업데이트 없음.**

### 남은 유력 가설 (확률순)
1. **스팸 정책 자동 강등 — "scaled content abuse"(대량 저가치 페이지 양산)**. 사이트 프로필이 정확히 이 정의에 부합: 도메인 나이 2.5개월(첫 커밋 2026-05-18), AI 생성 페이지 117개, 툴 중앙값 775단어/블로그 1064단어. 구글은 spam update를 수시로 refresh하며 이 refresh는 공지되지 않음.
2. **수동 조치(Manual Action)**. 절벽형 패턴에 가장 잘 맞음. **GSC에서 사용자가 직접 확인해야만 알 수 있음(코드로 확인 불가).**
3. **링크 스킴 관련 신뢰도 하락**. 아래 별도 항목 참고.

### 🔴 사용자가 직접 확인해야 할 것 (코드로는 불가, 최우선)
1. **GSC → 보안 및 수동 조치 → 수동 조치** — "문제가 감지되지 않음"인지 확인. 조치가 있으면 사유가 뜸.
2. **GSC → 보안 및 수동 조치 → 보안 문제** — 해킹/멀웨어 감지 여부.
3. **GSC → 페이지(색인 생성) 리포트** — 07-24 이후 "색인 생성됨" 79개가 유지되는지, 급감했는지. (export의 Coverage 차트는 07-24에서 끊겨 있어 이후를 알 수 없음)
4. **GSC URL 검사 도구**로 `https://diycalckit.com/tools/primer-calculator.html` 하나 찍어서 "URL이 Google에 등록되어 있습니다"가 나오는지 확인.
5. 구글에서 `site:diycalckit.com` 검색해서 대략 몇 개가 남아있는지 확인.
6. **애드센스 계정 상태** — 심사 결과가 나왔는지, 거절이면 사유는 무엇인지(거절 사유가 "가치 있는 콘텐츠 없음"이면 위 가설 1을 강하게 뒷받침함).

**위 6개 결과가 나오기 전까지는 콘텐츠 신규 제작·CTR 최적화 등 기존 루틴 작업을 하지 말 것.** 원인이 사이트 레벨 강등이면 페이지를 더 찍어내는 게 오히려 악화 요인이다.

## 🔴 링크 스킴 리스크 (사용자 직접 커밋분에서 발견)

`index.html` 하단 배지 영역에 사용자가 직접 추가한 링크 중 **`boostdomainrating.com`(2026-08-06 커밋 5f14ecd)이 유료 백링크 판매 업체**임을 확인했다. 해당 업체 사이트 자체가 "Ahrefs DR을 올려주는 do-follow 백링크 판매, 60일 내 미달성 시 환불"을 광고하며 vimeo/myspace/disqus 등 Web 2.0 링크를 판다고 명시. **이는 구글 링크 스킴 정책 정면 위반 카테고리**다.

- 배지 추가 시점(08-06)은 노출 붕괴(07-24)보다 뒤라서 **직접 원인은 아니다.** 다만 이미 해당 서비스를 이용했다면(배지는 보통 이용 후 제공됨) 링크 유입 시점은 더 앞설 수 있다.
- **권고 (사용자 승인 필요, 임의로 지우지 말 것 — 사용자가 직접 넣은 것이므로)**:
  1. `boostdomainrating.com` 배지·링크 **제거**.
  2. 해당 서비스를 실제로 결제했다면 **구글 링크 부인(Disavow) 도구** 사용 검토.
  3. 나머지 런칭 디렉토리 배지 8개(NewTool/FoundrList/Fazier/Findly/Twelve Tools/PitchWall/KittyLaunch/Sell With boost)는 정상 범주지만, 홈에 do-follow 외부링크 9개가 몰려 있는 건 신생 도메인에 좋지 않음 → **전부 `rel="nofollow sponsored"` 추가** 권고(현재 `rel="noopener"`만 있음).
  4. **앞으로 DR/DA를 올려준다는 유료 서비스는 어떤 것도 쓰지 말 것.** 이 사이트 규모에서 링크 스킴 적발은 회복 불가에 가깝다.

## GSC/GA 데이터 요약 (참고)
- Performance(3개월): 클릭 12, 노출 11,035, CTR 0.11%, 평균순위 55.2. 모바일 클릭8/노출3,387/CTR 0.24%, 데스크톱 클릭4/노출7,571/CTR 0.05% — 모바일 우위 추세 유지.
- 국가: 미국 노출 8,791(전체의 80%)에 클릭 9. 사실상 US 단일 시장.
- 클릭 발생 페이지(3개월 누적): square-footage(3), deck-size(3), primer-calculator(2), room-area(1), peel-and-stick-wallpaper(1), how-many-coats-of-primer(1), how-to-move-house(1).
- Coverage: 심각한 문제 41(발견됨12+크롤링됨26+리디렉션3), 색인 생성됨 79. 07-17 이후 45→41로 소폭 개선. 차트는 07-24에서 끊김.
- GA(07-10~08-06): 활성사용자 60, 신규 61, 평균참여시간 11.3초, 이벤트 361. **소스: (direct)/(none) 47명, google/organic 4명, bing 2명, 나머지는 런칭 디렉토리 referral.** 유기검색 유입은 사실상 0에 수렴.
- **평균 참여시간 11.3초 / 홈 이탈률 69.8%** — 유입되어도 계산기를 실제로 안 쓰고 나간다는 뜻. 트래픽 회복 후 별도 과제.
- GA에는 잡히는데 GSC 페이지 리포트엔 없는 신규 페이지: cement-board-vs-greenboard, backsplash-tile-calculator, grout-calculator, baseboard-trim-calculator, christmas-lights-calculator, insulation-calculator, how-to-install-hardwood-flooring — **07-20 이후 발행분이 아직 노출 0**. 신규 발행분이 색인·노출을 전혀 못 받고 있다는 추가 증거.

## 신규 콘텐츠 탐색 결과 — 11세션 연속 후보 0건
- Performance 1000개 검색어 전수 필터링(37툴/53블로그/20프로젝트 슬러그 토큰 매칭, 노출 8+ & 커버리지 40% 미만): 미매칭 13개. 전부 (a) 기존 스킵 확정 moving/labor 클러스터, (b) tile-calculator에 이미 커버된 overage 의도, (c) diy-vs-hiring-a-contractor에 이미 커버된 동일 의도, (d) `unilock calculator`(브랜드 전용 쿼리, 노출10) — **실사용 가능한 신규 기회 0건.**
- **이번 세션은 신규 콘텐츠를 의도적으로 만들지 않음.** 위 "scaled content abuse" 가설이 맞다면 페이지 추가는 정확히 반대 방향의 조치다. 원인 확정 전까지 신규 발행 동결 권고.

## 다음 세션 지침
1. 사용자가 위 6개 확인 항목의 답을 가져오면 **그때 시나리오별로 분기**:
   - **수동 조치 있음** → 사유에 맞춰 정리 후 재심사 요청. (scaled content면 저품질 페이지 대량 정리/통합이 선행되어야 함)
   - **수동 조치 없음 + 색인 유지 + 순위만 강등** → 자동 사이트 레벨 품질 강등. 신규 발행 중단 + 얇은 페이지 통폐합(툴 중앙값 775단어짜리들, 노출 0인 페이지들)이 최우선. 페이지 수를 늘리는 게 아니라 **줄이고 합치는** 방향.
   - **색인 자체가 급감** → 기술/호스팅 재점검 + 재색인 요청.
2. 회복 전까지 CTR 훅 최적화·Common Mistakes 보강 같은 기존 루틴은 ROI가 없음(노출이 없으면 CTR도 없음). 하지 말 것.
3. 트래픽 회복 후 수익화 착수 순서(위 "수익화 정책" 참고): 리드젠/제휴 우선, 디스플레이는 후순위. 구체안은 아래.
   - **1순위(트래픽 무관, 지금도 가능)**: Amazon Associates(승인 쉬움, 계산기 결과 옆 "필요한 자재 사러가기"), Home Depot(Impact, 최대 8%, 쿠키 짧음), Wayfair(7%, 쿠키 7일).
   - **2순위(고단가)**: 컨트랙터 리드젠 CPL — 건당 $20~150. contractor-cost-calculator / bathroom-remodel-cost-calculator / renovation-cost-estimator 3개 페이지가 이 트래픽과 정확히 일치. 트래픽 회복 후 즉시 검토.
   - **3순위(디스플레이)**: Ezoic은 2026-02-19부로 최소요건 250k MAU로 상향되어 우리는 불가. Mediavine Journey 10k세션, Mediavine 본편 50k세션, Raptive 100k PV. **당분간 애드센스 외 디스플레이 대안은 현실적으로 없음** → 애드센스 승인 자체의 가치는 "지금 당장의 수익"이 아니라 "유일하게 붙일 수 있는 디스플레이 옵션"이라는 점에 있음.
   - 현재 트래픽(월 60명)에서는 어떤 광고를 붙여도 월 수익 $1 미만. **수익화 논의보다 노출 회복이 100배 중요.**
4. 홈 히어로 섹션의 "34 Free Tools" 수치가 실제 37과 불일치(stale) — 회복 작업 중 같이 고칠 것.

---

# 2026-08-07 세션 계속 — GSC 수동조치/보안 확인 결과 + 1차 콘텐츠 정리 실행

## GSC 확인 결과 (사용자가 직접 캡처 제공)
- **직접 조치(Manual Actions): 감지된 문제 없음**
- **보안 문제: 감지된 문제 없음**
- **색인생성 → 페이지 리포트**: 색인 생성됨 79 / 색인 생성되지 않음 41(이유 3개). 그래프상 79는 07-18 전후로 상승 후 **평평하게 유지 중 — 07-24 이후에도 급감하지 않음.**

→ 위 두 가설(수동 조치, 보안/해킹) **완전 배제**. 색인 카운트 자체는 안 빠졌으므로 완전 디인덱스도 아님. **결론: 색인은 유지되는데 노출/순위만 죽은 상태 = 자동 알고리즘 품질 재평가(가장 유력하게는 얇고 중복된 콘텐츠가 사이트 전체 품질신호를 깎아먹는 케이스).** 이의제기(재심사 요청) 자체가 성립하지 않는 상황이라 그 절차는 진행하지 않음.

## 1차 콘텐츠 정리 실행 완료 (파일 3개 삭제)

노출 0 + 단어수 하위 페이지를 전수 스캔한 뒤, "그냥 얇은 것"과 "같은 주제를 계산기+블로그로 쪼갠 진짜 중복"을 구분했다. **후자 3건만 삭제 실행**, 나머지(storage-unit-size, home-renovation-roi, grout-calculator, window-treatment 등 노출 0인데 중복 아닌 독립 콘텐츠)는 이번 라운드에 손대지 않음 — 삭제하면 사이트 기능만 줄어들고 근본 문제(중복)는 해결이 안 됨.

실제로 내용을 대조해서 확인한 것만 삭제했다(제목만 보고 판단 안 함):

| 삭제한 블로그 | 흡수 대상(살아있는 페이지) | 확인 내용 |
|---|---|---|
| `blog/how-many-square-feet-does-a-gallon-of-paint-cover.html` | `tools/paint-coverage-calculator.html` | 표면별 커버리지표·룸사이즈별 갤런표까지 이미 더 상세하게 존재. 블로그의 유일한 고유 정보(2번째 도장 시 페인트량 약 1.8x, 딱 2x 아님)만 뽑아서 대상 페이지에 문장 추가 후 삭제 |
| `blog/how-to-calculate-room-area.html` | `tools/room-area-calculator.html` | "How Square Footage Affects Material Quantities" 표(페인트/바닥재/타일/카펫/드라이월 단위환산+waste factor)가 이미 동일하게 있음. 흡수할 고유 정보 없이 그대로 삭제 |
| `blog/how-many-shingles-do-i-need.html` | `tools/roofing-calculator.html` | 피치 배율표(3:12~12:12)까지 숫자 그대로 100% 동일. 완전 중복이라 그대로 삭제 |

**주의**: `blog/how-much-does-a-gallon-of-paint-cost.html`(페인트 갤런당 "가격" 블로그)는 처음엔 후보로 보였으나 내용 대조 결과 `paint-cost-calculator.html`(방 전체 페인트 "비용" 계산기)과 다른 의도(브랜드별 가격 비교 vs 방 전체 시공비 계산)라 **중복이 아님을 확인하고 삭제 대상에서 제외**했다. 이 블로그는 07-17 세션에 "gallon of paint price" 검색 클러스터(노출~100, 순위1위, 클릭0)를 잡으려고 의도적으로 만든 페이지라 오히려 지우면 안 되는 파일이었음 — 제목만 보고 판단했으면 실수할 뻔한 케이스.

### 연쇄 반영
- nav.js, blog/index.html(배열+noscript 정적목록), sitemap.xml, llms.txt에서 3개 항목 전부 제거
- 삭제된 URL을 가리키던 죽은 링크 7개 파일에서 정리(살아있는 페이지로 교체 또는 제거), 교체 중 생긴 중복 링크 1건도 같이 정리
- 사이트 전체 재검색으로 잔여 참조 0건 확인

### 검증
- 수정 대상 13개 파일 개별 HTML 태그 무결성 통과 + 사이트 전체 114개 파일 재검증(이상 0건)
- JSON-LD 파싱 전체 통과
- sitemap.xml `xml.etree` 유효성 통과, **URL 114 = 실제 html 파일 수 114 정확히 일치** (117 → 114, 삭제 3개 반영)
- node --check로 nav.js/blog-index 인라인 스크립트 통과
- push 후 `/repos/canghun13/diycalckit/pages/builds/latest`로 배포 확인 (`status: built`, 해당 커밋 SHA 일치) — **참고: 이 레포는 Actions 워크플로우 파일이 없는 legacy Pages 빌드 방식이라 `actions/runs` API엔 최신 커밋이 안 잡힘. 다음 세션부터는 배포 확인을 `actions/runs` 대신 `pages/builds/latest`로 할 것.**

## 다음 세션 지침
1. **바로 다음에 할 일**: 이번 조치 이후 GSC 재크롤링에 시간이 걸린다(보통 몇 주). 성급하게 2차 삭제를 밀어붙이지 말고, 다음 GSC export에서 노출이 조금이라도 회복 조짐이 있는지부터 확인. 회복 조짐이 없으면 2차 정리(아래 후보) 진행.
2. **2차 정리 후보 (이번 라운드에 보류한 것, 성급하게 지우지 말 것)**:
   - `tools/storage-unit-size-calculator.html`(557단어) + `blog/what-size-storage-unit-do-i-need.html`(907단어) — 툴+블로그 짝꿍 구조 자체는 정상 패턴이라 무조건 중복은 아님. 내용 대조 필요.
   - `tools/home-renovation-roi-calculator.html`(538단어) — `blog/home-renovations-that-add-the-most-value.html`(1226단어, 노출123로 사이트 내 성과 있는 페이지)과 주제 겹치지만 하나는 계산기·하나는 조언글이라 무조건 중복 아님. 얇은 쪽(538단어)을 보강하는 게 나을 수도 있음, 삭제보다 이 방향 검토.
   - `tools/grout-calculator.html`(683단어, 노출0) — 독립 계산기, 중복 아님. 다만 오래 발행됐는데도 노출0이라 다음 라운드 "삭제 후보"가 아니라 "보강/내부링크 강화 후보"로 볼 것.
3. **여전히 신규 콘텐츠 제작 금지.** 트래픽 회복 신호가 나올 때까지 유지.
4. 애드센스 심사 결과는 아직 미확인 — 다음에 물어볼 것 (6개 확인항목 중 유일하게 아직 안 받은 것).

---

# 2026-08-07 세션 3 — 2차 콘텐츠 정리 (전수 재스캔, 사용자 승인 후 실행)

사용자가 GSC 재확인 없이 "수동조치 없고 색인은 유지되는데 순위만 강등된 상태"를 전제로 2차 정리를 명시적으로 요청. 텍스트로 계획 먼저 보고 → 승인("니가 판단해서 알아서 잘하되 문제없게 해라") 받은 뒤 실행.

## 전수 재스캔 (107개 페이지, 1차 정리 이후 기준)
- 노출 0 페이지 38개, 그 중 단어수 800 미만 24개
- 노출0+얇은 페이지들을 대상으로 계산기↔블로그 페어 후보 약 20개를 **직접 본문 대조**해서 진짜 중복과 아닌 것을 구분(제목 유사성만으로 판단 안 함)

## 삭제 실행 완료 (블로그 7개, 계산기로 흡수)

| 삭제 | 흡수 대상 | 흡수한 고유정보 |
|---|---|---|
| `blog/how-much-insulation-do-i-need.html` | `tools/insulation-calculator.html` | R-value별 백(bag)당 커버리지표(fiberglass/cellulose × R-30/38/49/60) + 워크드 예시 |
| `blog/how-much-grout-do-i-need.html` | `tools/grout-calculator.html` | 없음 — TCNA 공식/그라우트 소요표까지 100% 동일 수치, 계산기가 샌디드/언샌디드/에폭시 비교표까지 더 충실해서 흡수할 것 자체가 없었음 |
| `blog/how-much-fabric-do-i-need-for-curtains.html` | `tools/window-treatment-calculator.html` | 헴 여유분(하단8"/상단4-8"), 원단폭(54"/108")과 시밍, 시어vs블랙아웃 풀니스 차이 |
| `blog/how-much-hardwood-flooring-do-i-need.html` | `tools/hardwood-floor-calculator.html` | 없음 — **H1 제목까지 완전히 동일**했고 설치패턴별 폐기율 숫자도 동일, 계산기가 이미 더 충실(솔리드vs엔지니어드, 비용표, 흔한실수까지 보유) |
| `blog/how-much-grass-seed-do-i-need.html` | `tools/lawn-seed-calculator.html` | 발아기간표(종별 5-30일) + 흔한실수 2건(폭우직전 파종, 오래된 종자 사용). **참고: 사고이력에 남아있는 과거 수치불일치 버그가 바로 이 페어였음** |
| `blog/how-many-christmas-lights-do-i-need.html` | `tools/christmas-lights-calculator.html` | FAQ 1개(퍼머넌트 올시즌 조명) — 나머지는 구글맵 위성뷰 팁부터 미니vs C9 표까지 거의 문장 단위로 동일했음(07-19/07-21 이틀 차이로 제작된 페어) |
| `blog/how-much-concrete-do-i-need.html` | `tools/concrete-calculator.html` | 프로젝트별 표준두께표(보도/패티오/진입로/헛간기초) + 포스트 풋팅 원기둥 부피공식(π×r²×depth) 워크드 예시 |

## 중복 아님으로 확인되어 보존한 페어들 (내용 대조 근거 남김)
- `home-renovation-roi-calculator.html` vs `home-renovations-that-add-the-most-value.html`(노출123) — 개인화 계산기 vs TOP10 서술형, 데이터출처만 같고 형식 다름
- `storage-unit-size-calculator.html` vs `what-size-storage-unit-do-i-need.html` — 계산기는 체크박스 인터랙티브, 블로그는 월 임대료 포함 사이즈 가이드표
- `fence-calculator.html` vs `how-much-does-it-cost-to-build-a-fence.html` / `flooring-calculator.html` vs `how-much-does-it-cost-to-lay-flooring.html` / `deck-size-calculator.html` vs `how-much-does-it-cost-to-build-a-deck.html` — 전부 "수량계산기 vs 자재별 시공비 가격표" 동일 패턴, 의도가 다름
- `tile-calculator.html` vs `how-many-tiles-do-i-need.html` — 07-15 세션에 의도적으로 다른 각도(개인화계산 vs 사이즈별 참조표)로 분리 제작, 실제 표 구조도 다름
- `backsplash-tile-calculator.html` vs `how-much-tile-do-i-need-for-a-backsplash.html` vs `how-to-install-a-backsplash.html`(프로젝트) — 경계선상 중복이나 완전 중복은 아님. 프로젝트는 시공단계라 명확히 다름. 계산기/블로그는 보류, 다음 라운드에도 노출0 지속되면 재검토
- `how-to-install-carpet.html` vs `how-to-install-carpet-tiles.html` — 니킥커+택스트립 전통시공 vs 필앤스틱 타일시공, 도구/공정 완전히 다름

## 연쇄 반영 및 검증
- nav.js, blog/index.html(배열+noscript), sitemap.xml, llms.txt에서 7개 항목 전부 제거(스크립트로 일괄 처리 후 grep 재검색으로 잔여 0건 확인)
- 개별 상호링크 9개 파일(계산기 자기참조 6개 + 프로젝트/블로그 교차링크 3개) 정리
- **정리 과정에서 중복 링크 1건 자체 발견/수정**: `projects/how-to-pour-a-concrete-slab.html`에 concrete-calculator 링크가 실수로 2번 들어간 것 확인, 하나 제거
- 사이트 전체 재검증: HTML 태그 무결성(107개 파일, 0건) + JSON-LD 파싱(0건) + 내부링크 href 대상 파일 실존여부 전수 스캔(0건 죽은링크) + sitemap.xml `xml.etree` 유효성(107 URL = 실제 파일 107개 정확히 일치) + nav.js/blog-index 인라인 스크립트 `node --check` 통과
- push 후 `pages/builds/latest`로 배포 확인(`status: built`, 커밋 SHA `daf928e1` 일치)

## 현재 상태 (2026-08-07 세션3 종료 시점)
- 콘텐츠: 툴 37개, 블로그 46개(53→46, 1차3+2차7=10개 삭제), 프로젝트 20개, 총 107개 파일
- **1차+2차 누적으로 117 → 107개 파일 정리 완료**
- 아직 GSC 재크롤링 결과 확인 전 — 다음 GSC export가 최우선 확인 대상

## 다음 세션 지침
1. **다음 GSC export 받으면 가장 먼저 할 일**: 07-24 붕괴 이후 노출이 회복되는 조짐이 있는지 확인. 있으면 이 방향이 맞았다는 뜻이니 3차 정리(아래 보류 후보들)를 계속 진행. 없으면 콘텐츠 중복이 원인이 아니었을 가능성도 열어두고 다른 가설(예: 도메인 나이 자체의 낮은 신뢰도, 백링크 프로필 등) 재검토.
2. **3차 정리 후보(이번에 보류한 것, 노출0 지속되면 재검토)**: backsplash 계산기/블로그 페어, home-renovation-roi-calculator(538단어, 얇지만 독립 콘텐츠 — 삭제보다 보강 검토)
3. **여전히 신규 콘텐츠 제작 금지.**
4. 애드센스 심사 결과 아직 미확인 — 물어볼 것.

---

# 2026-08-07 세션 4 — 제휴 마케팅(Amazon Associates) 착수 시점 판단: 보류 확정

## 결론: Amazon Associates 가입 신청 보류. 코드(제휴 CTA 블록)도 지금은 만들지 않음.

계산기 결과 영역에 Amazon 제휴 링크 블록 추가 작업을 진행하려다, **실행 전에 "이 시점에 제휴가 가능한 체급인가"를 먼저 따져야 한다**는 지적을 받고 중단·재검토함. 이후 세션에서 "제휴가 잘리지 않겠냐"는 재지적으로 판단 정확도 재점검, 처음엔 GSC 클릭수로 계산했다가 "구글 클릭이 문제가 아니라 애널리틱스를 봐야 한다"는 지적으로 최종 정정.

### Amazon Associates 프로그램 자체의 하드 컷오프 (2026년 기준, 웹서치로 확인)
- 가입 후 **180일 안에 서로 다른 결제 3건(qualifying sales)**을 못 만들면 계정이 자동으로 닫힘. 항의/이의제기 불가, 재신청만 가능.
- 심사 단계에서부터 "이 신청자가 180일 안에 3건 만들 현실적 경로가 있는가"를 보고 거절함 — 월 방문자가 낮으면 심사 자체에서 걸러짐.
- 2026-04-14 정책 개정으로 이 180일 룰이 더 엄격해짐(예전엔 유예기간에 결제해도 인정되던 게 축소).

### 왜 지금 이 사이트가 이 문턱을 못 넘는지 — GA 데이터 기반 정확한 판단
GSC 검색 클릭수(3개월 12건)만 보고 깔때기를 계산했던 첫 시도는 **틀린 지표를 썼던 실수**였음(검색 유입만 잡고 direct/referral 등 전체 방문을 놓침). GA 데이터(07-10~08-06, 28일)로 재점검:
- 활성 사용자 60명이지만 **78%가 (direct)/(none)** — 대부분 launch 디렉토리(NewTool.site/KittyLaunch/Twelve Tools 등) 경유로 "신제품 구경"하러 온 트래픽이지 "자재 계산하러 검색해서 온" 구매의도 트래픽이 아님. 오가닉 검색 전체(google+bing+duckduckgo 합산)도 7명뿐.
- **활성 사용자당 평균 참여시간 11.3초** — 계산기에 값 입력하고 계산 버튼 누르는 것조차 어려운 시간. 홈 이탈률 69.8%(이전 세션 확인)까지 같이 보면, 실제로 계산기를 완주해서 "결과"까지 보는 사람은 60명보다 훨씬 적을 것으로 추정.
- **결론: 볼륨(60명) 자체가 착시.** 진짜 문제는 사이트에 "구매 직전 단계의 사람" 자체가 현재 거의 없다는 것. 이 상태에서 아마존이 요구하는 "180일 내 3건 결제"는 사실상 불가능한 목표이고, 신청 자체가 리스크(거절 또는 승인 후 자동폐쇄로 향후 재도전 기회만 소모).

### 재개 판단 기준 (다음에 "이제 되지 않을까" 질문 나오면 이걸로 바로 확인)
GSC 클릭수 단독 기준(예: "월 오가닉클릭 100~150+") **사용하지 말 것 — 이건 틀린 지표였음.** 대신 GA 기준 아래 3가지가 **동시에** 개선되는지 확인:
1. **활성 사용자당 평균 참여시간**이 지금 11.3초 → 최소 1~2분대로 상승 (계산기를 실제로 쓰는 사람이 생겼다는 신호)
2. **홈페이지 이탈률**이 지금 69.8% → 확실히 하락
3. **오가닉 검색 유입 전체(구글만 보지 말 것 — 빙/덕덕고/야후 등 검색엔진 소스 전부 합산)**가 지금 4+2+1=7명/60명(11.7%, google 4 + bing 2 + duckduckgo 1) → 절대 인원 기준 최소 수십 명 단위로 증가 (검색 유입 = 구매의도 있는 방문자. GA 소스/매체 리포트에서 매체가 "organic"인 행 전부를 더할 것, "google/organic" 한 줄만 보고 판단하지 말 것)

셋 다 같이 안 움직이면 볼륨만 늘어도(예: launch 디렉토리 트래픽이 더 붙어도) 의미 없음 — 그 트래픽은 애초에 구매 전환이 안 되는 성격이라서.

### 이번 라운드 처리
- Amazon Associates 태그 요청 안 함(불필요해짐)
- 제휴 CTA 블록 코드 작성 안 함 — 태그도 없고 신청도 안 할 거라 지금 만들어봐야 붙일 데 없음. 실제 착수 시점에 20분이면 만들 수 있는 작업이라 미리 만들어둘 이유 없음.
- 대상으로 검토했던 7개 페이지(mulch/soil/gravel/paint/primer/tile/carpet) 구조는 파악해둠(각 계산 함수의 result id, 문구 매핑안) — 나중에 재개할 때 이 세션 기록 참고하면 처음부터 다시 조사할 필요 없음.

### 참고: 애드센스는 이 컷오프 리스크가 없음
디스플레이 광고(애드센스)는 노출당 과금이라 "180일 내 N건 결제" 같은 컷오프 자체가 없음. 지금 트래픽 붕괴 상황에서 유일하게 규모 안 맞아도 신청 자체는 시도해볼 만한 이유가 이거였음(이미 심사 진행 중, 결과 아직 미확인). Home Depot(Impact 네트워크) 등 실적 기반 심사가 있는 다른 제휴 프로그램도 Amazon과 같은 논리 적용 — 전부 트래픽 회복 신호 나올 때까지 보류.

---

# 2026-08-11 세션 (GSC 08-11 export + GA 07-14~08-10) — 사이트 구조 결함 발견/수정

## ★★★ 최우선 발견: 107개 전 페이지의 raw HTML에 내비게이션이 0개였음 (사이트 오픈 이후 계속) ★★★

**증상**: GSC에서 `/tools/` 허브가 "발견됨 - 색인 안됨"(크롤조차 안 됨) 상태.
허브 페이지가 색인이 안 되는 건 정상 사이트에서 나올 수 있는 상태가 아니라서 파고들었음.

**원인**: `assets/js/nav.js`가 헤더(`<header class="site-header">`)와 푸터를
`document.body.insertAdjacentHTML()`로 **클라이언트에서만** 주입하는 구조였음.
즉 107개 파일 전부 raw HTML은 `<body>` → 바로 `<main>`으로 시작. 헤더/푸터/`<nav>`가 통째로 없었음.
전수 스캔 결과 `<header>`나 `<nav>`가 raw HTML에 있는 페이지 **0 / 107**.

이 때문에 Googlebot 1차 크롤(HTML raw fetch)이 본 사이트 구조는:

| 대상 | 조치 전 raw 인바운드 페이지 수 | 조치 후 |
|---|---|---|
| `/` (홈) | **0** | 107 |
| `/tools/` | 1 | 107 |
| `/blog/` | 1 | 107 |
| `/projects/` | 1 | 107 |
| `/about.html` | 0 | 107 |
| `/privacy-policy.html` | 0 | 107 |

- 페이지당 raw HTML 고유 내부링크: **중앙값 4개 → 29개** (평균 5.6 → 29.7, 최소 0 → 25)
- 즉 지금까지 구글에게 이 사이트는 "계층 구조가 없는 107개 페이지 더미"로 보였음.
  **07-24 노출 붕괴의 유력 가설이었던 "scaled content abuse(대량 저가치 페이지 양산)"의 외형과 정확히 일치하는 상태**였다는 점이 중요.
  홈페이지로 향하는 내부링크가 사이트 전체에 0개인 구조는 정상 사이트에서 나올 수 없음.
- 07-15 세션에 허브 3개에 `<noscript>` 정적 목록을 넣은 조치는 "허브 → 개별 페이지" 방향만 뚫은 것이었고,
  **"개별 페이지 → 허브/홈" 역방향은 여전히 막혀 있었음**(일방통행 트리). 그때 이 절반을 놓쳤던 것.

## 실행한 조치

1. **107개 전 페이지에 정적 헤더/푸터 삽입** — `<body>` 직후 `<header class="site-header">`,
   `</body>` 직전 `<footer class="site-footer">`. 마크업은 nav.js가 출력하던 것과 **동일**하게 맞춰서
   CSS/레이아웃 변화 없음. 푸터 링크 목록은 nav.js의 TOOLS/BLOGS/PROJECTS 배열을 node로 실제 실행해 추출한 값으로 생성.
2. **nav.js 하위호환 수정** — `document.querySelector('.site-header')`가 이미 있으면 헤더/푸터 주입을 건너뛰도록 변경.
   모바일 드롭다운(툴 37개 전체 목록)은 JS 전용이라 계속 주입. 정적 마크업이 없는 페이지에서는 기존대로 동작.
3. **브레드크럼 추가 (하위 100개 페이지)** — `Home > Tools > 페이지명` 가시 UI + `BreadcrumbList` JSON-LD.
   tools/blog/projects 하위 페이지 전부. 허브/루트 페이지는 제외.
4. `style.css`에 `.breadcrumb` 스타일 추가(480px 이하 대응 포함).
5. `sitemap.xml` lastmod 107개 전부 2026-08-11 갱신(전 페이지가 실제로 바뀌었으므로 정당한 재크롤 신호).

### 검증
- HTML 태그 무결성 107/107 통과, JSON-LD 293블록 파싱 100% 통과, 죽은 내부링크 0건
- sitemap 107 URL = 실제 html 파일 107개 일치, `node --check` 통과, llms.txt 죽은 참조 0건
- **jsdom을 npm으로 설치해서 nav.js를 실제 실행**해 헤더/푸터/모바일내비/햄버거가
  **중복 주입되지 않는 것을 6개 대표 페이지에서 실측 확인**(전부 각 1개). 이 컨테이너는 npm(registry.npmjs.org)이
  허용 도메인이라 jsdom 설치 가능 — Puppeteer(googleapis 차단)가 안 될 때 **jsdom을 대안으로 쓸 것.**
- push 후 `pages/builds/latest` = `status: built`, sha `b8e62600` 일치 확인

### 🟡 사용자 화면 확인 필요
브레드크럼은 **새로 생긴 가시 UI**라 한번 봐야 함. 아무 툴/블로그 페이지에서 제목 바로 위에
`Home / Tools / 페이지명` 한 줄이 회색 작은 글씨로 뜨는지 확인.
헤더/푸터는 겉보기엔 이전과 100% 동일(HTML에 미리 들어간 것뿐)이라 따로 볼 필요 없음.

## 계산기 37개 전수 동작 테스트 (jsdom) — 전부 정상

과거 "17개 툴이 계산 로직 통째로 없어 고장" 사고가 있었기에 이번에 처음으로 **전수 자동 클릭 테스트**를 돌림.
입력값 채우기 → 계산 버튼 클릭 → 결과 텍스트 변화/JS오류/alert 발생 여부 확인.
**37/37 정상 동작.** (storage-unit-size-calculator는 버튼 텍스트가 "Find My Storage Size →"라
1차 테스트에서 패턴 매칭이 안 됐던 것뿐, 개별 확인 결과 `10×15 ft` 정상 산출.)
→ 테스트 스크립트 방식은 `/home/claude/tooltest2.js` 패턴 참고. 다음 세션에도 툴 수정 시 이걸 돌릴 것.

## GSC 데이터 판독 (사용자 제공분 기준)

### 색인 상태 — 실제 미색인은 38개가 아니라 28개
사용자가 준 Coverage 드릴다운 2건의 URL 목록을 **현재 레포 파일과 대조**한 결과:
- 크롤링됨-색인안됨 26개 중 **9개는 08-07 콘텐츠 정리 때 이미 삭제한 파일**(404로 자연 소멸 예정)
- 발견됨-색인안됨 12개 중 **1개도 삭제분**
- → **실제 살아있는 미색인 페이지는 28개 / 107개** (색인 79개는 이전 리포트와 동일)

주목할 미색인 페이지: `/tools/`(허브), `garden-area-calculator`, `grout-calculator`,
`raised-garden-bed-calculator`, 비용 블로그 4개(deck/fence/flooring/wallpaper), `what-size-storage-unit-do-i-need`.
**허브 페이지가 미색인이었던 건 위 내비게이션 결함으로 설명됨** — 이번 조치의 1차 검증 대상이 바로 이것.
다음 GSC export에서 `/tools/`가 색인됐는지부터 확인할 것.

### 노출 붕괴 — 아직 회복 없음. 단, 이전 세션의 "97% 붕괴" 해석은 과대평가였을 가능성 있음
- 일별 노출: 07-23 214 → 07-24 **7** → 08-09까지 1~6/일. **18일째 회복 없음.**
- **다만 GA 실제 오가닉 유입은 붕괴하지 않았음**:
  - 06-29~07-26: google 9 + bing 2 = 11명
  - 07-14~08-10(이번): google 3 + bing 2 + duckduckgo 1 + yahoo 1 = **7명**
  - 즉 **실제 사람 유입은 11 → 7명**. 97%가 아니라 표본 오차 수준의 감소.
- 붕괴 전 노출의 성격: 평균순위 45~55위(구글 5~9페이지), 3개월 CTR 0.11%. **거의 전부 사람이 안 보는 심층 노출**이었음.
  이런 심층 노출은 순위추적 툴/스크레이퍼가 만들어내는 비중이 큰 것으로 알려져 있음
  (2025-09-12 `&num=100` 파라미터 폐지 때 전 세계 사이트에서 같은 형태의 노출 절벽이 발생한 전례).
- 웹서치 확인: **07-24에 해당하는 구글 공식 업데이트·데이터 이상 공지 없음**
  (확인된 최근 건은 06-24~26 스팸 업데이트, 07-18~19 미확인 변동. 임프레션 로깅 버그는 2026-04-27 종료로 우리 구간과 무관).
- **판단**: (a) 사이트 레벨 품질 강등, (b) 심층 노출 소스(스크레이퍼 등) 소멸 — 둘 다 여전히 열려 있음.
  다만 **어느 쪽이든 "실제로 잃은 사람 트래픽"은 월 4명 수준**이라, 08-07 세션처럼
  긴급하게 페이지를 지우는 대응은 비용 대비 근거가 약했음. 앞으로는 GSC 노출 단독으로 패닉 판단하지 말 것 —
  **GA 오가닉 실사용자 수와 반드시 교차검증**할 것.

### 신규 콘텐츠 후보 — 12세션 연속 0건
- 1000개 검색어 전수 필터링(37툴/43블로그/20프로젝트 슬러그 토큰 매칭, 노출 8+, 커버리지 50% 미만) → 미매칭 9개.
  전부 (a) `diy-vs-hiring-a-contractor`가 이미 커버하는 동일 의도(107회+34회),
  (b) `tile-calculator`에 이미 보강된 타일 오버리지 의도, (c) 스킵 확정된 moving 클러스터.
  **참고: 07-24 이후 노출이 거의 0이라 검색어 데이터가 사실상 08-07 export와 동일. 새 신호 자체가 안 쌓임.**
- 웹서치 신규 확인 1건: **"paint and primer in one vs 별도 프라이머"** — KILZ/Spectrum/Aboff's 등 페인트 브랜드 +
  도장업체 블로그 8개+ 포화. **게다가 `blog/when-to-use-primer-before-painting.html`에 이미 5회 언급으로 커버 중** → 스킵.
- **이번 세션 신규 페이지 없음.** 노출이 거의 0인 상태에서 신규 페이지를 찍는 건
  (a) 색인/노출을 받을 확률 자체가 낮고 (b) scaled content 가설이 맞을 경우 정확히 반대 방향의 조치라 ROI가 음수.
  **전략(공격적 확장)을 바꾼 게 아니라, 이번 주 최고 ROI 액션이 구조 수정이었던 것.**

## 수익화 관점 우선순위 판단 (이번 세션)
1. 현재 월 활성사용자 63명 / 평균참여 12.2초 / 오가닉 실사용자 7명 — **어떤 광고·제휴를 붙여도 월 $1 미만.**
   Amazon Associates 보류 판단(08-07 세션4)은 이번 GA 데이터로도 그대로 유효
   (재개 기준 3가지 중 어느 것도 개선 안 됨: 참여시간 11.3초→12.2초, 오가닉 7명→7명).
2. 따라서 이번 주 최고 ROI = **색인·크롤 회복의 병목 제거**. 실제로 홈/허브 인바운드 링크 0~1개라는
   치명적 병목을 찾아 고쳤음. 이건 수익화의 전제조건(트래픽) 자체를 막고 있던 항목.
3. 부수 효과: 전 페이지에 헤더/푸터가 raw HTML에 들어가면서 **세션당 페이지뷰(=광고 노출 수)** 도 구조적으로 개선됨.
   기존엔 JS 실패/지연 시 사용자가 다음 페이지로 갈 링크가 본문 3~6개뿐이었음. 정적 헤더는 CLS(레이아웃 이동)도 줄여줌.

## 다음 세션 지침
1. **최우선 확인**: 다음 GSC export에서 (a) `/tools/` 허브가 색인됐는지, (b) 미색인 28개가 줄었는지,
   (c) 일별 노출이 한 자릿수를 벗어났는지. 이 3개가 이번 조치의 검증 지표.
2. **회복 조짐이 보이면**: 사용자 지시대로 공격적 확장 재개. 신규 후보는 "판단형 롱테일"(narrow mid-project decision)
   각도로만 탐색(07-19의 3건이 유일한 성공 패턴). 계산기/일반비교 포맷은 30개+ 카테고리 확인 결과 전 토픽 포화 확정.
3. **회복 조짐이 없으면**: 3차 삭제로 가지 말 것. 이미 10개를 지웠는데 회복이 없었고,
   위 GA 교차검증대로 "실제 잃은 트래픽"이 애초에 거의 없었기 때문에 삭제는 근거가 약함.
   대신 (a) 얇은 페이지 보강(툴 중앙값 775단어), (b) 백링크/외부 언급 확보, (c) 도메인 나이 대기 쪽으로 볼 것.
4. **애드센스 심사 결과는 이번에도 미확인** — 사용자에게 물어볼 것 (08-07부터 계속 미확인 상태).
5. **핸드오버 수치 정정**: 이전 기록의 "블로그 46개"는 오류. 실제 **블로그 43개**
   (53개 - 1차정리 3 - 2차정리 7 = 43). 툴 37 + 블로그 43 + 프로젝트 20 + 허브 3 + 루트 4 = **107개** (sitemap과 일치).
6. **신규 페이지 만들 때 체크리스트 추가**: 이제 신규 HTML에는 정적 헤더/푸터/브레드크럼도 같이 넣어야 함
   (nav.js가 없으면 주입해주긴 하지만 그러면 또 raw HTML에 내비가 없는 페이지가 생김).
   `/home/claude/inject_nav.py` 방식(멱등성 있음 — 이미 있으면 건너뜀)을 재사용하면 됨.

## 현재 콘텐츠 (2026-08-11 세션 종료 시점)
- 툴 37개, 블로그 43개, 프로젝트 20개, 허브 3개, 루트 4개 = 107개 파일 (sitemap 107과 일치)
- 계산기 동작: **37/37 정상** (jsdom 전수 테스트 통과)
- 전 페이지: 정적 헤더/푸터 보유, 하위 100개 페이지 브레드크럼 + BreadcrumbList 스키마 보유
- FAQPage 스키마·Common Mistakes 섹션: 이전 상태 유지(툴 37/37)
- 미색인 28개 / 색인 79개

---

# 2026-08-11 세션 계속 (사용자 "계속" 요청 후 능동 진행)

## 1) OG/트위터 카드 결함 — 107개 전 페이지 (신규 발견)

전수 감사 결과 **og:title 106/107 없음, twitter:card 107/107 없음** (index.html만 og:title/description 2개 보유).

**왜 중요한가 (이 사이트 특유의 이유)**: 지금 이 사이트의 실제 유입은 오가닉이 아니라
**런칭 디렉토리 referral + direct가 대부분**(GA 63명 중 direct 51명, 오가닉 7명).
OG 태그가 없으면 X/슬랙/디스코드/카톡/디렉토리 카드에서 **제목·설명·썸네일 없이 맨 URL로 렌더**됨
→ **유일하게 작동 중인 유입 채널의 CTR을 계속 버리고 있었던 것.** 오가닉 회복과 무관하게 즉시 효과가 나는 항목이라 최우선 처리.

- 107개 전 페이지에 `og:title / og:description / og:type / og:url / og:site_name / og:image(+width/height/alt) / og:locale`
  + `twitter:card=summary_large_image / twitter:title / twitter:description / twitter:image` 추가
- `og:type`은 blog·projects 하위 63개 = `article`, 나머지 = `website`
- 값은 각 페이지의 기존 `<title>` / `meta description` / `canonical`에서 자동 추출 (새로 쓰지 않음 = 불일치 위험 0)
- **`assets/img/og-default.png` 신규 생성** (1200×630, PIL로 제작). 브랜드 컬러(앰버 #e07b2a / 슬레이트 #1c2b3a),
  로고 표기, 카테고리 나열, 하단 pill 3개(37 Calculators / 20 Project Guides / 43 Cost Guides).
  → **툴/블로그 개수가 바뀌면 이 이미지의 pill 숫자도 stale이 됨. 신규 페이지 추가 시 같이 갱신할 것.**
  → 재생성 방법: PIL + `/usr/share/fonts/truetype/google-fonts/`(Lora, Poppins만 있음. DM Sans/DM Serif는 없음)

## 2) 폰트 렌더블로킹 체인 제거 (LCP 개선)

`assets/css/style.css` **최상단에 `@import url('https://fonts.googleapis.com/...')`** 가 있었음.
CSS `@import`는 브라우저가 style.css를 받아서 파싱을 시작한 **뒤에야** 폰트 CSS 요청을 걸고,
그 다음에 폰트 파일을 받는 **3단 직렬 체인**이라 LCP를 크게 늦추는 대표적 안티패턴.

- style.css에서 `@import` 제거
- 107개 페이지 `<head>`에 `preconnect`(fonts.googleapis.com / fonts.gstatic.com) + 폰트 `<link rel=stylesheet>`를
  **style.css 링크보다 앞에** 배치 → 폰트와 CSS가 병렬로 내려옴
- 이 사이트는 모바일 우위(모바일 CTR 0.24% vs 데스크톱 0.05%, 평균순위도 모바일이 우수)라 LCP 개선 효과가 큼.
  GA 평균 참여시간 12.2초 / 홈 이탈률 68.9%의 일부는 초기 렌더 지연일 가능성 있음.
- 부수: 이번 세션에 헤더를 정적으로 넣으면서 **CLS(레이아웃 이동)도 같이 줄어듦**
  (기존엔 JS가 헤더를 body 맨 앞에 밀어넣어 본문이 통째로 아래로 밀렸음).

## 3) ★ 중복 콘텐츠 정밀 스캔 — 처음으로 정량 측정 (7-gram 자카드)

지금까지 중복 판정은 전부 **사람이 짝꿍 페이지를 눈으로 대조**하는 방식이었음(08-07 1·2차 정리 포함).
이번에 103개 페이지 전 조합에 대해 **7-gram 자카드 유사도**를 계산해 정량 측정함.

### 결과: 사이트는 생각보다 깨끗했음 — 실측 중복은 단 2쌍

| 쌍 | 조치 전 | 조치 후 |
|---|---|---|
| `blog/how-much-tile-do-i-need-for-a-backsplash` ↔ `tools/backsplash-tile-calculator` | **52.7%** (390 공통 7gram) | 12% 미만 |
| `blog/how-much-baseboard-do-i-need` ↔ `tools/baseboard-trim-calculator` | **37.5%** (286) | 12% 미만 |
| gutter 블로그 ↔ 계산기 | 22.2% | (조치 안 함) |
| square-footage 블로그 ↔ 계산기 | 18.7% | (조치 안 함) |
| deck-stain 블로그 ↔ 계산기 | 15.1% | (조치 안 함) |

- **위 2쌍은 08-07 세션에서 "경계선상 중복이나 완전 중복은 아님 → 보류"로 판정했던 것**인데,
  실제로는 표·Common Mistakes·FAQ가 **문장 단위로 동일**했음. 눈대중 판정의 한계를 이번 정량 측정이 잡아냄.
  (둘 다 사용자가 "헤드키워드로 그냥 만들었잖아"라고 지적했던 07-24 세션 산출물)
- **잔여 3쌍(22%/19%/15%)은 문장 단위로 대조해보니 완전 동일 문장이 3~4개뿐**이고 나머지는
  같은 주제를 다루면 자연히 겹치는 공통 어휘였음 → **실제 중복 아님, 조치 불필요로 확정.**
  다음 세션에 이 목록 보고 또 손대지 말 것.

### 조치 방식: 삭제가 아니라 "차별화 재작성"
사용자 지시(공격적 확장 유지, 사이트 축소 금지)와 08-07 대량 삭제가 회복을 못 만든 사실을 함께 고려해,
**페이지를 지우지 않고 겹치는 블록만 서로 다른 각도로 다시 씀**. 각 페이지가 독립된 검색의도를 갖도록 함.

- **backsplash 블로그**: 중복 waste 테이블 → **박스 단위 구매 수량표**(포맷별 박스 커버리지, 대형타일이 소형 백스플래시에 불리한 이유),
  중복 Mistakes → **"How High Should the Backsplash Go?"** 판단형 섹션(18인치/레인지만 풀하이트/천장까지 + 엣지트림 영향),
  FAQ 4문항 전부 교체(박스 수량, 모자이크 시트 계산법, 페인트 벽 위 직접 시공, 후드 높이 판단)
- **baseboard 블로그**: 중복 자재 테이블 → **천장고별 걸레받이 높이 선택표** + 도어케이싱 폭 제약 규칙,
  중복 Mistakes → **"Coping vs. Mitering"** 비교표(구옥 직각 오차/계절 수축/추가 자재량),
  FAQ 4문항 전부 교체(보드 길이 선택, 베이스슈 필요 여부, 바닥재와의 시공 순서, 전체집 여유율)
- 두 파일 모두 **FAQPage JSON-LD를 새 문항으로 동기화**(화면 4문항 = 스키마 4문항 검증 완료)
- 단어수: 1125→1251, 1095→1216 (줄지 않고 늘어남)
- 07-19 세션에 통했던 **"판단형 롱테일" 각도를 신규 페이지가 아니라 기존 페이지 리라이팅에 적용**한 첫 사례.
  신규 발행 없이 판단형 콘텐츠를 늘리는 방법이라 지금 상황(노출 0)에 리스크 없이 쓸 수 있는 카드.

## 단어수 현황 (참고, 헤더/푸터/스크립트 제외 본문 기준)
- tools 37개: 중앙값 **842**단어 (최소 534 gutter-calculator, 최대 1347)
- blog 43개: 중앙값 **1155**단어 (최소 518, 최대 1568)
- projects 20개: 중앙값 **721**단어 (최소 613, 최대 883)
- 얇은 순 상위: how-many-boxes-do-i-need-to-move(518), how-to-measure-a-garden-bed(525),
  gutter-calculator(534), home-renovation-roi-calculator(538), paint-cost-calculator(557),
  storage-unit-size-calculator(558), raised-garden-bed-calculator(592)
  → **삭제 후보가 아니라 보강 후보**. 다음에 보강할 일 생기면 이 순서로.

## 다음 세션 지침 (이번 세션 전체 종합)
1. **검증 지표 3가지** (다음 GSC export에서 최우선 확인): `/tools/` 허브 색인 여부, 미색인 28개 감소 여부,
   일별 노출이 한 자릿수를 벗어났는지.
2. **신규 페이지 만들 때 체크리스트가 늘어남**: nav.js/blog·tools index/llms.txt/sitemap에 더해
   **정적 헤더·푸터·브레드크럼 + OG/트위터 태그 + 폰트 preconnect 3줄**도 같이 넣어야 함.
   `/home/claude/inject_nav.py` 패턴(멱등성 — 이미 있으면 스킵)을 재사용하면 한 번에 처리됨.
3. **중복 스캔은 이제 정량 방식으로**: 눈대중 짝꿍 대조 대신 7-gram 자카드로 돌릴 것.
   기준선 = 15% 초과면 실제 문장 대조까지 해보고, 완전 동일 문장이 10개 이상이면 진짜 중복.
4. **삭제는 더 이상 기본 옵션이 아님**: 08-07에 10개 지웠는데 회복 없었고, GA 교차검증상 실제 잃은 트래픽도
   월 4명 수준이었음. 중복이 나오면 **삭제보다 차별화 재작성**을 먼저 검토할 것(이번 세션이 그 첫 사례).
5. 애드센스 심사 결과 여전히 미확인 — 물어볼 것.
6. og-default.png의 pill 숫자(37/20/43)는 콘텐츠 수가 바뀌면 stale이 됨. 같이 갱신할 것.

## 현재 상태 (2026-08-11 세션 완전 종료)
- 툴 37 / 블로그 43 / 프로젝트 20 / 허브 3 / 루트 4 = **107개 파일** (sitemap 107 일치)
- 계산기 37/37 동작 정상 (jsdom 전수 테스트)
- 전 페이지: 정적 헤더·푸터, OG·트위터 카드, 폰트 preconnect 보유 / 하위 100개 브레드크럼+BreadcrumbList
- 실측 중복(15% 초과 & 동일문장 다수) 0쌍
- 커밋 3건: `b8e6260`(정적 내비) → `3ad1b2a`(OG+폰트) → `761f275`(중복 차별화)

## 배포 사고 기록 (2026-08-11) — .nojekyll 추가

`761f2757`, `749f0169` 두 커밋에서 GitHub Pages 빌드가 연속 실패(`Page build failed`, 상세 사유 미제공).
변경분에 Liquid 태그(`{{ }}`, `{% %}`)도 front matter도 없었고 `_config.yml`/`_layouts`/`_includes`도 존재하지 않음
= **Jekyll이 아무 역할도 안 하면서 실패 지점만 만들고 있던 상태**.

→ **`.nojekyll` 파일 추가**로 Jekyll 파이프라인을 건너뛰게 함. 재배포 성공(`a7234ca8`, `status: built`).

**다음 세션 참고**:
- 이 레포는 Actions 워크플로우가 없는 legacy Pages 빌드라 배포 확인은 `pages/builds/latest`로 할 것(기존 기록과 동일).
- 이제 `.nojekyll`이 있으므로 파일이 그대로 게시됨. 앞으로 이 계열 빌드 실패는 구조적으로 사라짐.
- 다만 **빌드가 실패해도 이전 배포본이 계속 서빙되므로 사이트가 죽지는 않음** — 대신 새 변경이 반영이 안 됨.
  push 후 `built` + 커밋 SHA 일치를 반드시 확인할 것(이번에 SHA까지 안 봤으면 3커밋 분량이 미반영인 채로 끝날 뻔했음).

---

# 2026-08-18 세션 (GSC 08-18 + **Bing Webmaster 최초 제공** + GA 07-21~08-17)

## ★★★ 이번 세션 최대 발견: 구글과 빙이 정반대다 ★★★

Bing Webmaster 데이터를 처음 받았는데, 구글만 보고 있던 그림이 크게 바뀐다.

| | 구글 (GSC) | 빙 (Bing WMT) |
|---|---|---|
| 평균 순위 | 40~90위 | **1~10위** |
| 상태 | 07-24 붕괴 후 노출 4~8/일 | 정상 노출 (총 43회/기간) |
| 쿼리 성격 | 짧은 헤드 키워드 | **전부 자연어 질문형** |

빙 상위 페이지: `1-2-vs-5-8-drywall`(10노출/6.2위), `how-much-primer-do-i-need`(10노출/6.7위),
`square-footage-calculator`(7노출/6.1위), `carpet-calculator`(6노출/7.5위), `baseboard-trim-calculator`(3노출/**3.0위**),
`cement-board-vs-greenboard`(2노출/4.5위), `hardwood-floor-calculator`(2노출/**2.0위**).

**빙 쿼리 31개가 전부 대화형 자연어**다. 예: "how many linear feet of baseboard are in a typical 1500 sf
3 bedroom two bath home?"(3위), "how many square feet will 1 gallon of primer go over fresh stucco"(10위),
"i have a square footage of 1300 sq, how much carpet tile do i order..."(3위).
이건 사람이 검색창에 치는 형태가 아니라 **Copilot/AI 검색에 말하듯 묻는 형태**다.

**GA가 이를 교차검증한다**: 오가닉 유입이 duckduckgo 6명 > google 2명 + bing 1명 + yahoo 1명.
DDG는 빙 인덱스 기반이므로 **실질 유입의 대부분이 빙 생태계**다. 구글이 죽어있는 동안
빙/DDG/AI검색에서는 우리 콘텐츠가 순위 1~10위로 정상 작동 중이라는 뜻.

→ **07-19 세션에 시작한 "판단형 롱테일" 전략이 빙/AI검색에서 정확히 먹히고 있다는 첫 실증.**
1/2-vs-5/8 드라이월, 시멘트보드-vs-그린보드, self-leveling-vs-plywood 세 글이 전부 빙 상위에 올라 있음.
구글 데이터만 보고 "판단형 롱테일도 소진됐다"고 결론냈던 건 채널을 하나만 본 판단이었다.

## 08-11 조치 검증 — **아직 판정 불가** (기다려야 함)

핸드오버에 남긴 검증 지표 3가지 전부 변화 없음(허브 여전히 미색인, 미색인 수 12→11, 노출 4~8/일).
**단, 결정적 사실이 있다**: Coverage 드릴다운의 "최종 크롤링" 날짜가 지난번과 **한 건도 안 바뀌었다**
(최신이 여전히 07-21, 대부분 06~07월). 즉 **구글이 08-11 이후 이 페이지들을 아예 재크롤링하지 않았다.**
조치가 실패한 게 아니라 아직 평가받지 못한 상태다. 다음 세션에서도 최종 크롤링 날짜부터 확인할 것 —
날짜가 갱신되기 전까지는 어떤 추가 조치도 인과를 판단할 수 없다.

색인 현황(제공 자료 기준): 크롤링됨-미색인 26 / 발견됨-미색인 11.
이 중 크롤링됨 26개 안에 **08-07에 삭제한 파일 9개가 아직 남아 있다**(404 처리 대기).
발견됨 11개는 전부 현존 파일. **실제 살아있는 미색인은 28개**로 지난번과 동일.

## GA 개선 신호 (08-11 조치의 유일한 긍정 지표)
- **홈 이탈률 68.9% → 53.6%** (뚜렷한 개선)
- 활성사용자당 평균 참여시간 12.2초 → **14.3초**
- 활성 사용자 63 → 52명(런칭 디렉토리 referral이 식은 영향, direct 51→36)
- 08-11에 넣은 정적 헤더(CLS 감소) + 폰트 preconnect(LCP 개선)와 시점이 맞는다. 확정은 못 하지만
  트래픽이 준 상태에서 이탈률이 15%p 떨어진 건 페이지 경험 쪽 개선으로 보는 게 자연스럽다.

## 이번 세션 실행 — 빙 실측 쿼리 기반 보강 (신규 페이지 없음)

빙 쿼리 31개 중 **8개가 프라이머 커버리지 계열**(최대 클러스터). 여기에 정확히 답하도록 보강:

1. **`tools/primer-calculator.html`**
   - 커버리지 표에 4종 추가: 콘크리트블록/벽돌 200~300, 스무스 스투코 150~200,
     **러프 스투코 80~150**, DTM 금속 250~350 (Sherwin-Williams Loxon 데이터시트가 러프 스투코 80 sq ft/gal 명시)
   - 전 행에 **m²/L 환산 병기** ("how many m2 does 1 gallon of primer cover" 대응)
   - 신규 섹션 "Three Surfaces That Break the 400 Sq Ft Rule": 스투코(28일 양생 + 알칼리 저항 프라이머 필수,
     안 그러면 비누화로 실패), 천장(커버리지는 벽과 동일, 도포 손실만 10% 추가), 금속(흡수가 아니라 도막두께가 변수)
   - **드롭다운에도 4종 실제 추가** — 표만 늘리고 계산기는 안 고치는 과거 lawn-seed 불일치 사고 반복 방지.
     jsdom 검증: 585 sq ft에서 250→2.75gal, 110→6.00gal 정상
2. **`blog/how-much-primer-do-i-need.html`** — "Primer by Total Square Footage" 표(200~1,500 sq ft × 표면 3종),
   "Metric Conversions" 섹션(변환 상수 40.75, 임페리얼 갤런이 US보다 20% 큰 함정 경고).
   **표 전 셀을 파이썬으로 검산해 3건 정정함** — 표를 손으로 쓰면 반올림이 어긋난다, 다음에도 검산할 것.
3. **`blog/how-much-baseboard-do-i-need.html`** — "Whole-House Estimates by Size and Layout" 표
   (900~2,500 sq ft × 침실/욕실 구성, 0.27~0.31 lf/sqft로 검산). 빙에서 순위 3위인 쿼리에 정확 대응.
   같은 평수에서 범위가 넓은 이유(파티션 수, 욕실, 클로짓, 도어 차감)를 판단 정보로 설명.
4. `llms.txt` 세 페이지 설명을 새 내용 반영해 갱신(AI검색이 실질 유입원이므로 여기 정확도가 중요해짐).

중복 방지: 세 페이지를 각도별로 배분(계산기=표면 물성 / 블로그A=면적 룩업+단위환산 / 블로그B=집 규모 룩업).
7-gram 자카드 재측정 결과 프라이머 계산기↔블로그 15% 미만 유지.

## 신규 콘텐츠 — 13세션 연속 0건 (근거 있음)
- 구글 검색어 1000개 전수 필터링(노출 8+, 커버리지 50% 미만) → 미매칭 10개, 전부 기존 스킵 확정 클러스터
  (contractor 의도, moving, tile overage, unilock 브랜드). 07-24 이후 노출이 거의 0이라 **새 신호 자체가 안 쌓임**.
- **빙 쿼리는 31개가 전부 기존 페이지가 이미 순위 1~10위로 잡고 있는 것들** — 즉 갭이 아니라 성과다.
  신규를 만들 자리가 아니라 잡히고 있는 페이지를 더 정확하게 만들 자리였고, 그렇게 했다.
- 웹서치 1건: "PVA primer vs regular primer"(빙 프라이머 클러스터 인접) → Fine Homebuilding, ProAm,
  PaintProSmart 등 6개+ 포화 + 우리 primer-calculator의 "Types of Primer" 표가 이미 커버 → 스킵.

## 다음 세션 지침
1. **최우선**: Coverage 드릴다운의 "최종 크롤링" 날짜가 08-11 이후로 갱신됐는지부터 볼 것.
   갱신 전이면 08-11/08-18 조치의 효과를 논할 수 없으므로 추가 구조 변경은 하지 말 것(변수만 늘어난다).
2. **Bing 데이터를 매번 같이 받을 것.** 구글 단독으로는 사이트 상태를 오판한다(이번이 그 사례).
   빙에서 순위가 좋은 페이지 = AI검색이 인용 중인 페이지이므로, 보강 우선순위를 여기서 뽑는 게 가장 정확하다.
3. **판단형 롱테일 전략은 유효하다** — 빙 실측으로 확인됨. 구글 데이터로 "소진됐다"고 판단했던 것은
   채널을 하나만 본 결과였다. 신규 후보를 찾을 때 빙 쿼리의 자연어 형태(구체 수치·특수 표면·단위 변환)를
   힌트로 쓸 것.
4. 표·수치를 새로 쓸 때는 반드시 스크립트로 검산할 것(이번에 3건 어긋났음).
5. og-default.png의 pill 숫자(37/20/43)는 현재 콘텐츠 수와 일치 — 신규 발행 시 같이 갱신.

## 현재 상태 (2026-08-18 세션 종료)
- 툴 37 / 블로그 43 / 프로젝트 20 / 허브 3 / 루트 4 = 107개 파일 (sitemap 107 일치)
- 계산기 37/37 jsdom 동작 정상
- 중복 15% 초과 쌍: gutter/square-footage/stain 3쌍 — **전부 동일 문장 3~4개뿐인 가짜 양성, 조치 불필요 확정**
- 커밋: `7252e54`(빙 기반 보강)

---

# 2026-08-24 세션 (GSC 08-24 + Bing Overview 08-12~22 + GA 07-27~08-23)

## 데이터 판독

### 빙: 노출 9배 급증 + 첫 클릭
| 기간 | 노출 | 일평균 |
|---|---|---|
| ~08-11 (3주) | 43 | 약 2 |
| 08-12~22 (11일) | **195** | **17.7** |

08-19에 클릭 1건 발생(CTR 3.33%) — **사이트 개설 이후 빙 첫 클릭**.
08-18 세션의 프라이머/베이스보드 보강과 시점이 맞지만 인과 확정은 불가.

### 구글: 변화 없음, 그리고 여전히 재크롤링 자체가 없음
- 일별 노출 1~6 유지(08-17~18은 1까지 내려감)
- **Coverage "최종 크롤링" 날짜가 지난주와 한 건도 안 바뀜**(최신 여전히 07-21).
  → 08-11 구조 조치, 08-18 콘텐츠 보강 모두 **아직 구글의 평가를 받지 못한 상태**.
  지난 세션 지침대로 이번 주에도 구조 변경은 하지 않았음. 이 원칙 유지할 것.
- 색인: 크롤링됨-미색인 26 / 발견됨-미색인 11 (지난주와 동일, 삭제분 9개 포함이라 실질 28개)

### GA: 참여시간 3주 연속 상승
| | 07-14~08-10 | 07-21~08-17 | 07-27~08-23 |
|---|---|---|---|
| 평균 참여시간 | 12.2초 | 14.3초 | **18.5초** |
| 활성 사용자 | 63 | 52 | 42 |
| 홈 이탈률 | 68.9% | 53.6% | 54.5% |

사용자 수 감소는 런칭 디렉토리 referral 소멸(direct 51→36→25)이 주원인이고,
**오가닉은 오히려 10 → 11명으로 유지·미증**. 그 중 duckduckgo 7 + bing 2 = **빙 생태계가 오가닉의 82%**.
구글 오가닉은 1명. 참여시간이 3주 연속 오른 건 08-11(정적 헤더/CLS, 폰트 preconnect/LCP)과
08-18(콘텐츠 정확도) 조치의 누적 효과로 보는 게 자연스럽다.

## 이번 세션 실행: 신규 판단형 롱테일 1건 (14세션 만의 신규 발행)

**왜 이번엔 만들었나.** 지난 13세션 신규 0건의 근거는 "구글 검색어에 갭이 없다"였는데,
빙에서 순위를 만들고 있는 페이지가 **전부 판단형 롱테일**(1/2-vs-5/8 드라이월 6.2위,
시멘트보드-vs-그린보드 4.5위, self-leveling-vs-plywood)이라는 게 지난주 확인됐고,
이번 주 빙 노출 9배 급증으로 그 채널이 커지고 있다는 게 더 분명해졌다.
구조 조치는 재크롤링 전까지 보류가 맞으므로, 이번 주 배분은 콘텐츠 확장이 맞다고 판단.

**신규**: `blog/mastic-vs-thinset-tile-adhesive.html` (1,458단어)
"Mastic vs. Thinset: Which Tile Adhesive Does Your Project Need?"

### 후보 선정 과정 (기록해둘 것 — 다음 세션에 같은 검토 반복 방지)
- `sanded vs unsanded grout` → **제외**. grout-calculator에 이미 비교 섹션 존재(중복).
- `faced vs unfaced insulation` → **후순위**. 커버는 얕지만(FAQ 1문항) 단열 클러스터가 얇고
  GSC/빙 어디에도 노출이 없음. 경쟁도 Bob Vila/Johns Manville/Knauf/Rmax 등 10개+ 포화.
- `mastic vs thinset` → **채택**. 타일은 우리 사이트 최대 클러스터
  (backsplash/tile/grout 계산기 3개 + 백스플래시/바닥타일 프로젝트 2개)라 내부링크 효과가 가장 크고,
  빙에서 타일·그라우트 쿼리가 실제로 잡히고 있음. 기존 파일엔 시공 단계에 한 줄씩만 있고 판단 콘텐츠 없음.

### 경쟁 회피 장치 (일반 헤드는 House Digest/TileTools/DIYTileGuy 등 7개+ 포화)
1. 경쟁 글 대부분이 "벽=매스틱, 바닥=씬셋"에서 멈추는데, **타일 재질을 위치보다 우선하는 결정표**를 넣음
   (유리=불투명 접착제가 비쳐 보이고 비흡수라 미건조 / 대리석=블리드 착색 / 대형포맷=ANSI A137.1 기준 한 변 15인치+)
2. **버킷에 실제 인쇄되는 크기 한계를 수치로**: 벽 12x12, 바닥 8x8 (TEC Skill Set Type 1 데이터시트).
   경쟁 글은 "작은 타일"이라고만 씀.
3. **ANSI A136.1 Type 1/Type 2 라벨 읽는 법 + "premixed thinset"이라는 제3 카테고리**
   (ANSI 등급 미보유 가능한데 이름 때문에 샤워에 쓰는 사고). DIYTileGuy 외 거의 없는 각도.
4. 방수막(RedGard/Kerdi) 위 매스틱 불가를 **건조 경로 차단 원리**로 설명 + 기존 cement-board 글과 상호링크.
5. 계산기 연동 CTA. 순수 텍스트인 경쟁 글에 없는 우리 자산.

**중복 검증**: 7-gram 자카드로 기존 106개 전 페이지 대조 → **3% 초과 쌍 0건**.

### 통합 처리 (신규 발행 체크리스트 — 이번에 전부 수행)
nav.js BLOGS 배열 / blog/index.html(noscript 목록 + JS 배열) / sitemap.xml / llms.txt /
**108개 전 페이지 정적 푸터의 Blog 최신 6개 목록 재동기화**(정적 푸터 도입 이후 신규 발행은 처음이라
이 단계가 새로 필요해졌음 — 다음에도 반드시 할 것) / og-default.png pill 숫자 43→44.

검증: HTML 무결성 108/108, JSON-LD 296블록 100%, 죽은링크 0, sitemap 108=파일 108,
llms.txt 104 URL 죽은링크 0, node --check, jsdom 렌더(헤더/푸터/모바일내비/브레드크럼 각 1개,
blog/index 카드 44개, 신규글 포함 확인).

## 다음 세션 지침
1. **최우선은 여전히 "최종 크롤링 날짜"**. 07-21에서 갱신되기 전까지 구조 변경 금지.
   갱신되면 그때 08-11/08-18 조치의 효과를 판정하고 다음 구조 작업을 결정할 것.
2. **빙 자료는 Keyword Report도 같이 받을 것.** 이번엔 Overview(일자별 노출)만 있어서
   노출 9배 증가가 어느 쿼리에서 왔는지 특정할 수 없었음. 다음 보강 우선순위를 뽑으려면 쿼리 단위 데이터가 필요.
3. **판단형 롱테일 확장 계속.** 빙 성과가 이 포맷에 집중돼 있음. 다음 후보는 위 "후순위"로 남긴
   `faced vs unfaced insulation`, 그리고 미검토 후보로 타일 트라월 노치 사이즈(우리 계산기와 연동 가능),
   자갈 규격 선택(#57 vs #411, gravel driveway 클러스터). 만들기 전 반드시 기존 파일 대조 + 7-gram 검증.
4. 신규 발행 시 정적 푸터 Blog 목록 동기화를 빠뜨리지 말 것(위 체크리스트).

## 현재 상태 (2026-08-24 세션 종료)
- 툴 37 / 블로그 **44** / 프로젝트 20 / 허브 3 / 루트 4 = **108개 파일** (sitemap 108 일치)
- 커밋: `51dc491`(신규 판단형 롱테일 1건)

---

# 2026-08-31 세션 (사용자 요청: 신규 콘텐츠 확장 — GSC 자료 없이 키워드 탐색 중심)

## 이번 세션의 가장 중요한 발견: 계산기 헤드 키워드는 카테고리 불문 전부 포화

사용자 지시대로 GSC 밖에서 폭넓게 키워드를 탐색했음. 계산기 신규 후보를 카테고리별로 조사한 결과,
**어느 영역이든 전용 계산기가 이미 7~8개씩 존재**했고 그중에는 그 주제만 다루는 전용 도메인도 있었음.

| 후보 | 클러스터 | 경쟁 강도 | 판정 |
|---|---|---|---|
| recessed lighting calculator | 신규(전기) | 전용 도메인 포함 7개+ (recessedlight-calculator.com 등) | 제외 |
| paver / patio calculator | 신규(하드스케이프) | 8개+ (Inch Calculator, Omni, CalcSummit…) | 제외 |
| fence post concrete calculator | 기존(펜스+콘크리트) | 8개+ (Omni, Inch, Bob Vila, Angi…) | 제외 |
| board & batten spacing | 기존(트림) | 전용 계산기 3~4 + 블로거 튜토리얼 다수 | **채택** |
| peel&stick vs 전통 벽지 | 기존(벽지 8p) | 판매자 편향 다수 | 보류(아래 사유) |
| carpet pad 밀도 | 기존(카펫 4p) | 판매점 블로그 다수 | **채택** |
| garage floor coating | **신규(차고)** | 시공업체 글이 거의 전부, 중립 소스 희소 | **채택** |

**결론적 판단**: 계산기를 헤드 키워드로 새로 세우는 전략은 이제 유효하지 않음.
대신 (a) 계산기는 **경쟁 도구에 없는 출력**을 넣어 차별화하고,
(b) 판단형 글은 **판매자·시공업체 편향이 지배해서 중립 콘텐츠가 비어 있는 주제**를 고르는 쪽이 맞음.
후자는 mastic vs thinset(08-24)에서 이미 성립을 확인한 패턴이고, 이번 차고 바닥 주제가 같은 구조였음.

## 발행한 3건

### 1) `tools/board-and-batten-calculator.html` — 트림 클러스터 2번째 계산기
경쟁 회피 장치의 핵심: **경쟁 계산기는 배튼 개수와 간격만 출력하는데, 여기서는 좌측 코너 기준
각 배튼 중심의 누적 마킹 위치를 1/16인치 단위로 전부 출력함.** 실제로 벽에 표시하려면 간격이 아니라
누적 위치가 필요한데 그걸 주는 도구가 없었음. 그 외 명목 vs 실제 치수표(1x4=3.5in, 배튼 9개면 4.5in 오차 누적),
스톡 보드 1장당 수율 기반 보드 개수, 커스텀 폭 입력, 상단 레일 별도 계산.
- 공식: `N = round((wallW + targetGap) / (battenW + targetGap))`, `gap = (wallW - N*battenW)/(N-1)`
- jsdom 7개 시나리오 검증. **마지막 배튼 우측 끝 = 벽 너비 정확히 일치**를 전 케이스 확인.
  극단값(벽 10in / 배튼높이 90in > 스톡 96in)과 입력 누락 alert 경로까지 통과.

### 2) `blog/garage-floor-coating-epoxy-vs-polyaspartic.html` — **신규 클러스터 개시(차고)**
검색 결과가 Garage Force / Garage Living / EnviroDek / Floortek / Concrete Refresh 등
**시공업체 글로 거의 전부** 채워져 있고 전원 "폴리아스파틱 압승, DIY는 실패" 결론.
경쟁 회피 장치: **제품 비교보다 슬래브 자가 진단 2종을 글 맨 앞에 배치**
(플라스틱 시트 24~48h 수분 테스트, 물 흡수 테스트로 실러·오염 판별). 구성 자체가 판매자 글과 반대.
그 외 hot tire pickup을 제품 결함이 아닌 접착/도막두께 문제로 설명, "1액형 에폭시 페인트=라텍스 아크릴"
라벨 함정, 슬래브 마감별 커버리지 할증표(빗자루 10~15%, 스폴링 25~40%), square-footage-calculator 연동.

### 3) `blog/carpet-pad-density-guide.html` — 카펫 클러스터 4→5
경쟁 회피 장치: **밀도와 두께가 반대로 작용한다**는 것을 핵심 축으로 삼음(두꺼운 저밀도 패드가 최악).
워런티의 **최소 밀도 + 최대 두께** 조항 — 판매점 글은 최소 밀도만 언급함. 계단/지하실 슬래브/롤링 체어
3가지 예외를 별도 섹션으로.

## 벽지 주제를 보류한 이유 (다음 세션에 재검토하지 말 것)
`peel and stick vs traditional wallpaper`는 벽지 클러스터(8페이지)에 붙이면 좋아 보이지만,
**기존 `blog/peel-and-stick-wallpaper-calculator.html`에 이미 "vs Traditional 커버리지·비용 비교표"와
"깨끗하게 떨어지는가(플랫 페인트 불가, 신규 도장 30일 대기, 텍스처 벽 불가)" 섹션이 들어 있음.**
신규 글의 주요 각도가 거의 전부 선점된 상태라 중복 위험이 컸음. 벽지 클러스터에 뭔가 추가하려면
이 두 섹션과 겹치지 않는 각도를 먼저 찾아야 함.

## 검증
- 7-gram 자카드로 기존 108개 전 페이지 대조 → 신규 3건 모두 **3% 초과 쌍 0건**
- 단어수: 계산기 1,077 / 차고 1,834 / 카펫패드 1,608
- HTML 무결성 111/111, JSON-LD 305블록 100%, 죽은링크 0, sitemap 111 = 파일 111,
  llms.txt 107 URL 죽은링크 0, node --check 통과
- **계산기 38/38 jsdom 동작 정상**(신규 포함), 신규 3페이지 헤더/푸터/모바일내비/브레드크럼 각 1개,
  tools grid 및 blog grid(46장)에 신규 항목 렌더 확인

## 신규 발행 체크리스트 (이번에 전부 수행 — 다음에도 동일하게)
nav.js TOOLS/BLOGS → tools/index.html(noscript + TOOLS_DATA) 또는 blog/index.html(noscript + BLOG_POSTS)
→ sitemap.xml → llms.txt → **111개 전 페이지 정적 푸터의 Tools/Blog 최신 6개 재동기화**
→ og-default.png pill 숫자 갱신(이번: 37/20/43 → 38/20/46)

## 다음 세션 지침
1. **구글 재크롤링 여부부터 확인**(08-24 시점까지 최종 크롤링 07-21에서 멈춰 있었음).
   갱신 전이면 구조 변경 금지 원칙 유지.
2. **신규 계산기를 만들 때는 "경쟁 도구에 없는 출력"이 무엇인지 먼저 정의할 것.**
   헤드 키워드 경쟁으로는 이길 수 없다는 게 이번 조사의 결론.
3. **판단형 롱테일 후보를 고르는 기준이 하나 확립됨**: 검색 결과 1페이지가 판매자·시공업체 글로
   채워져 있으면 중립 콘텐츠의 빈자리다. mastic vs thinset, garage floor coating이 둘 다 이 패턴이었음.
4. 차고 클러스터를 이번에 열었으므로 확장 여지 있음(차고 수납, 차고 단열, 차고문). 단 만들기 전
   기존 파일 대조 + 7-gram 검증 필수.
5. 미검토로 남긴 후보: 타일 트라월 노치 사이즈, 자갈 규격(#57 vs #411), faced vs unfaced 단열재.

## 현재 상태 (2026-08-31 세션 종료)
- 툴 **38** / 블로그 **46** / 프로젝트 20 / 허브 3 / 루트 4 = **111개 파일** (sitemap 111 일치)
- 클러스터: 차고(garage) 신규 개시
- 커밋: `e9d31cd`(신규 3건)

---

# 2026-09-07 세션 (GSC 08-31 + **Bing Keyword Report 첫 수령** + GA 08-03~08-30)

## 구글: 4주 연속 재크롤링 없음
- **최종 크롤링 날짜가 여전히 07-21에서 멈춰 있음**(08-11, 08-18, 08-24에 이어 4번째 확인).
  색인 26/11도 변화 없음. 일별 노출 1~5.
- 지침대로 **구조 변경은 하지 않았음**. 이 원칙 계속 유지할 것.
  08-11 구조 조치가 언제 평가받을지는 여전히 알 수 없음.

## ★ Bing Keyword Report 첫 수령 — contractor 인건비가 최대 클러스터

지난 세션에 요청했던 쿼리 단위 데이터가 처음 도착(121개 쿼리). 결과가 사이트 방향을 바꿀 만함.

**Bing PageTraffic 1위 페이지 = `tools/contractor-cost-calculator.html`**
(41노출 / 순위 3.66 / **클릭 1건, CTR 2.44%**). 2위 square-footage(35), 3위 1-2-vs-5-8-drywall(32).

**contractor 인건비 계열 쿼리가 15개 이상**이고 평균 순위가 1~5로 사이트 전체에서 가장 높음:
`4 guy average cost of buolding contractor per hr`(1위), `how much does it average to get a
contractor estimate`(1위), `hows much would an independant contractor charge fot doing 128 feet yard`
(2위, **클릭 1, CTR 100%**), `what to expect to pay a contractor to construct a new 2'x5' linen closet`(2위),
`how much labor charge for office 18x12 finished everything`(2위),
`what's the going rate labor only to install a 4 ft wide`(2위),
그리고 `as a contractor what would a reasonable price range be for this full scope of work, including
450 sq ft of glue down flooring removal... painting, door-trim repair, and baseboard work?`(2위).

**기존 계산기는 "시급 × 시간" 구조라 이 쿼리들 대부분에 답을 못 하고 있었음.**
일당도, 크루 단가도, 소규모 작업 총액도, 멀티 트레이드 스코프도 없었음.
수익화 관점에서도 contractor 계열은 홈임프루브먼트 중 CPC 최상위권이라 우선순위 1위로 판단.

## 실행

### 1) `blog/contractor-labor-cost-per-day-and-square-foot.html` 신규 (1,774단어)
경쟁(Angi / HomeGuide / Homewyse / CountBricks)이 헤드를 장악하고 있으나 공통 약점 3가지가 있음:
자재+인건 **합산** 총액만 주고, **단일 작업 하나**만 다루며, **소규모 작업의 단가 폭등을 정량화하지 않음**.
(참고: CountBricks는 같은 사이트 안에서 트림 인건비를 $15~45/hr, $60~90/hr, $15~60/hr로 글마다 다르게 씀 —
이 영역 상위 콘텐츠의 품질이 생각보다 낮다.)
그 세 지점을 경쟁 회피 장치로 삼음:
- **labor only로 일관되게 분리** (쿼리가 실제로 "labor only"를 묻고 있음)
- **일당 = 시급×8에서 10~15% 할인**이라는 구조 + 트레이드별 일당표
- **크루는 인원수×리드단가가 아님**. 리드/중급/헬퍼 혼합이라 4인 마감크루 시간당 $150~280
  ("4 guy... per hr" 1위 쿼리 정면 대응)
- **작업 규모별 유효단가 역전표** — 방 1개 트림 $4~7/lf vs 전체집 $3~5/lf,
  방 1개 페인트 $1.80~3.50/sqft vs 전체집 $1.50~2.50/sqft.
  **온라인 평균단가가 전부 whole-house 스코프**라는 함정을 수치로 보여줌. 이게 이 글의 핵심 차별점.
- 최소 출동료(GC·목수 2~4시간, 전기·배관 1~2시간)가 소규모 인보이스를 지배
- **멀티 트레이드 스코프 6개 라인아이템 분해 워크시트** (2위 쿼리 그대로 대응, GC 조정비 10~20% 포함)
- 지역 보정 메트로 +15~25% / 시골 −15~20%, 견적 유료 여부 3가지 예외

### 2) `tools/contractor-cost-calculator.html` 보강 (797 → 999단어)
**빙 1위 페이지라 계산기 로직은 일절 건드리지 않고 콘텐츠만 추가.**
"Day Rates, Crew Rates, and Small-Job Minimums" 섹션 신설 + 신규 글 링크.
기존 시급/sqft 표와 겹치지 않는 축(일당·크루·최소출동료)만 담음.

## 보강하지 **않기로** 판단한 것 (다음 세션에 재검토하지 말 것)
- **square footage 멀티룸 쿼리 11개**(순위 3~10, `how to calculate square footage for multiple floors` 등)
  → `square-footage-calculator`에 **이미 Add Room 멀티룸 기능이 있어서** 그 쿼리들을 잡고 있는 것.
  순위가 높은 건 갭이 아니라 성과. 추가 작업 불필요.
- **carpet 야드 변환 쿼리 6개**(클릭 1건 발생) → carpet-calculator와 how-much-carpet 양쪽에
  sq yd·롤폭 언급이 각 25회/24회로 이미 충분히 커버 중.

## GA (08-03~08-30)
- 활성 35명(전 42), **평균 참여시간 22.6초** — 12.2 → 14.3 → 18.5 → **22.6초로 4주 연속 상승**
- 오가닉 12명: duckduckgo 7 + bing 3 + google 1 + yahoo 1.
  **빙 생태계가 오가닉의 83%**, 구글은 1명. direct는 25→18로 계속 감소(디렉토리 효과 소멸).
- GA 페이지 목록에 **Contractor Cost Calculator가 조회 2**로 등장 — 빙 데이터와 정합.

## 검증
- 7-gram 자카드로 기존 111개 전 페이지 대조 → 신규 글 **2% 초과 쌍 0건**
- HTML 무결성 112/112, JSON-LD 308블록 100%, 죽은링크 0, sitemap 112 = 파일 112,
  llms.txt 108 URL 죽은링크 0, node --check, **계산기 38/38 jsdom 동작 정상**,
  blog grid 47장 렌더 확인

## 다음 세션 지침
1. **Bing Keyword Report를 매주 받을 것.** 이번에 사이트 최대 기회를 찾아낸 유일한 자료였음.
   구글은 4주째 재크롤링이 없어 데이터가 사실상 정지 상태.
2. **contractor 클러스터를 계속 키울 것.** 빙 순위 1~5에 클릭까지 나오는 유일한 영역이고 CPC도 최상위.
   미대응 각도: 트레이드별 인건비 상세(전기/배관/HVAC 서비스콜 구조), 견적서 항목 읽는 법,
   계약금·중도금 지급 일정, 자재를 직접 사는 경우의 단가 협상. 단 만들기 전 기존 파일 대조 필수.
3. **빙 쿼리에서 순위가 이미 높은 것 = 갭이 아니라 성과.** 이번 square-footage/carpet 케이스처럼
   먼저 기존 파일이 그 기능을 갖고 있는지 확인하고, 있으면 손대지 말 것.
4. 구글 최종 크롤링 날짜부터 확인하는 루틴 유지. 07-21에서 갱신되면 그때 08-11 구조 조치를 판정.

## 현재 상태 (2026-09-07 세션 종료)
- 툴 38 / 블로그 **47** / 프로젝트 20 / 허브 3 / 루트 4 = **112개 파일** (sitemap 112 일치)
- 커밋: `0a8a8c3`(contractor 인건비 클러스터 확장)

---

# 2026-09-14 세션 (사용자 요청: 신규 확장 — GSC 자료 없이 키워드 탐색 중심)

## 키워드 탐색 → 경쟁 강도 → 판정

| 후보 | 클러스터 | 경쟁 강도 | 판정 |
|---|---|---|---|
| contractor 지급일정·계약금 | 기존(contractor) | 8개+ 이나 **절반이 시공자용 SaaS**(Joist / TaskTag / BlueprintKit / TakeoffConvert / QuoteChecker). 집주인용 **계산 도구는 없음** | **채택** |
| 계단 rise/run | 신규(계단) | 8개+ 이고 **전용 도메인**까지 존재(stairfox.com) | 제외 |
| 자갈 규격 #57 vs #411 | 기존(자갈 6p) | 8개+ 이고 계산기 연동 다수(crushedstonecalculator.com 등) | 제외 |
| 트라월 노치 사이즈 | 기존(타일 8p) | 8개+ 이나 **권고가 서로 상충**하고 수량 계산은 아무도 안 함 | **채택** |

**계산기 헤드 키워드가 전 카테고리 포화라는 08-31 결론이 이번에도 그대로 재확인됨.**
그래서 두 채택 건 모두 **"경쟁 도구에 없는 출력"을 먼저 정의한 뒤** 설계했음. 이 순서를 계속 유지할 것.

## 발행한 2건 (둘 다 계산기)

### 1) `tools/contractor-payment-schedule-calculator.html` (1,395단어)
빙에서 contractor 클러스터가 순위 1~5에 클릭까지 나오는 유일한 영역이고 CPC도 최상위라 수익화 1순위로 판단.
핸드오버에 미대응 각도로 적어뒀던 항목이기도 함.

**경쟁 도구에 없는 출력 = 단계별 "누적 지급액 vs 누적 완성가치"의 차이(과지급 노출액).**
철거·러프인은 공기의 절반을 쓰지만 계약가의 25~33%에 불과하고 마감이 대부분을 차지하는 비대칭 때문에,
일정대로 내면 프로젝트 **중반 내내 지급이 진도를 앞지른다**. 그 격차를 금액으로 보여주는 도구가 없었음.
- 프로젝트 5종(욕실/주방/전체/증축/단일트레이드)별 완성가치 배분, 각각 합 100%로 검산
- 잔액을 가치 비중대로 배분하되 **최종 잔금 최소 5% 확보**(펀치리스트 레버리지)
- 주별 계약금 상한 검사(10%or$1,000 / 33% / 50%) → 초과분을 금액으로 경고
- **버그 하나 잡음**: 계약금 시점은 정의상 완성가치가 0이라 항상 최대 노출이 되는데,
  초기 구현이 "계약금 마일스톤을 쪼개라"는 말이 안 되는 조언을 출력했음. 노출 추적에서 계약금 행을 제외해 수정.
  → **누적 지표를 만들 때 시작점이 자동으로 극값이 되는지 항상 확인할 것.**
- jsdom 8케이스: 지급 합계 = 계약 총액 일치(±1), 각 경고 발화, 범위 초과 alert 확인

### 2) `tools/thinset-calculator.html` (1,475단어)
**경쟁 도구에 없는 출력 = 노치별 봉지 수.** 기존 가이드는 전부 노치 사이즈만 알려주고
그 노치에서 몇 봉지가 드는지는 계산하지 않음. 08-24 mastic 글에서 "노치가 봉지당 커버리지를 거의 절반으로 바꾼다"고
써놓고 수치를 안 줬던 갭이기도 함(자기 콘텐츠의 미완성 지점을 후속 도구로 메운 첫 사례).
- 타일 6구간 → 권장 노치 + 50lb 백 커버리지 범위 + 봉지 수(하한 기준 +10% 여유)
- 백버터링 2배, 25lb 백 커버리지 절반 반영 / 건식 85% · 습식 95% 요구치 표시
- 경쟁 회피 장치로 **"published 차트가 서로 다른 지점"** 섹션:
  서브웨이 1/4x1/4 vs 1/4x3/8, 플랭크 1/2x1/2 vs 1/4x1/2 U노치. DIYTileGuy가 controversial이라 표현한 지점들.

## 이번에 잡은 통합 실수 (다음에도 확인할 것)
`tools/index.html`의 `cat` 값에 **존재하지 않는 카테고리 "surface"**를 넣었다가 발견해 `flooring`으로 수정.
필터 버튼은 8종(paint/flooring/space/cost/garden/moving/roofing/seasonal)뿐이라 새 값을 쓰면
**필터에서 조용히 누락된다**. 신규 계산기 추가 시 `grep -o 'cat: "[^"]*"' tools/index.html | sort | uniq -c`로
기존 값과 대조할 것.

## 검증
- 7-gram 자카드로 기존 112개 전 페이지 대조 → 신규 2건 모두 **2% 초과 쌍 0건**
- HTML 무결성 114/114, JSON-LD 314블록 100%, 죽은링크 0, sitemap 114 = 파일 114,
  llms.txt 110 URL 죽은링크 0, node --check, **계산기 40/40 jsdom 동작 정상**,
  tools grid 36장 렌더 및 신규 2건 포함 확인
- 상호링크: contractor-cost-calculator·contractor-labor-cost 글 → 지급일정 계산기,
  mastic-vs-thinset 글·grout-calculator → 씬셋 계산기

## 다음 세션 지침
1. 구글 **최종 크롤링 날짜부터 확인**(07-21에서 5주째 정지). 갱신 전까지 구조 변경 금지 원칙 유지.
2. **Bing Keyword Report를 계속 받을 것.** 유일하게 살아있는 신호원.
3. contractor 클러스터에 남은 미대응 각도: 견적서 항목 읽는 법, 변경명세(change order) 처리,
   전기·배관·HVAC 서비스콜 요금 구조, 자재 직접 구매 시 단가 협상.
4. 신규 계산기는 **"경쟁 도구에 없는 출력"을 먼저 정의**한 뒤 만들 것. 헤드 키워드로는 이길 수 없음이
   두 세션 연속 확인됨. 자기 콘텐츠가 언급만 하고 수치를 안 준 지점을 뒤지는 것도 좋은 소스(씬셋 사례).
5. 미검토로 남은 후보: faced vs unfaced 단열재, 차고 클러스터 확장(수납/단열/차고문).

## 현재 상태 (2026-09-14 세션 종료)
- 툴 **40** / 블로그 47 / 프로젝트 20 / 허브 3 / 루트 4 = **114개 파일** (sitemap 114 일치)
- 커밋: `389d67a`(신규 계산기 2건)

---

# 2026-09-21 세션 (GSC 09-07 + Bing Keyword/PageTraffic 09-07 + GA 08-10~09-06)

## 데이터 판독

### 구글: 5주 연속 재크롤링 없음 + **신규 발행물이 전부 "발견됨-미색인"에 적체**
- 최종 크롤링 날짜 여전히 **07-21 정지**. 지침대로 구조 변경 안 함.
- **"발견됨-색인 안됨"이 11 → 18로 증가**했는데, 늘어난 7건이 **전부 8월 이후 신규 발행물**
  (carpet-pad / contractor-labor / garage-floor / mastic-vs-thinset / board-and-batten /
  contractor-payment-schedule / thinset). 최종 크롤링이 `1970-01-01` = 한 번도 크롤 안 됨.
  → 구글이 sitemap에서 URL은 **발견**하지만 **크롤 자체를 안 하는** 상태. 콘텐츠 품질 문제가 아니라
  사이트 레벨 크롤 예산 문제로 봐야 함. 신규를 더 찍는다고 구글에서 풀릴 항목이 아님.
- 색인 26/18 (크롤링됨-미색인 26은 지난주와 동일, 그중 9개는 08-07 삭제분)

### 빙: 계속 성장, 신규 발행물이 즉시 성과
| 페이지 | 노출(전주) | 순위 |
|---|---|---|
| contractor-cost-calculator | **84**(41) | 4.7 |
| square-footage-calculator | **65**(35) | 5.9 |
| how-much-primer-do-i-need | 38 | 5.4 |
| carpet-calculator | 38 | 5.9 (클릭 1) |
| 1-2-vs-5-8-drywall | 36 | 5.3 |
| **board-and-batten-calculator** | **29** | 6.9 |
| contractor-labor-cost | 7 | 5.7 (**클릭 1, CTR 14.3%**) |

- 클릭 5건 발생(contractor-cost / square-footage / carpet / peel-and-stick / contractor-labor)
- **"board and batten calculator"가 단일 최다 키워드(8노출)** — 08-31에 만든 계산기가 정확히 그 쿼리를 잡음.
  **신규 발행 → 빙에서 2~3주 내 노출 발생**이라는 사이클이 확인됨.

### GA: 활성 52명(전 35), 참여 19.4초 — **신규 발행물이 전부 조회 발생**
`contractor-labor-cost` 5조회로 **사이트 2위**, thinset 2, board-and-batten 1, carpet-pad 1.
→ 구글이 죽어 있는 동안에도 신규 콘텐츠가 빙 경유로 실제 유입을 만들고 있음. **확장 전략이 작동 중.**

## 실행 3건

### 1) `tools/attic-insulation-top-up-calculator.html` 신규 (1,574단어)
빙 쿼리 `how much batt insulation do i need to add over r-30 insulation to equal r-49 and does it
have to be without a backing`(순위 5) 대응. 9월은 다락 단열 시즌 시작이라 계절성도 맞음.

경쟁 8개+(EnergyStar/MoneyPit/ProToolReviews/usainsulation/fixupfirst/iamhome/atticman)이나
**전부 "기존 R값을 빼면 된다"고 산문으로만 말하고 그 계산을 해주는 도구가 없음.**
경쟁 도구에 없는 출력 = 측정 깊이 → 현재 R값 역산 → 부족분 → 추가 두께/수량/마감 깊이.
- **faced/unfaced 자동 판정**: 기존 단열재가 있으면 무조건 unfaced(이중 증기막 → 수분 갇힘 → R값 손실 + 골조 부식).
  이 영역 최대 실수인데 다들 계산과 분리해서 다룸.
- **조이스트 매몰 안내**: 마감 깊이 vs 조이스트 깊이 비교 후 워크보드·해치 표시·이브 배플 안내.
  조이스트를 덮는 게 정상(열교 차단)이라는 점 명시.
- **버미큘라이트 선택 시 석면 검사 경고를 결과 최상단에 별도 박스로 표시.**
  본문에만 두면 계산만 보고 넘어갈 수 있어 결과에도 배치함. → **안전 관련 정보는 본문이 아니라 결과에 띄울 것.**
- 셀룰로스 침하 10~20%를 설치 깊이에 반영
- **블론 백 수량은 기존 insulation-calculator와 동일한 상수(약 970 R·sq ft/bag)를 사용**해
  두 계산기 결과가 어긋나지 않게 함. 기존 값(R-30/32sqft, R-38/25.7, R-49/20)에서 역산해
  960/977/980으로 일정함을 확인한 뒤 채택. → **관련 계산기끼리 상수를 공유하는지 항상 확인할 것.**

### 2) ★ `tools/index.html` 허브 그리드 렌더 버그 수정 (실사용 버그)
`renderTools()`의 `catOrder` 배열이 6개(`paint/flooring/space/cost/garden/moving`)뿐이라,
`CATEGORY_LABELS`와 필터 버튼에는 존재하는 **`roofing`과 `seasonal`이 걸러지고 있었음.**

**결과: 계산기 5개(roofing 4 = roofing/insulation/gutter/신규 attic, seasonal 1 = christmas-lights)가
`/tools/` 허브 그리드에 전혀 렌더되지 않았고, "Roofing & Insulation"과 "Holiday & Seasonal"
필터 버튼을 눌러도 빈 화면이 나왔음.** `/tools/` 허브는 색인조차 안 된 상태인데 그 허브에서
5개 계산기가 내부링크를 못 받고 있던 셈.

수정 후 검증: 그리드 링크 36 → **41**(전체 계산기 수와 일치), 섹션 6 → 8,
roofing 필터 4개, seasonal 필터 1개, all 41개 정상.
→ **신규 계산기 추가 시 `cat` 값이 `CATEGORY_LABELS`에만 있으면 부족하다. `catOrder`에도 있어야 렌더된다.**
지난 세션에 "cat 값을 기존과 대조하라"고 적었는데, 대조 대상이 하나 더 있었던 것.

### 3) `tools/board-and-batten-calculator.html` 보강 (1,077 → 1,321단어)
빙 신규 쿼리 `board and batten isn't long enough for exterior wall`(순위 7) 대응.
"When the Wall Is Taller Than the Boards" 섹션 — 수평 밴드로 2단 구성, 스카프 조인트(45도 겹침,
버트 조인트는 건조 시 벌어짐), 조인트 스태거, 긴 자재는 필요한 벽에만 구매.

## 검증
- 7-gram 자카드로 기존 114개 전 페이지 대조 → 신규 계산기 **2% 초과 쌍 0건**
- HTML 무결성 115/115, JSON-LD 317블록 100%, 죽은링크 0, sitemap 115 = 파일 115,
  llms.txt 111 URL 죽은링크 0, node --check, **계산기 41/41 jsdom 동작 정상**
- 상호링크: insulation-calculator / how-to-install-insulation → 신규 계산기

## 다음 세션 지침
1. 구글 최종 크롤링 날짜 확인은 계속하되, **"발견됨-미색인"에 신규 발행물이 쌓이는 것은
   콘텐츠 문제가 아니라 크롤 예산 문제**로 해석할 것. 신규를 더 찍어서 풀 수 있는 항목이 아님.
   반대로 빙에서는 신규가 2~3주 내 노출을 만들고 있으므로 **확장은 빙 기준으로 계속 정당함.**
2. **빙 쿼리에서 "우리 신규 페이지 이름 자체"가 키워드로 등장하는지 볼 것.**
   이번에 "board and batten calculator" 8노출이 그 사례이고, 발행이 수요를 만들었다는 증거.
3. contractor 클러스터 미대응 각도(그대로 유효): 견적서 항목 읽는 법, 변경명세 처리,
   전기·배관·HVAC 서비스콜 요금 구조.
4. 이번 빙 쿼리에서 새로 보인 미대응 각도:
   - `can you use greenboard behind a full slab ceramic shower wall panels`(2건, 순위 8·10)
     — 기존 cement-board-vs-greenboard 글이 타일 기준이라 **대형 슬랩 패널 각도는 미커버**
   - `how many 1x12 boards to vertically cover a 24' wall with a 3/4" gap`(순위 8)
     — 진짜 board-and-batten(보드 자체를 세로로) 각도, 현 계산기는 배튼만 다룸
   - `gypcrete vs self leveling compound over 3/4 plywood with pex`(순위 1) — 방통/난방배관 각도
5. 신규 계산기 추가 시 체크: `cat` 값이 **CATEGORY_LABELS + catOrder 양쪽**에 있는지,
   관련 기존 계산기와 **상수가 공유되는지**, 안전 정보는 **결과 영역에** 있는지.

## 현재 상태 (2026-09-21 세션 종료)
- 툴 **41** / 블로그 47 / 프로젝트 20 / 허브 3 / 루트 4 = **115개 파일** (sitemap 115 일치)
- 커밋: `8e29297`(단열 계산기 + 허브 렌더 버그 수정 + board&batten 보강)

---

# 2026-09-28 세션 (GSC 09-14 + Bing Keyword/PageTraffic 09-14 + GA 08-17~09-13)

## 데이터 판독

### 구글: 6주 연속 정지 — 지난주와 **완전히 동일**
색인 26/18, 최종 크롤링 07-21. 신규 발행물은 여전히 "발견됨-미색인"에 `1970-01-01`(크롤 이력 없음)로 적체.
GSC export 날짜가 09-14인데 차트 마지막이 09-04로, 09-07분과 실질 동일한 데이터. 구조 변경 안 함.

### 빙: 노출·클릭 모두 가속
| 페이지 | 노출(전주) | 클릭 | CTR |
|---|---|---|---|
| contractor-cost-calculator | **111**(84) | 2 | 1.8% |
| square-footage-calculator | **94**(65) | **4** | 4.26% |
| carpet-calculator | **59**(38) | **3** | 5.08% |
| how-much-primer-do-i-need | 43 | 0 | — |
| 1-2-vs-5-8-drywall | 41 | 0 | — |
| board-and-batten-calculator | 35(29) | 0 | — |
| **grout-calculator** | **18**(8) | 0 | — |
| deck-size-calculator | 5 | **3** | **60%** |
| contractor-labor-cost | 8 | 1 | 12.5% |

**총 클릭 14건(전주 5건).** grout-calculator가 2배 이상 성장.

### GA: 활성 60명(전 52), 참여시간 **23.6초**(전 19.4) — 5주 연속 상승
12.2 → 14.3 → 18.5 → 22.6 → 23.6초. contractor-cost 6조회로 홈 다음 2위.

## 실행 2건

### 1) `tools/lvp-layout-calculator.html` 신규 (1,409단어)
LVP 쿼리가 신규 등장(`how to measure to start laying lvp flooring in a room` 순위 8.7,
`how can is lvp flooring to diy` 순위 3)하고 `how-to-install-lvp-flooring`이 빙에 9노출로 첫 진입.

경쟁 8개+ 이고 tileprocalculator는 전용 LVP 계산기까지 보유. 그런데 **전부 "마지막 열이 슬리버면
첫 열을 리핑하라"는 규칙만 산문으로 말하고 실제 치수를 계산해주지 않음.**
우리 프로젝트 페이지도 같은 수준이라 중복 아님.

**경쟁 도구에 없는 출력 = 행 끝 오프컷이 다음 행 시작재로 쓸 수 있는지 판정.**
- 너비 방향: 행 수, 마지막 행 폭, 슬리버 2단 판정(2인치 미만 필수 / 플랭크 절반 미만 권장), 균등 배분값
- **길이 방향(핵심)**: 끝 컷과 오프컷이 **둘 다** 스태거 최소를 넘어야 함.
  끝 컷이 짧으면 벽에 안 잠기는 토막, 오프컷이 짧으면 매 행마다 새 플랭크 → 실질 웨이스트 폭증.
  tileprocalculator가 "오프컷 8인치 미만은 스크랩"이라 언급만 한 지점.
- 둘 다 불만족일 때 **첫 플랭크를 몇 인치 잘라 시작할지 0.25인치 단위로 탐색해 제시**
- 전 치수 1/16인치 표기

**검산에서 2건 수정** (둘 다 기록해둘 가치 있음):
- `lvFmt(0.5)`가 `0 1/2"`로 출력 → `whole === 0`이면 분수만 반환하도록. **분수 포맷터는 정수부 0을 따로 처리할 것.**
- 초기 구현이 **"끝 컷이 짧을 때"만 트림을 제안하고 "오프컷이 짧을 때"는 스크랩이라고만 하고 해법을 안 줬음.**
  두 조건을 통합해 `stag <= endCut <= pl-stag`를 만족하는 최소 트림을 탐색하도록 변경.
  144x192/6x48 → 6.5in 트림(끝컷 6, 오프컷 42), 240x300/7.5x60 stag12 → 13in 트림(끝컷 12, 오프컷 48).
  수동 검산과 일치 확인. → **대칭적인 두 제약이 있으면 한쪽만 처리하고 있는지 확인할 것.**

### 2) `tools/grout-calculator.html` 보강 (646 → 1,107단어)
빙 그라우트 쿼리가 **12개 이상으로 최대 클러스터**이고 계산기 노출이 2배 성장했는데,
기존 계산기는 수량만 주고 믹싱을 전혀 다루지 않았음(프로젝트 페이지에 절차만 존재).
실측: `i need to mix grout for around 1 12x12 tile, how much grout and water do i use`(순위 8.5),
`how much grout should i expect to mix for a 8x14 bathroom with mapei all in one grout`(6.75),
`how much grout do you need for a coaster`(4), `how many bags of grout do i need for 2.3m3`.

"Mixing: Water Ratio, Small Batches, and Pot Life" 섹션 신설.
핵심 차별점: **제조사는 전량(25lb) 기준 물 비율만 표기하므로, 부분 배치용 파운드당 수치를 제공.**
이게 소량 쿼리의 실제 미충족 지점. 그 외 무게 계량(스쿱은 밀도 편차), 물 먼저 파우더 나중,
슬레이크 후 물 추가 금지(시멘트 비율 영구 파괴), 포트라이프, 0.5lb 미만은 프리믹스 권장, 미터법 환산.

## 검증
- 7-gram 자카드로 기존 115개 전 페이지 대조 → 신규/보강 모두 **2% 초과 쌍 0건**
- HTML 116/116, JSON-LD 320블록 100%, 죽은링크 0, sitemap 116 = 파일 116,
  llms.txt 112 URL 죽은링크 0, node --check, **계산기 42/42 jsdom 동작 정상**
- **지난주 체크리스트 적용됨**: cat은 기존 `flooring` 사용(새 키 안 만듦), catOrder 8개 정합 확인,
  tools grid **42개 전부 렌더** 및 신규 포함 확인

## 작업 환경 주의 (이번에 걸렸던 것)
컨테이너가 세션 간 리셋되므로 `/home/claude`의 헬퍼 스크립트(`mktool.py`, `mkblog.py`, `tooltest.js`)와
`npm install jsdom`이 **매 세션 사라진다.** 이번에 mktool.py를 재작성해야 했음.
템플릿은 기존 계산기 파일에서 head/footer를 잘라 쓰면 되므로(`/tmp/head0.html`, `/tmp/foot0.html`) 복구는 빠름.

## 다음 세션 지침
1. 구글 최종 크롤링 날짜 확인 루틴 유지. 07-21에서 안 움직이면 구조 변경 금지.
2. **빙 클릭이 5 → 14건으로 늘었다. 이 추세를 계속 볼 것.** CTR이 4~5%대인 페이지
   (square-footage, carpet, deck-size)는 이미 상위 노출 중이므로 순위보다 **해당 쿼리의
   미충족 각도**를 찾는 게 효율적.
3. 이번 빙 쿼리에서 미대응으로 남긴 것:
   - `how much bags of insulation needed for 16x16 garage`(순위 9) — 차고 단열. 차고 클러스터 확장 여지
   - `what is the procedure for hanging wallpaper strips?`(4노출), `where to start wallpaper —
     eye first or center`(2노출) — 벽지 **시작 위치** 각도. 우리 how-to-hang-wallpaper가 절차만 다룸
   - `gypcrete vs self leveling compound over 3/4 plywood with pex`(순위 1) — 방통/난방배관
   - `can you use greenboard behind a full slab ceramic shower wall panels`(2건) — 대형 슬랩 패널
4. contractor 클러스터 미대응(그대로 유효): 견적서 항목 읽는 법, 변경명세 처리, 서비스콜 요금 구조.
5. 신규 계산기 체크리스트(누적): cat이 CATEGORY_LABELS+catOrder 양쪽에 있는지 /
   관련 기존 계산기와 상수 공유하는지 / 안전 정보는 결과 영역에 / 분수 포맷터 정수부 0 처리 /
   대칭 제약을 한쪽만 처리하고 있지 않은지.

## 현재 상태 (2026-09-28 세션 종료)
- 툴 **42** / 블로그 47 / 프로젝트 20 / 허브 3 / 루트 4 = **116개 파일** (sitemap 116 일치)
- 커밋: `95ddb3f`(LVP 레이아웃 계산기 + 그라우트 믹싱 보강)

---

# 2026-09-21 세션 (GSC 09-21 + Bing Keyword/PageTraffic 09-21 + GA 08-24~09-20)

> **날짜 주의**: 이전 세션 기록이 "2026-09-21", "2026-09-28" 등 실제보다 앞선 날짜를 세션명에 써왔음.
> 실제 오늘은 **2026-09-21**. 이번 세션에서 sitemap의 미래 lastmod 2건(grout, lvp-layout → 09-28)을
> 09-21로 정정함. **datePublished / lastmod에는 항상 실제 날짜를 쓸 것.** 미래 날짜는 크롤러에 부정 신호.

## 데이터 판독
- **구글**: 최종 크롤링 07-21 정지 7주째. 발견됨-미색인 18 → 20(지난 신규 2건 적체). 구조 변경 안 함.
- **빙**: 노출 성장 둔화(contractor 111→128, square-footage 94→108, carpet 59→66, grout 18 정체).
  PageTraffic 클릭 합계는 지난주와 같고, 키워드 리포트상 이번 주 가장 뚜렷한 신호는
  **덱 목재 쿼리 3건이 순위 1~2에서 전부 클릭**: `lumber needed for 6x20 deck`, `what lumber do i need to
  build a deck14x28`, `how to calculate how much lumber needed for deck`.
- **GA**: 활성 55, 참여 23.0초(보합). Deck Size Calculator 3조회, **이탈률 80%**.

## 판단 — 클릭이 나오는 페이지가 약속을 못 지키고 있었다
`deck-size-calculator`는 빙 누적 CTR 60%로 사이트 최고 전환 페이지인데, 설명문은
"decking boards, joists, posts, and fasteners"를 약속하고 **실제 출력은 데크보드 수·장선 수 두 숫자뿐**이었음.
사용자는 "6x20 / 14x28 덱에 필요한 목재 전부"를 찾아 들어와서 80% 이탈.
구글이 신규를 크롤조차 안 하는 상황에서, **이미 클릭을 받는 페이지를 약속대로 채우는 것이 최고 ROI**로 판단.

## 실행
### 1) `tools/deck-size-calculator.html` 전면 개편 (663 → 1,291단어, URL·타이틀 유지)
- 장선 사이즈 자동 선택: **IRC 2021 Table R507.6, No.2 Southern pine** (16"oc: 2x6 9'-0", 2x8 11'-10",
  2x10 14'-0", 2x12 16'-6"; 12"/24"도 수록). 복수 소스로 교차 확인함.
- 타 수종(DF/HF/SPF)은 **보수 계수 0.82**(SPF/SYP 비율) — 세 수종 모두에 안전한 쪽.
- 스팬 초과 시 중간 보 추가 + **"간격을 줄이면 보 없이 2x12로 가능" 대안 제시**(대개 더 저렴).
- 보: 2-ply 2x10 SYP, 부담폭별 포스트 간격 보간(4ft 9'-9" / 8ft 6'-11" / 12ft 5'-8", IRC R507.5).
- 출력: 장선·림·레저(최소 2x8)·보·포스트·기초 콘크리트·데크보드·행거·허리케인타이·스크류.
- 경고: 스팬 여유 7% 미만, 24" 간격 시 데크보드 제한, 타 수종 추정치.
- **계산 로직 원본은 `/home/claude/decklogic.js`**(세션 종료 시 사라짐 — 페이지 인라인 스크립트가 정본).

### 2) `blog/deck-lumber-list-by-size.html` 신규 (1,494단어)
12개 사이즈(8x8~28x14) 룩업 표 2종. **표는 계산기와 같은 JS 로직을 node로 돌려 생성** → 페이지 간 수치 불일치 차단.
경쟁 회피: 돌출 깊이 브레이크포인트(12ft 돌출이 2x8 한계를 살짝 넘는 점), **같은 192sqft라도
16x12(2x10×13, ~260bf) vs 12x16(2x12×10, ~320bf) 프레이밍 23% 차이**.
→ 향후 이 표 수치를 바꿀 일이 생기면 계산기 로직부터 바꾸고 표를 재생성할 것(손으로 고치지 말 것).

## 검증
HTML 117/117, JSON-LD 323블록, 죽은링크 0, sitemap 117=파일 117, llms 113 URL 죽은링크 0,
계산기 42/42 jsdom, 7-gram 최고 중복 1.8%(계산기↔신규 글).

## 다음 세션 지침
1. **덱 계산기 개편 효과 확인**: 빙 deck-size-calculator 노출·클릭, GA 이탈률(80%에서 떨어지는지).
   이게 "기존 클릭 페이지의 약속 채우기" 전략의 첫 검증 지표.
2. 같은 패턴 점검: **클릭은 나오는데 출력이 빈약한 계산기**가 더 있는지 확인할 것(설명문 vs 실제 출력 대조).
   후보: square-footage(클릭 4), carpet(클릭 3) — 둘 다 이미 기능은 있으나 확인 가치 있음.
3. 미대응 각도(누적): 벽지 시작 위치, 차고 단열, gypcrete vs SLC, 대형 슬랩 샤워패널 뒤 보드,
   contractor 견적서/변경명세/서비스콜, LVP 적응(acclimation) 시간.
4. 구글 최종 크롤링 날짜 확인 루틴 유지.

## 현재 상태
- 툴 42 / 블로그 **48** / 프로젝트 20 / 허브 3 / 루트 4 = **117개 파일** (sitemap 117)
- 커밋: `4ada4b6`(덱 개편 + 신규 글 + 날짜 정정)

---

# 2026-09-28 세션 (실제 날짜 09-28 / GSC 09-28 + Bing Keyword/PageTraffic 09-28 + GA 08-31~09-27)

## 데이터 판독
- **구글**: 여전히 정지. 크롤링됨-미색인 26 그대로, 최종 크롤링 07-21. 발견됨-미색인 20(09-15부터 불변, 지난주 신규 2건은 아직 발견조차 안 됨). 3개월 누적 페이지 표에서 deck-size-calculator 3클릭(순위 17.9)이 1위지만 과거분. 구조 변경 안 함.
- **빙 PageTraffic 09-28은 09-21과 숫자가 완전히 동일** — 빙 쪽 리포트가 갱신 안 된 것. 다음 주 재확인.
- **빙 Keyword**: contractor 쿼리가 여전히 최대 클러스터(50건+). 새로 눈에 띄는 패턴은 **"작업 크기만 알고 시간은 모르는" 쿼리**
  (`how much do i charge ... labor only to install 21 sq ft of base cabinets`, `paint a 1000 sq home labor only`,
  `15 by 20 square foot labor cost`, `do trades charge hourly or by square foot` 순위 2, `how to check contractor unit prices` 순위 5.5).
  배튼: `1x2 vs 1x3 batts`(순위 4), 간격 틀렸을 때(`12 12 19 18 19 12 12`, 순위 4), `1x12 세로 보드 24ft 벽 3/4 갭`(순위 8).
- **GA**: 활성 55, 참여 19.8초(23.0→하락). 소스: **bing/organic 10이 direct 다음 1위**, **chatgpt.com/ai-assistant 첫 유입 1건**.
  **덱 계산기 이탈률 0.80 → 0.67 (4조회)** — 표본 작지만 "약속 채우기" 개편의 첫 긍정 신호.
  contractor-cost-calculator 이탈률 0.83 (5조회) → 이번 개편 대상.

## 실행 (둘 다 기존 페이지 보강, URL 유지)
### 1) `tools/contractor-cost-calculator.html` — "작업 크기로 가격" 모드 추가
기존 계산기는 **시간(hours)을 입력해야** 결과가 나오는데, 실제 쿼리는 전부 면적/길이 기반. 빙 노출 1위(128) 페이지가 CTR 1.56%, 이탈 83%.
- 13개 작업(페인트/LVP/엔지니어드/원목/재마감/카펫/세라믹/포슬린/타일철거/접착식철거/석고보드/걸레받이/주방캐비닛) × 단위단가 × 지역계수
- **단가는 사이트 기존 수치 재사용**(how-much-does-it-cost-to-lay-flooring 표, 이 페이지 per-sq-ft 표, contractor-labor 블로그). 캐비닛만 신규: HomeGuide stock $50–120/linear ft.
- **경쟁 도구에 없는 출력**: ① 최소출장비(minimum) vs 단가×면적 중 큰 값 채택 + "최소비가 가격을 결정함 / 실효 단가 $X" + 손익분기 면적
  ② 시간 환산(같은 작업이 몇 시간어치인지 — "시간제냐 평당이냐" 쿼리 대응) ③ **받은 견적 입력 시 판정**(30% 미만 저가 경고 / 범위 내 / 상단 / 30% 초과).
- 최소비 = 기존 `CONTRACTOR_RATES` 시급 밴드(×0.85~×1.3) × 최소시간(페인터 8h, 나머지 4h) — 위쪽 시급 계산기와 같은 상수 공유.
- 타이틀 변경: "Fair Rates by Trade ($25–$150/hr)" → **"Hourly or Per Sq Ft, Labor Only"** (쿼리 언어에 맞춤). 설명문, FAQ 2개(JSON-LD 포함), 해설 섹션 2개 추가.
- 계산기 JS 검산: 144sqft 페인트 $306–504(블로그 12x12 방 $300–600과 정합), 1x3 등 7케이스 확인.

### 2) `tools/board-and-batten-calculator.html` — 섹션 2개 (1,978단어)
- 1x2 / 1x3 / 1x4 비교표(144in 벽, 16in 목표 간격): 9개 16 5/16 / 9개 15 3/16 / 8개 16 9/16 — **계산기 실제 출력과 대조 일치 확인**.
- 간격이 이미 틀어졌을 때: 대칭이면 의도된 패턴으로 읽힘(쿼리 예시 그대로 사용), 수정 시 양 끝은 두고 중간만 이동 + 벽 재도장.
- 외장 board-and-batten 사이딩 보드 수 예시(24ft, 1x12, 3/4 갭 → 24장, 갭 23개 ≈25/32in, 배튼 23개). **별도 사이딩 계산기는 만들지 않음** — Inch Calculator 전용 계산기 존재, 포화.

## 검토 후 스킵
- 업자 측 "얼마 받아야 하나" 가격책정 계산기(handyman pricing) — Housecall Pro·Jobber·MethodMe·WrenchBid 등 SaaS가 전용 계산기 보유, 포화.
  → 이 쿼리들은 위 1)의 작업크기 모드로 흡수.

## 검증
HTML 117/117, JSON-LD 323블록, 죽은링크 0, sitemap 117=파일 117, llms 113 URL 죽은링크 0, nav.js/인라인 JS node --check,
**계산기 42/42 jsdom 정상**, 7-gram 최고 중복 0.8%(contractor 계산기 ↔ contractor-labor 블로그).

## 작업 환경 주의 (추가)
- tooltest.js 입력 자동채움에서 placeholder `"e.g. 12"`를 `/[0-9.]+/`로 파싱하면 `"."`이 먼저 잡혀 빈값 → 29개 계산기가 가짜 실패. **`/\d+(\.\d+)?/` 사용.** storage-unit은 체크박스 하나 체크해야 통과.
- **배포 확인 경로 변경**: 이번 세션부터 `pages/builds/latest`가 프록시에서 차단됨. 대신
  `curl -s https://api.github.com/repos/canghun13/diycalckit/deployments?per_page=1`의 `sha`가 푸시 SHA와 같은지 +
  해당 `statuses_url`의 최신 state가 `success`인지 확인. push도 토큰 URL이 아니라 세션에 레포를 추가(add_repo)한 뒤 일반 URL로 해야 통과했음.
- 이번 배포: `95d7338` success 확인.

## 다음 세션 지침
1. contractor-cost-calculator: 빙 CTR(1.56%)이 새 타이틀로 움직이는지, GA 이탈률 0.83에서 떨어지는지.
2. 덱 계산기 이탈률 추이 계속(0.80 → 0.67).
3. 빙 PageTraffic이 이번처럼 전주와 동일하면 리포트 미갱신으로 보고 판단 보류.
4. 미대응 각도(누적): 벽지 시작 위치, 차고 단열, gypcrete vs SLC, 대형 슬랩 샤워패널 뒤 보드, LVP 적응 시간.

## 현재 상태
- 툴 42 / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **117개 파일** (sitemap 117)

---

# 2026-10-05 세션 (GSC 10-05 + Bing Keyword/PageTraffic 10-05 + GA 09-07~10-04)

## 데이터 판독
- **빙 PageTraffic·Keyword 리포트 10-05가 09-28본과 바이트 단위로 동일**(cmp 확인). PageTraffic은 3주째 같은 숫자.
  빙 쪽 미갱신이거나 내보내기 기간이 고정돼 있을 가능성 → **사용자에게 빙 리포트 기간 설정 확인 요청함.** 빙 신호로는 판단 보류.
- **구글**: 정지 그대로. 색인 26/20, 차트 마지막 09-21, 최종 크롤링 07-21. 실적 일일 노출 0~3.
  3개월 페이지 표: **primer-calculator 557노출(순위 15.8, 2클릭)이 구글 내 계산기 최다 노출**.
- **GA**(28일 창이 이동): 활성 34(55에서 감소 — 창에서 8월 말 유입이 빠진 영향), 참여 21.0초. bing 5, chatgpt 1 유지.
  contractor 계산기 새 타이틀로 1조회(이탈 0) 첫 집계.

## 실행 (기존 페이지 보강 2건, URL 유지)
### 1) `tools/primer-calculator.html` — "면적 숫자 하나만 아는" 모드 추가
빙 프라이머 쿼리 대부분이 방 치수가 아니라 숫자 하나: `1700 sq ft`, `2000 sq ft house`, `3500 square feet`, `7100 sqft of wall`,
`900/1000 sq ft ceiling`, `400sqft room`, `how many m2 does 1 gallon cover`. 기존 계산기는 가로×세로만 받음.
- 입력: 면적, 단위(sq ft / m²), **그 숫자가 무엇인지**(측정한 표면 / 집 바닥면적-벽만 / 집 바닥면적-벽+천장), 천장고, 코트, 표면.
- **경쟁 도구에 없는 출력 = 집 바닥면적 → 실제 도장 면적 환산.** 계수 2.13~2.45 × (천장고/8)는
  how-much-baseboard-do-i-need의 "1,500 sq ft 집 = 벽 400~460 linear ft"에서 유도(사이트 내부 수치 공유). 천장 = 바닥면적.
- 출력: 갤런 범위 + 리터, 5갤런 페일 구매 수(나머지 4갤런 이상이면 페일 1개 추가), m²/L 환산.
- 표면 select는 기존 `#surface`의 options를 JS로 복사 → **커버리지 수치 단일 출처**.
- "House Size Is Not the Area You Prime" 섹션 + 집 크기별 갤런 표(**표 수치는 계산기 함수 `primerQuickEstimate`를 node로 돌려 생성** —
  처음 손으로 쓴 1,000/1,500 행이 틀려서 교정함. 표는 항상 함수로 생성할 것) + FAQ 1개(JSON-LD 포함).

### 2) `blog/self-leveling-compound-vs-plywood-underlayment.html` — 바닥난방 PEX 위 타설 섹션
빙 순위 1인데 우리 페이지에 해당 내용이 없던 쿼리: `gypcrete vs self leveling compound over 3/4 plywood with pex`(1위),
`density of plywood vs density of self leveler concrete`(1위), `using plywood versus pouring leveler`(3위).
- 두께별 무게 표: 합판 2.2 / 석고계(Maxxon Gyp-Crete 건조밀도 110~120 pcf) / 시멘트계 표준·경량(Laticrete 공표치).
- **차별점: IRC 장선 스팬표가 고정하중 10 psf / 20 psf 두 열로 나뉘는데, 1.5인치 타설(14~16 psf)은 20 psf 열로 넘어간다는 점.**
- 석고계(펌프 시공·실러 필요·물에 약함) vs 시멘트계(타일 직접 가능·깊은 1회 타설 제품 필요·합판 위 라스) + 200sqft×1.5in ≈ 50lb 포대 48개.
- FAQ 1개 추가, dateModified 10-05.

## 검토 후 스킵
- 바닥난방 별도 신규 글: 쿼리량 극소(각 1~2노출)라 기존 글 섹션으로 충분. 노출 늘면 분리 검토.

## 검증
HTML 117/117, JSON-LD 323블록, 죽은링크 0, sitemap 117=파일 117, llms 113 URL 죽은링크 0, node --check,
**계산기 42/42 jsdom**, 프라이머 신규 모드 6케이스 수동검산, 7-gram 최고 중복 1.3%(primer ↔ paint-calculator).

## 다음 세션 지침
1. **빙 리포트가 또 동일하면** 기간 설정 문제로 보고 사용자에게 재확인. 갱신되면 contractor(타이틀 변경 후 CTR), primer 쿼리 클릭 확인.
2. 구글: primer-calculator가 구글에서 가장 노출 많은 계산기 — 구글 크롤 재개 시 이 페이지 순위 변화 우선 확인.
3. 미대응 각도(누적): 벽지 시작 위치, 차고 단열, 대형 슬랩 샤워패널 뒤 보드, LVP 적응 시간, contractor 견적서/변경명세.

## 현재 상태
- 툴 42 / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **117개 파일** (sitemap 117)

---

# 2026-10-12 세션 (GSC 10-12 + Bing Keyword/PageTraffic 10-12 + GA 09-14~10-11)

## 데이터 판독 — 이번 주 핵심은 "빙 유입이 GA에서 사라졌다"
- **빙 리포트 10-12도 09-28본과 바이트 동일**(4주째). 빙 숫자로 판단 불가.
- **GA 09-14~10-11: 오가닉 유입 0.** 첫 사용자 소스가 direct 22 / newtool.site 1 / twelve.tools 1뿐.
  bing·duckduckgo·yahoo·ecosia·chatgpt가 **동시에 0** — 이 다섯은 전부 빙 인덱스를 쓰는 곳이라, 빙 쪽에서 유입이 끊긴 것으로 판단.
  창을 이어 보면 빙 사용자: 08-31~09-06 약 5 / 09-07~09-13 약 5 / **09-14 이후 0**. 평균 참여 4.5초(오가닉 빠지고 봇성 direct만 남음).
- 사이트 자체는 정상: 라이브 페이지 로드·noindex 없음·robots Allow·GA 태그(nav.js) 정상 확인. 우리 쪽 장애 아님.
- 빙 site: 검색은 이 환경에서 robots 차단으로 확인 불가. **사용자에게 빙 웹마스터에서 확인 요청**:
  ① 리포트 기간 설정 ② 인덱싱된 페이지 수 추이 ③ 사이트 차단/수동 조치 알림.
- **구글**: 정지 그대로. 발견됨-미색인 20→21, 크롤링됨-미색인 26, 최종 크롤링 07-21. 일일 노출 0~4.

## 실행
### 1) IndexNow 연동 (빙 대응, 인프라)
- 키 파일 `/e4dab337aa6bc4aebb0ef152933601ab.txt`(루트, 지우지 말 것) + `.github/workflows/indexnow.yml`.
- push 시 그 push에서 바뀐 .html만 제출, 수동 실행(workflow_dispatch) 시 sitemap 전체 제출. Pages 배포 대기 90초 후 제출.
- 이 컨테이너에서는 api.indexnow.org가 프록시 차단이라 GitHub Actions에서 보내도록 함.
- **10-12 첫 실행: push분(c7126f5) 성공 + 수동 실행으로 sitemap 전체 118개 제출 성공**(둘 다 Actions success = IndexNow가 2xx 응답).
  Actions 로그 본문은 이 환경의 gh가 blob 리다이렉트를 거부해 못 읽음 — 성공/실패 여부만 runs API로 확인.

### 2) `tools/garage-insulation-calculator.html` 신규 (계산기 43개째)
빙 미대응 쿼리 `how much bags of insulation needed for 16x16 garage`(순위 9). 일반 단열 계산기는 포화(Inch/InsulationPal/전용 사이트 다수)라
**차고 전용 각도로 회피**: 차고문·출입문·창 면적 차감, **집과 공유하는 벽을 별도 면**으로, 방 위 차고는 바닥 R값 + **5/8 Type X 천장 경고**,
배트 봉투 커버리지는 배트 면적이라 **15인치 배트가 16인치 간격을 채우는 16/15 보정**, 석고보드 장수.
- 봉투 커버리지 기본값(오웬스코닝): R-13 15x93 11장 106.56 / R-19 15x93 77.5 / R-30 16x48 53.33 / R-38 16x48 42.67. **같은 R-13도 11장·13장 팩이 있어 입력칸으로 수정 가능.**
- 크기별 표(12x20/16x16/20x20/24x24/32x24)는 계산 함수로 생성.
- 수익화: 단열재·차고문 단열 키트·석고보드 제휴 접점. 기존 1/2 vs 5/8 drywall 글(빙 노출 46)과 양방향 링크.
- **기존 insulation-calculator의 batt R-13 커버리지 88은 현재 팩 기준보다 낮음(보수적).** 손대지 않았지만 다음에 정리 후보.

### 3) 버그 수정: H1 이중 이스케이프
attic-insulation-top-up, thinset 계산기 H1에 `&amp;mdash;`가 그대로 찍혀 화면에 "&mdash;" 문자열이 보이고 있었음 → 수정.
**신규 페이지 만들 때 H1에 엔티티를 이중 이스케이프하지 말 것**(mktool 계열 템플릿 생성 시 발생한 것으로 보임).

### 기타
- 툴 개수 표기 "37"이 홈(View all)·툴 허브(hero)에 남아 있던 것 → 43으로 갱신.
- 푸터 Tools 목록 118페이지 갱신(신규 추가, 가장 오래된 roofing 제거).

## 검증
HTML 118/118, JSON-LD 326블록, 죽은링크 0, sitemap 118=파일 118, llms 114 URL 죽은링크 0, node --check(nav.js·신규·허브),
**계산기 43/43 jsdom**, 허브 그리드 43개 렌더(신규 포함), 신규 4케이스 수동검산, 7-gram 최고 0.5%.

## 다음 세션 지침
1. **최우선: 빙 웹마스터 확인 결과**(사용자). 인덱스 수가 떨어졌으면 원인 추적이 콘텐츠보다 먼저.
2. GitHub Actions의 IndexNow 실행 결과 확인(`gh api repos/canghun13/diycalckit/actions/runs`). 실패면 키 파일 경로·응답코드 확인.
3. GA에서 오가닉(bing 계열)이 다시 잡히는지.
4. 미대응 각도(누적): 벽지 시작 위치, 대형 슬랩 샤워패널 뒤 보드, LVP 적응 시간, contractor 견적서/변경명세.

## 현재 상태
- 툴 **43** / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **118개 파일** (sitemap 118)

---

# 2026-10-19 세션 (GSC 10-19 + Bing Keyword/PageTraffic 10-19 + GA 09-21~10-18)

## 데이터 판독
- **빙 리포트 10-19도 09-28본과 바이트 동일(5주째).** 사용자 쪽 빙 웹마스터 확인 답변 아직 없음 → 이번 보고에서 재요청.
- **GA 09-21~10-18**: 활성 34, 참여 2.7초. 소스: direct 28 / **google organic 2(오랜만에 구글 유입)** / newtool.site 2 / chatgpt 1 / twelve.tools 1.
  bing·ddg·yahoo는 여전히 0. **신규 차고 단열 계산기 발행 1주 만에 2조회**(1명, 이탈 0).
- **구글**: 정지. 발견됨-미색인 21, 크롤링됨-미색인 26(최종 크롤링 07-21), 일일 노출 0~5.
- IndexNow: 10-12 이후 html 변경 push가 없어서 실행 기록 없음(정상). 이번 push에서 자동 실행됨.

## 실행 (기존 페이지 보강 2건)
### 1) `tools/carpet-calculator.html` — 롤 폭(12ft/15ft) 재단 계획 추가
빙 3위 페이지(66노출·3클릭)인데 계산은 면적×여유율뿐이었음. 실측 쿼리는 전부 **롤 기준 주문**:
`18' x 21'9" and carpet comes in 12' width, how much would i need to order in length`(순위 5), `14x15 would you need more carpet if its 12ft or 15 ft`(3),
`how many yards to order for a 12x6 carpet`(2~3), `106.86 sq yd 12' carpet`.
- 방마다 두 방향 모두 계산해 적게 드는 방향 채택: 스트립 수 = ceil(가로/롤폭), 주문 길이 = 스트립 × (세로 + 6인치 트림), 이음매 수, 바닥면적 대비 초과율.
- **12ft vs 15ft 둘 다 보여주고 어느 쪽이 몇 sq yd 아끼는지 판정.** 14x15는 15ft가 24.2 vs 38.7 sq yd, 18x21'9"는 12ft가 49.3 vs 61.7.
- 크로스 필(가로 조각 메우기)은 가정하지 않음(보수적) — 텍스트로 안내.
- 섹션 1개 + FAQ 2개(JSON-LD 포함) + 메타 설명 갱신. 타이틀은 CTR 4.55%로 양호해서 유지.

### 2) `tools/insulation-calculator.html` — 배트 커버리지 수치 교정
R-13 88 / R-19 49 / R-21 45 / R-30 40 → **106.56 / 77.5 / 67.81 / 53.33 + R-38 42.67 추가**(오웬스코닝 현행 팩).
R-19는 기존 수치로 약 58% 과다구매가 나오던 상태. 차고 단열 계산기와 같은 수치로 통일. 결과에 "팩 크기는 매장마다 다름" 안내 추가.

## 작업 주의
- sitemap lastmod를 sed로 바꿀 때 `insulation-calculator.html`이 `garage-insulation-calculator.html`에도 매칭됨 → 되돌림. **sed 패턴엔 `/tools/` 경로까지 포함할 것.**

## 검증
HTML 118/118, JSON-LD 326블록, 죽은링크 0, sitemap 118, llms 114 URL 죽은링크 0, node --check, **계산기 43/43 jsdom**,
카펫 4케이스 수동검산, 7-gram: 카펫 계산기↔카펫 블로그 3.6%(기존 4.4%에서 감소, 신규 문장 중복 0).

## 다음 세션 지침
1. 빙 웹마스터 확인 결과(사용자) — 여전히 최우선.
2. 구글 유입 2건이 생긴 것 — 다음 GSC에서 어느 페이지인지 확인.
3. 미대응 각도(누적): 벽지 시작 위치, 대형 슬랩 샤워패널 뒤 보드, contractor 견적서/변경명세.

## 현재 상태
- 툴 43 / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **118개 파일** (sitemap 118)

---

# 2026-10-26 세션 (GSC 10-26 + Bing Keyword/PageTraffic 10-26 + GA 09-28~10-25)

## 데이터 판독
- **빙 리포트 10-26도 09-28본과 바이트 동일(6주째).** 빙 웹마스터 확인 답변 여전히 없음. 빙 숫자로는 판단하지 않음.
- **구글 3개월 창이 07-24부터로 넘어가면서 붕괴 전 데이터가 빠짐** → 이제 페이지 표가 "현재" 구글 상태를 보여줌. 총 노출 246, 클릭 0.
  **SLC 글이 구글 페이지 2위(24노출, 순위 49.5)** — `self leveling compound on plywood` 계열 쿼리 8종(합계 약 16노출, 순위 45~55).
  10-05에 바닥난방 섹션을 넣은 그 페이지. 쿼리 의도는 "합판 위에 부을 수 있나"인데 페이지는 "둘 중 뭘 쓰나" 비교형이었음.
- 색인: 발견됨-미색인 22(+1, 지난주 신규), 크롤링됨-미색인 26, 최종 크롤링 07-21. 구조 변경 안 함.
- **GA**: 활성 36, chatgpt 2 / google organic 2 / newtool 2. 차고 단열 3조회, 카펫 2조회(이탈 0).

## 실행
### 1) `tools/self-leveling-compound-calculator.html` 신규 (계산기 44개째, cat flooring)
구글에서 유일하게 움직이는 쿼리 군 + 사이트에 셀프레벨러 계산기가 없었음. 일반 SLC 계산기는 영국·소형 사이트 다수.
**경쟁 도구에 없는 출력 = 합판 위 최소 두께를 바닥 전체에 강제 적용**(TEC EZ Level 데이터시트: 라스 + 장선 16" 3/8, 20" 1/2, 24" 5/8 / 합판 2겹 라스 없이 3/8;
USG Durock은 라스 1/2, 라스 없이 3/4 — 본문에 병기). 경사(쐐기 = 깊이/2)·국부 함몰(접시형 = 깊이/2 × 함몰 면적) 모드, 메탈 라스 장수(27x96, 2" 겹침 → 16.3 sq ft), 프라이머 면적, 추가 하중.
- 포대 수율 0.5 cu ft/50lb(TEC 1/8" 48~54, 1/4" 24~28 sq ft에서 역산) + 10% 여유. 기존 SLC 글의 "포대당 약 0.5 cu ft"와 동일.
- 핵심 예시: 150 sq ft 바닥에 30 sq ft·3/4" 함몰 → 콘크리트 3포대 vs 합판(16") 13포대.
- 수익화: 레벨러·프라이머·라스 제품 제휴 접점.

### 2) `blog/self-leveling-compound-vs-plywood-underlayment.html` — "합판 위에 부을 수 있나" 섹션을 맨 앞에 추가
요건(3/4" 이상·장선 24" 이하·L/360), 라스/프라이머, 최소 두께 표기, 제외 기재(파티클보드·라우안·하드보드·스트립 원목) + 계산기 링크.
FAQ 1개 추가, dateModified 10-26. **<title>만** "Self-Leveling Compound on Plywood vs. Plywood Underlayment: Which Do You Need?"로 변경(H1 유지) — 구글 쿼리 문구에 맞춤.

### 기타
툴 개수 표기 43→44(홈·허브), 푸터 119페이지 갱신(신규 추가, board-and-batten 제거).

## 검증
HTML 119/119, JSON-LD 329블록, 죽은링크 0, sitemap 119=파일 119, llms 115 URL 죽은링크 0, node --check(nav·신규·허브),
**계산기 44/44 jsdom**, 신규 6케이스 수동검산 + 표 수치는 함수로 생성, 7-gram 최고 1.1%(신규 ↔ SLC 글).

## 다음 세션 지침
1. 빙 웹마스터 확인(사용자) — 6주째 미갱신.
2. 구글: SLC 글 순위(49.5)가 타이틀·섹션 변경 후 움직이는지, 신규 계산기가 발견되는지.
3. 미대응 각도(누적): 벽지 시작 위치, 대형 슬랩 샤워패널 뒤 보드, contractor 견적서/변경명세, 데크 스테인(구글 `deck staining`·`best way to apply deck stain`, 프로젝트 페이지 순위 70대).

## 현재 상태
- 툴 **44** / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **119개 파일** (sitemap 119)

---

# 2026-11-02 세션 (GSC 11-02 + Bing Keyword/PageTraffic 11-02 + GA 10-05~11-01)

## 데이터 판독
- **빙 리포트 11-02도 09-28본과 바이트 동일(7주째).** 판단 제외.
- **GA**: 활성 35, 참여 4.5초. 소스: direct 29 / **chatgpt.com 3명·4세션(1→2→3, 유일하게 증가 중인 채널)** / google organic 2 / newtool 1.
  신규 SLC 계산기 1조회. 차고 단열 3조회 유지.
- **구글 3개월**: 노출 192, 클릭 0. 페이지 1위 how-to-build-a-deck(26, 순위 70), SLC 글 17(순위 51.5 — 지난주 49.5, 타이틀 변경 효과는 아직 없음).
  눈에 띈 쿼리: **`cement board system calculator` 순위 29**(전용 페이지 없이 노출), `how to cut densshield`(78).
- 색인: 발견됨-미색인 22, 크롤링됨-미색인 26, 최종 크롤링 07-21 그대로.

## 실행
### `tools/cement-board-calculator.html` 신규 (계산기 45개째, cat flooring)
구글에서 순위 29로 걸리는 `cement board system calculator` + 빙 시멘트보드 클러스터(`is cement board ok for tile showers` 1위, greenboard vs cement 4위).
경쟁(projectcalcs, vibecalc, simplified.tools, projectyards, Lowe's PDF)은 **총면적 ÷ 시트 면적**만 함. 회피 장치:
- **벽 단위 레이아웃**(욕조 알코브 = 뒷벽+양 끝벽 / 샤워 스톨 / 커스텀 3벽), 벽마다 세로·가로 배치 중 시트 적은 쪽(동률이면 이음매 짧은 쪽).
- **3x5 vs 4x8 동시 표시** + 오프컷 재사용 시 절감 수. 3x5를 옆으로 눕히면 5ft = 표준 욕조 길이라는 점을 본문 근거로.
- 메시 테이프 = 시트 이음매 + 벽 사이 내부 코너, 10% 여유, 50ft 롤 수.
- 나사: Lowe's 시멘트보드 견적표(벽: 3x5당 36, 4x8당 ~50), 25개 단위 올림.
- 액상 방수막: RedGard TDS 견적표 **약 55 sq ft/gal(방수, 2코트)**, 1갤런/3.5갤런 구매 안내.
- IRC R307.2 "바닥에서 6ft 이상 비흡수 마감" 안내, 방수막+비닐 이중 방습 금지 경고.
- 표 수치는 계산 함수로 생성(테이프 반올림 2건 교정).
- cement-board-vs-greenboard 글에 계산기 링크 추가(양방향), dateModified 11-02.
- 수익화: 시멘트보드·방수막·전용 나사·메시테이프 제휴 접점(욕실 리모델 클러스터).

### 기타
툴 개수 44→45(홈·허브), 푸터 120페이지 갱신(신규 추가, thinset 제거).

## 작업 환경 주의
- 컨테이너 교체로 스크래치 스크립트(validate.py, tooltest.js) 소실 → 재작성. 둘 다 위 기록대로 재현 가능.
  tooltest: placeholder 파싱은 `/\d+(\.\d+)?/`, storage-unit은 체크박스 1개 체크.

## 검증
HTML 120/120, JSON-LD 332블록, 죽은링크 0, sitemap 120=파일 120, llms 116 URL 죽은링크 0, node --check(nav·신규·허브),
**계산기 45/45 jsdom**, 신규 3케이스 수동검산, 7-gram 최고 0.5%.

## 다음 세션 지침
1. 빙 웹마스터 확인(사용자) — 7주째 미갱신.
2. **ChatGPT 유입이 3주 연속 증가** — 어떤 페이지로 들어오는지 GA 랜딩 확인 요청 고려. llms.txt 최신 유지.
3. 구글: SLC 글 순위, `cement board system calculator` 쿼리에 신규 페이지가 잡히는지.
4. 미대응 각도(누적): 벽지 시작 위치, DensShield 재단(`how to cut densshield`), 데크 스테인 방법, contractor 견적서/변경명세.

## 현재 상태
- 툴 **45** / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **120개 파일** (sitemap 120)

---

# 2026-11-09 세션 (GSC 11-09 + Bing Keyword/PageTraffic 11-09 + GA 10-12~11-08)

## 데이터 판독
- **빙 리포트가 7주 만에 갱신됨.** PageTraffic 페이지 45→50, 노출 662→754, 클릭 15→19. → 지난 7주 "동일 파일"은 빙 쪽 리포트 정체였고 사이트 문제는 아니었던 것으로 정리.
  눈에 띄는 변화: grout 18→**36**(2배), peel-and-stick 11→17·클릭 1→**3**(CTR 17.6%), how-many-coats 4→14, garden-area 1→8,
  **신규 진입: backsplash 블로그 6노출·1클릭, christmas-lights-calculator 3노출·1클릭**(`how many christmas lights ... around a standard door` 순위 2).
  신규 쿼리: `how deep is a standerd garden bed in cm`(5노출, 순위 7.8), `circular garden area calculation`(3, 9), `what size curtain panel to cover 70 in window`(2, 8),
  `can i use mastic over dry thinset on floor tiles`(2, 2), `contractor charge per square foot labor only 8x8 deck`(SC, 순위 2).
- **GA 10-12~11-08**: 활성 83(35→83), 참여 26.9초. bing 7 / ddg 4 / yahoo 2 / chatgpt 3 / google 2 → **빙 계열 오가닉이 다시 잡힘**.
  단, 마지막 4일에 신규 52명 급증 + 도시 Ashburn 12(데이터센터 지역) + 페이지마다 1조회씩 고르게 분포 → **크롤러성 트래픽 섞인 것으로 판단. 83명을 실사용자로 해석하지 말 것.**
- 구글: 정지 그대로(색인 수치 변화 없음, 최종 크롤링 07-21).

## 판단 — 시즌성 우선
11월 = 크리스마스 조명 수요 정점 직전. 조명 계산기는 빙 클릭이 막 시작됐고(순위 2) GA 3조회. 제휴(LED 조명·타이머·실외 연장선) 전환 시기이므로 최우선.

## 실행
### 1) `tools/christmas-lights-calculator.html` — 전원 계획 추가
기존은 길이·세트 수·전구 수뿐. **경쟁 계산기에 없는 출력 = 플러그/회로/전기료**:
- LED/백열 선택, 세트당 소비전력(Christmas Light Emporium 기준: 백열 미니 100구 ~40W, LED 미니 ~5W, 백열 C9 25구 ~175W, LED C9 ~15W).
- 끝끝 연결 한도(박스 태그, 기본 LED 20 / 백열 미니 3 / 백열 C9 2, 수정 가능) → **콘센트·연장선 run 수**.
- 15A 회로 연속부하 80% = 1,440W 기준 **필요 회로 수** + 실외 콘센트가 차고·욕실과 같은 회로인 경우 경고.
- 시즌 전기료(기본 6시간 × 40일 × $0.18/kWh — 2026-11 미국 평균 18.34¢) + **반대 기술(LED↔백열) 비용 비교**(LED 전환 제휴 훅).
- 섹션 1개 + FAQ 3개(끝끝 연결 수, 문 둘레 필요 길이 = 36x80 문 약 16ft, 회로당 몇 개) + 메타 설명 갱신.

### 2) `blog/how-deep-should-raised-garden-bed-be.html` — cm 섹션
`how deep is a standard garden bed in cm`(빙 신규 최다 쿼리) 대응: 표준 30cm, 작물별 cm 범위, **미터법 베드 5종의 흙 리터·50L/40L 봉지 수 표**, 공식(m×1,000 = L), FAQ 1개.

## 검증
HTML 120/120, JSON-LD 332블록, 죽은링크 0, sitemap 120, llms 116 URL 죽은링크 0, node --check, **계산기 45/45 jsdom**, 조명 5케이스 수동검산, 7-gram 최고 0.7%.

## 다음 세션 지침
1. 조명 계산기: 빙 노출·클릭, GA 조회 추이(12월 초까지 시즌). 필요 시 "타이머/스마트 플러그" 각도 추가 검토.
2. 빙 갱신 재개 — 다음 주 리포트와 비교해 정상 주기 확인.
3. 미대응(누적): 원형 화단 면적(`circular garden area calculation` — 계산기에 원형 탭은 있으나 cm/미터 입력 없음), 커튼 패널 폭(70in 창),
   매스틱 위 씬셋(`can i use mastic over dry thinset`), 데크 시공 인건비(평당) — contractor 작업크기 모드에 데크 항목 추가 후보(출처 확인 필요),
   벽지 시작 위치, DensShield 재단, contractor 견적서/변경명세.

## 현재 상태
- 툴 45 / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **120개 파일** (sitemap 120)

---

# 2026-11-16 세션 (GSC 11-16 + Bing Keyword/PageTraffic 11-16 + GA 10-19~11-15)

## 데이터 판독 — 빙 2주 연속 갱신, 성장 확인
| 페이지 | 노출(11-09) | 클릭 |
|---|---|---|
| contractor-cost-calculator | **187**(132) | **4**(2) |
| square-footage | 124(115) | 4 |
| **1-2-vs-5-8-drywall** | **85**(53) | **2**(0) |
| carpet | 61 | 3 |
| **how-many-coats-of-primer** | **57**(14) | **2**(0) |
| grout-calculator | 54(36) | 1 |
| peel-and-stick 블로그 | 16 | 3 (CTR 18.8%) |
| christmas-lights | 7 | 1 |
| carpet-pad-density | 6 | 1 |
PageTraffic 합계 페이지 57개. **contractor 계산기는 10-02 타이틀 변경 후 클릭 2→4.**
- 키워드: 프라이머 코트 수 쿼리 다수 신규(`two coats of primer on new walls or one coat primer and two coats paint`, `1 coat primer and 2 coats paint`, `what does extra coats and prime mean`, `wooden windows exposed to rain and sea salt` 등),
  드라이월 두께 쿼리 신규(`fire rating of 1/2 inch type x vs 5/8`, `drywall 5/8 vs two ply 1/2`, `drywall return window 1/2 or 5/8`, `when to use 1/2 next to 5/8`, `5/8 vs 1/2 for bedroom ceiling`, `basement ceiling`).
- GA: 활성 124, **bing organic 14명(7→14)**, yahoo 4, ddg 4, chatgpt 2. Ashburn 15 등 크롤러성 유입 계속 섞임.
- 구글: 정지. 크롤링됨-미색인 26, **발견됨-미색인 24**(+2, 최근 신규). 3개월 노출 151, 클릭 0.

## 실행 (빙에서 급성장 중인 블로그 2개 보강)
### 1) `blog/1-2-vs-5-8-drywall.html`
- **오류 2건 교정(중요)**:
  ① 무게 "5/8가 sq ft당 2.5~3lb 더 무겁다" → 실제 5/8 Type X **2.2 lb/sq ft**(USG Firecode X 공표, 4x8 약 70lb), 1/2는 1.2~1.6lb.
  ② 차고 FAQ·본문 "차고 벽·천장 모두 5/8 Type X 필요" → **IRC R302.6: 집과의 벽은 1/2 이상, 천장은 위에 거실 공간 있을 때만 5/8 Type X**(차고 단열 계산기와 일치시킴).
- 신규 섹션 "Where the Two Thicknesses Meet": 천장(처짐 — 24" 간격, sag-resistant 1/2), 창문 리턴(5/8 쓰면 잼 1/8" 들어감 → 연장 잼), 같은 면 혼용(1/8" 단차 처리, 내부 코너에서 전환),
  1/2 두 겹 vs 5/8 한 겹(질량 약 60% 증가·소음, 내화등급은 시험된 조립체로만 — Type C 언급).
- FAQ 2개 추가(1/2 Type X/Type C 내화, 침실·지하 천장 두께), JSON-LD 교정 반영, dateModified 11-16.

### 2) `blog/how-many-coats-of-primer-do-i-need.html`
- 신규 섹션 "Primer Coats and Paint Coats Together": 표면별 **프라이머 코트 + 페인트 코트 조합표**(신규 석고보드·동색 재도장·중간톤 변경·진한 색/얼룩·외부 목재 창호·콘크리트 바닥),
  "페인트 2코트는 고정, 프라이머 수가 바뀜", paint-and-primer-in-one 의미와 대체 불가한 표면, 외부 목재 창·트림(염분·비, 단면 프라이밍, 2주 이상 노출 시 재샌딩).
- **사이트 기존 입장(신규 석고보드 프라이머 2코트) 유지**하며 조합표 작성 — 모순 없음 확인.
- FAQ 2개 추가, dateModified 11-16.

## 남겨둔 것 (다음 정리 후보)
- `blog/how-much-drywall-do-i-need.html`, `tools/drywall-calculator.html`에 "차고는 보통 5/8 Type X 필요(지역 확인)" 문구 — 틀린 건 아니나 위 교정 기준(벽 1/2, 위층 있는 천장 5/8)과 표현을 맞추면 좋음.

## 검증
HTML 120/120, JSON-LD 332블록, 죽은링크 0, sitemap 120, llms 116 URL 죽은링크 0, **계산기 45/45 jsdom**, 7-gram 최고 0.7%.

## 다음 세션 지침
1. 빙: drywall·primer-coats 블로그 노출·클릭 변화(이번 보강 효과), contractor 클릭 추이.
2. 크리스마스 조명 계산기 시즌 추적(12월 초까지).
3. 미대응(누적): 원형 화단 면적·미터 입력, 커튼 패널 폭, 매스틱/씬셋 세부, 데크 시공 인건비, 벽지 시작 위치, DensShield 재단.

## 현재 상태
- 툴 45 / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **120개 파일** (sitemap 120)

---

# 2026-11-23 세션 (GSC 11-23 + Bing Keyword/PageTraffic 11-23 + GA 10-26~11-22)

## 데이터 판독 — 지난주 보강 2건이 바로 반응
| 페이지 | 노출(11-16) | 클릭 |
|---|---|---|
| contractor-cost-calculator | 221(187) | 5(4) |
| **1-2-vs-5-8-drywall** | **191**(85) | **6**(2) |
| **how-many-coats-of-primer** | **149**(57) | **9**(2), CTR 6% |
| square-footage | 108 | 4 |
| grout-calculator | 86(54) | 1 (CTR 1.2% — 낮음) |
| how-much-primer-do-i-need | 59 | 0 |
| **how-much-does-a-gallon-of-paint-cost** | **54**(15) | 1 |
| carpet | 53 | 3 |
| projects/how-to-install-lvp-flooring | 38(21) | 0 |
| christmas-lights | 18(7) | 1 |
- **11-16에 보강한 drywall·primer-coats 두 글이 1주 만에 노출 2.2~2.6배, 클릭 4~4.5배.** "빙에서 노출 오르는 글에 쿼리 각도 섹션 추가" 패턴 유효 확인.
- GA: 활성 204, **bing organic 25명(14→25)**, yahoo 7, ddg 5. 페이지 조회 1~2위가 drywall 11·primer-coats 11. Ashburn/Singapore 크롤러성 유입 여전.
- 구글: 정지(변화 없음).

## 실행 (같은 패턴: 노출 급증 중인 페이지에 실측 쿼리 각도 보강)
### 1) `blog/how-much-does-a-gallon-of-paint-cost.html` (수익화 1순위 — 구매 의도 페이지)
쿼리: `how much is a gallon of paint`(순위 3.4, 클릭), `cheap/cheapest gallon`, `premium gallon`, `cost per gallon` 등.
- 섹션 "What a Gallon Really Costs on the Wall": 12x12 방(벽 약 350 sq ft) 기준 **등급별 실제 커버리지·코트 수·구매 갤런·방 1개 비용** 표 —
  예산 $60~80 / 중급 약 $70 / 프리미엄 $60~120 → "캔 가격은 3배, 방 비용은 거의 같다". 큰 색 변경·주방·아이방에서 프리미엄이 이기는 이유, 세일(기존 표의 SW 세일가와 일치).
- 가격은 글의 기존 등급 표 수치만 사용(새 가격 주장 없음). FAQ 2개(가장 싼 갤런, 프리미엄 가치), dateModified 11-23.
### 2) `projects/how-to-install-lvp-flooring.html`
쿼리: `how do you lay lvp diy beginner`, `random horizontal lvp install`, `lvp straightlay`, `lay lvp in closet or pantry`, `where to start installing lvp`, `install lvp short end`.
- 섹션 "Layout Questions Beginners Ask": 시작 벽·스트링 라인·스크라이브, 랜덤 스태거(H-조인트·계단 패턴 회피, 여러 박스 섞기), 단부 체결 방식(앵글-앵글 vs 드롭락, 탭핑 방법),
  옷장·팬트리·문턱 연속 시공(제품별 최대 연속 길이 — 수치 단정 안 함), LVP 레이아웃 계산기 링크. FAQ 2개, Article에 dateModified 추가.
### 3) `blog/1-2-vs-5-8-drywall.html` 추가 보강
쿼리 `5/8 drywall`(5), `5/8 drywall what is it used for`, `drywall comes in 5/8 and 1/2 only?` → 섹션 "Other Drywall Thicknesses"(1/4·3/8·3/4 용도) + FAQ 2개.

## 남겨둔 것
- grout-calculator CTR 1.2%(86노출) — 타이틀/설명 개선 후보. 이번엔 콘텐츠 우선으로 보류.
- how-much-primer-do-i-need(59노출, 클릭 0) — 프라이머 계산기 쪽으로 의도 분산 중일 수 있음, 다음 주 재확인.

## 검증
HTML 120/120, JSON-LD 332블록, 죽은링크 0, sitemap 120, llms 116 URL 죽은링크 0, **계산기 45/45 jsdom**, 7-gram 최고 1.8%(LVP ↔ 원목 시공 프로젝트).

## 다음 세션 지침
1. 이번 3개 페이지(paint cost·LVP·drywall) 빙 노출·클릭 변화.
2. grout CTR 개선 여부 판단, how-much-primer 글 클릭 0 원인 확인.
3. 크리스마스 조명 시즌(12월 초 정점).
4. 미대응(누적): 원형 화단(미터), 커튼 패널 폭, 매스틱/씬셋, 데크 인건비, 벽지 시작 위치, DensShield.

## 현재 상태
- 툴 45 / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **120개 파일** (sitemap 120)

---

# 2026-11-30 세션 (GSC 11-30 + Bing Keyword/PageTraffic 11-30 + GA 11-02~11-29)

## 데이터 판독 — 노출은 계속 급증, CTR은 하락
| 페이지 | 노출(11-23) | 클릭 | CTR |
|---|---|---|---|
| 1-2-vs-5-8-drywall | **356**(191) | 7(6) | 1.97%(3.1%) |
| how-many-coats-of-primer | **304**(149) | 10(9) | 3.29%(6.0%) |
| contractor-cost-calculator | 233(221) | 6 | 2.6% |
| grout-calculator | 95(86) | 1 | **1.05%** |
| how-much-does-a-gallon-of-paint-cost | **94**(54) | 2 | 2.1% |
| cement-board-vs-greenboard | 32(20) | 0 | — |
| deck-size-calculator | 10 | 4 | 40% |
- 해석: 보강으로 더 넓은 쿼리(`5/8 drywall` 16노출, `5/8 vs 1/2`, `how many coats of primer` 7)에 노출되면서 CTR 희석. → **이번 주는 CTR(타이틀·설명) 손질 + 새 쿼리 각도 보강.**
- GA: 활성 248, **bing organic 32**(25→32), yahoo 10, ddg 6. Singapore 37·Ashburn 17 등 크롤러성 계속.
- 구글: 정지.

## 실행
### 1) 타이틀/설명 (CTR 대응)
- drywall `<title>`·og·twitter: "5/8" vs. 1/2" Drywall: Weight, Fire Rating, Ceilings & When to Use Each" (H1·브레드크럼·Article headline은 유지), 설명에 수치(2.2 lb/sq ft, 70 lb/장, 24" 천장).
- grout-calculator 타이틀: "Grout Calculator — Pounds & Bags by Tile Size and Joint Width", 설명에 **부분 배치 물 비율**(경쟁 도구에 없는 출력) 명시.
- primer-coats 설명: 답 먼저("보통 기존 도막 위 1코트, 신규 석고보드 2코트, 그 위 페인트 2코트").
- **버그 발견·수정: og:title/twitter:title에 인치 기호 `"`가 이스케이프 안 돼 속성이 깨져 있었음**(drywall, how-deep-raised-bed 2페이지). `&quot;`로 교정.
  validate.py에 meta 속성 무결성 검사 추가(재발 방지). **제목에 인치 `"` 쓸 때 메타 속성은 반드시 `&quot;`.**
### 2) `blog/contractor-labor-cost-per-day-and-square-foot.html` — "같은 일 견적이 3배 차이 나는 이유"
쿼리: `why do some contractors quote $3 per square foot while others quote $15`, `$90 per foot vs $35`, `installers quote per square foot while others charge hourly`, `labour quotation per day vs per sq ft`, `charge per hole instead of per square foot`.
범위(철거·폐기·보수), 인건비만 vs 자재 포함, 단위 차이(바닥 vs 벽 면적, 개당·홀당), 최소비, 면허·보험·보증, 일정 → 같은 단위로 맞춰 비교 + contractor 계산기 job-size 모드 링크. FAQ 2개.
### 3) `blog/cement-board-vs-greenboard-shower-tile.html`
쿼리: `can i cement board over the greenboard before tiling in a shower`(3, 순위 6), `cement board vs green board 12x24 shower`.
섹션 "Can You Put Cement Board Over Greenboard?"(비권장 — 습기 트랩, 1/2" 두께로 욕조 플랜지·밸브 트림 문제, 긴 나사 → 샤워 구역은 철거 후 직접 시공)
+ "Large-Format Tile (12x24 and Bigger)"(15" 이상 타일 기판 평탄도 10ft당 1/8", 2ft당 1/16", LHT 모르타르, 백버터링). FAQ 2개.

## 검증
HTML 120/120, JSON-LD 332블록, 죽은링크 0, sitemap 120, llms 116 URL 죽은링크 0, **meta 깨짐 0**, **계산기 45/45 jsdom**, 7-gram 최고 0.7%.

## 다음 세션 지침
1. **타이틀 변경 효과**: drywall CTR(1.97%), grout CTR(1.05%), primer-coats CTR 회복 여부. 나빠지면 되돌릴 것(이전 타이틀은 위 기록에 있음).
2. paint-cost 노출 증가 추이(94) — 수익화 페이지라 계속 우선.
3. 크리스마스 조명(12월 초 정점), 미대응 누적 목록 유지.

## 현재 상태
- 툴 45 / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **120개 파일** (sitemap 120)

---

# 2026-12-07 세션 (GSC 12-07 + Bing Keyword/PageTraffic 12-07 + GA 11-09~12-06)

## 데이터 판독
| 페이지 | 노출(11-30) | 클릭 | CTR |
|---|---|---|---|
| 1-2-vs-5-8-drywall | 464(356) | 8(7) | 1.72%(1.97) |
| how-many-coats-of-primer | 367(304) | **13**(10) | 3.54%(3.29) ↑ |
| contractor-cost-calculator | 231 | **8**(6) | 3.46% ↑ |
| how-much-does-a-gallon-of-paint-cost | **129**(94) | 2 | **1.55%** |
| grout-calculator | 103 | 1 | 0.97% |
| **christmas-lights-calculator** | **71**(25) | 1 | **1.41%** |
- 11-30 타이틀 변경 효과: primer-coats CTR 소폭 회복, drywall·grout은 아직 하락/정체 — 빙 스니펫 반영에 시간 필요, 1주 더 관찰(되돌리기 판단은 12-14).
- GA: bing 27, yahoo 12, ddg 6. Singapore 41 크롤러성.
- 구글: 정지.

## 실행 (CTR 낮은 시즌·수익 페이지 우선)
### 1) `tools/christmas-lights-calculator.html` (12월 시즌 정점, 노출 3배)
- 타이틀 "Christmas Lights Calculator — Feet & Strands for Roof, Windows, Doors & Tree", 설명에 즉답(문 16ft, 4x6 창 20ft, 7ft 트리 약 700구).
- 섹션 "Quick Answers: Feet of Lights for Common Spots": 표준문·창(3x5, 4x6)·슬라이딩도어·차고문(단/쌍)·8x10 창고·7ft 트리 → 실측 길이, 미니(33ft)/C9(25ft) 세트 수.
  전구 수↔길이 환산(300구 4" = 100ft, 6" = 150ft), 인치→피트(220in ≈ 18ft). 빙 쿼리 그대로 대응(`double window`, `sliding glass door`, `300 christmas lights`, `220 inches`, `garage door`, `shed`).
- 기존 비교표 오류 교정: "End-to-end runs 3-5 strands" → 미니 약 3세트 / C9 2~3세트(계산기 기본값과 일치).
- FAQ 2개 추가.
### 2) `blog/how-much-does-a-gallon-of-paint-cost.html` 타이틀/설명
"How Much Is a Gallon of Paint? $15–$75 by Tier & Brand (2026)" — 최다 쿼리 `how much is a gallon of paint`(12노출, 순위 4) 문구 + 가격 범위를 타이틀에. 설명에 등급별 가격·브랜드명.
(이전: "How Much Does a Gallon of Paint Cost? (2026 Price Guide)")

## 작업 환경
- 컨테이너 교체로 스크래치 폴더 소실 → 검증 스크립트를 `/home/claude/vt/`(validate.py, tooltest.js, jsdom)로 재작성. validate.py에 meta 속성 검사 포함.

## 검증
HTML 120/120, JSON-LD 332블록, 죽은링크 0, sitemap 120, llms 116 URL 죽은링크 0, meta 깨짐 0, **계산기 45/45 jsdom**.

## 다음 세션 지침
1. **12-14: 11-30 타이틀 변경(drywall·grout·primer-coats) 판정** — CTR 계속 하락이면 drywall은 이전 타이틀로 복귀.
2. 크리스마스 조명·페인트 가격 타이틀 효과.
3. 시즌 전환 대비: 1월은 실내 리모델(페인트·바닥·욕실) 계획 수요 — contractor·paint 클러스터 유지.

## 현재 상태
- 툴 45 / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **120개 파일** (sitemap 120)

---
# 2026-12-14 세션

## 데이터 요약 (빙 중심, 구글 정지 지속 — 마지막 크롤 07-21)
- 11-30 타이틀 변경 판정: primer-coats CTR 3.68%(16클릭) → 유지 / paint gallon CTR 1.55→1.76% → 유지 / 크리스마스 71→109노출, CTR 1.41→1.83% → 유지.
- drywall CTR 1.72→1.54% 하락 → **이전 타이틀로 복귀**. grout 103→93노출, CTR 약 1% → **"How Much Grout Do I Need?" 문구 복원한 혼합 타이틀**.
- contractor 207노출/7클릭(최대 클릭 페이지 유지). 페인트 방 비용 쿼리 다수(`cost to paint 12x12x8 room` 클릭, `how much does a painter charge to paint rooms`, `350 sq foot room`, `20x17 room`).
- GA: bing 27, yahoo 11, ddg 7. Singapore 50 크롤러성.

## 실행
1. `blog/1-2-vs-5-8-drywall.html` 타이틀 복귀: `1/2" vs. 5/8" Drywall: Which Do You Need for Walls & Ceilings?` (숫자 들어간 설명은 유지).
2. `tools/grout-calculator.html` 타이틀: `How Much Grout Do I Need? — Grout Calculator (Pounds & Bags)`.
3. `tools/christmas-lights-calculator.html`: 빠른답 표에 24in 리스(50~100구)·10x12 가제보(44ft, 2세트) 행, 50구 4" 간격 ≈ 16~17ft 문장, FAQ "wreath" 추가(HTML+JSON-LD).
4. **`tools/paint-cost-calculator.html` 인건비 버그 수정(수익 페이지)**: 기존 계산식이 칠면적당 $3.0/$3.5 → 12x12 방 인건비 약 $1,050로 자체 표($450–750)·블로그·시장가와 모순.
   → 칠면적(벽, 천장 포함 시 천장 면적 합산)당 **$1.00–$2.00** 범위로 변경, 결과를 범위로 표시(자재 ±10% + 인건비 lo/hi).
   빠른참조 표를 계산기 출력값으로 재생성(12x12 중급: DIY $125–155, 프로 $460–820, 천장 포함 $645–1,160). "What's Included" 인건비 문단·FAQ 2개(HTML+JSON-LD) 같은 기준으로 수정(벽면적 $1–2 = 바닥면적 약 $2.40–4.80, 벽만).
5. `blog/contractor-labor-cost-per-day-and-square-foot.html` 12x12 페인트 행 → $350–700, "$2.40–4.80 per sq ft of floor ($1–2 per sq ft of wall)".
   - contractor 계산기 painting($1.50–3.50/바닥sqft, 벽+천장)은 다중 방·집 전체 용도라 그대로 둠 — 단일 방 기준으로는 낮게 나옴. 손볼 경우 블로그 전체집 행($1.50–2.50)과 함께 판단.

## 검증
HTML 120/120, JSON-LD 332, 죽은링크 0, sitemap 120, llms 116 죽은링크 0, meta 깨짐 0, 계산기 45/45 jsdom.

## 다음 세션 지침 (12-21)
1. drywall 복귀 타이틀·grout 혼합 타이틀 CTR 확인.
2. paint-cost-calculator 노출/클릭 (방 크기 쿼리) — 반응 있으면 방 크기별(10x12, 12x14, 20x17 등) 빠른답 보강.
3. 크리스마스는 12-25 이후 시즌 종료 — 1월은 실내 리모델(페인트·바닥·욕실) 클러스터에 집중.

## 현재 상태
- 툴 45 / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **120개 파일** (sitemap 120)

---
# 2026-12-21 세션

## 데이터 (빙 중심, 구글 정지 지속 — 최종 크롤 07-21)
- 빙 페이지: drywall 572노출/10클릭 **1.75%**(복귀 타이틀, 11-30판 1.54%보다 회복) / primer-coats 541/18 3.33% / gallon paint 242/3 **1.24%(1.76%→하락)** / contractor 208/7 3.37% / christmas 111/2 1.8% / grout 93/1 1.08%(혼합 타이틀, 정체) / **paint-cost-calculator 31/2 6.45%**(12-14 인건비 수정 후) / square-footage 52/2 / how-much-primer 52/2.
- GA(11-23~12-20): 활성 210, bing 21명·26세션, yahoo 9, ddg 8, google 1, perplexity 1, Findly.tools 1. Singapore 92 크롤러성. paint-cost 계산기 12조회.
- 구글: 발견됨-미색인 22→29, 크롤링됨-미색인 26→21. **새 쿼리 `deck mud calculator` 22노출, `deck mud calculator square feet` 15, `floor mud calculator` 8** (전용 페이지 없이 데크 글 등에 매칭).

## 실행
### 1) `tools/deck-mud-calculator.html` 신규 (계산기 46개째, cat flooring, 🚿)
타이틀 "Deck Mud Calculator — Bags for a Shower Pan or Floor Mud Bed by Sq Ft".
경쟁(everycalculators, calculator.academy, codingace, netlify 허브)은 면적×두께만 하거나 경사를 단순 평균. 회피 장치:
- 둘레 수평 + 가장 먼 벽까지 1/4"/ft 기준 → 원형 배수구 평균두께 = 배수구 두께 + 상승분 2/3(배수구 위치 무관), 리니어 드레인 = +1/2. 중앙/편심(벽 거리 입력)/리니어.
- 전통식(프리슬로프 + 라이너 + 균일 상부층 기본 1.5") vs 단일 경사층(막 방수) 분리.
- 평면 floor mud 모드는 **sq ft 직접 입력**(`square feet` 쿼리 대응).
- 제품 수율: Quikrete Floor Mud 60 lb 0.50 / 80 lb 0.66 cu ft, Deck Mud 50 lb 0.41 / 75 lb 0.62 (데이터시트). 직접 배합 4:1 = 마감 1 cu ft당 모래 50lb 2포 + 포틀랜드 약 23 lb.
- 표 3개(샤워 크기별 8행 / 두께별 포대당 sq ft / 전통식 예시)는 계산 함수 출력으로 검산(42x60 포틀랜드 53→54 교정).
- 내부 링크: cement-board 계산기(본문+관련), SLC 계산기(관련), cement-board-vs-greenboard 글("샤워 바닥은 시멘트보드가 아니라 경사 모르타르" 항목 추가).
- 수익화: 욕실·타일 클러스터(시멘트보드→데크머드→타일→thinset→grout 동선 완성).
### 2) `blog/how-many-coats-of-primer-do-i-need.html` (빙 클릭 1위)
빙 롱테일(`mdf`, `metal primer`, `red to grey`, `dark wall`) 대응: 빠른참조 표 3행(MDF 면/절단면, 금속, 진한 색), 섹션 "MDF, Metal and Saturated Colors", FAQ "How many coats of primer does MDF need?"(HTML+JSON-LD).
### 기타
툴 개수 45→46(홈·허브), 푸터 121페이지 갱신(deck mud 추가, contractor payment schedule 제거), sitemap 121, llms 117.

## 검증
HTML 121/121, JSON-LD 335, 죽은링크 0, sitemap 121, llms 117 죽은링크 0, meta 깨짐 0, 계산기 46/46 jsdom, 신규 수동 검산(중앙·편심·리니어·전통식·평면), 7-gram 최고 0.5%(tools/index 제외 0.04%).

## 다음 세션 지침 (12-28)
1. gallon paint CTR 1.24% 계속 하락이면 타이틀 조정 검토(`how much will a gallon of paint paint` 커버리지 문구).
2. grout 혼합 타이틀 1주 더 관찰. drywall 복귀 타이틀 유지.
3. deck mud 신규 페이지 빙 노출 여부. 크리스마스는 시즌 종료 → 1월 실내 리모델(페인트·바닥·욕실) 집중.

## 현재 상태
- 툴 46 / 블로그 48 / 프로젝트 20 / 허브 3 / 루트 4 = **121개 파일** (sitemap 121)
