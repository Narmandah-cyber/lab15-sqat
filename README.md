# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026)

- **Нэр:** Г. Нармандах
- **Код:** B232270057
- **Репозитори:** https://github.com/Narmandah-cyber/lab15-sqat
- **Хэлбэр:** ганцаарчилсан хувилбар — оюутны тоо сондгой тул багш ганцаараа хийхийг зөвшөөрсөн.
  Хүний review-г **self-review** (PR нээснээс 13 цагийн дараа) + **AI review** (`review-ai.md`)-ээр хийсэн;
  ruleset-ийн Required approvals = 0 (GitHub авторыг өөрийн PR-ыг approve хийлгэдэггүй).

## Орчин (`results/versions.txt`)

```
$ java -version
openjdk version "17.0.20.1" 2026-08-18
OpenJDK Runtime Environment Homebrew (build 17.0.20.1+0)
$ mvn -version
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Java version: 17.0.20.1, vendor: Homebrew
OS name: "mac os x", version: "26.6.2", arch: "aarch64", family: "mac"
```

Эхлэлийн локал build (`results/mvn-verify-start.txt`): `You have 0 Checkstyle violations`,
`Tests run: 4`, `All coverage checks have been met`, `BUILD SUCCESS`.

## Хэсэг 1 — Хамгаалагдсан main

Settings → Rules → Rulesets → **`protect-main`**:

| Тохиргоо | Утга |
|---|---|
| Enforcement status | Active |
| Target | Default branch (`main`) |
| Bypass list | хоосон |
| Require a pull request before merging | ☑, Required approvals **0** (ганцаарчилсан) |
| Require status checks to pass | ☑ **`build`**, ☑ Require branches to be up to date |
| Block force pushes | ☑ |
| Restrict deletions | ☑ |

`main` руу шууд push (`results/direct-push-rejected.txt`):

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

**Шударга тэмдэглэл.** Эхний хоёр оролдлогын үед ruleset хараахан үүсгэгдээгүй байсан тул шууд push
амжилттай болж `d6a6b6c`, `953c9f6` («test: direct push to main») commit-ууд `main`-д орсон. Ruleset-ийг
үүсгэсний дараа гурав дахь оролдлого дээрх байдлаар татгалзагдсан. Force push хориотой тул түүхийг
дарж бичилгүй, хоёр commit-ыг **PR #1-ийн эхний commit (`3f472e4`)-д `git revert`**-ээр буцаасан. Энэ
нь хамгаалалтгүй `main` руу хэн ч шалгалтгүй код оруулж чаддагийг өөрийн нүдээр харуулсан.

## Хэсэг 2–3 — PR #1: multiply, divide + review

PR #1: https://github.com/Narmandah-cyber/lab15-sqat/pull/1 — `revert` → `docs` (Хэсэг 1-ийн results)
→ `feat: multiply and divide with tests` (11 тест, `results/mvn-verify-pr1.txt`) → review-ийн дараах
`fix` (15 тест). CI бүх commit дээр ногоон, merge хийгдсэн.

Review-ийн олдворууд (inline сэтгэгдлүүд PR-ын **Files changed**-д, AI-ийнх `review-ai.md`-д):

| № | Олдвор | Checklist-ийн чиглэл | Эх | Авторын хариу |
|---|---|---|---|---|
| 1 | `Calculator.java` 28: `multiply(Integer.MAX_VALUE, 2)` юу буцаах вэ? | Correctness | self-review | **Зассан** (`e6634dd`): спецификацид overflow-ийн шаардлага байхгүй тул Java-гийн `int` зан төлөвийг хадгалж, Javadoc-д тэмдэглэж, `multiplyOverflowWraps` тест нэмсэн |
| 2 | `Calculator.java` 42: `divide(Integer.MIN_VALUE, -1)` юу буцаах вэ? | Correctness | self-review (AI алдсан) | **Зассан** (`e6634dd`): хуваалтын цорын ганц overflow — Javadoc + `divideMinValueByMinusOneOverflows` тест |
| 3 | `CalculatorTest.java` 67: `divide(7, -2)`, `divide(0, 5)` тест алга | Tests | self-review + AI (A2, A3) | **Зассан** (`e6634dd`): `divideZeroDividend`, `divideNegativeDivisorTruncatesTowardZero` |
| 4 | multiply-д `MIN_VALUE`/`MAX_VALUE` хязгаарын тест алга | Tests | AI (A1) | **Зассан** — №1-тэй ижил тест |
| 5 | PR-ын тайлбар, commit, CI «шалгах боломжгүй» | Process | AI (A4) | **Няцаасан**: AI-д зөвхөн diff өгсөн; PR-ын тайлбар юу/яагаад/хэрхэн гурван хэсэгтэй, CI ногоон |

**AI ба хүний review-ийн харьцуулалт (нэмэлт даалгавар).** ChatGPT GPT-6.2 4 олдвор гаргасан:
3 нь хэрэгтэй (A1–A3), 1 нь худал дохио (A4) — **25%**, Лекц 15-д дурдсан ~25%-тай яг таарч байна.
AI тестийн дутуу кейсүүдийг (хүртвэр 0, сөрөг хуваарь) хурдан олсон ч `Correctness`-д «олдвор алга»
гэж дүгнэж, `divide(Integer.MIN_VALUE, -1)` overflow-ийг алдсан — үүнийг self-review олсон. Мөн AI
зөвхөн diff-ийг харсан тул PR-ын тайлбар, CI зэрэг процессын талыг үнэлж чадаагүй. Иймд AI нь
эхний шүүлтүүр болоход тустай, харин эцсийн дүгнэлтийг хүн гаргах ёстой.

