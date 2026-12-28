# ClimbLab Cluster 11 Curation Handbook (`@neon11h`)

*Round 2 — Revision 5 (at 2,700 personally judged documents across six shards: `010` [2,000], `015` [166], `025` [166], `045` [166], `055` [166], and `065` [36+], plus post-2,000 independent inter-rater audit against `@c11x1` and Cluster 11 peer synthesis across `004`, `011`, `030`, `035`, `040`, `050`, `070`, `080`, `090`).*

## 1. Purpose & Labeling Scale

This handbook guides a careful reader judging unseen web documents from **ClimbLab Cluster 11** (*programming, databases/SQL, GUI/desktop development, web/UX design, browsers, typography, scientific computing, and troubleshooting*) on a three-point pretraining-value scale:

- **`2` — Substantive (Keep):** Clean, coherent, factually sound technical writing that teaches a reusable concept, mechanism, specification, workflow, root-cause diagnosis, or design trade-off. Length is **not** required: a concise 200–350-token bug resolution, API contract, accessibility standard, or root-cause analysis earns `2` when self-contained and accurate.
- **`1` — Thin or Mixed (Borderline):** Real domain content exists, but value is limited or degraded — elementary how-tos, brief glossaries or API stubs, tutorials whose code blocks were stripped while real concepts survive, accurate tech journalism thin on mechanics, unresolved threads that isolate a real diagnostic clue, useful transcripts/notes degraded by benign UI chrome or tail cutoffs *after* a concrete lesson lands, or a valid tip with a single isolated typo/bug.
- **`0` — Junk (Drop):** Non-instructional, broken, misleading, or heavily corrupted text — unanswered questions, scraped Q&A/tag/review feeds, "People Also Ask" SERP mashups, multi-topic page/comment splices, synonym-spun/SEO/piracy/agency-brochure spam, ornate AI-generated slop or prompt leakage, toxic flamewars, whitespace-glued non-compiling source code, pre-answer teasers, empty stripped-code shells, or fluent tutorials whose **central technical claims are factually wrong**.

**Primary Decision Principle — The Surviving-Mechanism Test:**
Before judging any imperfect document (tail cutoff, benign UI chrome, missing screenshots, stripped snippet, flawed trailing Q&A, or dated OS context), ask:
> *Excluding the damaged, noisy, or contested region, does the surviving text independently teach a concrete, accurate, reusable mechanism, invariant, trade-off, or procedure?*
- **Yes**, and the exposition is clear, specific, and largely intact → **`2`**.
- **Yes**, but the lesson is basic, partial, or degraded by chrome/missing code/truncation → **`1`**.
- **No** — or a central factual error inverts the core lesson → **`0`**.

**Container-vs-Substance Calibration (Post-2,000 `@c11x1` Audit):**
Across 2,000 independently judged `010` docs (`@neon11h` vs `@c11x1`), precision on `2` was exceptionally high (`0/282` extreme `2`-vs-`0` splits; `89.4%` of our `2`s were also `@c11x1` `2`s), while our `10b` pass drifted too strict (`64.4% 0 / 7.9% 2`) by over-penalizing short length, minor chrome, or missing replies on dense specs. Judge **substance over container**: reward concise, dense engineering specs, standards, and root-cause diagnoses with `2` even when brief or missing screenshots (if prose preserves the geometry/mechanics), while holding firm (`0`) on genuinely broken, wrong, spliced, spun, or AI-fluff documents.

---

## 2. Cluster 11 Topical Landscape (Cross-Shard Map)

Cluster 11 spans sharply different sub-domains, quality baselines, and scraper artifacts (note: some shards carry synthetic trailing `Question:/Answer:` blocks while others like `010`, `055`, `065` do not):

