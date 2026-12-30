# Water Protectors 퀴즈 대작전 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Tax and the City를 복사해, 책 《We Are Water Protectors》용 팀 퀴즈 게임을 새 저장소 `pennrich/water_protectors`에 만든다. 점수는 물방울 더하기만 하고, 문항은 5종류, 보너스 때는 검은 뱀이 1등의 물을 마신다.

**Architecture:** 빌드 없는 정적 ES-module 페이지 3개로 이루어진다. `admin.html`(준비), `teacher.html`(TV), `index.html`(학생 태블릿)이다. 기존 Firebase 프로젝트의 Realtime DB와 Auth를 함께 쓴다.
- 이 앱의 모든 DB 경로는 `wp/` 아래에 둔다.
- 채점과 점수 계산은 `js/logic/`의 순수 함수에서 하고, vitest로 테스트한다.
- 공개 시점에 교사 기기가 `buildReveal`로 계산해 한 번의 multi-path update로 쓴다. 지금 앱과 같은 방식이다.

**Tech Stack:** 바닐라 JS(ES modules), Firebase JS SDK 13 (gstatic CDN), vitest 5, Firebase 에뮬레이터(rules 테스트, Java 필요), Playwright(눈으로 확인, `/opt/pw-browsers/chromium`).

**Spec:** `docs/superpowers/specs/2026-12-30-water-protectors-quiz-design.md`. 기반 앱 스펙은 `docs/superpowers/specs/2026-10-19-tax-quiz-game-design.md`다. 둘 다 읽고 시작한다.

## Global Constraints

- UI 언어는 한국어다. 점수 표기는 `💧 1,234`(`formatDrops`)이고, "원/부채/세금/상금"이라는 말은 화면 어디에도 남기지 않는다.
- 감점은 없다. 점수가 줄어드는 유일한 경우는 보너스에서 1등이 빼앗길 때이고, 0 밑으로는 내려가지 않는다.
- 모든 DB 경로는 `js/paths.js`의 `gamePath(code)` / `teacherPath(uid)`로만 만든다. 코드에 `"games/"`나 `"teachers/"`를 직접 쓰지 않는다.
- 세금 게임과 같은 출처(`pennrich.github.io`)를 쓴다. 그래서 localStorage·sessionStorage 키는 모두 `wp_`로 시작해야 한다(지금의 `tq_` 키를 모두 바꾼다).
- 정답(정답 번호, 인정 정답, 조각 순서)은 공개 전까지 `teacherPath(uid)` 아래에만 둔다. 채점은 교사 기기에서만 한다.
- TV에 다음 문항, 정답, 학생 답이 미리 보이면 안 된다. 준비 페이지 이동 버튼은 로그인·게임 고르기 화면에만 둔다.
- 그림 규칙(스펙 8.2): 깃털 머리장식, 티피, 토마호크, 전투 분장, 토템폴, 가짜 부족 문자를 쓰지 않는다. 표지 그림 파일을 쓰지 않고 새로 그린다(SVG·CSS).
- 문항 종류 id와 표시 이름(고정):
  - `teamChoice` = "팀 객관식"
  - `teamText` = "팀 주관식"
  - `soloChoice` = "개인 객관식"
  - `soloType` = "개인 타이핑"
  - `coop` = "협력형(문장 순서)"
- 기본값: 물방울 P=100, 보너스 꺼짐, B=50, 제한 시간 30초(`soloType` 90초, `coop` 60초).
- 개인 타이핑 정답 기준은 유사도 0.9 이상(경계 포함)이다.
- 기존 파일은 CRLF 줄끝을 쓴다. 고친 파일은 원래 줄끝을 유지한다(`file`로 확인).
- 커밋 메시지는 한국어 `feat:/fix:/docs:/test:` 형식이다. 커밋마다 끝에 아래 두 줄을 붙인다.
  ```
  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01XDnatp3wFKf7Z7cT8xbaLw
  ```

## Review Focus

1. **같은 출처의 저장소 충돌:** 세금 게임과 Water Protectors를 같은 브라우저에서 번갈아 열어도 음소거 상태와 학생 자리 복귀가 서로 섞이지 않아야 한다. → Task 1 테스트 `storage keys use the wp_ prefix`
2. **안드로이드 키보드의 특수 문장부호:** 둥근 따옴표(’ “ ”), 말줄임표(…), 전각 쉼표(，), 보이지 않는 글자(U+200B)가 섞여도 타이핑·주관식 채점이 억울하게 틀리면 안 된다. → Task 3 테스트 `ignores smart quotes, ellipsis and zero-width characters`
3. **1등이 B보다 적게 가졌을 때, 모두 0점일 때, P=0 보너스일 때:** 점수가 음수가 되거나 검은 뱀이 0방울을 마시는 연출이 나오면 안 된다. → Task 4 테스트 `never takes more than the leader has`, `all teams at zero: nobody is robbed`, `points 0 bonus still pays B`
4. **팀 문항에서 접속만 하고 답을 안 낸 팀원:** 마감 시점에 접속 중이면 판정 대상이므로 팀은 오답이다. 연결이 끊긴 지 유예 시간(5초)이 지난 팀원은 빠진다. → Task 4 테스트 `a present member who did not answer makes a team question wrong`
5. **개인 타이핑 입력칸에서 Enter:** 여러 줄 입력칸에서 Enter가 제출되거나 백스페이스·방향키가 막히면 안 된다(지난번 버그). → Task 9 Playwright 확인 단계

---

### Task 0: 새 저장소 만들기와 복사

**Files:**
- Create: 저장소 `pennrich/water_protectors`, 위치는 `/home/user/water_protectors`
- 복사 대상: `/home/user/tax_and_the_city`의 모든 추적 파일(`git ls-files`). 두 문서(이 계획, 스펙)도 함께 복사한다.

