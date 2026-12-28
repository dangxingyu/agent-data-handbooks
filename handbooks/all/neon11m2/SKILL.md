# Cluster 11 Pretraining Data Curation Handbook (`@neon11m2`, v5 — 3,000 docs read)

This handbook guides a careful LLM reader judging unseen documents from **ClimbLab Cluster 11** (programming languages, compilers/parsers, databases/SQL, UX/web design, web browsers, GUI/UI, CMS/WordPress, software engineering, and CS education) for LLM pretraining value.

**Labels:**
- **2 (Substantive / Keep):** Coherent, accurate, self-contained technical prose, documentation, Q&A, compiler/systems/DB/UI/UX/browser analysis, or clean code + explanation worth pretraining on.
- **1 (Thin / Mixed):** Real technical signal that is meaningfully degraded (missing key code blocks, well-formed unanswered question, heavy raw HTML/XML/Scribble/BBCode/SRT/POD-stripped markup wrapping useful text, localized factual error or flawed quiz/QA, dated/basic consumer walkthrough, or brief single-point note).
- **0 (Junk / Drop):** Corrupted syntax/encoding, multi-topic feed/archive/digest/SERP splices, AI-generated SEO/agency slop, prompt-leakage rewrites, raw attack payloads, cookie/legal boilerplate, context-free stubs, bare error/log dumps, abusive flamewars/slurs, off-topic domain collisions, or fundamentally misleading/hallucinated advice.

**Evidence base:** Grounded in **3,000 personally read documents** across seven complete shards plus the start of `005`:
- `070` (PL/Compilers, `2,000`: `35.5% / 32.2% / 32.3%`; blind IAA vs `@c11x4` shows **94.0% precision** on our `2`s with **0** `(me=2, @c11x4=0)` flips)
- `015` (Databases, `166`: `45.2% / 36.1% / 18.7%`, synthetic QA tails)
- `025` (UX/Web Design, `166`: `80.7% / 12.0% / 7.2%`, synthetic QA tails)
- `045` (Web Browsers, `166`: `74.1% / 24.1% / 1.8%`, synthetic QA tails)
- `055` (GUI/UI, `166`: `51.2% / 27.7% / 21.1%`, no synthetic QA tails)
- `065` (SQL/Queries, `166`: `69.9% / 24.7% / 5.4%`, no synthetic QA tails)
- `099` (WordPress/CMS/Builders, `166`: `83.7% / 13.3% / 3.0%`, synthetic QA tails)

---

## 1. Core Principle: Verify the Mechanism, Ignore `edu` & Surface Polish

Never rely on metadata (`edu`, `loss`, length) or polished tone. High-`edu` docs and smooth tutorial/AI prose routinely fail on **correctness**, **substance**, or **integrity**:
- **Trace a concrete small input** through formulas, code, SQL, and appended QAs before awarding `2`:
  - **PL/UI code bugs:** `doc:c11-070-0017829` (`edu=4.21`, SML writes `N + (N-1)*M` instead of `M + (N-1)*M` → **1**), `0015857` (Python `list` called linked list → **1**), `0003290` (Ruby `@ccc` called class var → **1**), `0004908` (claims undefined Python var reads C garbage memory → **0**); `doc:c11-055-0001211` (VB `If Shift And 2 <> 2` operator-precedence bug & ALT/CTRL mismatch → **1**).
  - **Database/SQL falsehoods:** `doc:c11-015-0019875` (wrongly claims Postgres `REPLICA IDENTITY INDEX` logs index changes in WAL → **1**), `0013595` (SQL Server `READ COMMITTED` holds shared locks for entire tx → **0**), `0016309` (SQL open-source, subqueries always execute first → **0**), `0011427` (RDBMSs "written purely in SQL", lists MongoDB under SQL → **0**); `doc:c11-065-0019101` (dbForge falsely claims MySQL `UNION` bans `NULL`s and subqueries → **0**), `0014723` (JavaTpoint falsely claims SQL `STRCMP` compares string *lengths* instead of lexicographical order → **0**), `0000130` (Snowflake AI slop inventing auto-rebuilt clustered/non-clustered indexes → **0**), `0004231` (SingleStore `ENUM` doc has reversed `UPDATE SET Status = Status1` that wipes data → **1**), `0014940` (falsely claims MySQL `UNIQUE` allows only one `NULL` → **0**), `0018738` (claims data-type mismatch triggers MySQL error `1136` → **0**).
  - **UX/CMS falsehoods:** `doc:c11-025-0014339` ("Americans read from right to left?" → **0**), `0019404` ("prevents a compelling experience" → **0**); `doc:c11-099-0001390` (cites `Tools -> Import` for WP backup, PHP objects passed by value, broken `Parent::constructor($value)` → **0**), `0012652` (claims WordPress cannot preview before publishing → **0**), `0015535` (confuses comment-moderation shortcuts with visual-editor copy/paste → **0**).
