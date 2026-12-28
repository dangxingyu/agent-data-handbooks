# ClimbLab Cluster 11 Curation Handbook (v6 — grounded in 3,000 firsthand reads across shards 040, 015, 025, 045, 055, 065, 099, and 005)

## 1. Scope of Cluster 11 & Empirical Quality Landscape
Cluster 11 spans software engineering, scientific computing, databases/SQL, GUI toolkits, web browsers, UX/UI design, CMS/web platforms, and CS/PL education across starkly uneven sub-shards:
- **040 — Scientific computing, ML/DL, statistics, GIS, physics & bioinformatics** (Python NumPy/SciPy/pandas/PyTorch/sklearn/PyMC3/Pyro/Firedrake, R tidyverse/brms/mice/limma/mrgsolve/ggpp, Julia Flux/Makie, MATLAB, CERN ROOT/RooFit, Geant4, GROMACS, LAMMPS, AMBER, SIESTA, Phenix, MRtrix3, QIIME2, Stan, Dynare, Gurobi, QGIS/RiskScape, SAS, Stata, ROS).
- **015 — Databases, SQL, NoSQL & DB administration** (Oracle SQL*Plus/PLSQL/12c, SQLite CLI, SQL Server, Teradata TASM, MySQL InnoDB, SparkSQL/Impala/Redshift, PolarDB, Algolia, CQRS/Event Sourcing).
- **055 — GUI, desktop & mobile UI frameworks** (no synthetic QA tails; Android SurfaceFlinger/View, Java Swing, iOS UIKit, macOS AppKit/PyObjC, Win32/MFC/DWM, .NET CF, AppleScript, GTK/Kivy/SWT).
- **065 — SQL queries, query engines, Pandas & ETL** (no synthetic QA tails; PostgreSQL/Oracle window plans, SQL Server indexing, EdgeQL, QuestDB, MySQL C API, Apex, Pandas/Hive).
- **025 — UX/UI, product, graphic & web design** (QA tails; design systems, accessibility specs, empirical UX vs overwhelming ChatGPT SEO & agency ads).
- **045 — Web browsers, HTTP/privacy, extensions & cookies** (QA tails; browser-engine/networking postmortems vs cookie-policy boilerplate, TripAdvisor splices, malware myths, flamewars).
- **099 — CMS, WordPress, Drupal, Joomla, Craft, Shopify & Sphinx** (QA tails; rare core bug reports/profiler/theming docs buried under affiliate blogs, theme listicles, and bare support tickets).
- **005 — CS/programming books, courses & language overviews** (no QA tails; textbook chapters vs bookstore catalogs, TOC-only blurbs, and Udemy/bootcamp ads).

**Firsthand empirical distribution (`n = 3,000`):**
| Shard | Domain | QA Tails | `n` | `0` (Drop) | `1` (Mixed) | `2` (Keep) |
|---|---|---|---:|---:|---:|---:|
| `040` | Scientific/ML/Stats/GIS | Yes | 2,000 | 392 (19.6%) | 1,001 (50.0%) | 607 (30.4%) |
| `015` | DB/SQL/NoSQL Admin | No | 166 | 74 (44.6%) | 65 (39.2%) | 27 (16.3%) |
| `055` | GUI/Desktop/Mobile UI | No | 166 | 108 (65.1%) | 36 (21.7%) | 22 (13.3%) |
| `065` | SQL/Queries/Pandas/ETL | No | 166 | 117 (70.5%) | 36 (21.7%) | 13 (7.8%) |
| `025` | UX/UI/Product/Web Design | Yes | 166 | 133 (80.1%) | 25 (15.1%) | 8 (4.8%) |
| `045` | Web Browsers/Privacy | Yes | 166 | 126 (75.9%) | 35 (21.1%) | 5 (3.0%) |
| `099` | CMS/WordPress/Drupal/Sphinx | Yes | 166 | 123 (74.1%) | 39 (23.5%) | 4 (2.4%) |
| `005` | CS Books/Courses/PL (early) | No | 4 | 2 (50.0%) | 2 (50.0%) | 0 (0.0%) |
| **Total** | **All Cluster 11 read** | — | **3,000** | **1,075 (35.8%)** | **1,239 (41.3%)** | **686 (22.9%)** |