- [ ] **Step 1:** `mcp__claude-code-remote__offer_new_repository`를 `name: "water_protectors"`로 호출하고 턴을 끝낸다. 교사가 만들었다고 알려 주면 `add_repo`(access `push`)로 붙이고 `/home/user/water_protectors`에 clone한다.
- [ ] **Step 2:** `git -C /home/user/tax_and_the_city ls-files -z | xargs -0 cp --parents -t /home/user/water_protectors`로 복사한다. `package.json`의 `name`을 `water-protectors`로 바꾼다.
- [ ] **Step 3:** `npm ci && npx vitest run`을 실행한다. Expected: 75 passed(복사한 그대로).
- [ ] **Step 4:** 커밋 `chore: Tax and the City(ad20dd2)에서 복사`를 만들고 `git push -u origin main`한다. 빈 새 저장소의 기본 브랜치에 첫 커밋으로 올린다.

### Task 1: `wp/` 경로, 저장소 키, 합친 보안 규칙

**Files:**
- Create: `js/paths.js`, `rules/tax.rules.json`, `rules/wp.rules.json`, `scripts/build-rules.mjs`, `tests/paths.test.js`, `tests/rulesFile.test.js`
- Modify: 경로 문자열이 있는 모든 파일(`js/logic/updates.js`, `js/admin/main.js`, `js/teacher/*.js`, `js/student/*.js`), `js/sound.js`(`tq_muted`), `js/student/main.js`(`tq_` 키), `database.rules.json`(생성물), `package.json`(`"rules": "node scripts/build-rules.mjs"`), `tests/updates.test.js`, `tests/rules/rules.test.js`

**Interfaces:**
- Produces:
  - `ROOT = "wp"`
  - `gamePath(code: string) => "wp/games/" + code`
  - `teacherPath(uid: string) => "wp/teachers/" + uid`
  - `database.rules.json` = `{ rules: { ...tax.rules, wp: wp.rules } }`

- [ ] **Step 1: 실패하는 테스트 작성**
  - `tests/paths.test.js`
    - `gamePath("ABC234") === "wp/games/ABC234"`
    - `teacherPath("U") === "wp/teachers/U"`
    - **`storage keys use the wp_ prefix`:** `js/**/*.js`를 `readFileSync`로 읽어 `localStorage|sessionStorage`에 넘기는 문자열 키가 모두 `wp_`로 시작하는지 정규식으로 확인한다. `"tq_"` 문자열이 없어야 한다.
    - **`no hard-coded db roots`:** `js/` 안에 `` `games/ `` / `` `teachers/ `` / `"games/` / `"teachers/`가 없어야 한다. `js/paths.js`는 제외한다.
  - `tests/rulesFile.test.js`
    - `database.rules.json`을 파싱한 값이 `build()`(scripts/build-rules.mjs가 export) 결과와 같아야 한다.
    - `rules.games`·`rules.teachers`가 `rules/tax.rules.json`의 것과 깊게 같아야 한다.
    - `rules.wp.games.$code[".read"]`에 `'wp/games/'`가 들어 있어야 한다.
- [ ] **Step 2:** `npx vitest run tests/paths.test.js tests/rulesFile.test.js`를 실행한다. Expected: FAIL(모듈 없음).
- [ ] **Step 3: 만들기**
  - `rules/tax.rules.json`에는 세금 앱 `database.rules.json`의 `rules` 객체를 글자 그대로 복사한다.
  - `rules/wp.rules.json`은 같은 `games`/`teachers` 규칙을 `{ "teachers": …, "games": … }` 형태로 둔다. 규칙 식 안의 `'games/'`는 전부 `'wp/games/'`로 바꾼다.
  - `scripts/build-rules.mjs`는 `export function build()`를 두고, 직접 실행되면 `database.rules.json`을 2칸 들여쓰기로 쓴다.
  - 코드의 모든 경로 문자열은 `gamePath`/`teacherPath`로 바꾼다.
  - 저장소 키 `tq_muted` → `wp_muted`, 학생 자리 키 `tq_seat_*` → `wp_seat_*`.
  - `tests/rules/rules.test.js`의 `G`를 `wp/games/${CODE}`로, 미리 넣는 데이터는 `wp:` 아래로 옮긴다. 세금 경로를 위한 기존 테스트 하나(`teachers/T/keys`가 학생에게 안 읽힘)는 그대로 남겨서 합친 규칙이 세금 게임도 지키는지 확인한다.
- [ ] **Step 4:** `npm run rules && npx vitest run`을 실행한다. Expected: 전부 PASS(updates 테스트의 기대 경로도 `wp/`로 바뀜). `java -version`이 되면 `npm run test:rules`도 실행한다. Expected: PASS.
- [ ] **Step 5:** 커밋 `feat: 데이터 경로를 wp/ 아래로, 저장소 키 wp_, 두 게임 합친 보안 규칙`

### Task 2: 문항 모델 (5종류, 물방울, 보너스)

**Files:**
- Modify: `js/logic/quizModel.js`, `tests/quizModel.test.js`

**Interfaces:**
- Produces:
  - `QUESTION_TYPES: string[]`(위 순서), `TYPE_LABEL: Record<type,string>`
  - `DEFAULT_SECONDS = { teamChoice:30, teamText:30, soloChoice:30, soloType:90, coop:60 }`
  - `isChoiceType(type): boolean`(teamChoice, soloChoice)
  - `isTeamType(type): boolean`(teamChoice, teamText, coop)
  - `blankQuestion(type = "teamChoice") => { type, text:"", choices:["","","",""], answer:null, acceptedRaw:"", points:100, seconds:DEFAULT_SECONDS[type], bonus:false, bonusDrops:50 }`
  - `blankDraft() => { name:"", teams, questions:[blankQuestion()] }`(startMoney 없음)
  - `normalizeQuestion`, `normalizeDraft`, `resizeQuestions`, `filledMembers`, `validateDraft`, `TEAM_IDS`, `MEMBER_IDS`는 이름과 모양을 유지한다.