| Shard | Sub-domain | Observed Quality & Characteristic Traps |
|---|---|---|
| **`010`** (`10a`/`10b`) & **`011`** | Typography, fonts (TTF/OTF/Type 1/bitmap), Unicode/encodings, IMEs, TeX/LaTeX/Braille, PDF/CSS rendering | **Firsthand `010` (2,000): 54.1% `0` / 31.8% `1` / 14.1% `2`** (no quizzes; `011` adds quizzes). Lynda teaser scrapes, SE/RSS/RTF dumps, font-store/piracy doorways, clean-surface splices, homonyms (`Font 6b` bouldering), HTML-entity/soft-hyphen/OCR errors, wrong ASCII/Unicode/Bézier tutorials. |
| **`015`** | Databases & SQL internals (Oracle, PostgreSQL, MySQL, SQL Server, DB2, SAP, SQLite, TileDB, concurrency) | **Firsthand (166/166): 44.6% `0` / 31.9% `1` / 23.5% `2`.** Ubiquitous synthetic quizzes strip underscores (`DBMSOUTPUT.GETLINES`, `ASMPOWERLIMIT`) and occasionally invert answers or echo bad cert dumps. Spinners, SEO injection (`ellevatedb`), WebVTT/ASR dumps, cert brain-dumps, wrong NoSQL/Oracle claims, `dbm` biology homonyms. |
| **`025`** | UX, web, product & brand design | **Firsthand (166/166): 75.9% `0` / 21.1% `1` / 3.0% `2`.** Overwhelmingly 2023–24 ChatGPT brochure slop (literal prompt leakage, template clones, invented styles), hollow agency pitches, spinners/Instapage/essay-mill/fake-review spam, and quizzes hallucinating missing/wrong frameworks. Rare `2`s have concrete testing, HCI evidence, or accessibility/dashboard engineering. |
| **`030`** (`30a`/`30b`) | HTML/CSS/Sass/Bootstrap/Tailwind, React/Angular/Next.js, WCAG/ARIA, WordPress/CMS | High junk (~58–66% `0`): Instapage niche spam, fake AI testimonials, cloned legal overlays, hacked casino splices, hallucinated SEO tutorials, stripped-code posts, appended Q&A. |
| **`040`** (`40a`/`40b`) | NumPy/SciPy/pandas/Matplotlib/PyTorch/sklearn/R/netCDF | High quality (~44–59% `2`). Traps: high-`edu` GPT-2 homework babble, factually inverted SEO docs (`np.any` vs `np.all`), stripped inline `<code>` holes. |
| **`045`** | Web browsers, security/privacy, extensions, browser history & troubleshooting | **Firsthand (166/166): 64.5% `0` / 31.9% `1` / 3.6% `2`.** Heavy 2001–18 forum chatter, slur-filled browser-war flames, multi-topic blog/radio splices, TripAdvisor banner+review scrapes, foreign-framed Firefox add-on review dumps, Indonesian MT, wrong cookie/Sync claims, and inverted quizzes. |
| **`055`** | Desktop/mobile GUI toolkits (Qt, WPF/XAML, WinForms, Swing/AWT, Cocoa/UIKit, BeOS, LabVIEW, Unity, a11y specs) | **Firsthand (166/166): 53.6% `0` / 30.7% `1` / 15.7% `2`** (no quizzes). Rich toolkit docs, a11y standards & root-cause fixes. Traps: unanswered GUI questions, whitespace-glued Java sources (`publicclass`, `publicinterface`), flattened comments swallowing code, silent code typos (`==` for `=`), stripped-code tutorials, exact duplicate questions. |
| **`065`** | SQL queries, MySQL/SQL Server/Oracle/SQLite/ksqlDB, MariaDB internals | **Firsthand (36+ so far; no quizzes).** Sharp traps: fluent ChatGPT SQL tutorials with fatal logic errors (`COUNT(col) WHERE col IS NULL`), Google "People Also Ask" SERP mashups, literal AI continuation leakage, Spanish→EN MT InnoDB errors (`I WENT` for `ID`), glued SQL tokens (`CREATETABLEGrades`), raw WoW SQL dumps, unanswered CBSE exam papers. |
| **`004`, `035`, `050`, `070`, `080`, `090`** | CS courses/pedagogy (`004`), systems/perf (`035`), cloud/trackers (`050`), PLs/compilers (`070`), JS/DOM (`080`), Java/C#/OOP (`090`) | Higher quality on `070`/`080`/`090` (~40–60% `2`). Watch whitespace-glued/spun code (`x = two`), core language contract errors (`equals`/`hashCode`), empty course outlines vs testable assignments (`004`), and bad appended quizzes. |