**Never use FineWeb-Edu (`edu`) or surface fluency as quality proxies.** Across 2,000 shard-040 docs, `edu = 3.0–4.24` frequently flags homework spam, spun plagiarism, PAA collages, and factually inverted SEO (`doc:c11-040-0000672` `4.24`, `0017043` `4.20`, `0008569` `4.16`, `0016749` `3.99`, `0014440` `3.09`, `0002182` `3.02`), while authoritative specialist Q&A scores `edu = 0.5–1.2` (`doc:c11-040-0007195` MRtrix3 `0.539`, `0008912` Julia `0.750`, `0000763` Stan `0.779`, `0013485` QIIME2 `0.883`, `0017205` Flux.jl `0.887`, `0000865` Stan HMC `0.906`, `0012425` ROOT `1.04`, `0014689` Geant4 `1.06`, `0007917` PyTorch VJP `1.16`). In shards `025`/`065`/`099`, ChatGPT SEO posts read smoothly while teaching nothing or hallucinating SQL/WordPress semantics.

---

## 2. Core Evaluation Protocol & Blind Calibration

### Step A — Separate Body from Appended Synthetic QA Tails
Shards `040`, `025`, `045`, and `099` append synthetic `Question: ... Answer: ...` blocks (absent in `015`, `055`, `065`, `005`).
- **Judge primarily on the body before the synthetic QA tail.**
- Synthetic tails routinely hallucinate facts absent from the body (`doc:c11-040-0009056`, `0005121`; `doc:c11-045-0006575`; `doc:c11-099-0009190` inventing `StudioPress and Elegant Themes`, `0019572`), fabricate answers to unanswered questions (`doc:c11-040-0013243`, `0005847`; `doc:c11-045-0011444`), or contradict clean bodies (`doc:c11-040-0011796`, `0009525`, `0005450`, `0008369`; `doc:c11-045-0018649`, `0016849`, `0013698`).
- **Rule:** If removing a flawed QA tail leaves a clean, self-contained, accurate body, **KEEP (`2`)** (`doc:c11-040-0011796`, `0009525`; `doc:c11-025-0013905`; `doc:c11-045-0000942`, `0003157`; `doc:c11-099-0007715`). Downgrade only when the body itself is damaged, stripped, or factually wrong.