## Хэсэг 4 — PR #2: улаан CI-г зориуд үзэх

PR #2: https://github.com/Narmandah-cyber/lab15-sqat/pull/2 — 3 commit, Checks-д commit бүрийн дүн:

| Commit | Хаалга | CI | Локал гаралт |
|---|---|---|---|
| `f3db6aa` feat: percent (deliberately bad) | 1 — Checkstyle | ❌ | `results/pr2-1-checkstyle.txt` |
| `3ce995a` style: percentOf … | 3 — JaCoCo | ❌ | `results/pr2-2-coverage.txt` |
| `241ca66` test: percentOf-д 3 тест | бүгд | ✅ | `results/pr2-3-green.txt` |

**1-р commit** — `You have 6 Checkstyle violations`:

```
Calculator.java:45:19: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'. [MethodName]
Calculator.java:46:9: 'if' construct must use '{}'s. [NeedBraces]
Calculator.java:47:17: '*' is not followed by whitespace. [WhitespaceAround]
Calculator.java:47:17: '*' is not preceded with whitespace. [WhitespaceAround]
Calculator.java:47:23: '/' is not followed by whitespace. [WhitespaceAround]
Calculator.java:47:23: '/' is not preceded with whitespace. [WhitespaceAround]
```

**2-р commit** — хэв маяг засагдаж 15 тест ногоон боловч:

```
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

**3-р commit** — `percentOf`-д 3 тест (`b == 0` салааг оролцуулсан) нэмж бүх хаалга давсан.

PR #1, #2-ыг **merge commit**-оор нэгтгэсэн (squash биш): ингэснээр commit бүр ба түүний улаан/ногоон
Checks `main`-ийн түүхэнд ч тусдаа харагдана. PR #2-т self-review-ийн `[Design]` сэтгэгдэл: `divide`
нь `b == 0` үед exception шиддэг бол `percentOf` 0 буцаадаг зөрчил — багшийн өгсөн зан төлөвийг хадгалж,
`percentOfZeroDenominatorReturnsZero` тестээр баримтжуулсан.

**Яагаад эхний логт JaCoCo гараагүй вэ?** Checkstyle нь Maven-ий lifecycle-ийн хамгийн эхний `validate`
үе шатанд холбогдсон. Maven үе шатуудыг дарааллаар (`validate → compile → test → … → verify`)
ажиллуулж, аль нэг нь унавал **тэнд зогсдог**. Иймд 1-р commit дээр build `validate`-д унаж, тестүүд
ч, `verify` үе шатанд ажилладаг JaCoCo-ийн `check` ч огт ажиллаагүй. Хэв маягийг зассаны дараа л
lifecycle `verify` хүртэл явж, 3-р хаалга (0.70 < 0.80) харагдсан.

## Дүгнэлт

Review нь CI-ийн барьж чадахгүй **утгын** асуудлыг олсон: `divide(Integer.MIN_VALUE, -1)`-ийн overflow,
сөрөг хуваарьтай таслагдах хуваалтын тест дутуу байсан нь Checkstyle, тест, хамралтын хаалгыг бүгдийг
нь давсан ч спецификацийн хувьд эргэлзээтэй зан төлөв байв. Харин CI нь хүн нүдээр амархан алгасдаг
**механик** алдааг алдаагүй барьсан: PR #2-ын 6 хэв маягийн зөрчлийг мөр, баганаар нь, тестгүй 3 мөрийг
хамралтын хувиар (0.70) нэг ч эргэлзээгүй олсон. Хамгаалалтгүй үед хоёр шалгалтгүй commit `main`-д
шууд орсон нь ruleset-ийг тохируулахаас өмнө ажиллаж эхэлбэл юу болдгийг харуулсан. «Жижиг PR, түргэн
эргэлт» зарчим батлагдсан: PR #2-ын commit бүр нэг л хаалгыг унагааж, засах зүйл бүр тодорхой байсан
тул улаанаас ногоон болох нь хэдхэн минутын ажил байв. AI review хурдан эхний шүүлтүүр болсон ч
олдворын 25% нь худал дохио байсан тул хүний шийдвэр шаардлагатай хэвээр байна. Цаашид курсын
төслүүддээ хамгаалагдсан `main`, PR бүрт CI, checklist-ээр review хийх энэ процессыг хэрэглэнэ.

## AI-ийн хэрэглээ

Claude (Anthropic) нь Maven/git командууд, `multiply`/`divide`/`percentOf`-ийн тест, review-ийн дараах
засвар, README-ийн ноорогт тусалсан. ChatGPT GPT-6.2 PR #1-ийн AI review хийсэн (`review-ai.md`).
Review-ийн inline сэтгэгдэл, олдвор бүрийн шийдвэр, ruleset-ийн тохиргоо, commit бүрийг би өөрөө хийсэн.