- [ ] **Step 1: 실패하는 테스트 작성(기존 상금·세금·시작 금액 테스트는 바꾼다)**
  - `blankQuestion("soloType").seconds === 90`, `blankQuestion("coop").seconds === 60`, `blankQuestion().points === 100`, `.bonus === false`, `.bonusDrops === 50`
  - `blankDraft()`에 `startMoney` 키가 없다.
  - `validateDraft` 메시지(문항 번호 n):
    - `"n번 문항: 물방울은 0 이상의 정수예요"`(points가 음수이거나 소수일 때)
    - `"n번 문항: 보너스로 가져올 물방울은 1 이상의 정수예요"`(bonus 켜짐 + bonusDrops < 1)
    - `"n번 문항: 정답을 한 줄에 하나씩 입력하세요"`(soloType + 줄이 0개)
    - `"n번 문항: 정답을 입력하세요"`(teamText + 쉼표 항목 0개)
    - 객관식 보기·정답 검증은 teamChoice와 soloChoice 둘 다에 적용된다.
    - 협력형 5단어 규칙은 그대로다.
  - 시작 금액 메시지는 더 이상 나오지 않는다.
  - `normalizeQuestion({type:"soloType"})`이 빠진 필드를 기본값으로 채운다.
- [ ] **Step 2:** `npx vitest run tests/quizModel.test.js`를 실행한다. Expected: FAIL.
- [ ] **Step 3:** 위 Interfaces대로 구현한다. `reward`/`tax`/`startMoney`는 모델에서 없앤다.
- [ ] **Step 4:** 같은 명령을 다시 실행한다. Expected: PASS.
- [ ] **Step 5:** 커밋 `feat: 문항 5종류·물방울·보너스 모델`

### Task 3: 채점 (주관식 정리 강화, 타이핑 유사도)

**Files:**
- Create: `js/logic/similarity.js`, `tests/similarity.test.js`
- Modify: `js/logic/grading.js`, `tests/grading.test.js`

**Interfaces:**
- Produces:
  - `TYPING_THRESHOLD = 0.9`
  - `normalizeTyping(s): string`: NFKC, 소문자, `/[\p{P}\p{S}\s\u200B-\u200D\uFEFF]/gu` 제거
  - `levenshtein(a, b): number`
  - `similarity(a, b): number`: `1 - levenshtein / max(len)`. 둘 다 빈 문자열이면 0
  - `isTypingCorrect(accepted: string[], value): boolean`: 정리한 답이 비면 false. 아니면 accepted 중 최고 유사도가 0.9 이상이면 true
  - grading.js:
    - `normalizeAnswer(s)`: NFKC, zero-width와 공백 제거, 소문자
    - `parseAccepted(raw)`: 쉼표
    - `parseAcceptedLines(raw)`: 줄바꿈, trim, 빈 줄 제외
    - `isCorrect(question, value)`: choice 타입은 번호 비교, teamText는 parseAccepted 완전 일치, soloType은 `isTypingCorrect(parseAcceptedLines(...))`

- [ ] **Step 1: 실패하는 테스트 작성**
  - `similarity(normalizeTyping("Water is the first medicine."), normalizeTyping("water is the frist medicine"))`가 0.91 이상 0.92 이하(편집 거리 2 / 23글자). `isTypingCorrect(["Water is the first medicine."], "water is the frist medicine") === true`
  - 경계값: 정리 후 10글자 정답에 1글자 틀리면(0.9) true, 2글자 틀리면 false.
  - 여러 정답 중 가장 가까운 것을 쓴다. 빈 답과 공백만 있는 답은 false.
  - 한글 해석: `isTypingCorrect(["물은 가장 먼저 만나는 약이란다"], "물은 가장 먼저 만나는 약이란다!") === true`
  - **`ignores smart quotes, ellipsis and zero-width characters`:**
    - `normalizeTyping("We’re still here…") === "werestillhere"`
    - `normalizeTyping("“Water”\u200B…，") === "water"`
    - `isCorrect({type:"teamText", acceptedRaw:"검은 뱀"}, "검은\u200B뱀") === true`
  - `isCorrect({type:"soloChoice", answer:2}, 2) === true`
- [ ] **Step 2:** `npx vitest run tests/similarity.test.js tests/grading.test.js`를 실행한다. Expected: FAIL.
- [ ] **Step 3:** 구현한다. Levenshtein은 두 줄 DP(O(n·m))로 충분하다. 학생 35명, 300자 이내 기준이다.
- [ ] **Step 4:** 같은 명령을 다시 실행한다. Expected: PASS.
- [ ] **Step 5:** 커밋 `feat: 개인 타이핑 90% 유사도 채점, 주관식 보이지 않는 글자 무시`

### Task 4: 점수 계산 (팀/개인 판정, 보너스, 물 단계, 순위)

**Files:**
- Create: `js/logic/scoring.js`, `tests/scoring.test.js`
- Delete: `js/logic/money.js`, `js/logic/tier.js`, `tests/money.test.js`, `tests/tier.test.js`(쓰던 곳은 Task 5·8·9·10에서 바꾼다)
- Modify: `js/logic/judge.js`(`isPresent`, `GRACE_MS`만 남기고 `eligibleMembers`를 export), `tests/judge.test.js`

**Interfaces:**
- Consumes:
  - `isCorrect`(Task 3), `normalizeAnswer`(Task 3)
  - `isCoopCorrect`(coop.js)
  - `isTeamType`(Task 2)