**Do NOT trust surface fluency or high `edu` scores:** Worst traps are textbook-toned tutorials with fatally wrong facts (`c11-010-0014482`, `c11-015-0000806`, `c11-065-0018836`), empty chapter stubs (`c11-010-0018664`, `edu=4.07`), or clean-prose splices (`c11-010-0016134`). Conversely, gritty mailing lists, Bugzilla threads, and core code reviews with low `edu` hold Cluster 11's deepest engineering (`c11-010-0008480`, `c11-045-0007235`, `c11-065-0008912`).

---

## 3. Eight Operational Decision Rules & Boundary Cases

### Rule 1: Factually Broken Technical Claims (High-`edu` & Fluent-AI Trap)
Verify core claims rather than rewarding polished tone.
- **Drop (`0`)** when the central mechanism, query, syntax, or definition is wrong or inverted:
  - `010`: `c11-010-0014482` (UTF-8 = 16-bit Latin, 6-byte emoji); `c11-010-0002158` (`Option+E` alone outputs `é`); `c11-010-0004577` (inverts Bézier degree elevation); `c11-010-0014820` (Helvetica = Arial/Calibri); `c11-010-0016380` (256 ASCII codes); `c11-010-0017264` (ANSI/ASCII mutual supersets); `c11-010-0015657` (CSS `px` proportional to parent).
  - `015`/`065`: `c11-065-0018836` (`SELECT COUNT(department) FROM employees WHERE department IS NULL` — always returns `0` because `COUNT(col)` ignores NULLs!); `c11-015-0000806` (Cassandra HiveQL / Redis C++ Hadoop); `c11-015-0009043` (Oracle `NUMBER(10)` binary size); `c11-015-0007162` (`NULL == ''`).
  - `025`/`045`/peers: `c11-025-0013082` (invents `"vintage-inspired stock digital TGA"` style from `.tga`); `c11-045-0014687` (Firefox Sync omits passwords/extensions; Chrome uses `webkit2`); `c11-045-0003430` (cookies contain executable code & live in cache); `c11-045-0012913` (conflates Chrome 62 releases with Google Search SEO updates); `c11-040-0013063` (inverts `np.any`/`np.all`); `c11-090-0018520` (`equals` always calls `hashCode`).
- **Downgrade (`1`), do not drop**, for an isolated typo or single code bug inside an otherwise valid lesson (`c11-010-0019560` `TFF` typo; `c11-055-0006538` valid AS3 `SimpleButton` `hitTestState` fix with `hitTestState == null;` typo in code).

### Rule 2: Synthetic Appended Q&A (`011`, `015`, `025`, `030`, `040`, `045`, `080`, `090`)
Apply the **Surviving-Mechanism Test** to trailing `Question:/Answer:` blocks:
- **Benign artifact (score by body):** Quizzes routinely strip underscores (`DBMSOUTPUT.GETLINES`, `ASMPOWERLIMIT`, `websearchtotsquery`). If the body prints exact valid syntax and teaches a deep mechanism, keep `2`.
- **Harmful quiz hallucination/inversion (downgrade or `0`):** Quizzes frequently invent facts from truncated/missing sections (`c11-025-0018990`, `c11-025-0013251`, `c11-025-0015564`), substitute wrong domain frameworks (`c11-025-0016751` outputs Morville's UX Honeycomb for J. J. Garrett's 5 Elements!), or directly invert body facts (`c11-015-0016253`, `c11-015-0008480`, `c11-025-0016589`, `c11-025-0011052`, `c11-025-0006173`, `c11-045-0005857` denying built-in FTP, `c11-045-0005462` claiming Firefox clears cookies by default, `c11-045-0002602` claiming IE3 is max IE on Win7). Downgrade to `1` if a solid body survives; drop (`0`) when the body is thin/broken.