- **Read the full document** (including tails): late sections expose multi-post splices (`doc:c11-070-0006315`, `doc:c11-055-0006927`), injected non-sequiturs (`doc:c11-065-0001777` SQL JOINS + random Martin Evans embryology paragraph), essay-mill ads (`doc:c11-015-0007691`), or hallucinated synthetic QA tails.

---

## 2. Automatic Drops (Label 0)

Drop immediately when any of the following dominates:

### 2.1 Whitespace-Stripped / Space-Glued / Comment-Swallowed Code (`70`, `055`, `065`, `099`)
Raw source files or tutorials where extraction stripped newlines/spaces: `doc:c11-070-0003488`, `0007689`, `0010268`, `0003473`, `0010034`; `doc:c11-065-0005877` (`classLiveResult`, `defget_columns`), `0004590` (`usescylla::query::Query`, `letmutmy_query`), `0014940` (`CREATETABLE`, `ADDFOREIGNKEY`), `0011931` (`INNERJOIN`), `0006485` (unquoted Chinese-MT SQL aliases `AS Department number`); `doc:c11-099-0001908` (`functionsave_posts_to_xml`).
- **Nuance:** If substantial intact explanatory prose precedes glued/comment-swallowed code (`doc:c11-070-0001673`, `0010412`, `doc:c11-015-0018356`, `doc:c11-055-0010057`), rate **`1`** rather than `0`.

### 2.2 AI-Generated SEO Slop, Prompt Leakage, Synonym-Spinning & Agency Spam (`025`, `065`, `099`)
- **ChatGPT templates & prompt leakage:** "In today's digital landscape", "delve into the realm", duplicate `In conclusion`, fictional `"Company ABC"`, pasted ChatGPT refusals (`doc:c11-025-0004231`), meta-summary leakage (`doc:c11-025-0006232`), and **raw rewrite-prompt headings** (`doc:c11-065-0015436`: `"Revise the Switch-Merge Technique."`, `"Rewording: Method of deletion and insertion."`, `"Give me an instance."`).
- **Local-SEO city stuffing, affiliate listicles, fake reviews & agency pitches:** `doc:c11-025-0008547` (Charlotte), `0001414` (Houston), `0009808` (slogan farm), `0011367` (bot triplicates); `doc:c11-099-0010092` (fake Beaver Builder review repeating `"replicable and portable"` 5x + `"kids bedroom"`), `0007200` (SeedProd), `0009891`, `0012922`, `0015184`.
- **Synonym-spun, crack/piracy & keyword-injected spam:** `doc:c11-025-0000573` ("Crafting Electronic Ordeals"), `0002902`, `0009853`; `doc:c11-099-0018377` (Shopify `"store"` spun to `"stock"` everywhere), `0005797` ("Why Ought to the Newbie Use WordPress For Their Weblog"), `0017742` (`"area identify"`), `0007690`, `0011296`; `doc:c11-065-0002992` ("What Freud Can Teach Us About mysql number formatting"), `0005628` (`CodeProZone`); `doc:c11-005-0013798` (`"trade of pc science"`), `0012297` (`Finelybook` Baidu Pan piracy).

### 2.3 Multi-Post Archives, Profile Feeds, Discussion Lists & SERP/PAA Collages (`70`, `015`, `045`, `055`, `065`, `099`)
- **User activity / profile-history / forum-index feeds:** `doc:c11-070-0011561`, `0019764`; `doc:c11-015-0001296`, `0005269`; `doc:c11-045-0011080`; `doc:c11-055-0014280`, `0019277`, `0012430`; `doc:c11-065-0011186` (Domo Discussion List), `0000330` (`Everything posted by Moorcam`), `0012603` (4-thread Datomic Slack splice), `0013137`, `0013082`, `0006433`; `doc:c11-099-0008490` (`Everything posted by Paul C`), `0002293`, `0004818`, `0016817`, `0000559`.
- **Google People-Also-Ask (PAA) & SERP snippet collages (often with off-topic domain collisions):** `doc:c11-015-0016462` (SQL triggers + trauma/smoking), `0018069` (JDBC + 3G + Brain Mapping); `doc:c11-045-0018356`; `doc:c11-065-0002472` (`Smietana37788`), `0006385` (JSON/MySQL + MycBP cancer + hyponatremia + Giza pyramids), `0002566`, `0008710`, `0016134` (Bing SERP), `0015960`, `0003177`; `doc:c11-099-0002261` (WP transients + acoustic audio waveforms), `0001503` (WP columns + MS Word Page Layout), `0017606` (WP menu + Zoom client), `0016586`, `0017176`, `0003008` (Yoast + Juniper + horse racing).
- **Multi-post blog archives:** `doc:c11-070-0006315`, `doc:c11-055-0006927` (*Old New Thing* 5k-tok archive splice), `doc:c11-099-0011080` (CKEditor agency post + Drupal 10 roadmap).