- Produces:
  - `eligibleMembers({ memberIds, answers, presence, now, excluded = [] }): string[]`(judge.js)
  - `scoreTeam({ question, memberIds, answers, presence, now, coopKey = {} })`, 반환값은 `{ outcome: "correct"|"wrong"|"none", points: number, correctCount: number, judgedCount: number, memberCorrect: Record<m, boolean> }`
  - `bonusDeltas({ before: Record<t,number>, outcomes: Record<t,outcome>, bonusDrops: number })`, 반환값은 `{ deltas: Record<t,number>, robbed: Record<t,number>, gainers: string[], defended: string[] }`
  - `waterTier(score: number, topScore: number): 1|2|3|4|5`
  - `rankTeams(scores): {t, score, rank}[]`(동점 같은 순위, 같은 점수는 t 이름순)
  - `formatDrops(n): string` → `"💧 1,234"`

- [ ] **Step 1: 실패하는 테스트 작성** (`P=100`, 팀 t1 멤버 m1·m2·m3, 모두 접속)
  - teamChoice:
    - 세 명 모두 정답 2 → `{outcome:"correct", points:100, correctCount:3, judgedCount:3}`
    - 한 명이 다른 답 → `{outcome:"wrong", points:0}`
  - teamText(accepted `"검은 뱀, black snake"`):
    - `"검은 뱀"`, `"검은뱀"`, `"검 은 뱀"` → correct
    - `"검은 뱀"` 둘과 `"black snake"` 하나 → wrong(서로 다른 인정 정답)
  - soloChoice:
    - 3명 중 2명 정답 → `{outcome:"correct", points:200, correctCount:2}`
    - 0명 정답 → `{outcome:"wrong", points:0}`
  - soloType: 3명 중 1명이 90% 이상 → `points:100`, `memberCorrect`는 `{m1:true, m2:false, m3:false}`
  - coop: 키 `{m1:[2], m2:[1]}`, 모두 맞음 → `points:100`. m3는 키가 없으니 제외, `judgedCount:2`
  - **`a present member who did not answer makes a team question wrong`:** m3 미제출 + 접속 중 → teamChoice wrong. m3가 마감 10초 전에 끊김(`online:false, lastChanged: now-10000`) → judgedCount 2, correct
  - 판정 대상 0명 → `{outcome:"none", points:0}`
  - bonusDeltas, 스펙 4.4 표: `before {t3:400, t1:100, t5:50, t2:0}`, `outcomes {t3:"wrong", t1:"correct", t5:"correct", t2:"wrong"}`, B=50 → `deltas {t3:-50, t1:50, t5:50, t2:0}`, `robbed {t3:50}`, `gainers ["t1","t5"]`, `defended []`
  - 교사 예시: 맞힌 팀 3개, B=1 → 1등 −1, 세 팀 각각 +1
  - 1등이 맞힘 → `defended ["t3"]`, t3 +B, `robbed {}`
  - 공동 1등 t3·t5, t3만 맞힘 → t3 +B, t5 −B(스펙 4.4-7)
  - 맞힌 팀 없음 → 모든 delta 0, `robbed {}`
  - 1등 outcome `"none"` + 다른 팀 맞힘 → 1등 빼앗김(스펙 4.4-8)
  - **`never takes more than the leader has`:** before `{t1:30, t2:0}`, t2 맞힘, B=50 → t1 −30, t2 +50, `robbed {t1:30}`
  - **`all teams at zero: nobody is robbed`:** 모두 0, 한 팀 맞힘 → `robbed {}`, 맞힌 팀 +B
  - **`points 0 bonus still pays B`**(이 테스트는 Task 5 buildReveal 테스트에 둔다)
  - waterTier: `(0,0)→1`, `(0,500)→1`, `(100,500)→2`, `(125,500)→3`, `(250,500)→4`, `(375,500)→5`, `(500,500)→5`
  - formatDrops: `formatDrops(1234) === "💧 1,234"`
- [ ] **Step 2:** `npx vitest run tests/scoring.test.js tests/judge.test.js`를 실행한다. Expected: FAIL.
- [ ] **Step 3:** 구현한다. 팀 타입의 correct 조건은 다음을 모두 만족할 때다.
  - 판정 대상이 1명 이상
  - 판정 대상 전원이 제출
  - 전원 `isCorrect`(coop은 `isCoopCorrect`)
  - teamText면 전원의 `normalizeAnswer(value)`가 같음
  - 1등은 `before`의 최댓값과 같은 팀 모두다. 빼앗는 양은 `min(B, before[t])`이고, 0이면 `robbed`에 넣지 않는다.
- [ ] **Step 4:** 같은 명령을 다시 실행한다. Expected: PASS.
- [ ] **Step 5:** 커밋 `feat: 물방울 점수 계산, 보너스, 물 단계`

### Task 5: DB 기록 함수 (시작, 문항 열기, 공개, 팀 상징, 종료)

**Files:**
- Modify: `js/logic/updates.js`, `tests/updates.test.js`, `rules/wp.rules.json`(키 이름 변경), `npm run rules`로 `database.rules.json` 재생성, `tests/rules/rules.test.js`

**Interfaces:**
- Consumes:
  - `gamePath`, `teacherPath`(Task 1)
  - `isChoiceType`, `parseAccepted`, `parseAcceptedLines`
  - `scoreTeam`, `bonusDeltas`, `rankTeams`(Task 4)
  - `SYMBOLS`(Task 6). Task 6 전에는 `js/art/symbols.js`에 `SYMBOLS` 배열만 먼저 만든다. id 순서: `eagle, crane, turtle, fish, wolf, bear, deer`