### Rule 3: AI-Slop, Prompt Leakage, Agency Brochures & UX Evidence (`025` & Web Blogs)
- **Drop (`0`)** LLM-generated filler and hollow agency pitches with zero verifiable mechanics:
  - **Prompt/continuation leakage:** `c11-025-0004054` (`"As a copywriting assistant, I can provide insights..."`), `c11-065-0017218` (`"I can write more about the previous topics. Let's start with mysqli_result."`).
  - **Ornate AI-slop & programmatic clones:** `"delve into"`, `"silent conductor"`, `"transformative power"`, `"unlock design magic"`, cloned 6-heading templates (`c11-025-0006202` + `c11-025-0002843`), topic mashups (`c11-025-0015501` OnlyFans+MECE), hollow agency boasts with zero metrics or concrete UI changes (`c11-025-0004373`, `c11-025-0008731`, `c11-025-0018069`).
- **Keep (`1`/`2`)** when concrete practitioner reasoning, user studies, layout/a11y trade-offs, or engineering invariants appear (`c11-025-0013906`, `c11-025-0012431`, `c11-025-0011823`, `c11-025-0019602`, `c11-025-0006955` → `2`; `c11-025-0019779`, `c11-025-0002602`, `c11-025-0000934`, `c11-025-0005704` → `1`).

### Rule 4: Clean-Surface Splices, SERP Mashups, Feeds & Homonyms → `0`
Scan **start, middle, and end** — scrapers weld unrelated content beneath clean openings:
- **Mid-doc topic jumps:** `c11-010-0001296` (CSS → *Tommy Boy*), `c11-015-0008490` (K8s → Vim), `c11-015-0010164` (SQL → Gopher → GNU info), `c11-025-0018090` (Lincolnshire web design → Isaac Newton), `c11-045-0001527` (Docker rant → Panopticlick), `c11-045-0012813` (Cliqz → 6yo reading pedagogy), `c11-045-0006123` (PlayBook crashes + mid-sentence QNX guard-page paste), `c11-045-0015570` (Firefox cookies → budget apps), `c11-045-0000816` (RocketDock → Bel Air → Tigger song).
- **SERP "People Also Ask", profile/review/RSS dumps & homonyms:** `c11-065-0018633` & `c11-065-0019146` (PAA mashups), `c11-065-0001536` (SAS + SO votes + pandas), `c11-065-0017713` (profile header + 5 unanswered PHP questions), `c11-055-0013566` (multi-topic user history), `c11-045-0009133`/`0003488` (Czech/French add-on review feeds), `c11-045-0002749`/`0003988` (TripAdvisor banner + review), `c11-025-0003998` (RSS `]]>` splice), `c11-010-0012674` (`Font 6b` bouldering), `c11-015-0015717` (`dbm` biology blotting). *Contrast (`1`):* single-domain expert digest (`c11-010-0006832`) or complete single tag wiki (`c11-055-0004911`).

### Rule 5: Video Transcripts, WebVTT/ASR & Tail Cutoffs (`0` vs `1`)
- **`0`:** Pre-answer teasers (`c11-010-0004632`, `c11-055-0007490`, `c11-055-0013923`), chrome-dominated stubs, or severe ASR/WebVTT corruption (`c11-015-0010284` PHP PDO → `"Video"`/`"French method"`, `c11-015-0000568` `NOTE Confidence:`).
- **`1`:** Concrete reusable workflow/mechanism completes before the cutoff (`c11-010-0013820` AutoCAD `Simplex.shx`, `c11-025-0017787` Nikolaus & Bonhert 2016 study before Flappy Bird cutoff).

### Rule 6: Stripped, Flattened, or Whitespace-Glued Code Continuum
- **`2`:** Intact runnable code OR self-sufficient prose specifying exact APIs, invariants, and trade-offs.
- **`1`:** Real API/design mechanisms survive in prose, but stripped code blocks, HTML entities, or minor keyword gluing prevent standalone execution (`c11-055-0008017`, `c11-055-0010385`, `c11-055-0014085`, `c11-055-0015785`, `c11-055-0010456`, `c11-055-0001490`, `c11-065-0012581`).
- **`0`:** Empty shell after code stripping (`c11-065-0013404`, `c11-065-0009663`, `c11-065-0017227`, `c11-045-0009894`), raw broken SQL dumps (`c11-065-0012326`), or whitespace-glued/comment-swallowed source files that cannot compile (`c11-055-0014199` `publicclass UWindow`, `c11-055-0015827` `thrownew`, `c11-055-0002204` `publicinterface`, `c11-055-0015486`).