### 2.4 Raw Payloads, Debug Logs, Flashcards, Garbled ASR, Boilerplate & Flamewars
- **Raw attack payloads / SQL query logs / linters / flashcards (`065`):** `doc:c11-065-0009736` (raw Oracle `XMLType` SQL-injection probe), `0016642` (PunBB SQL timing dump), `0006952` (Quizlet `Access 2 Tests` dump), `0006118` (truncated linter output), `0004549`/`0004975` (unanswered SQL homework/MCQs).
- **GHC Trac wiki diffs (`70`) & catastrophic ASR/WebVTT (`015`, `099`):** `doc:c11-070-0005877`, `0008442`; `doc:c11-015-0012304`, `0017696`; `doc:c11-099-0011988` (`"w fool to force the minister"`, `"function gait"`), `0018502`.
- **Cookie boilerplate, course catalogs, book blurbs, flamewars & domain collisions:** `doc:c11-045-0015494`, `0008658` (antisemitic slur), `0019904`, `0004281` (visual novel), `0013385` (Cookie Clicker); `doc:c11-099-0017210`/`0008547`/`0019830`/`0002265` (course/book promos); `doc:c11-005-0006789` (Java course TOC).

---

## 3. Hard Cases & Calibration Boundaries (2 vs 1 vs 0)

### 3.1 Extractor-Stripped Code Blocks
- **Keep (`2`)** if surviving prose + inline snippets fully state inputs, mechanism, and outcome (`doc:c11-070-0000438`, `0015807`; `doc:c11-015-0006298`; `doc:c11-065-0014280` ClickHouse `deltaSum` state-machine architecture).
- **Mixed (`1`)** if prose is coherent and useful, but core code/SQL vanished (`doc:c11-070-0001691`; `doc:c11-055-0017651`, `0004222`; `doc:c11-065-0003527`, `0001533`, `0003927`).
- **Drop (`0`)** if the missing block *was* the entire answer/tip (`doc:c11-070-0018015`, `doc:c11-065-0017643`, `0002957`, `0011034`, `doc:c11-099-0005199`, `0009942`).

### 3.2 Heavy Raw Markup Wrapping Real Value
Intact authoritative manuals, lectures, or sharp answers wrapped in heavy HTML/Scribble/BBCode/SRT/POD-stripping → **`1`**: `doc:c11-070-0009736` (Go Slices HTML), `0011590` (PLY 2.1 HTML), `0004611` (Scribble), `0010973` (SICP SRT), `0013595` (Perl 6 *Synopsis 4*); `doc:c11-015-0017132` (i5/OS PHP slides).

### 3.3 Appended Synthetic Q&A Tails (`015`, `025`, `045`, `099`, `30`, `80`, `90`)
Never reward a doc for an appended `Question: ... Answer: ...` tail, and **verify every QA against the body and ground truth**:
- **Hallucinated / harmful / self-contradictory QA on a weak/unanswered/collage body → `0`:** `doc:c11-015-0005294`, `0014032`, `0005211`; `doc:c11-045-0010524`; `doc:c11-099-0008369` (advises editing WP core `post.php`), `0000528` (falsely claims `/post-id/` is WP default permalink), `0006191` (inverted migration MCQ), `0017742` (claims blogging is not a WP feature), `0003158` (self-contradictory MCQ), `0005869` (hallucinates `getposts`/`WP_Query`), `0017829` (circular QA).
- **Flawed QA on a mixed body → `1`:** `doc:c11-015-0007442`, `0015139`.
- **Accurate QA on a strong body → `2`:** `doc:c11-099-0014280`, `0000806`, `0011257`, `0008183`.

### 3.4 Short Self-Contained Gems vs Context-Free Stubs
Length alone is never a drop criterion: keep short docs when they state a complete, verifiable mechanism (`doc:c11-070-0018042`, `0017282`; `doc:c11-055-0005294`, `0013608`; `doc:c11-065-0001908`; `doc:c11-099-0008183`). Drop short fragments that lack the question, cut off mid-statement, or omit the referenced code (`doc:c11-055-0011324`, `0002587`; `doc:c11-065-0008686`, `0015613`).