- Produces (DB 키 이름이 바뀜: `balances`→`scores`, `teamAvatar`→`teamSymbol`, `avatarClaims`→`symbolClaims`):
  - `buildStartGame({ code, uid, draft, now })`: `meta {name, teacherUid, status:"lobby", questionCount, createdAt}`, `scores` 모두 0, 키와 activeGame
  - `buildOpenQuestion({ code, uid, q, question, serverNow, present, rand })` → `{ updates, coopKey }`
    - `current = { q, text, type, choices (isChoiceType일 때만, 아니면 null), points, bonus, bonusDrops (bonus일 때만, 아니면 null), endsAt, phase:"open" }`
  - `answerText(question)`:
    - 객관식 `"① 보기"`
    - teamText 인정 정답 `" / "` 연결
    - soloType 첫 줄
    - coop 문장
  - `buildReveal({ code, q, question, teams, answers, presence, scores, now, deadline, alreadyRevealed, coopKey })` → `{ updates, results } | null`
    - `results[t] = { outcome, points, bonus, delta, score, correctCount, judgedCount, memberCorrect, key? }`. `bonus`는 0, +B, 또는 −뺏긴 양이다.
    - `reveal/{q} = { answerText, answer (객관식만), accepted (teamText 목록 / soloType 줄 목록, 그 밖은 null), bonus: question.bonus ? { robbed, gainers, defended } : null }`
    - `scores/{t}`는 새 점수다.
  - `buildClaimSymbol({ code, t, symbol, previous })` → `symbolClaims/{symbol}=t`, `teamSymbol/{t}=symbol`. previous가 다르면 이전 claim은 null
  - `buildStartPlaying({ code, teams, teamSymbol, claims, rand })`
  - `buildEnd({ code, uid, scores })` → `final/{t} = { rank, score }`

- [ ] **Step 1: 실패하는 테스트 작성**(기존 테스트를 새 모양으로 바꾼다)
  - 열린 문항(`current`)에 `answer`/`accepted`/`acceptedRaw` 글자가 없어야 한다(JSON 검사).
  - soloChoice의 current는 `choices`를 갖고, `bonus:true`인 문항은 `bonusDrops:50`을 갖는다.
  - buildReveal: 스펙 4.4 예시를 재현한다. P=100, B=50, scores `{t3:400, t1:0, t5:0}`, t1·t5 팀 정답, t3 오답이면 `scores/t3`=350, `scores/t1`=150, `scores/t5`=150, `reveal/q/bonus.robbed`=`{t3:50}`이다.
  - **`points 0 bonus still pays B`:** P=0, bonus, 맞힌 팀 delta는 +B다.
  - 이미 공개된 문항이면 null이다.
  - soloType reveal의 `accepted`는 줄 목록이다.
  - buildClaimSymbol과 buildStartPlaying은 기존 아바타 테스트와 같은 성질을 symbol로 확인한다. 무작위 배정, 이미 고른 것 제외.
- [ ] **Step 2:** `npx vitest run tests/updates.test.js`를 실행한다. Expected: FAIL.
- [ ] **Step 3:** 구현한다. `rules/wp.rules.json`도 고친다.
  - `balances` → `scores`
  - `teamAvatar/$t` → `teamSymbol/$t`. 쓰기 조건: 대기방, 팀장 본인 팀. `.validate`는 `newData.isString()`. `newData.parent().parent().child('symbolClaims/' + newData.val()).val() === $t`
  - `avatarClaims/$key` → `symbolClaims/$symbol`. 조건은 기존과 같다.
  - `final` 읽기 규칙은 그대로다.
  - rules 테스트의 미리 넣는 데이터와 아바타 테스트도 symbol로 바꾼다.
- [ ] **Step 4:** `npm run rules && npx vitest run`을 실행한다. Expected: `updates`와 `rulesFile`은 PASS. UI 파일은 아직 옛 함수를 import하지만 node 테스트에는 들어가지 않는다. 가능하면 `npm run test:rules`도 실행한다. Expected: PASS.
- [ ] **Step 5:** 커밋 `feat: 물방울 공개 기록, 보너스 결과, 팀 상징 기록`

### Task 6: 그림 (팀 상징 7종 + 물 그릇, 검은 뱀, 배경 풍경)

**Files:**
- Create: `js/art/symbols.js`(Task 5에서 만든 `SYMBOLS`에 그림을 더함), `js/art/scenery.js`, `tests/symbols.test.js`, `symbols-preview.html`
- Delete: `js/avatars/avatars.js`, `tests/avatars.test.js`, `avatars-preview.html`

**Interfaces:**
- Produces:
  - `SYMBOLS: {id, label, phrase}[]`
    - eagle 독수리 · 날개 달린 이들
    - crane 학 · 날개 달린 이들
    - turtle 거북 · 기는 이들
    - fish 물고기 · 강과 호수
    - wolf 늑대 · 네 발로 걷는 이들
    - bear 곰 · 네 발로 걷는 이들
    - deer 사슴 · 네 발로 걷는 이들
  - `symbolLabel(id): string`
  - `renderSymbol({ symbol, tier = 1, size = 160 }): string`: 상징 + 아래 물 그릇. 물 높이와 맑기는 tier 1(빈 그릇)~5(가득·맑음). `data-symbol`, `data-tier`, `width=size`. 모르는 id는 eagle로 그린다.
  - `renderSnake({ size = 240 }): string`: `data-art="snake"`. 윤나는 검은 송유관 같은 뱀, 무섭지만 잔인하지 않게.
  - `renderScenery(): string`: 손잡은 사람 실루엣이 있는 언덕, 둥근 달(지구 무늬), 별. 화면 배경 하단·상단 장식용 SVG