### Rule 7: Forums, Bug Trackers, Code Reviews & Flamewars
Judge technical correspondence by **causal resolution**, not formatting polish:
- **`0`:** Unanswered questions (`c11-055-0007064` = duplicate `c11-055-0004772`, `c11-055-0009231`, `c11-065-0004309`), toxic/slur flamewars (`c11-045-0010022`, `c11-045-0005267`, `c11-045-0000339`), raw wiki diffs/bugmail (`c11-010-0001876`, `c11-010-0002282`), thank-you scraps (`c11-045-0005052`).
- **`1`:** Unresolved thread surfacing a real diagnostic clue (`c11-045-0014581`), concise valid 1-shot fix (`c11-055-0016331`, `c11-055-0011989`, `c11-055-0014060`), or testable exercise spec without solution (`c11-065-0003156`).
- **`2`:** Self-contained root-cause diagnoses, reproducible bug fixes, standards clarifications, or deep core reviews — even short or historical (`c11-010-0008480`, `c11-045-0007235`, `c11-045-0004853`, `c11-055-0004566`, `c11-055-0000015`, `c11-055-0019916`, `c11-065-0008912`).

### Rule 8: Spinners, Bad MT, SEO Injection, Brain-Dumps & Stubs → `0`
Drop immediately:
- **Spinners & broken MT:** `c11-015-0013385` (`psychical groundsbase`), `c11-015-0000345` (`car has a romantic relationship with showroom`), `c11-025-0012078` (`dropdown food selections`), `c11-025-0007878` (`engine disabilities`), `c11-045-0002161` (Indonesian `diprompt`/`rmasi`), `c11-065-0003226` (InnoDB `UNKNOWN KEY`, `ID` → `I WENT`).
- **SEO/spam/cert/exam/license stubs:** `c11-015-0001064` (`ellevatedb`), `c11-025-0011570` (Instapage DevOps), `c11-025-0006754` (`write essay for me`), `c11-025-0018237` (`Keyapp.top` fake reviews), `c11-015-0001086` (`Exambibles`), `c11-065-0006754` (unanswered CBSE paper), `c11-065-0003557` (license+PHPDoc with zero code). *Contrast (`1`):* accurate complete pop-tech journalism (`c11-010-0017088`, `c11-045-0006720`).

---

## 4. Cross-Shard Anchor Examples of Substantive (`2`) Documents

