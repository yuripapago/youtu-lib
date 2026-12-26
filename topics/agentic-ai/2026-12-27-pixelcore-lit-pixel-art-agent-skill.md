# 클로드 야근시키는 픽셀 아트 — 스프라이트 시트 없이 빛을 계산하는 도트 에이전트 스킬 'pixelcore'

| 항목 | 내용 |
| --- | --- |
| 영상 제목 | 클로드 야근시키는 픽셀 아트 |
| 채널 | NIBKUNA ([@nibkuna](https://www.youtube.com/@nibkuna), 구독자 1.14천명) |
| 원본 링크 | <https://youtu.be/CQwBBPhVxgs> |
| 런타임 | 4:09 (챕터 8개) |
| 공개일 | 2026-12-26 (2026-12-26 13:50 UTC) |
| 정리일 | 2026-12-27 |
| 조회·좋아요 | 521회 · 좋아요 51 (2026-12-27 확인) |
| 태그 | `#pixelcore` `#픽셀아트` `#도트` `#ClaudeCode` `#에이전트스킬` `#WebGL2` `#2D조명` `#애니메이션` |
| 자료 출처 | 영상 설명란(챕터·링크·음악) + 타임스탬프별 영상 화면 캡처 10장 + 유튜브 자막(짧은 음성 구간) + `xikhar/pixelcore` 저장소(README·SKILL.md·CHANGELOG·스크립트 도움말) + 프롬프트 gist 원문 대조 |

> [!NOTE]
> 근거의 범위를 먼저 적어 둔다.
> - **영상은 4분 9초짜리 짧은 시연**이고, 말로 한 설명은 몇 마디뿐이다(유튜브 자막에도 그만큼만 잡혔다). 나머지는 음악이 깔린 화면 시연·화면 자막이라, 본문은 **타임스탬프별로 브라우저에서 영상을 멈춰 찍은 프레임**을 직접 읽어 정리했다. 자막 구절은 `"픽셀코어라는 게 있다함 클로드가 도트를 찍게 해주는 도구라... 빛까지 지가 계산한다고?"`, `"이거 횡스크롤 게임처럼도 해봐야지"`, `"오 잠만 그럼 이걸로 애니메이션도 만들수 있겠네?"` 등이다.
> - **원작자 글(`x.com/xikhar/...`)은 직접 접근이 403으로 막혀**, 영상 0:20 화면에 띄워진 글의 문구를 그대로 옮겼다. 프롬프트 원문은 gist를 직접 읽었다(`metroidvania-prompt.md`, 2026-12-01 공개·fork 16).
> - **`pixelcore` 저장소는 2026-12-27 클론해 확인**했다: MIT, ★3,661 · fork 278, 2026-12-04 생성, 최신 커밋 2026-12-19 `pixelcore 0.3.0`(`SKILL.md` `metadata.version: 0.3.0`), 엔진 ES 모듈 **146개**, references 16개, Node 스크립트 13개.
> - 영상은 만드는 과정에서 **도구 조합을 화면 라벨로 보여 줄 뿐 명령·프롬프트 전문은 보여 주지 않는다**. 따라서 "영상에서 본 것"과 "저장소가 뒷받침하는 것"을 구분해 적었다.

---

## TL;DR — 3줄 요약

1. **스프라이트 시트를 전혀 쓰지 않는 도트 아트 에이전트 스킬 `pixelcore`(xikhar, MIT·무료)** 를 4분짜리 실전 시연으로 훑는 영상이다. Claude Code가 깊이 레이어·표면(형태+재질)·실시간 2D 조명(키/필 라이트, 램프, 캐스트·컨택트 섀도, 안개, 블룸)·팔레트 스냅으로 도트 장면을 조립한다.
2. **흐름: 참고 게임(*미니 코지 룸: Lo-Fi*, *REPLACED*)으로 분위기 잡기 → 아이소메트릭 도트 방 → 횡스크롤 밤 도시 → "이걸로 애니메이션도 되겠네?" → Claude Code + pixelcore + Blender + ChatGPT + DaVinci Resolve 파이프라인 → 완성 단편 《Farewell》**.
3. **`pixelcore` 저장소는 엔진(무의존 WebGL2 + Web Audio ES 모듈 146개)과 Node 스크립트(`new-project`·`refkit`·`round`·`shot`·`record`·`build-single` 등)를 함께 배포**한다. 단일 HTML 출력, 헤드리스 PNG 캡처, 프레임 스텝 MP4/GIF 녹화까지 있어 "브라우저에서 바로 돌아가는 픽셀 장면"을 결과물로 뽑는다.

---

## 한눈에 — 영상이 보여 준 것 vs 저장소가 뒷받침하는 것

| | 영상에서 보인 것 | `pixelcore` 저장소(0.3.0) 기준 |
| --- | --- | --- |
| 도트 만드는 법 | 스프라이트 시트가 아니라 **코드로 그리는 장면**(0:53 JS `put()`/`iso()` 코드 화면) | 법칙 2 "No sprite sheets, no pre-drawn bitmaps" · 프리미티브 여섯 가족(PLANE·SHAPE·FORM·MATERIAL·LIGHT·MOTION) |
| 빛 | 램프·창문 불빛·그림자·안개·블룸이 **실시간**으로 계산 | deferred 2D light: 두 각도로 정한 키 라이트, 램프, 바운스, 플레이 평면 전체 레이어의 캐스트 섀도, 베이크된 컨택트 섀도, 헤이즈, 섀프트, 이미터 스필, 선 반사, 블룸, **팔레트 스냅** |
| 크기·비율 | 방(데모), 횡스크롤 화면, 단편 애니메이션 | 아무 크기·비율(16:9 640×360, 480×270, 320×180 / 4:3 / 1:1 / 9:16 / 21:9 프리셋). "한 아트 픽셀 = 한 내부 픽셀, 정수 배율" |
| 결과물 | 도트 방, 횡스크롤 게임풍 화면, 《Farewell》 단편 | 산출물 종류: `still` · `loop` · `film` · `game` · `character` · `ui` (종류별 첫 페이지 `assets/pages/*.js` 제공) |
| 에이전트가 쓰는 방식 | Claude Code + pixelcore (+ Blender·ChatGPT·TRELLIS.2·DaVinci Resolve) | 에이전트 스킬 포장: `SKILL.md` + `references/*.md` + 엔진 + 첫 페이지 + Node 스크립트 + `round` 예산 시계 |
| 비용 | 화면 문구 **"Claude Code (유료 구독) + pixelcore (무료)"** | MIT 라이선스. 실행 비용은 에이전트(Claude Code 등) 구독 쪽 |
| 배포·검증 | (영상에선 안 다룸) | `build-single` 단일 HTML · `shot` PNG 캡처(`--strict` 콘솔 오류 검사) · `record` 프레임 스텝 MP4/GIF · `selftest` 환경 점검 |
| 요구 환경 | — | 보기: WebGL2 브라우저. 스크립트: Node.js 22+ 와 Chrome/Chromium. 선택: `ffmpeg`(MP4/GIF) |

---

## 전체 타임라인 한눈에

| # | 시작 | 챕터(설명란 표기) | 화면에서 한 일 | 핵심 키워드 |
| --- | --- | --- | --- | --- |
| 1 | 0:00 | 픽셀코어 | pixelcore 렌더 예시와 함께 소개 — "빛까지 지가 계산한다고?" | 도트 도구, 실시간 조명, 0:08 빛줄기 있는 홀 장면 |
| 2 | 0:14 | 만든 사람은 어떻게 했나 | 원작자 @xikhar의 "How It's Made: Pixel Metroidvania" 글·프롬프트 원문 화면 | X 글, gist `metroidvania-prompt`, Claude Code(유료)+pixelcore(무료) |
| 3 | 0:29 | 시안 | *미니 코지 룸 : Lo-Fi* 스팀 페이지로 분위기 참고, 전에 만든 방·클로드 캐릭터로 시안 | 레퍼런스, 재사용, "귀엽당" |
| 4 | 0:50 | 도트 방 | 코드(`put`/`iso`)로 아이소메트릭 방을 그리고, 조명 들어간 밤 방 완성 | 아이소메트릭, 프로시저럴, 코드로 그리기 |
| 5 | 1:05 | 횡스크롤 | "횡스크롤 게임처럼도 해봐야지" → 비 오는 밤 도시 횡스크롤 화면 | 패럴랙스, 네온, 비, "분위기 좋고" |
| 6 | 1:25 | 급발진 | "오 잠만 그럼 이걸로 애니메이션도 만들수 있겠네?" → Claude Code 터미널 `> 애니메이션 만들자` | 방향 전환, (노가다 ON) 밈 |
| 7 | 1:35 | 만드는 과정 | ChatGPT+Claude Code → +pixelcore → +Blender(3D 버스·도시·발광 패스) → +DaVinci Resolve(색보정) | 도구 조합, 3D→픽셀, `Farewell.grade` |
| 8 | 2:34 | Farewell | 완성 단편: 우산 쓴 소녀와 개, 하늘의 홀로그램 강아지, 빨간 버스 C404, 버스 안, 엔딩 크레딧 | 단편 애니메이션, TOOLS 크레딧, "You did well today." |

---

## 1. 픽셀코어 — "빛까지 계산하는 도트 도구" (0:00)

**영상의 소개 문장:** "픽셀코어라는 게 있다함. 클로드가 도트를 찍게 해주는 도구라... 빛까지 지가 계산한다고? 한번 도트나 찍어보실까." 0:08에는 빛줄기가 떨어지는 큰 홀 장면(영상 도입부 예시)이 나온다.

![빛줄기가 내려오는 pixelcore 장면 — 도입부 (영상 0:08)](images/01-pixelcore-intro.png)

**저장소가 말하는 정체(README·SKILL.md):** pixelcore는 **"lit, layered, living pixel art"를 위한 Agent Skill**이다. 게임·필름·이음매 없는 루프·스틸·포스터·UI 화면·애니메이션 캐릭터를 다루고, 입력은 말뿐만 아니라 사진·그림·픽셀아트·스케치·자기 게임 스크린샷·영상 클립까지 받는다. 스프라이트 시트는 **전혀 쓰지 않고**, 모든 프레임을 일반 프리미티브로 조립한다.

- **깊이 레이어(planes)** — 레이어 스택, 레이어별 깊이·패럴랙스·헤이즈 비중
- **표면(surfaces)** — `paintSurface(shape, form, material)`: 형태(법선·깊이 오프셋) + 재질(램프·패턴·마모·발광·광택/투과/반사/비조명 속성)
- **빛 연산자(light operators)** — 키/필 라이트, 램프, 바운스, 캐스트 섀도, 컨택트 섀도, 헤이즈, 광선 기둥(shaft), 발광체 스필, 선 반사, 블룸, **팔레트 스냅**
- **움직임 연산자(motion operators)** — 어떤 칠한 형태든 움직이는 연산자(필드, 회전 부품, 워프, 주기·상태)
- **엔진** — `skills/pixelcore/assets/engine/`의 **무의존 ES 모듈 146개**, WebGL2 + Web Audio. 2D 지연(deferred) 조명을 계산하고, 계산된 프레임을 정해진 팔레트로 스냅한다. 피규어 키트, 물리, 카메라, 오토파일럿, UI 키트, 신스 보이스 오디오, 스크립트 입력이 가능한 앱 프레임워크까지 포함.

**SKILL.md의 "법칙" 중 핵심 네 줄**

1. 한 아트 픽셀 = 한 내부 픽셀, 정수 배율로만 표시한다.
2. 스프라이트 시트·미리 그린 비트맵은 없다. 레퍼런스는 **재서** 쓰지 텍스처로 붙이지 않는다.
3. 빛은 계산한다, 칠하지 않는다. 알베도는 조명 없는 중간 톤 재질이고, `light` 뷰만 봐도 그림의 구조가 보여야 한다.
4. 모든 표면에 형태·재질이 있고, 깊이는 레이어로 만든다. 움직임은 정수 픽셀·고정 스텝(1/60초)·공유 원인으로. 시드는 고정(`Math.random` 금지).

**설치(README):**

```bash
npx skills add xikhar/pixelcore            # 현재 프로젝트에
npx skills add xikhar/pixelcore -g         # 사용자 전역
npx skills add xikhar/pixelcore -a claude-code
# 수동: skills/pixelcore/ 폴더를 ~/.claude/skills/pixelcore/ (또는 에이전트의 스킬 폴더)로 복사
```

**완료 기준:** 내 에이전트에 pixelcore를 붙이고 "480×270 횡스크롤 장면 하나"처럼 말로 시켜 본다. 결과가 안 나오면 `node skills/pixelcore/scripts/selftest.mjs`로 Node 22+·Chrome/Chromium 환경부터 점검한다.
**한 줄 정리:** pixelcore는 "도트를 그려 주는 모델"이 아니라, **빛 계산 엔진과 작업 규칙을 에이전트에게 쥐여 주는 스킬 꾸러미**다.

---

## 2. 만든 사람은 어떻게 했나 — 프롬프트와 에이전트 팀 (0:14)

화면에는 원작자 `@xikhar`의 X 글이 띄워진다. 문구는 다음과 같다(영상 0:20 화면 기준).

> "How It's Made: Pixel Metroidvania — I break down my prompt, and the entire technical workflow for this game. I used Fable 5.2 and fal MCP. Full prompt linked below. This entire video is made using AI too. Enjoy!"

![원작자 @xikhar의 X 글과 설명란 링크 (영상 0:20)](images/02-author-x-post.png)

바로 아래에 **"Claude Code (유료 구독) + pixelcore (무료)"** 라는 문구가 붙는다(0:17). 즉 이 영상이 보여 주는 조합은 **Claude Code 구독 하나 + 무료 오픈소스 pixelcore**다.

**프롬프트 원문 gist(`metroidvania-prompt.md`, 2026-12-01 공개):** 왜 pixelcore가 "스프라이트 시트 없이"를 강조하는지 알 수 있는 대목이다. 요지는 이렇다(원문 요약).

- 브라우저에서 도는 **완성도 높은 픽셀 메트로이드바니아**를 만들 것. 그래픽도 게임플레이 엔진도 **WebGL 위에 외부 라이브러리 없이** 직접 만든다.
- **1단계 Research** — 메트로이드바니아의 생김새·카메라·월드 설계·기법, WebGL 지식을 조사한다.
- **2단계 Reference & Design** — `main-ref/PIXELGAME.jpg`를 기준(source of truth)으로 삼고 부족하면 **FAL MCP**로 레퍼런스 이미지·영상을 더 생성한다. 테마·스토리·캐릭터·지역을 먼저 정해 레퍼런스를 먼저 잠그고, 잠근 레퍼런스를 다음 생성의 가이드로 쓴다. 캐릭터·적·오브젝트 애니메이션은 영상 모델로 움직임을 만든 뒤 그 프레임을 엔진에 **절차적으로** 코드화한다.
- **ENGINE** — "고정 스프라이트가 아니라 **모든 것이 픽셀 요소로 렌더**되는" 스타일. 빛·그림자 시스템을 하드코딩이 아닌 래스터화로 계산하고, 물리·애니메이션도 같은 방식으로 만든다.
- **3단계 Build** — 서브 에이전트를 팬아웃해 **빌더 에이전트**와 **전문 비평(critic) 에이전트**로 나누고, 레퍼런스와 스타일·디자인·모션·성능을 엄격히 대조하는 **build → review 루프**를 여러 라운드 돈다. 나빠진 변경은 되돌리고, **전역 상태 마크다운**에 모든 변경 이력을 추적한다(컨텍스트 압축 뒤에도 다시 읽고 쓴다).

gist에는 댓글도 붙어 있다 — "pls give me a job", "hi mate thanks for sharing the prompt", "where actually is the .jpg file?"(원문 파일이 없어서인지). 원작자가 영상에서 공개한 것은 이 프롬프트와 그 결과물(픽셀 메트로이드바니아)이다.

**완료 기준:** 내 다음 픽셀 작업에서 "레퍼런스 → 잠금 → 빌더/비평 에이전트 → build/review 루프 → 상태 로그"를 한 문장씩이라도 프롬프트에 적어 본다.
**한 줄 정리:** 결과물 품질의 절반은 도구가 아니라 **"레퍼런스를 잠그고, 비평 에이전트에게 되돌리게 하는" 작업 방식**에서 나온다.

---

## 3. 시안 — 참고 게임과 전에 만든 방 (0:29)

영상 0:30에는 스팀 페이지(**미니 코지 룸 : Lo-Fi**, Tesseract Studio·Nugem Studio, 2025-03-30 출시)가 뜨고, 자막은 "전체 분위기나 디자인은 게임을 참고하고, 저번에 만든 방 갖다 써야지"다.

![참고 게임 《미니 코지 룸 : Lo-Fi》 스팀 페이지 (영상 0:30)](images/03-reference-mini-cozy-room.png)

- 설명란의 참고 게임 두 개: **미니 코지 룸 : Lo-Fi** (`store.steampowered.com/app/3511030/`) — 아늑한 아이소메트릭 도트 방의 분위기·디자인 참고, **REPLACED** (`playreplaced.com`) — 사이버펑크 횡스크롤 픽셀 게임(1:31 화면에도 다시 등장).
- 0:44에는 "이전에 만든 방"에 전에 만들어 둔 **클로드 캐릭터(치비 도트)** 를 세워 둔 시안이 나오고(오른쪽 위 "시안" 오버레이), 자막은 "일단 전에 만든 클로드 캐릭터로 시안 잡고 귀엽당 ㅎㅎ".
- 새로 시작하지 않고 **전에 만든 방과 캐릭터를 그대로 가져와** 분위기만 바꿔 보는 흐름이다.

**완료 기준:** 내 작업에서 "분위기만 빌려올 참고작 1개"와 "다시 쓸 기존 에셋 1개"를 먼저 정한다.
**한 줄 정리:** 시안 단계의 속도는 생성 모델보다 **참고작과 기존 에셋을 고르는 눈**이 좌우한다.

---

## 4. 도트 방 — 코드로 그리는 아이소메트릭 방 (0:50)

0:53부터 화면에 **자바스크립트 코드**가 뜬다. `put(x, y, color)`, `iso(x, y, z)` 같은 함수로 아이소메트릭 방의 바닥·벽·가구를 직접 칠하고, 오른쪽에는 그 결과 도트 방이 실시간으로 붙는다.

![코드로 그리는 아이소메트릭 방 — put/iso 함수 화면 (영상 0:53)](images/04-room-code.png)

0:58~1:04에 완성된 방은 이렇다: 밤, 창문, 책상·모니터·램프, "claude" 레터링 간판, 책상에 엎드려 자는 클로드 치비. 다른 방 장면에서는 난로·러그·소파·창밖 풍경 등이 들어간다.

![완성된 아이소메트릭 도트 방 (영상 1:04)](images/05-isometric-room.png)

**이 대목이 저장소의 법칙과 맞닿는 점:** pixelcore는 스프라이트를 붙이지 않고 **표면을 코드로 칠한다**(`paintSurface(shape, form, material)`). 방 하나가 "그림 파일"이 아니라 "파라미터·함수 묶음"이라서, 팔레트를 바꾸거나 조명을 바꾸거나 각도를 바꿀 때 래스터 이미지를 다시 그리지 않아도 된다. 영상의 코드는 `pixelcore` 전용 API가 아니라 저자가 직접 쓴 그림 코드로 보이지만(내 해석), "도트를 코드로 만든다"는 점이 pixelcore의 `still`/`scene` 페이지 방식과 같은 결이다.

**완료 기준:** 내 도트 방에서 "벽돌 하나·창문 하나·램프 하나"를 함수/레시피로 적어 본다. 같은 방의 낮·밤 버전을 파라미터만 바꿔 뽑는 게 목표다.
**한 줄 정리:** 도트 방이 **코드로 남으면** 조명·팔레트·시각이 전부 바뀔 수 있는 변수가 된다.

---

## 5. 횡스크롤 — 같은 것을 게임 화면으로 (1:05)

자막 "이거 횡스크롤 게임처럼도 해봐야지"와 함께 화면이 도시로 바뀐다. 1:18에는 비 내리는 밤 도시, 네온 간판, 창가에 선 클로드 캐릭터가 나오고 자막은 "캬 분위기 좋고"다.

![비 오는 밤 도시 횡스크롤 화면 (영상 1:18)](images/06-scroller-city.png)

- 같은 캐릭터·같은 도트 규칙으로 **깊이 레이어(원경 스카이라인·중경 건물·근경 간판·전경)** 를 갖춘 횡스크롤 장면으로 확장한 것.
- pixelcore 쪽 산출물 종류로는 `game`(레벨이 실제로 플레이되는 첫 페이지 포함)과 `still`(한 장면)이 이 단계에 해당한다.
- 1:05~1:25 사이에는 지하철 입구·가게 거리 등 도시 변주가 이어진다.

**완료 기준:** 도트 방과 횡스크롤 화면에서 **같은 캐릭터가 같은 비율·같은 팔레트**로 서는지 본다. 캐릭터 시트가 따로 놀면 레이어·스케일 규칙이 깨진 것이다.
**한 줄 정리:** pixelcore의 재사용 단위는 파일이 아니라 **프리미티브·팔레트·캐릭터**라서 방에서 게임 화면으로 그대로 넘어간다.

---

## 6. 급발진 — "이걸로 애니메이션도 되겠네?" (1:25)

자막 "오 잠만. 그럼 이걸로 애니메이션도 만들 수 있겠네?" → 1:28 화면에 Claude Code 터미널이 뜨고 타이핑은 한 줄이다.

```text
> 애니메이션 만들자
```

그 직후 고양이 짤과 **"(노가다 ON)"** 자막이 지나간다. 즉 이 시점부터는 "정적 도트 장면 시연"이 아니라 **짧은 애니메이션 한 편 만들기**로 목표가 바뀐다. 저장소에도 이 방향의 산출물이 있다 — `loop`(이음매 없는 루프), `film`(단편), `character`(턴어라운드·걷기 시트), `record`(프레임 스텝 MP4/GIF) 스크립트.

**완료 기준:** 내 도트 장면이 **정지 한 장인지, 루프인지, 단편인지**를 먼저 정한다. pixelcore README 기준 예산 기본값은 스틸·UI 약 45분, 루프·필름·작은 게임 약 90분(말하지 않으면 이 값으로 잡고 알려 준다).
**한 줄 정리:** 조명이 계산되는 도트는 **프레임마다 다시 계산되므로** 애니메이션으로 넘어가는 문턱이 낮다.

---

## 7. 만드는 과정 — 도구 조합 파이프라인 (1:35)

영상의 절반(1:35~2:34)을 쓰는 구간이다. 말 대신 **화면 위 라벨**로 어떤 도구 조합이 어떤 조각을 맡았는지 보여 준다(아래 표는 화면 라벨 기준, 시각은 캡처 시점).

| 시각 | 화면 라벨 | 화면에 보인 작업 |
| --- | --- | --- |
| 1:36 | `ChatGPT + Claude Code` | 우산 쓴 캐릭터 걷기 6프레임(포즈 시트) → 확대한 도트 캐릭터 |
| 1:39 | `Claude Code + Blender + pixelcore` | 우산 쓴 캐릭터 컷아웃(3D 모델을 픽셀로) |
| 1:43 | `Claude Code + pixelcore` | 횡스크롤 도시 배경(빌딩·타워 스카이라인) |
| 1:48 | `Claude Code + pixelcore` | 지하철 입구·우산 쓴 캐릭터 |
| 1:56 | `Claude Code + Blender + pixelcore` | 빨간 버스 **C404** 3D 모델(내부·좌석·창문 실루엣까지)과 픽셀 버스 컷아웃 |
| 2:06 | `Claude Code + Blender` | 도시 거리 3D 모델(건물·차량·신호등·가로등 배치) |
| 2:14 | `Claude Code + Blender + pixelcore` | 조명(발광)만 남긴 패스 — 도시 불빛만 보이는 화면 |
| 2:20 | `Claude Code + Blender` | 버스 정류장 장면(3D → 픽셀화) |
| 2:26 | `Claude Code + DaVinci Resolve` | DaVinci Resolve 20 프로젝트 `Farewell.grade`, 타임라인 14클립 색보정 |
| 2:30 | `Claude Code + DaVinci Resolve` | Fusion 노드(`ColorGain`)로 버스 정류장 장면 색보정 |

![Claude Code + Blender + pixelcore 라벨의 제작 화면 — 우산 캐릭터 컷아웃 (영상 1:39)](images/07-making-blender-pixelcore.png)

![Claude Code + DaVinci Resolve — Farewell.grade 색보정 화면 (영상 2:26)](images/08-making-davinci-grade.png)

**영상이 보여 주는 역할 분담(내 정리):**

- **Claude Code** — 모든 도구를 지휘하는 손. 3D 모델링(Blender 스크립트/조작), 픽셀 장면(pixelcore), 색보정(DaVinci Resolve)까지 이 한 곳에서 명령이 나간다.
- **pixelcore** — 픽셀 장면·조명·팔레트 스냅의 중심. "도트로 보이게 하는" 렌더 쪽.
- **Blender** — 3D 자산(버스·도시·정류장)과 카메라·구도를 만들고, 발광 패스·픽셀화의 재료를 공급.
- **ChatGPT** — 캐릭터 동작 참고 프레임(걷기 포즈 시트)을 뽑는 쪽으로 등장.
- **TRELLIS.2** — 엔딩 크레딧 TOOLS에 이름을 올림(영상 화면에는 별도 장면이 크게 나오지 않음; 3D 생성 계열 도구로 보인다 — 내 해석).
- **DaVinci Resolve 20** — 최종 편집·색보정(`Farewell.grade`).
- **Python·NumPy·SciPy·OpenCV·Pillow·Node.js·FFmpeg** — 엔딩 크레딧 TOOLS 목록에 함께 올라간 유틸리티들.

**저장소 쪽에서 "만드는 과정"을 실제로 굴리는 스크립트(README·`--help` 기준):**

| 스크립트 | 하는 일 |
| --- | --- |
| `new-project` | 프로젝트 시작 — `--kind <still\|loop\|film\|game\|character\|ui>` 첫 페이지 복사, `--size WxH`(프리셋 16:9 640×360·480×270·320×180, 4:3 480×360, 1:1 360×360, 9:16 360×640, 21:9 840×360) |
| `ref` | 산출물 종류별로 읽어야 할 참고 문서·섹션 안내(`--route <kind>`) |
| `refkit` | 레퍼런스/스크린샷 분석 — 팔레트·그리드·크롭·영역별 재질 검사·반복 오브젝트 체크 |
| `round` | **한 번의 룩 라운드**: 프레임+디버그 뷰+4배 크롭 시트, 예산 시계, 남은 항목, 다음 스텝 출력. `--handover`가 유일한 인계 통로(80%에서 `CAPTURE NOW`) |
| `shot` | 페이지 계약(`window.__px`)으로 **안정된 PNG 캡처**. `--view final prelut albedo depth normal emissive light ...` 디버그 뷰, `--strict`는 콘솔 오류·예외·실패 요청·GL 오류 시 종료 코드 3 |
| `record` | **프레임 스텝**(벽시계 무관) MP4/GIF 녹화 + 스크립트 입력·사운드, 이음매 판정, 프레임별 변경 픽셀 수·모션 계측(`--pix-fmt yuv444p`는 픽셀당 풀 컬러) |
| `build-single` | 프로젝트의 ES 모듈 그래프를 인라인해 **단일 자립 HTML 파일**로 출력(`--out`, `--title`, `--embed`, `--audio`, `--budget MB` 기본 8MB 경고) — http(s)와 `file://` 모두 동작 |
| `look` / `rigid` / `node-run` / `harness` / `serve` / `selftest` | 스타일 지표 / 배경광 고정 검사 / Node에서 페이지 베이크·스텝(게임을 한 방향 키로 걸어 보기) / 헤드리스 Chrome 드라이버 / 로컬 서버 / 환경 자체 점검 |

**완료 기준:** 내 제작에서 "2D만으로 안 되는 부분"이 있으면(회전·원근·복잡한 카메라) Blender 같은 3D 단계를 끼워 넣고, 마지막에 pixelcore로 픽셀화·조명·팔레트를 통일한다. 결과 검증은 `shot --strict`(오류 0)와 `record`의 이음매 판정으로 한다.
**한 줄 정리:** 영상의 핵심은 "픽셀 도구 하나"가 아니라 **Claude Code가 2D(pixelcore)·3D(Blender)·색보정(DaVinci)을 한 파이프라인으로 지휘**하는 그림이다.

---

## 8. Farewell — 완성 단편과 엔딩 크레딧 (2:34)

2:34부터 엔딩까지 약 95초는 완성 단편이다.

![《Farewell》 — 비 오는 밤 도시와 하늘에 떠오른 홀로그램 강아지 (영상 3:10)](images/09-farewell-hologram.png)

- **2:34~2:48** 완성된 pixelcore 횡스크롤 지하철 거리 장면(비·네온·줄무늬 차양).
- **2:55~3:20** 해상도가 더 높은 비 오는 밤 거리 — 우산 쓴 소녀와 강아지, 택시, 그리고 하늘에 떠오르는 거대한 **홀로그램 강아지**(푸른 빛 몸통에 주황 부분).
- **3:30~3:55** 빨간 버스 **C404**(행선지 "C26", "퇴근 ▶ 집") — 소녀와 개가 타고, 버스 안 창가에 앉은 소녀의 머리핀은 **클로드 별(✳) 모양**.
- **4:01** 엔딩 크레딧: 음악 "At The End Of All Things — Scott Buckley (CC BY 4.0)" / **TOOLS: Claude Code, pixelcore, Blender, ChatGPT, TRELLIS.2, Python, NumPy, SciPy, OpenCV, Pillow, Node.js, FFmpeg** / "STREET LAYOUT REFERENCE".
- **4:07** 마지막 카드 — **"You did well today."**

![엔딩 크레딧의 TOOLS 목록 (영상 4:01)](images/10-end-credits.png)

- 설명란의 음악: `2:23 AM - しゃろう`, `Hopes and Dreams (UNDERTALE) - Toby Fox`, `'At The End Of All Things' by Scott Buckley - CC-BY 4.0 (www.scottbuckley.com.au)`.
- 크레딧에 **pixelcore와 Claude Code가 나란히** 올라간 것이 이 영상의 요지다. 즉 "야근한 클로드"가 3D·픽셀·색보정·편집까지 맡아 1인 제작을 굴렸다.

**완료 기준:** 내 단편에서 "픽셀 장면(pixelcore) → 3D(Blender) → 색보정(DaVinci)" 중 어느 단계까지 에이전트에게 맡길지 범위를 정한다.
**한 줄 정리:** pixelcore는 완성품이 아니라 **한 편의 영상을 만드는 파이프라인의 픽셀 담당**으로 놓일 때 가장 강하다.

---

## pixelcore 저장소 — 무엇이 들어 있나 (2026-12-27 클론 기준)

```text
pixelcore/
  README.md · CHANGELOG.md · LICENSE(MIT)
  skills/pixelcore/                 ← 설치되는 전부
    SKILL.md                        진입점: 프레임의 구성, 법칙 10개, 방법론, 읽을 참고 문서
    references/                     16개 주제별 문서 (primitives, surfaces, light, motion, scenes, style, process, formats, checks, sound, characters, life, translate, gallery, framework, references)
    assets/engine/                  ES 모듈 146개 (WebGL2 + Web Audio, 무의존)
      gfx/  paint/  phys/  anim/  audio/  ui/  world/  fxkit/  live/  app/  core/
    assets/pages/                   산출물 종류별 첫 페이지 5개: still.js · loop.js · game.js · character.js · ui.js
    assets/starter/                 index.html · main.js · DECISIONS.md
    assets/gallery/                 source(엔진 렌더) · made-with-engine · generated
    scripts/                        Node 도구 13개 + lib/ + selftest/
```

**엔진(`assets/engine/`)의 주요 모듈 묶음**

- `gfx/` — 렌더러, 지연 조명 패스(`passes/` bloom·composite·extract·fx·gbuffer·gi·lut·present·shafts·sun·uipass), 섀도·반사·재질·팔레트·렌더 예산 거버너
- `paint/` — 표면 페인터(`surface.js`, `form-*.js`, `form-shape/form-material/form-frame`), 패턴·디더·노이즈·레시피·필드·방·나무·물 등
- `phys/` — 플랫포머·무버·타일맵·높이필드·베를레·파티클·파일럿
- `anim/` — 피규어 키트(몸통·표정·걷기·IK·천·비행), 시트·상태·키·스프링
- `audio/` — 신스·시퀀서·믹스·오프라인 렌더
- `ui/` — 픽셀 폰트·UI·목업
- `world/` — 레이어 스택·카메라·그리드·베이크·블로카웃
- `app/` — 앱 프레임워크·디버그·스크립트 입력·헤드리스 페이지 계약(`window.__px`)

**동작 방식(README에서):**

- 말로 시키면 에이전트가 **예산 시계**를 켜고, 산출물 종류(still·loop·film·game·character·ui)를 정해 그 종류에 필요한 것만 읽는다(`scripts/ref.mjs --route <kind>`).
- 입력을 **계획(plan)** 으로 바꾼다: 보이는 사물마다 한 줄로 `PLANE | SHAPE | FORM | MATERIAL | LIGHT | MOTION`을 프레임 비율로 적는다.
- 첫 페이지가 계획을 **첫 조명 프레임**으로 보여 주고, 표면 → 빛(연산자 하나씩) → 움직임 순으로 쌓고, 대부분의 시간을 **룩 라운드**(`round.mjs`)에 쓴다. `round.mjs`는 크롭·지표·남은 시간·열린 항목·다음 스텝을 출력하고, 예산 80%에서 `CAPTURE NOW`를 띄운다.
- 인계는 `round.mjs --handover` 한 줄로만 하며, 노트에 **쓴 분 수·아직 열린 항목·검사한 것/못 한 것**을 적는다.

**설치 후 환경 점검·실행 예시:**

```bash
node skills/pixelcore/scripts/selftest.mjs                 # Node 22+·Chrome/Chromium·WebGL2 확인
node skills/pixelcore/scripts/new-project.mjs my-room --kind still --size 480x270
node skills/pixelcore/scripts/round.mjs                    # 한 번의 룩 라운드
node skills/pixelcore/scripts/shot.mjs http://localhost:8100 --out shot.png --strict
node skills/pixelcore/scripts/record.mjs http://localhost:8100 --out clip.mp4
node skills/pixelcore/scripts/build-single.mjs index.html --out dist/game.html
```

**요구 사항(README):** 보기는 WebGL2 지원 브라우저면 된다. 스크립트는 **Node.js 22 이상**(헤드리스 드라이버가 Node 내장 WebSocket 사용)과 Chrome/Chromium(`CHROME=/path/to/chrome`로 지정 가능). `ffmpeg`는 선택(없으면 `record`가 PNG 프레임 시퀀스로 출력). npm 패키지·번들러·CDN은 필요 없다.

---

## 한계와 주의

- **영상은 4분 시연**이라 프롬프트·명령어·설정을 말해 주지 않는다. 같은 결과를 재현하려면 `pixelcore` 저장소의 `SKILL.md`·`references/`·스크립트가 실제 근거다.
- **영상의 Blender·TRELLIS.2·DaVinci Resolve 조합은 pixelcore 저장소 범위 밖**이다(영상 제작자의 사설 파이프라인). 저장소가 보장하는 것은 WebGL2 엔진·픽셀 페이지·Node 스크립트까지다. 3D→픽셀 변환·색보정을 그대로 따라 하려면 별도 도구 조작(Blender 스크립트, DaVinci)을 에이전트에게 시켜야 한다.
- **pixelcore는 "에이전트 스킬"** 이라 Claude Code 같은 코딩 에이전트가 있어야 편하다. 영상 화면 문구대로 비용은 "Claude Code(유료 구독) + pixelcore(무료·MIT)" 쪽이다. 도구 자체에는 모델이 없다.
- **pixelcore는 벡터·3D·실사 아트를 위한 것이 아니다**(SKILL description: "Not for vector, 3D or photoreal art"). 도트·레트로·16비트·2D 게임·픽셀 애니메이션·패럴랙스·2D 조명·픽셀 GIF/루프/월페이퍼·픽셀 메뉴/HUD가 대상이다.
- **엔진 법칙이 빡빡하다** — 한 아트 픽셀=한 내부 픽셀, 스프라이트 시트 금지, 빛은 계산(칠 금지), 표면마다 형태·재질, 레이어 깊이·헤이즈 비중(뒤 레이어 8% 이상, 하늘+플레이 평면 85% 이하), 램프 반경 안 재질은 램프 최대 세기까지 램프로 섞여 있어야 함, 스펙클 0.15%·스티플 0.25% 이하, 움직임은 정수 픽셀·1/60초 고정 틱… 규칙을 어기면 `round`·`shot` 점검에서 걸린다. 처음부터 자유롭게 그리려면 오히려 답답할 수 있다.
- **영상 자체가 AI 제작 도구를 많이 썼다는 점을 원작자 글에서 밝히고 있다**("This entire video is made using AI too"). 수치는 없고, 인용할 만한 성능 주장도 없다.
- **자동 자막 분량이 아주 적다**(음성 몇 마디). 화면 자막·화면 문구로 내용을 보완했고, 자막 문장은 구어체를 그대로 옮겼다.
- 영상 속 캐릭터·게임 화면은 원작자가 참고 게임(*미니 코지 룸: Lo-Fi*, *REPLACED*)의 분위기를 참고했다고 밝힌 것이며, 해당 게임 에셋을 그대로 쓴 것은 아니다.

---

## 실무에 옮길 것 (내 정리)

1. **"에셋 = 코드"로 두면 변수가 된다.** pixelcore는 장면을 파일이 아니라 프리미티브(레이어·표면·형태·재질·빛·움직임)로 적게 한다. 같은 방의 낮/밤·주간/야간, 같은 캐릭터의 방/횡스크롤 버전을 파라미터만 바꿔 뽑는 식이 가능하다.
2. **단일 HTML 출력(`build-single`)이 리뷰 단위를 바꾼다.** 결과물이 파일 하나라서 공유·검토·보존이 쉽다. `shot --strict`로 "콘솔 오류 0"을 기계 검사하고, `record`로 루프 이음매·프레임별 변경 픽셀까지 수치로 남긴다.
3. **에이전트 스킬의 포장 방식을 벤치마킹한다.** `SKILL.md`(진입점·법칙) + `references/`(주제별 상세) + 첫 페이지(종류별 스타터) + 스크립트(Node 도구) + `round`(예산 시계·인계 게이트). "에이전트에게 규칙과 완료 기준을 문서로 주고, 도구로 측정하게 하는" 구조는 픽셀 아트가 아닌 다른 작업에도 그대로 쓸 수 있다.
4. **렌더 결과를 사람이 보는 단계를 정해 둔다.** `round`는 프레임·디버그 뷰(`albedo`·`depth`·`normal`·`emissive`·`light`·`final`)·4배 크롭·지표를 한 번에 뽑는다. "빛이 계산됐는지"는 `light` 뷰만 봐도 판정할 수 있다.
5. **2D의 한계는 3D 단계로 메운다.** 영상처럼 Blender로 버스·도시 모델을 만들고 발광 패스와 카메라를 뽑아 pixelcore로 픽셀화하는 식으로, "2D 조명 엔진 + 3D 자산"을 섞으면 회전·원근·복잡한 원경이 해결된다. 마지막 색보정은 DaVinci Resolve 같은 외부 앱을 에이전트가 조작해 나눠 맡긴다.
6. **우리 쪽 적용 순서(제안):** ① `still`로 야간 캠프·도시 한 장을 뽑아 무드 검증 → ② 같은 자산으로 `loop` 한 장(불꽃 흔들림·비) → ③ `game` 첫 페이지로 횡스크롤 한 레벨 → ④ `build-single`로 HTML 공유. Unity 2D 게임의 라이팅·배경 레퍼런스나 `ai-chat-room` 2.5D 방 배경의 분위기 시안으로 먼저 써 볼 만하다.

---

## 추천 대상

- **Claude Code·에이전트 스킬로 그래픽 결과물을 만들고 싶은 개인 개발자·1인 제작자** — 스프라이트를 손으로 찍지 않고, 코드·프롬프트·스크립트로 도트 장면·루프·게임 화면을 굴리고 싶은 사람.
- **2D 게임(플랫포머·탑다운·메트로이드바니아)의 라이팅·배경 무드를 먼저 검증하려는 사람** — Unity/Godot에 들어가기 전에 브라우저에서 조명·팔레트 레퍼런스를 뽑아 볼 수 있다.
- **에이전트 스킬 설계·에이전트 워크플로에 관심 있는 사람** — README·SKILL.md·스크립트 구조가 "에이전트에게 작업 규칙과 측정 도구를 쥐여 주는" 좋은 표본이다.
- 반대로, 실사·벡터·3D 렌더가 목적이거나, 4분짜리 영상에서 명령어까지 배우길 기대한다면 저장소 문서를 함께 봐야 한다.

---

## 참고

- 원본: <https://youtu.be/CQwBBPhVxgs> · 채널: <https://www.youtube.com/@nibkuna> · 사이트: <https://nibkuna.com/>
- 도구: <https://github.com/xikhar/pixelcore> (MIT, ★3,661 · fork 278, 2026-12-27 확인 · 최신 `pixelcore 0.3.0`, 2026-12-19)
- 원작자 글: <https://x.com/xikhar/status/2127886539103609325> (직접 접속 403 — 영상 0:20 화면 인용)
- 프롬프트 원문: <https://gist.github.com/xikhar/4ebdb9a8e5d01f2ada942dedaefcf525> (`metroidvania-prompt.md`, 2026-12-01 공개)
- 참고 게임: [미니 코지 룸 : Lo-Fi (Steam)](https://store.steampowered.com/app/3511030/) · [REPLACED](https://playreplaced.com)
- 음악: `2:23 AM - しゃろう` · `Hopes and Dreams (UNDERTALE) - Toby Fox` · [`At The End Of All Things — Scott Buckley (CC BY 4.0)`](https://www.scottbuckley.com.au)
- 스크린샷 10장은 영상 재생 화면에서 해당 타임스탬프에 멈춰 캡처한 것(0:08, 0:20, 0:30, 0:53, 1:04, 1:18, 1:39, 2:26, 3:10, 4:01)이며, 타임스탬프는 플레이어 기준이다.