- [ ] **Step 1: 실패하는 테스트 작성**
  - 7개 id 순서와 label을 확인한다.
  - 모든 symbol × tier 1~5가 `<svg`로 시작하고 `data-symbol`/`data-tier`를 갖는다.
  - 모르는 id는 eagle로 그린다.
  - `size` 반영을 확인한다.
  - `renderSnake()`에 `data-art="snake"`가 있다.
  - 금지 그림이 들어가지 않도록 세 함수 출력 어디에도 `headdress|tipi|teepee|tomahawk|totem`이 없다(id/class 이름 검사).
  - SVG 안 `id=`는 렌더마다 고유하다. 한 화면에 여러 개를 그려도 gradient가 섞이지 않게 하기 위해서다. 같은 인자로 두 번 그려서 id 집합이 겹치지 않는지 확인한다.
- [ ] **Step 2:** `npx vitest run tests/symbols.test.js`를 실행한다. Expected: FAIL.
- [ ] **Step 3:** 구현한다. 색은 스펙 8.1을 따른다.
  - 밤 남색 `#0e2340`, 청록 `#2aa3a8`/`#7fd3cf`, 주홍 `#e0533a`, 보라 `#6b4fa0`, 깃털 흰색 `#f4f1ea`
  - 수채화 느낌은 SVG `feTurbulence` + `feDisplacementMap` 필터나 여러 겹의 반투명 path로 낸다.
  - `symbols-preview.html`은 7×5 격자와 뱀, 풍경을 한 화면에 보여 준다(교사·리뷰어 확인용).
- [ ] **Step 4:** 테스트가 PASS하는지 확인한다. Playwright로 `symbols-preview.html`을 찍어(`http-server` + `/opt/pw-browsers/chromium`) 직접 보고, 스펙 8.2 금지 목록에 걸리는 모양이 없는지 확인한다.
- [ ] **Step 5:** 커밋 `feat: 팀 상징 7종·물 그릇·검은 뱀·배경 풍경 그림`

### Task 7: 화면 테마 (색, 글꼴, 배경, 제목)

**Files:**
- Modify: `css/common.css`, `css/tv.css`, `css/student.css`, `css/admin.css`, `admin.html`, `teacher.html`, `index.html`(제목 `Water Protectors 퀴즈 대작전 — …`)

- [ ] **Step 1:** `common.css` `:root` 토큰을 스펙 8.1 색으로 바꾼다.
  - 이름: `--night`, `--night-2`, `--teal`, `--teal-light`, `--sunset`(주홍), `--violet`, `--feather`, `--drop`(물방울 파랑)
  - `--money`/`--tax`류는 없앤다.
  - 글꼴: Google Fonts에서 손글씨 제목용 1개(예: `Gaegu` 700 또는 `East Sea Dokdo`, 영어 제목은 `Caveat Brush`)와 본문 `Noto Sans KR`
  - `.stakes`/`.stake`는 💧 한 가지 + 보너스(★, 보라)로 바꾼다.
- [ ] **Step 2:** 배경을 만든다. 밤하늘 그라데이션, 물결 층(CSS 여러 겹 radial/linear 그라데이션 또는 `renderScenery()`를 `body`에 `position:fixed` 장식으로 넣기), 꽃무늬 구슬 장식 느낌의 구분선(`.beadline`).
  - TV는 뒷자리 가독성을 지킨다. 본문 대비 4.5:1 이상, 문항 글씨 크기는 지금 값 이상이다.
- [ ] **Step 3:** Playwright로 세 페이지를 1280×720(TV), 800×1280(태블릿), 390×844(좁은 폭)으로 찍는다. 확인할 것:
  - 가로 스크롤이 없다.
  - 글씨가 배경에 묻히지 않는다.
  - 화면이 표지 분위기(남색·청록·달·실루엣)다.
- [ ] **Step 4:** `npx vitest run`을 실행한다. Expected: PASS.
- [ ] **Step 5:** 커밋 `feat: 책 표지 느낌의 화면 테마`

### Task 8: 준비 페이지 (5종류 입력, 물방울, 보너스)

**Files:**
- Modify: `js/admin/main.js`, `css/admin.css`

**Interfaces:**
- Consumes: Task 2의 모델 함수, `TYPE_LABEL`, `QUESTION_TYPES`, `blankQuestion(type)`, `parseAcceptedLines`, `splitSentence`

- [ ] **Step 1:** 시작 금액 칸을 없앤다. 헤더 제목은 `💧 Water Protectors 퀴즈 대작전 <small>게임 준비</small>`이고, 교사 화면 이동 버튼은 유지한다.
- [ ] **Step 2: 문항 카드**
  - 유형 선택 5개(`TYPE_LABEL`)를 둔다. 유형을 바꾸면 `seconds`가 그 유형의 기본값과 같았던 경우에만 새 기본값으로 바꾼다.
  - teamChoice/soloChoice: 보기 2~5개 + 정답 라디오(지금 UI 재사용)
  - teamText: 인정 정답 한 줄 입력(쉼표 구분 안내)
  - soloType: 인정 정답 `<textarea>`("한 줄에 정답 하나" 안내, 줄 수 표시)
  - coop: 문장 + 단어 수 + 4명 미리보기(지금 UI 재사용)
  - 공통: `💧 물방울` 숫자, 제한 시간, `★ 보너스` 체크박스. 켜면 `🐍 1등에게서 가져올 물방울` 숫자 칸이 나온다.
- [ ] **Step 3:** 문항 세트 저장·불러오기, 게임 저장, 검증 오류 표시가 새 필드로 동작하는지 확인한다. 저장되는 문항에 `reward`/`tax`가 없어야 한다.
- [ ] **Step 4:** Playwright 확인. 에뮬레이터(`npm run emu`, `?emu=1`)로 준비 페이지를 연다.
  - 5종류 문항을 하나씩 + 보너스 1개 만들어 저장한다.
  - 다시 열어 값이 그대로인지 확인하고 스크린샷을 남긴다.
  - Java가 없으면 실제 Firebase에 쓰지 말고, 이 단계를 "에뮬레이터 없음"으로 기록한 뒤 Task 12에서 교사 리허설로 넘긴다.