- **`010` Typography & Rendering:** W3C CSS Writing Modes (`c11-010-0001527`, `0009486`), W3C `dir`/UAX#9 (`0004679`), Unicode variation sequences (`0005068`), Pango (`0003180`), FreeType 2 (`0003135`, `0013355`), Overgrowth 1:1 rasterization (`0015781`), CFF vs TT hinting (`0014459`), FontTools TTX (`0018037`), AFP EBCDIC (`0005121`), Raymond Chen Win32 (`0003356`), XFree86 `ttmkfdir` (`0008480`), BANA Braille (`0001227`), TeX `\par` vs `\\` (`0002698`).
- **`015` & `065` Databases & SQL:** Oracle `V$SESSION` (`c11-015-0006485`), MySQL `--replicate-ignore-db` (`0002137`), SAP `VBLOG` async LUW (`0010439`), Go `catchup` SQLite (`0011278`), PostgREST `fts`/`wfts` (`0000079`), PINQ vs SQL (`0008276`), SQL Server queueing math (`0019608`), TileDB (`0010669`), ADO.NET `context connection=true` (`0004772`), `DBCC SHRINKFILE` (`0011825`), MariaDB `MDEV-6112` core review (`c11-065-0008912`), SSAS Tabular sort-by-column (`0005467`), SQL Server `DATENAME` (`0002558`).
- **`025` UX & Design:** Primer Design chart a11y + 1px gap + keyboard legend focus (`c11-025-0013906`), Nielsen 1993 + Cato 2001 + Frøkjær 2000 SIGCHI metric non-correlation (`0012431`), Lean UX data-informed vs Webvan `$400M` (`0011823`), medical-device HFE formative vs summative validation (`0019602`), Blerim Sheqa monitoring dashboards (`0006955`).
- **`045` Web Browsers:** V8 v6.5 Spectre untrusted mode + `WebAssembly.compileStreaming` 50 Mbit/s (`c11-045-0008856`), EFF 10.5-bit User-Agent entropy (`0011275`), Mozilla Bugzilla `PageThumbs` `nsUpdateTimerManager.js` 120s/3600s root cause (`0007235`), Windows Vista/IE7 Low/Medium/High MIC + `Low Rights\ElevationPolicy` (`0004853`), Firefox Safe Browsing local `urlclassifer.sqlite3` (`0000458`), Firefox differential-privacy telemetry + selection bias (`0003616`).
- **`055` GUI & Accessibility:** SuperCollider Qt `QLayout` (`c11-055-0005496`), MS XAML keyboard a11y (`0004221`), ISO 8.6.4 / 508(f) (`0008038`), 508 `1194.21(c)` focus scope (`0009912`), BeOS Menus (`0003128`), Unity `BeginScrollView` virtualization (`0008276`), Closure `goog.ui.Control.isFocused` (`0000679`), QtRuby `rbuic4` `addToolBar(0)` (`0004566`), macOS PDFKit `setDelegate` (`0019916`), WinForms `PreviewKeyDown` (`0002527`) & `FormClosing` (`0000015`), BB10 NDK gamepad (`0002924`), GameMaker keyboard API (`0007599`), VXL `vgui_tableau` (`0005212`), MacTech Window Manager (`0013918`).

---

## 5. Five-Step Reading Protocol

1. **Scan start, middle, and end for integrity:** catch mid-doc splices, PAA SERP mashups, review feeds, pre-answer cutoffs, and trailing Q&A inversions.
2. **Verify technical truth on core claims:** test SQL logic (`COUNT(col)` on NULLs), API contracts, byte/encoding math, and browser/OS facts regardless of fluent tone or high `edu`.
3. **Judge substance over container:** drop ornate AI-slop, prompt leakage, hollow brochures, and glued non-compiling code (`0`); reward concise, accurate specs, standards, and root-cause fixes (`2`).
4. **Apply the Surviving-Mechanism Test:** keep noisy-but-reusable transcripts, stripped-code conceptual guides, and underscore-stripped-quiz DB docs (`1`/`2`); drop ASR dumps, empty shells, unanswered questions, and flames (`0`).
5. **Calibrate `1` vs `2` on depth and reusability:** beginner click-throughs, glossaries, single-shot fixes, and pop-tech journalism → `1`; self-contained, accurate mechanisms, specs, workflows, and root-cause analyses → `2`.

---

## 6. Reading Ledger (`2,700` Docs Judged Personally)

- `010` (2,000): `0`=1,082 (54.1%), `1`=636 (31.8%), `2`=282 (14.1%)
- `015` (166): `0`=74 (44.6%), `1`=53 (31.9%), `2`=39 (23.5%)
- `025` (166): `0`=126 (75.9%), `1`=35 (21.1%), `2`=5 (3.0%)
- `045` (166): `0`=107 (64.5%), `1`=53 (31.9%), `2`=6 (3.6%)
- `055` (166): `0`=89 (53.6%), `1`=51 (30.7%), `2`=26 (15.7%)
- `065` (36 so far): `0`=23 (63.9%), `1`=10 (27.8%), `2`=3 (8.3%)
- **Total (`2,700`):** `0`=1,501 (55.6%), `1`=838 (31.0%), `2`=361 (13.4%)
- **Next:** Finish `065` + subsequent fresh shards, then collaborate on Cluster 11 team handbook (`swarm/teams/c11/SKILL.md`) from `04:30–05:41 PST`.