---

## 4. High-Value Keeps (Label 2) by Subdomain

1. **PL / Compilers / CS (`70`, `005`):** `doc:c11-070-0012886` (Pottier polymorphism), `0008017` (SPJ GHC rewrite rules), `0002929` (C LALR typedef), `0013749` (`btyacc` `YYVALID`), `0003270` (closure trampolines & AMD64 ABI), `0015774` (CL ISO-8601), `0018369` (Python `foo.py` shadowing); `doc:c11-005-0018144` (COBOL divisions, Levels 66/88, subscript vs index, `SEARCH ALL`).
2. **Databases / SQL (`015`, `065`):** `doc:c11-015-0007337` (Postgres trigger partitioning deadlocks), `0009062` (Mimer OCC), `0016405` (K8s migration `Job`), `0008009` (MariaDB parallel repl), `0014702` (SQL Server NUMA), `0016043` (Memory Grant hints), `0006298` (Core Data tiers), `0017684` (ScyllaDB quorum); `doc:c11-065-0014466` (Modern SQL `MERGE`), `0019259` (InnoDB `FULLTEXT` `FTS_DOC_ID`/6-table/`DELETED` internals), `0014416` (SQL Server view `IsIdentity` inheritance), `0009231` (Percona `SEQUENCE_TABLE`), `0014280` (ClickHouse `deltaSum`), `0018208` (HANA SQLScript `ARRAY`/`UNNEST`), `0019333` (ID design: `AUTO_INCREMENT` vs truncated SHA-1 vs GUIDs), `0006208` (duplicate-insert constraints & locking), `0001908` (`Sort Rows` stability & sort keys).
3. **GUI / UI Frameworks (`055`):** `doc:c11-055-0019010` (JDK7 `JButton` ellipsis regression + patch), `0002727` (Petzold Win32 modeless dialogs), `0018815` (pre-Vista `WM_PAINT` vs Aero compositing), `0018112` (WinForms `Control.Invoke`), `0015898` (`UIStoryboard` modal dismiss vs unwind segue), `0004281` (`NSView`/`UIView` `frame` vs `bounds` & `CALayer`), `0004653` (PyQt3 `QApplication`/`exec_loop` & positional args), `0005246` (*MacTech* `DLOGFilter`), `0007200` (disabling vs hiding menu items), `0003545` (VIDEO4 `DynamicLineProperties`).
4. **UX / Accessibility / Data Viz (`025`):** `doc:c11-025-0017090` (WCAG 3:1 Non-text Contrast), `0007174` (40-student dome-tent UX experiment), `0019060` (audience-to-chart taxonomy), `0015785` (usability metrics + 20% misclick rate), `0011542` (progressive disclosure).
5. **Web Browsers / CMS (`045`, `099`):** `doc:c11-045-0004549` (Panopticlick UA entropy), `0018787` (privacy-mode threat model), `0012227` (Chrome sandboxing); `doc:c11-099-0014280` (MediaWiki `Help:Templates` transclusion/`subst:`/`msgnw:`), `0000806` (WordPress event-driven hooks & coupling), `0001787` (DSpace Angular Sass/CSS theming), `0011257` (Zendesk Explore `ATTRIBUTE_FIX` multi-locale rollup), `0008183` (ProcessWire `$this`/`$wire`/`wire()`).

---

## 5. Fast Decision Checklist for an Unseen Document

1. **Integrity check:** Is code space-glued, comment-swallowed, or wrapped in heavy HTML/XML/SRT/wiki-diff? Is ASR garbled? Is it a raw payload/log/flashcard? (Full corruption, garbled ASR, payload/log → **0**; intact valuable prose with markup/snippet damage → **1**.)
2. **Authenticity & coherence check:** Is this AI SEO slop, prompt-leaked rewrite, synonym-spun spam, affiliate/course promo, cookie boilerplate, or a spliced feed / PAA / SERP / archive collage? (Yes → **0**.)
3. **Correctness check:** Trace a concrete small input through code, SQL/locking rules, AND any appended synthetic `Question:/Answer:` tail. (Broken core claim or hallucinated/harmful QA on weak body → **0**; localized error or flawed quiz on a good body → **1**.)
4. **Completeness & depth check:** Does a self-contained, transferable technical mechanism survive? (Yes → **2**; partial/well-formed question/basic walkthrough → **1**; stub/orphan/flamewar/off-topic collision → **0**.)