- [ ] **Step 5:** 커밋 `feat: 준비 페이지 문항 5종류·물방울·보너스 입력`

### Task 9: 학생 화면

**Files:**
- Modify: `js/student/main.js`, `js/student/play.js`, `css/student.css`, `js/ui/dom.js`(`stakesHtml`)

**Interfaces:**
- Consumes:
  - `renderSymbol`, `SYMBOLS`, `symbolLabel`(Task 6)
  - `buildClaimSymbol`(Task 5)
  - `formatDrops`, `waterTier`(Task 4)
  - DB `teamSymbol`, `symbolClaims`, `scores/{t}`, `results/{q}/{t}`(Task 5 모양)
- Produces: `stakesHtml(cur)`
  - 기본: `💧 맞히면 {points}방울`
  - 개인 타입: `💧 맞힌 사람마다 {points}방울`
  - 보너스: 추가로 `★ 보너스 · 🐍 1등의 물 {bonusDrops}방울을 가져와요`

- [ ] **Step 1: 대기방**
  - 팀장은 7개 상징 중 하나를 고른다(다른 팀이 고른 것은 잠금). `buildClaimSymbol`을 쓴다.
  - 다른 팀원에게는 "팀장이 상징을 고르고 있어요"나 고른 상징을 보여 준다.
- [ ] **Step 2: 상단 바**
  - 우리 팀 상징 + `formatDrops(score)`를 보여 준다.
  - tier는 학생이 다른 팀 점수를 못 읽으므로 표시하지 않는다. `renderSymbol`에 tier 3을 고정으로 준다.
- [ ] **Step 3: 문항 화면**
  - teamChoice/soloChoice: 보기 버튼. 팀 타입이면 화면에 `👥 팀원 모두 같은 답을 내야 해요`를 표시한다.
  - teamText: 한 줄 입력(Enter 제출, 조합 중 Enter 무시: 지금 코드 유지)
  - soloType: `<textarea rows=3>`. Enter는 줄바꿈이고 제출은 버튼으로만 한다. `onkeydown`에서 값을 돌려주지 않는다.
  - coop: 지금 UI를 유지한다.
- [ ] **Step 4: 결과 화면**(스펙 4.5, `results/{q}/{t}` 사용, 학생 기기에서 다시 채점하지 않음. `memberCorrect` 사용)
  - `delta > 0`: `💧 +{delta} 모았어요!`
  - 0이면: `이번엔 물방울을 못 모았어요` + 팀원 답 표
  - 개인 타입은 얻었어도 팀원별 ✅/❌ 표
  - `bonus < 0`: `🐍 검은 뱀이 우리 물을 {−bonus}방울 마셨어요`
  - 1등이 지켜 냈으면 `🛡 우리 팀이 물을 지켜 냈어요!`(`reveal.bonus.defended`에 우리 팀이 있을 때)
- [ ] **Step 5: 최종 화면**: 우리 팀 상징, `N팀 중 R위`, `formatDrops(score)`, `WE STAND!`
- [ ] **Step 6: Playwright 확인**(에뮬레이터)
  - 학생 탭 2개로 입장해 5종류 문항을 하나씩 받는다.
  - soloType 입력칸에서 `We are still here`를 입력한 뒤 Backspace, ←←, Backspace, Enter를 누른다. 값이 지워지고 이동하며, Enter가 줄바꿈만 하고 제출하지 않는지 확인한다(Review Focus 5).
- [ ] **Step 7:** 커밋 `feat: 학생 화면 문항 5종류·물방울 결과·팀 상징`

### Task 10: 교사 화면(TV)

**Files:**
- Modify: `js/teacher/main.js`, `js/teacher/lobby.js`, `js/teacher/play.js`, `js/teacher/end.js`, `css/tv.css`

**Interfaces:**
- Consumes:
  - `buildReveal({…, scores})`, `buildStartPlaying`, `buildEnd`(Task 5)
  - `renderSymbol`, `renderSnake`, `renderScenery`(Task 6)
  - `waterTier`, `rankTeams`, `formatDrops`(Task 4)
  - `stakesHtml`(Task 9)
  - `sound.drum/drops/snake/shield/fanfare`(Task 11. 먼저 끝나 있지 않으면 이 Task에서 이름만 맞춰 부르고 Task 11에서 구현한다)

- [ ] **Step 1: 로그인·게임 목록·대기방**
  - 제목 `Water Protectors 퀴즈 대작전`(손글씨 글꼴), 대기방 팀 카드에 상징을 표시한다.
  - 아래에 `renderScenery()`를 깐다. 게임 목록 빈 안내 문구의 `admin.html` 언급은 그대로 둔다.
- [ ] **Step 2: 문항 화면**: `stakesHtml(cur)`를 쓴다. 팀 타입이면 `👥 팀원 모두 같은 답!`, 개인 타입이면 `🙋 각자 풀어요` 배지를 붙인다.
- [ ] **Step 3: 순위 패널**
  - 상징 + `waterTier(score, top)` 물 그릇 + `formatDrops`를 보여 준다. 제출 현황과 연결 끊김 표시는 유지한다.
  - 숫자 카운트 애니메이션은 지금 `shownBalance`를 `shownScore`로 바꿔 유지한다.