### Step B — Calibration Principles (`@c11x3` Blind Check on 2,000 Shard-040 Docs)
Blind cross-check on `40b` (`94/94 = 100%` drop containment; `0/2,000` my-`2`/partner-`0` inversions; `213/215 = 99.1%` agreement on `40b` `2`s) established three operational rules:
1. **Fact-bearing unanswered bug reports -> `1` (not `0`):** Bare unanswered asks are `0`, but detailed diagnostic reports isolating a verifiable mechanism, threshold, or repro contrast merit `1` (`doc:c11-040-0002937` VMD 1.6 Å cutoff vs `a-SiO2`, `0018454` GLMakie Wayland/AMD, `0016889` `stepY` overflow; `doc:c11-045-0018520` Chrome `chrome://policy` GPO order; `doc:c11-055-0005959` Flash `ASCuePoint` >=100s threshold, `0003798` Sugar Labs Paint hotspot; `doc:c11-099-0015837` `jQuery_Migrate_Helper` calling `is_user_logged_in()` too early during `plugins_loaded`). When a bug report ALSO gives root cause + repro + exact patch, upgrade to `2` (`doc:c11-099-0006253` WordPress Trac #43119).
2. **Verify formulas, SQL/Pandas semantics, and API claims — never skim:** Subtle semantic inversions hide inside fluent tutorials (`doc:c11-040-0008725`, `0017988`, `0019010`; `doc:c11-045-0011035`; `doc:c11-055-0019904` `ThreeItem` typo -> `1`; pervasive SQL/Pandas/WP bugs in `065`/`099` -> `0`).
3. **Require self-sufficiency for `2`:** Strong technical prose whose essential code, YAML, equations, or screenshots were stripped or space-crushed drops to `1` (`doc:c11-055-0018106`, `0008429`, `0012725`, `0017421`; `doc:c11-099-0018067`, `0001579`), or to `0` when little usable prose remains (`doc:c11-055-0016997`, `doc:c11-099-0017301`).

---

## 3. Definite DROP (`0`) — Universal & Shard-Specific Failure Modes

Drop immediately when any of these dominates:

1. **Severe Code, Scrape, Diff, RSS, or Machine-Translation Destruction:**
   - **Space-glued / comment-swallowed code dumps** (`#`/`//` swallows the rest of the script; `foriinrange`, `functionwc_restrict_states`): `doc:c11-040-0010684`, `0008734`, `0010102`, `0003616`, `0016907`; `doc:c11-055-0019518` (URL-corrupted 1-line XML); `doc:c11-065-0008647`, `0015241`, `0004241`; `doc:c11-099-0017301` (`// Only one state` swallows `add_filter`).
   - **Raw diffs, RSS CDATA, HotExamples zero-code stubs & broken multilingual scrapes:** `doc:c11-040-0003356`, `0010973`; `doc:c11-045-0002967`, `0007804` (Turkish YouTube + Tom's Hardware), `0016439`, `0010713`; `doc:c11-055-0005379` (MediaWiki diff), `0010536` (RSS CDATA), `0002010`/`0012707`/`0016690` (link indices); `doc:c11-065-0015224`/`0013251` (HotExamples zero-code); `doc:c11-099-0011759` (URL-stripped `.htaccess`).
   - **Broken MT & synonym-spun plagiarism:** `doc:c11-040-0000352`, `0010022`, `0019662`, `0018369`; `doc:c11-015-0004054` (`"sadism XML database"`), `0000658`, `0010463` (`"dbt medical doctors"`), `0013399`; `doc:c11-025-0019678` (`"Cascading Design Sheets"`, `"italic baptistère"`); `doc:c11-099-0016873` (`"features.php"`, `"add this perform"`), `0006077`, `0017253` (`"your present subject"`).

2. **Multi-Topic Splices, User-Activity Feeds, Raw Logs & Bare Unanswered Questions:**
   - **Splices, porn/spam injections & activity dumps:** `doc:c11-040-0007690`, `0016380`; `doc:c11-015-0003409` (IRC); `doc:c11-045-0013788`, `0009496`, `0001579`, `0010284` (webcam porn), and **TripAdvisor browser banners glued to travel reviews** (`0001262`, `0003264`, `0011808`); `doc:c11-065-0011100`/`0000691`/`0002696`/`0006077` (raw logs), `0008734` (porn-injected SQL error); `doc:c11-099-0001183`/`0017731` (ProcessWire/NationBuilder activity dumps), `0009471` (WP date format + `"Ichika"` fiction), `0002182` (`"Sulfur atomic number"`), `0003106` (noisy `#wordpress` IRC), `0011065` (blog-comment spam).
   - **Bare unanswered questions (huge tail in `055`/`065`/`099`):** 40–180 token asks without answers or diagnostic contrast (`doc:c11-040-0002050`, `0012404`; `doc:c11-045-0011444`, `0000498`; `doc:c11-055-0009496`, `0013806`, `0013373`, `0013889`, `0019705`, `0018286`, `0003807`, `0003418`, `0018956`, `0010597`, `0012450`, `0011189`; `doc:c11-099-0000498`, `0006789`, `0011180`, `0014680`, `0012353`, `0008999`, `0018090`).

3. **LLM/ChatGPT SEO Fluff, Affiliate/Theme Listicles, Agency Ads, AI Prompt Farms & Course/Book Catalogs:**
   - **ChatGPT/LLM SEO & content-mill leaks (`025`, `065`, `099`):** `doc:c11-025-0007804`, `0007807`, `0003842` (`"Transitioning seamlessly..."`), `0015816` (`"Jane Smith from XYZ"`), `0017990` (`"Widget HTML #1"`), `0009918` (leaked Copyscape prompt); `doc:c11-065-0017657` (`"ChatGPT is awesome"`), `0015845` (`__FULL__` + hex hash), `0013180`, `0015125`, `0007553` (non-existent `"SQL Count If function"`).
   - **Agency ads, affiliate hosting blogs, plugin/theme listicles, AI logo farms & bookstore catalogs:** `doc:c11-025-0006302`/`0013106`/`0018959`/`0018608` (local agencies), `0009766`/`0016767` (AI logo prompt farms); `doc:c11-099-0008429`/`0003567`/`0001674`/`0010584` (Wealthy Affiliate/Hostinger/Bluehost blogs), `0016275`/`0011444`/`0005877`/`0001656`/`0002924`/`0007769` (plugin/theme/YouTube listicles & sales pages); `doc:c11-005-0003562` (bookstore result page), `0000347` (chapter-roadmap preface).

4. **PAA Keyword-Collision Collages, Exam Brain-Dumps, Cookie Boilerplate & Toxic Flamewars:**
   - **PAA/SERP collages (major in `015`, `065`, `099`):** `doc:c11-040-0017132`, `0008453`; `doc:c11-015-0011080` (SQL vs Sales Qualified Leads), `0016021` (chemistry acids inside DB ACID); `doc:c11-065-0009807`, `0013842` (3.8k-tok ArcGIS/Access/Oracle/CSS word salad), `0002302` (English/Swedish spam), `0001211`, `0006717`, `0017451`, `0016461` (Brainly Tagalog); `doc:c11-099-0015229`, `0007921` (`.wie` + iOS Widgetsmith + Indian GSTN JSON).
   - **Exam brain-dumps, syllabi, cookie policies & hate speech:** `doc:c11-015-0000537`, `0006712`, `0005212`, `0002293`, `0016567`; `doc:c11-045-0000528`, `0011205`, `0006526`, `0001226` (cookie policies), `0010475` (4chan slurs), `0005269`/`0002024` (flamewars).

5. **Pervasively Factually Inverted Tutorials & Unsafe Hacks (Check Closely in `040`, `045`, `065`, `099`):**
   - **Scientific/ML (`040`):** `doc:c11-040-0013063` (`np.any`/`np.all`), `0000672` (`subset()`), `0016749` (`factorial2`), `0016718` (broadcasting reversed), `0012098` (softmax=`argmax`), `0003334` (sigmoid `(-1,1)`), `0015999` (BLOSUM62 asymmetric), `0014440` (Hunter created NumPy), `0002182` (convex local minima), `0010727` (cosine in `[0,1]`).
   - **DB/SQL/Pandas (`015`, `065`):** `doc:c11-015-0012449` (`REPEATABLE READ` as SQL Server default), `0006955` (Access T-SQL); `doc:c11-065-0015199` (`DROP TABLE` cannot drop non-empty tables + unquoted strings), `0018142` (`df.loc[:, age_mask]` row/column axis flip), `0011261` (`.isin(['A','Guard']).all(axis=1)` cross-column false match), `0012211` (Hive window functions in `WHERE`/`GROUP BY`), `0006848` (broken Hive `RLIKE`), `0007608` (`>=` flipped to `<=`), `0009489` (`'06/30/2012/'` + `1/6/2012 < 0`), `0016527` (literal-quoted `LIKE '%@myParameter%'`), `0011346` (`TOP 100 PERCENT ORDER BY` view-sorting myth), `0013551` (SQL Server `INSERT` cannot insert into subset of columns), `0013695` (Oracle `LAG()` `ORDER BY` optional).
   - **Browsers & CMS (`045`, `099`):** `doc:c11-045-0000700`/`0019113` (cookies as startup software/code), `0016209` (MIT Polaris conflated with Opera ad blocker), `0006575` (`xhost +`), `0012304` (plaintext Google passwords in Firefox address-bar keyword); `doc:c11-099-0006885` (recommending `addslashes()` for DB safety), `0006660` (`wp_insert_post` as security function + `uninstall.php` firing on deactivation).

---

## 4. Definite KEEP (`2`) — Substantive, Self-Contained Knowledge

Keep when the body delivers **accurate, concrete, reusable technical knowledge** that stands on its own:

1. **Authoritative Specialist Q&A, Architecture Explainers & Root-Cause Postmortems:**
   - **040 (Scientific/ML):** `doc:c11-040-0007195`/`0008342`/`0016688` (MRtrix3), `0000763`/`0000865` (Stan), `0017205`/`0000039` (Julia), `0009525`/`0007917`/`0004850` (PyTorch), `0000473` (HF ragged padding), `0015339`/`0006741` (PyMC3/Pyro), `0010439`/`0012425`/`0000130` (ROOT/RooFit), `0019371` (ITK), `0019839` (Dynare), `0013485` (QIIME2), `0004935`/`0013729` (AMBER/SIESTA), `0005675` (MATLAB), `0005105` (ROS), `0010993` (Gurobi), `0004373` (Tufte).
   - **015 & 065 (Databases & Query Engines):** `doc:c11-015-0013837` (`PSSDIAG`/DAC), `0003616` (Spark/Impala/Redshift benchmark), `0005933` (`innodb_force_recovery=5`), `0011237` (least-privilege SQLi defense), `0007769` (CQRS); `doc:c11-065-0019670` (4M-row PostgreSQL vs Oracle 19.1 `WindowAgg`/`DBMS_XPLAN` rewrite benchmark), `0003917` (SQL Server Key Lookups & `INCLUDE` covering indexes, 12.5ms->73µs), `0004110` (NCI hidden Clustering Key & `Constant Scan`), `0019554` (QuestDB ILP `SYMBOL` 256 hash-bucket internals), `0018285` (relational bidirectional graph `A < B` + inverted B-tree), `0015416` (Apex 50M `QueryLocator` + 12MB heap), `0009167` (JDBC `executeBatch()` DML-only), `0015317` (PowerShell `${col.column_name}` vs `$($col.column_name)`), `0001545` (Temporal `OUTPUT`).
   - **055 (GUI Internals):** `doc:c11-055-0011988` (Dianne Hackborn Android `Surface`/`SurfaceFlinger`/`Window`/`View`/`SurfaceView`/`Bitmap` stack), `0013063` (Swing EDT `Thread.sleep()` freeze + `Timer` modulo fix), `0000498` (iOS `UIView` `frame` vs `bounds` + out-of-bounds touch drop), `0008090` (`onmspointercancel` 5 triggers & 3-state contract), `0007380` (Win32 `RegisterHotkey`/`#UseHook` & Win7 Aero DWM `BitBlt` GPU sync), `0001390` (macOS borderless `NSWindow` `canBecomeKeyWindow`), `0010343` (PyObjC `NSOutlineView`), `0019720` (AppleScript API design), `0008173` (.NET CF windowless `Panel` double-buffering), `0012704` (Access `Me.Undo` vs Error 2046), `0015858` (MFC `PreSubclassWindow`).
   - **045 & 099 (Browsers & CMS — rare gems!):** `doc:c11-045-0000942` (Chrome HTTP 500 exponential-backoff formula & loopback vs Pow), `0003157` (Firefox 4.0b2 bug 418521 `blur`-event bookmark resurrection), `0002175` (HTTP/SPDY priority hints & XHR concurrency math), `0017088` (MathML vs MathJax debate), `0013171` (Tor Canvas anti-fingerprinting); `doc:c11-099-0006253` (WordPress Trac #43119 `media_handle_sideload()` `get_post(0)` global post `$time` bug + 4-step repro + exact patch).

2. **Substantive Tutorials, Textbooks, Design Specs & Official Manuals:**
   - **040:** `doc:c11-040-0005210`/`0005211` (LSTM), `0013783`/`0013788` (Real NVP), `0004067` (Firedrake DG CFL), `0000408` (Method of Lines), `0004772` (bifurcation), `0000335` (Interleaved Gradient Noise), `0006892` (Stata `.a`–`.z`), `0018520` (VTK), `0008369` (`mrgsolve`), `0011533` (`ggpp`), `0019209` (`dispRity`).
   - **015 & 065:** DB textbooks (`doc:c11-015-0002368`, `0011972`, `0009033`), official manuals (`doc:c11-015-0008242` SQL*Plus, `0009236` SQLite CLI, `0000601` Algolia, `0001395` Oracle 12c, `0007452` TASM; `doc:c11-065-0015560` EdgeDB/EdgeQL Sets, `0019364` MySQL C API `mysql_stmt_prepare()`, `0003148` SingleStoreDB `LAST_INSERT_ID`, `0001856` PG TOAST).
   - **025, 055 & 099:** Design/UX specs (`doc:c11-025-0013905` Primer empirical color-blind chart tests, `0000569` Sketch Symbols/Smart Layout, `0014392` PatternFly Empty State tokens, `0016269` UN CRPD / EU `EN 301 549` / `WCAG 2.0 AA`, `0010984` Win95 vs Win8 affordances, `0011825` Laura Klein); GUI docs (`doc:c11-055-0013144` `MONITORINFOEX`, `0014973` VS Breakpoints, `0013844` Android Drag-and-Drop, `0000435` `UISearchDisplayController`, `0002460` `NSProgressIndicator`); CMS/Sphinx docs (`doc:c11-099-0016942` Backdrop CMS Layouts, `0019433` Sphinx HTML Theming `inherit`/`pygments_dark_style`/3-level templates, `0007715` Sail `xhprof` CLI profiler defining `Count`/`iWT`/`eWT`/`iMem`/`eMem` and commands).

---

## 5. Borderline & Hard Cases (`1`) — Thin, Partial, or Mixed

Assign `1` when genuine domain value is capped by partiality, extraction loss, or localized slips:
1. **Fact-bearing unanswered bug reports & partial multi-part threads:** `doc:c11-040-0002937`, `0018454`, `0013501`; `doc:c11-045-0018520`; `doc:c11-055-0005959`, `0003798`; `doc:c11-099-0015837`, `0018707`.
2. **Code-, YAML-, formula-, or screenshot-stripped strong guides:** `doc:c11-040-0008655`, `0006595`, `0011798`; `doc:c11-025-0007926`; `doc:c11-045-0015626`; `doc:c11-055-0018106` (VPython), `0008429` (J2ME), `0012725` (Mac Toolbox), `0017421` (Kivy), `0013798` (Gtk2-Perl), `0012603` (Win32 `SendInput`); `doc:c11-099-0018067` (Drupal hierarchical taxonomy migration missing YAML/output), `0001579` (Craft CMS Assets docs with space-crushed Twig), `0009084` (WP Rig CSS custom properties).
3. **Partial damage, ASR typos, or localized code/math slips inside solid material:** `doc:c11-040-0000664`, `0008725`, `0017988`, `0019010`; `doc:c11-045-0008369` (Boomerang ASR), `0011035` (disk-vs-RAM cache slip); `doc:c11-055-0019904` (SWT `Three`/`ThreeItem` typo); `doc:c11-099-0000875` (`utf_strtolower()` thread with messy top paste).
4. **Accurate introductory overviews, admin guides & practitioner notes:** `doc:c11-025-0005558`, `0015342`; `doc:c11-045-0016598`, `0019628`; `doc:c11-099-0012115` (WP Posts vs Pages), `0017988` (MediaWiki template FAQ), `0017039` (WooCommerce/MaxMind/Klarna), `0018649` (Shopify Vintage sections), `0017927` (Act-On forms), `0019259` (disabling WP trackbacks/self-pings), `0019578` (Docebo hidden pages); `doc:c11-005-0014060` (ML/I), `0010166` (TensorFlow intro).

---

## 6. Cross-Shard Triage Map
- **`040` (Scientific/ML, 20% `0` / 30% `2`):** Reward specialist Q&A regardless of low `edu`; catch comment-swallowed code and math/API inversions.
- **`015` (DB Admin, 45% `0` / 16% `2`):** Drop exam brain-dumps, 5-day syllabi, SQL/Sales & ACID/chemistry PAA collisions, and spun essays; keep manuals, textbooks, and DBA postmortems.
- **`055` (GUI, 65% `0` / 13% `2`, no QA):** Almost zero LLM SEO; drop tiny unanswered SO asks and stripped-code stubs; keep EDT/layout/rendering/Win32/AppKit/Android internals.
- **`065` (SQL/Pandas, 71% `0` / 8% `2`, no QA):** Audit every SQL/Pandas/Hive snippet for semantic inversions (`df.loc` axis, `DROP TABLE`, `TOP 100 PERCENT`, `RLIKE`, `LAG()`); drop PAA collages and ChatGPT mashups; keep query-plan benchmarks and engine internals.
- **`025` (UX/UI, 80% `0` / 5% `2`):** Drop ChatGPT SEO, agency ads, and AI logo farms; mine for design-system specs, accessibility laws, and empirical UX studies.
- **`045` (Browsers, 76% `0` / 3% `2`):** Drop cookie policies, TripAdvisor splices, flamewars, and cookie/plugin myths; keep engine postmortems and privacy specs.
- **`099` (CMS/WP, 74% `0` / 2.4% `2`):** Lowest keep rate; drop affiliate/hosting blogs, theme listicles, bare theme tickets, and unsafe/spun PHP (`addslashes()`, `uninstall.php` myth); keep core bug reports with repro+patch, profiler/theming manuals, and clean CMS architecture docs.