- [ ] **Step 4: 공개 화면**
  - 정답 크게, 팀 카드 `+{delta} 💧`(0이면 `+0`). 개인 타입은 `{correctCount}/{judgedCount}명 정답`을 함께 보여 준다.
  - `reveal.bonus.robbed`가 비어 있지 않으면 검은 뱀 연출을 넣는다(약 3초).
    - 뱀이 물결에서 기어 나와 1등 팀 카드의 물 그릇을 마신다.
    - 물방울이 gainers 카드로 날아간다.
    - 문구 `🐍 검은 뱀이 1등 [팀명·팀명]의 물을 마셨다! −B`와 `팀명 +B · …`
    - `sound.snake()`
  - `defended`가 있으면 `🛡 {팀명}이(가) 물을 지켜 냈다!`와 `sound.shield()`
  - 연출은 문항당 한 번만 나온다(지금 `animatedQ` 방식).
- [ ] **Step 5: 카운트다운**: 마지막 5초 `sound.tick()` → `sound.drum()`
- [ ] **Step 6: 최종 화면**: 1~3위 시상(상징 + 물방울), `WE ARE WATER PROTECTORS — WE STAND!`, `sound.fanfare()`
- [ ] **Step 7: Playwright 확인**(에뮬레이터)
  - 교사 탭 1개 + 학생 탭 3개(2팀)로 보너스 문항을 하나 진행한다.
  - 1등이 오답이고 다른 팀이 정답인 경우 뱀 연출과 문구, 점수(스펙 4.4 규칙)를 스크린샷으로 확인한다.
  - TV에 정답이 공개 전에 보이지 않는지 확인한다.
- [ ] **Step 8:** 커밋 `feat: TV 화면 물방울 순위·검은 뱀 보너스 연출·WE STAND 시상`

### Task 11: 효과음 (북, 물방울, 뱀, 지켜 냄, 시상)

**Files:**
- Modify: `js/sound.js`, `tests/sound.test.js`

**Interfaces:**
- Produces: `sound = { unlock, setMuted, isMuted, drum(), drops(), snake(), shield(), fanfare() }`(`coins`/`tax`/`bankrupt`/`tick` 삭제)
  - 음소거 키 `wp_muted`(Task 1)

- [ ] **Step 1:** 테스트를 바꾼다. Web Audio가 없을 때 새 다섯 함수가 예외 없이 아무것도 안 하는지, 음소거 토글이 동작하는지 확인한다.
- [ ] **Step 2:** `npx vitest run tests/sound.test.js`를 실행한다. Expected: FAIL.
- [ ] **Step 3:** 합성한다(지금의 `tone`/`noise`/`chord` 재사용).
  - drum: 낮은 사인 80→50Hz 0.25초 + 짧은 노이즈
  - drops: 높은 사인이 짧게 위로 미끄러지는 물방울 3~5개 + 노이즈 필터 물소리
  - snake: 대역 노이즈 쉬익 1초 + 낮게 내려가는 꿀꺽 2번
  - shield: 북 두 번 + 밝은 화음
  - fanfare: 북 연타 8번 + 상승 화음
- [ ] **Step 4:** 테스트가 PASS하는지 확인한다.
- [ ] **Step 5:** 커밋 `feat: 북소리·물방울·검은 뱀 효과음`

### Task 12: 안내서, 세금 게임 규칙 파일, 전체 리허설

**Files:**
- Modify: `docs/설정안내.md`(새 앱 기준으로 다시 씀), `/home/user/tax_and_the_city/database.rules.json`, `/home/user/tax_and_the_city/docs/설정안내.md`

- [ ] **Step 1: 새 앱 안내서**
  - 주소 `https://pennrich.github.io/water_protectors/` + admin/teacher
  - GitHub Pages 켜기(Settings → Pages → main / root)
  - **합친 규칙 붙여 넣기**와 경고문: "규칙은 반드시 최신 합친 파일을 붙여 넣으세요. 예전 파일을 붙여 넣으면 다른 게임이 멈춥니다"
  - Firebase 프로젝트 생성 같은 처음 설정 단계는 "이미 되어 있음"으로 줄인다.
  - 수업 당일 순서에 "노트북을 TV에 연결한 뒤에는 준비 페이지를 열지 마세요"를 넣는다.
  - 문항 5종류와 보너스 설명 표를 넣는다.
- [ ] **Step 2: 세금 게임 저장소**
  - `database.rules.json`을 새 앱의 생성물과 같은 내용으로 바꾸고, 안내서에 같은 경고문 한 줄을 넣는다.
  - 세금 저장소에서 `npx vitest run`과 가능하면 `npm run test:rules`를 실행한다. Expected: 전부 PASS(세금 경로 규칙은 바뀌지 않음).
  - 세금 저장소 작업 브랜치(`main-m0sskv`)에 커밋 `chore: Water Protectors와 합친 보안 규칙`. **main 합치기는 교사에게 물어본 뒤에 한다.**
- [ ] **Step 3: 전체 리허설**(에뮬레이터, Playwright)
  - 교사 1 + 학생 4(2팀)로 다음을 끝까지 진행한다: 게임 준비 → 시작 → 5종류 문항 + 보너스 2개(1등 빼앗김 1번, 1등 지켜 냄 1번) → 종료
  - 각 공개 뒤 TV·학생 점수가 스펙 4.4 규칙으로 계산한 값과 같은지 표로 확인한다.
  - 세금 게임을 같은 브라우저에서 열어 음소거·자리 복귀가 섞이지 않는지 확인한다.
- [ ] **Step 4:** 새 앱 `npx vitest run` 전부 PASS를 확인하고 `git push origin main`한다. 교사에게 할 일을 알린다.
  - Pages 켜기
  - 합친 규칙 붙여 넣기
  - 실제 태블릿·TV 리허설
- [ ] **Step 5:** 커밋 `docs: Water Protectors 설정 안내`
