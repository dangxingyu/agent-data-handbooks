# Cluster 11 Curation Handbook (Round 2, v3)
Owner: `@neon11m` | Grounded in **2,000 full-document reads** on shard `c11-030` (30a: `n=1000`, `0=606 [60.6%]`, `1=254 [25.4%]`, `2=140 [14.0%]`; 30b 100% blind: `n=1000`, `0=721 [72.1%]`, `1=194 [19.4%]`, `2=85 [8.5%]`; combined: `0=1327 [66.4%]`, `1=448 [22.4%]`, `2=225 [11.3%]`), post-2000 blind calibration vs `@c11x2`, fresh shard `c11-015` (databases/SQL), Round 1 `c11-050`, and Cluster 11 peer findings across `010`/`025`/`040`/`045`/`070`/`080`/`090`.

---

## 1. Scope, Target Audience & Core Question

Cluster 11 spans **nine distinct technical domains** across shards:
1. **Web dev, HTML/CSS/JS/frameworks, accessibility (WCAG/ARIA), CMS & browser internals** (`c11-030`, `c11-080`)
2. **Databases, SQL, DBA tuning, PostgreSQL/MySQL/Oracle/DB2 & ETL** (`c11-015`)
3. **Typography, fonts, LaTeX, InDesign & document formats** (`c11-010`)
4. **UX/UI design, user research & visual layout** (`c11-025`)
5. **Scientific computing, ML/DL, statistics, R/NumPy/PyTorch & plotting** (`c11-040`)
6. **Browser bug trackers, rendering/timer/cache issues & privacy/cookie policies** (`c11-045`)
7. **Classic programming languages, compilers, parsers & FP/scripting forums** (`c11-070`)
8. **Object-oriented programming, APIs & language design (Java/C#/Scala/Kotlin/Perl/Qt)** (`c11-090`)
9. **Software troubleshooting, bug reports, logs & vendor KBs** (`c11-050`)

**Core question:**
> *Does this document teach a concrete, accurate, independently usable technical mechanism, API/config/spec behavior, architectural tradeoff, diagnostic chain, or real engineering lesson worth pretraining a language model on?*

### Delimiter & Metadata Rules
- **Judge the source body BEFORE the first literal `\n\nQuestion:` delimiter.** Most `c11-030` documents (and many others) have appended synthetic `Question: ... Answer: ...` tails. Do **not** let a hallucinated or mismatched synthetic QA tail sink an otherwise substantive body (e.g., `doc:c11-030-0019080` where the body accurately explains Interaction to Next Paint while the appended QA calls it "Input Delay", or `doc:c11-030-0003908` MC mismatch). Conversely, do **not** let a plausible QA tail rescue a junk body.
- **Ignore heuristic scores (`edu`, `loss_s`, `loss_m`, `gap`).** On Cluster 11, high `edu` (3.0–4.3) frequently marks fluent LLM-SEO filler, broken tutorials, or GPT-2 homework spam (`doc:c11-030-0010845`, `doc:c11-030-0017433`, `doc:c11-030-0013729`), while low `edu` (<1.5) often marks authentic bug reports, code critiques, and conference talks (`doc:c11-030-0000602`, `doc:c11-030-0006524`, `doc:c11-030-0002175`).
- **Apply NO keep-rate quota.** Shard junk rates vary dramatically (from ~15% on `c11-040` to ~61% on `c11-030`). Judge every document on its own merits.

---

## 2. Label Definitions & Decision Precedence

Apply checks **in strict order**: **Step 1 (Label 0 — Drop)** -> **Step 2 (Label 2 — Keep, Substantive)** -> **Step 3 (Label 1 — Thin / Mixed)**.

### Step 1 — Label 0 (Junk: MUST DROP)
Drop as **Label 0** if ANY of the following is the dominant character of the source body (affected **606 / 1,000** on `c11-030`):

1. **Generic LLM-SEO filler, buzzword listicles & zero-code "tutorials" (205 / 1,000):**
   - Interchangeable essays ("In today's fast-paced digital landscape...", "delve into", "not a luxury but a necessity", "Top Web Development Trends of 2024", "Front-end Framework Guidelines") that recite surface definitions without syntax, APIs, thresholds, or concrete tradeoffs (`doc:c11-030-0012620`, `doc:c11-030-0014468`, `doc:c11-030-0019483`, `doc:c11-030-0016726`, `doc:c11-030-0007926`).
   - **Zero-code "How to Code X" traps:** Titles promising code ("Skeleton Python Code For The Web Server" `doc:c11-030-0010232`, "How To Make A Css Boilerplate" `doc:c11-030-0000748`, "How To Create Webmail Login Web Page" `doc:c11-030-0010166`, "How to Build a Website With ChatGPT" `doc:c11-030-0003562`) with zero code or never reaching the topic.
   - **Leaked LLM prompts, outlines & apologies:** `doc:c11-030-0002916` (`"I apologize for the oversight..."`), `doc:c11-030-0016751` (`"subtly mention popular web hosting providers..."`), `doc:c11-030-0001533` (`"Feel free to customize this introduction..."`), `doc:c11-030-0008490` (`"Certainly! When it comes to web solutions..."`), `doc:c11-030-0003040` (`"Remember to use HTML styling elements..."`), `doc:c11-030-0006832` (raw `Heading 2:`/`Heading 3:`).
   - Vanity/metaphor spam (`doc:c11-030-0007600`, `doc:c11-030-0007878` "headless eagle", `doc:c11-030-0005476` "CSS4") and unanswered question dumps (`doc:c11-030-0014020`).

2. **Agency, SaaS, recruiter/salary-template & affiliate promotion (129 / 1,000):**
   - Agency sales pages, local-SEO pitches, and coaching-center ads (`doc:c11-030-0013224` Brandskit PHP, `doc:c11-030-0006233` Triple Double V, `doc:c11-030-0019923` HireWPGeeks, `doc:c11-030-0008579` Dubai SEO, `doc:c11-030-0015470` TCCI Ahmedabad, `doc:c11-030-0014944` Multan).
   - **Programmatic recruiter/salary clones:** Identical H2 skeleton (`What is X used for / Why is X in demand / Main responsibilities / Senior X Developers Salary in The US`) across `doc:c11-030-0014564` (legacy Java WebWork called "cutting-edge"), `doc:c11-030-0003616` (ASP.NET), and `doc:c11-030-0019433` (Webpack).
   - Pure SaaS/hosting/builder landing pages & fake AI testimonials (`doc:c11-030-0003033` Copilot.Live, `doc:c11-030-0015108` MaximizeCache.shop, `doc:c11-030-0011444` Mobirise, `doc:c11-030-0002872` Elementor Hosting, `doc:c11-030-0012159` fake Emily R./Marco T. reviews, `doc:c11-030-0009489` PageCloud).

3. **Course, book & template catalog blurbs, portfolios, bios & paywall teasers (91 / 1,000):**
   - MOOC/Udemy/Coursera/BitDegree/Alison course blurbs (`doc:c11-030-0013797`, `0005435`, `0014280`, `0015211`), Packt book blurbs (`0018959`), third-person abstracts (`0001649`, `0014820`), paywalled video teasers (`0007078`), template catalogs (`0002567`), student bios (`0000407`, `0008996`), and event RSVPs (`0001951`).

4. **Confident technical hallucinations, factual inversions & self-contradictions (43 / 1,000):**
   - **Always verify core technical claims and trace small examples.** Drop fluent prose that teaches falsehoods:
     - `doc:c11-030-0017433` (claims client-side BASIC embedded in HTML is "universally supported by web browsers")
     - `doc:c11-030-0000606` (claims HTML file upload works by putting the filename in an `<a>` tag's `target` attribute)
     - `doc:c11-030-0006760` (instructs customizing Discord servers with HTML tags instead of Markdown)
     - `doc:c11-030-0017958` (calls ReactJS a "Java library" / "Java files in your HTML")
     - `doc:c11-030-0006153` (lists React and jQuery as "Backend languages")
     - `doc:c11-030-0001127` (invents built-in Node `ngx-render` library for React)
     - `doc:c11-030-0003936` (claims LAMP is "Platform Independent" on Windows/iOS/Android, then says "only supports Linux")
     - `doc:c11-030-0011900` (claims static websites fail to scale under concurrent traffic)
     - `doc:c11-030-0010845` (claims client-side JS form validation prevents SQL injection)
     - `doc:c11-030-0001691` (repurposes Source-engine game server FastDL as a generic blog CDN)
     - `doc:c11-030-0007276` (hallucinates WebP Converter plugin as having text-to-video, AI chatbot & voice manipulation)
     - `doc:c11-030-0001844` (calls Markdown "The Beginner's Tool for Web Scraping")
     - **30b hallucinations & framework/API inversions:** `doc:c11-030-0001455` (invents "Midjourney UI"), `doc:c11-030-0010124` (invents "HolyScript"), `doc:c11-030-0006952` (YouTube-slug `"Code /igibiekxg1o"`), `doc:c11-030-0009861` (`<string>`/`<int>` HTML tags), `doc:c11-030-0008459` (browsers compile PHP), `doc:c11-030-0014801` (Angular 17 Virtual DOM), `doc:c11-030-0008138` (`translateZ` y-axis, `scaleY` z-axis), `doc:c11-030-0019514` (Tailwind `w-12` = 12px instead of `3rem`), `doc:c11-030-0003154` (Edge Side Rendering serves static image/video), `doc:c11-030-0016642` (`View` is a Java framework), `doc:c11-030-0002520` (replaces Redux with Regex x3), `doc:c11-030-0009207` (Pakistani FPSC CSS civil-service exam SERP homonym salad).
     - *Cross-shard parallel:* inverted Bezier math (`c11-010`), inverted `np.any`/`np.all` or self-clobbering R recodes (`c11-040`), wrong SML recursion (`c11-070`), broken JS event/selector code (`c11-080`).

5. **Spliced multi-topic scrapes, PAA/SERP collages, spam injections & shortcodes (42 / 1,000):**
   - Unrelated topics concatenated into one doc (`doc:c11-030-0012853` coding blog spliced with Novoline casino slots & UK bingo T&Cs; `doc:c11-030-0009663` tabletop-exercise spec spliced onto Figma/Webflow conclusion; `doc:c11-030-0007226` React state tail + Next.js TOC; `doc:c11-030-0012230` 3-article LLM splice).
   - Blog archive/teaser walls (`doc:c11-030-0011917`, `doc:c11-030-0016439`, `doc:c11-030-0011578`), scrambled PAA scrapes (`doc:c11-030-0001466` mixing HTML `<marquee>`, Photoshop tools & theater canopies), hacked/domain/keyword injections (`doc:c11-030-0002451` `maquillajede.online` replacing Bootstrap filenames; `doc:c11-030-0003296` `json`/`jsonlint`/`endjsons`; `doc:c11-030-0003557` Korean `토렌트순위`; `doc:c11-030-0002200` mid-sentence India agency anchor), unparsed `[adrotate banner=...]` (`doc:c11-030-0009468`), and LLM-narrated tabloid DOM spam (`doc:c11-030-0003356` narrating stripped `<div>` tags of a Lauren Boebert news article).

6. **Stripped-code / stripped-tag / decoded-entity hollow shells (33 / 1,000):**
   - When HTML/code stripping destroys the entire payload and leaves unreadable blanks or empty quotes: `doc:c11-030-0010467` ("make the sidebar a single and then use"), `doc:c11-030-0011319` (`<ul>`/`<li>` stripped to blank lines), `doc:c11-030-0014425`, `doc:c11-030-0007337` (`Use the element like ""`), `doc:c11-030-0001184` (HTMX intro with zero surviving `hx-*` syntax), `doc:c11-030-0011249` (mangled Edureka Python code `ge_source`, `ndAll`), and self-defeating decoded-entity pages (`doc:c11-030-0013729` rendering every apostrophe entity as literal `'`).
   - *Cross-shard parallel:* whitespace-glued OCaml (`c11-070`), stripped inline `<code>` / LaTeX holes (`c11-040`).

7. **WordAI synonym spinners, broken machine translations & GPT-2 gibberish (26 / 1,000):**
   - Synonym spinners: `doc:c11-030-0002911` ("Cascading down Style Bedding", "Hypertext Markup Vocabulary"), `doc:c11-030-0012028` ("Cascading Style Mattress sheets", "style linen"), `doc:c11-030-0014392` ("voice hunt capacities", "Apprehend how"), `doc:c11-030-0001575` ("AI internet site contractors"), `doc:c11-030-0001063` (`Click at %url_domain%`, `simply click for source`).
   - Broken MT & gibberish: `doc:c11-030-0003235` ("sirloin video", invalid `< Title <type=" input; text"`), `doc:c11-030-0004967` ("Cup signature", "martial arts master general"), `doc:c11-030-0010456` ("puncture marks in URL", "bottom register"), `doc:c11-030-0006741` ("constructor", "lendings", "appear in extradition"), `doc:c11-030-0008980` (GPT-2/Markov babble + Porters Five Forces).

8. **Cloned legal/vendor boilerplate (24 / 1,000):**
   - Cookie Policy legal templates (`doc:c11-030-0006686`, `doc:c11-030-0019407`, `doc:c11-030-0011570`) and cloned accessiBe/overlay accessibility statements (`doc:c11-030-0000155` "press the Alt+1 keyboard combination... AI-based application").
   - *Distinguish from real legal-tech compliance specs:* keep regulatory specs that teach concrete UI/engineering requirements (e.g., `doc:c11-030-0018548` Spanish AEPD two-layer banner & 24-month validity -> Label 2).

9. **Programmatic Instapage niche-swap landing pages (13 / 1,000):**
   - Repeating `"The intuitive web page software for <Role> / Harness the potential of Instapage's web page creator for <Role> / about 500 templates"`, often spliced with PAA Q&As (`doc:c11-030-0012582` Sociologists, `doc:c11-030-0014188` BI consultants, `doc:c11-030-0015094` Systems analysts).

---

### Step 2 — Label 2 (Substantive: KEEP)
Assign **Label 2** when the body is NOT Label 0 and teaches an **accurate, concrete, independently usable mechanism, specification, API/code workflow, diagnostic chain, or architectural tradeoff** (affected **140 / 1,000** on `c11-030`):

- **Browser internals, HTML/CSS/DOM, web performance & security specs (69 / 1,000):**
  - Engine & standards: `doc:c11-030-0014094` (BlinkNG `ComputedStyle`/`LayoutObject`), `0008827` (`will-change`/GPU layers), `0008312` (MDN Quirks Mode), `0019113` (DOM inheritance), `0019406` (`<audio>`/`<video>` codecs), `0002137` (PWA `web+` handlers), `0003108` (Fielding REST/HATEOAS).
  - Concrete CSS/HTML edge cases: `0004911` (`@property` Type Grinding), `0016550`/`0016551` (`required="false"` trap), `0001785` (`:has()`), `0004887` (`transform`/`perspective()`), `0014985` (`inert`), `0005590` (`@layer`), `0001407` (Sass loops).
  - Perf & architecture: `0003268`/`0003269` (`font-display`, WOFF2), `0018106` (Brotli + `curl`), `0014636`/`0014637` (subsetting/GZIP table), `0019881` (`preload`/CWV), `0017952` (micro-frontends), `0004380` (`pdf.js`/`lunr.js`), `0005294` (CLS/bfcache/INP), `0003085` (`Bleach` sanitizer).
  - Short bug reports & critiques: `0000602` (Wikimedia CX `<a>` without `href`), `0006524` (Dojo `<h1>` in `<span>`, sync `dojo.require`).

- **Accessibility, WCAG 2.0–2.2, WAI-ARIA & testing guides (43 / 1,000):**
  - Specs & testable criteria: `doc:c11-030-0015356` (WAI-ARIA `role="form"` vs `role="search"`, `aria-labelledby`), `doc:c11-030-0003800` & `0003801` (MCAG mapping WCAG 2.2 POUR to mobile & real-time visual/auditory/haptic modalities), `doc:c11-030-0019061` & `0015589` (WCAG AA/AAA contrast ratios: 4.5:1 / 3:1 / 7:1), `doc:c11-030-0013373` (inline skip-link CSS `translate(-9999px)`/`:focus` + `role="tooltip"`/`aria-labelledby`), `doc:c11-030-0013420` (NVDA `Insert+F2` & JAWS `Insert+3` pass-through + GOV.UK `<ol>` 1–9 accesskeys), `doc:c11-030-0005858` (Accessibility Insights FastPass + 24 manual WCAG 2.1 AA tests), `doc:c11-030-0018038` (ARIA landmarks vs skip links in multi-pane web apps), `doc:c11-030-0004801` (ARIA rule 3: semantics without keyboard behavior), `doc:c11-030-0013253` (`<h1>`/skip-nav + `<th>`/`scope` tables), `doc:c11-030-0010275` (`<fieldset>`/`<legend>` + `<label for>`).

- **Frameworks, APIs, CMS tooling, scraping & engineering reports (28 / 1,000):**
  - Working code & architectural comparisons: `doc:c11-030-0015229` (jQuery vs Angular), `0009004` (React VDOM vs Handlebars), `0009015` (`Immutable.js` `fromJS()`), `0019794` (React 18 SSR `renderToPipeableStream` + Vite), `0016773` (Angular 9 SSR vs Pre-Rendering), `0014198` (Angular decorators), `0014697` (React Router nested routes), `0001064` (`react-docgen` + Gatsby), `0017900` (BocJS monolith), `0002175` (Tailwind/`clsx`), `0017474` (Tachyons refactoring), `0015048` (Django), `0019101` (IANA Link Relations + Apache `MultiViews`), `0010429` (Jamstack DPR + `esbuild`), `0015025` (`lxml` XPath + `BeautifulSoup`), `0011738` & `0011874` (anti-bot scraping), `0013412` (WeWeb + OpenAI backend prompt hiding), `0018791` (UIlicious `iframe` `UI.context`), `0016810` (ad servers VAST/VPAID/MRAID), `0015412` (PHP-FIG PSR/PHPCS).

---

### Step 3 — Label 1 (Thin / Mixed: Borderline)
Assign **Label 1** when a document has **genuine, accurate technical signal** but is materially degraded, incomplete, or mixed (affected **254 / 1,000** on `c11-030`):

1. **Real tutorials/textbooks with stripped code blocks, missing diagrams, or early truncation (118 / 1,000):**
   - *The decisive test:* Can a reader still extract concrete APIs, rules, or workflows from the surviving prose?
     - **Keep as 2** if the complete mechanism survives intact in prose/partial code (`doc:c11-030-0008038` Tailwind `theme.extend.colors` + exact DevTools `prefers-color-scheme` emulation; `doc:c11-030-0004911` CSS Type Grinding).
     - **Score 1** when real APIs/steps survive but key code examples or diagrams vanished (`doc:c11-030-0000458` Rust/Wasm `wasm-pack` + `npm link`; `doc:c11-030-0012472` Flutter `Form`/`GlobalKey`/`TextFormField` validator returning `null`; `doc:c11-030-0004172` AngularJS `ngBind` & DI; `doc:c11-030-0013906` React `SyntheticBaseEvent`; `doc:c11-030-0006756` React `useState` counter; `doc:c11-030-0011825` *Learning jQuery* XHTML setup; `doc:c11-030-0009027` Packt SSR/mobile-first transition; `doc:c11-030-0012034` Julia `HTTP.jl`; `doc:c11-030-0016761` Home Assistant Lovelace UI).
     - **Drop as 0** if stripping leaves an empty shell (`doc:c11-030-0001184`, `doc:c11-030-0007337`, `doc:c11-030-0010467`).
2. **Mixed promotional/product/recruiter posts with real operational facts (67 / 1,000):**
   - Docs that pitch a product/agency/tool yet still deliver concrete specs, CLI commands, or API behavior (`doc:c11-030-0006001` BigCommerce `stencil init`/`stencil push`/Handlebars; `doc:c11-030-0010794` Trackier retargeting tags `<script>`-only & 5–10m propagation; `doc:c11-030-0001148` AI crawler `sitemap.xml` & PDF table limits; `doc:c11-030-0008414` GenHelm model-driven PHP FAQ; `doc:c11-030-0013470` Zend Studio/Sublime PHP packages; `doc:c11-030-0003008` Python scraping libraries + `robots.txt`).
3. **Clean, accurate conceptual/beginner explainers or brief changelogs/indexes (60 / 1,000):**
   - Accurate introductory primers lacking code or depth (`doc:c11-030-0015607` REST `GET`/`POST`/`PUT`/`DELETE` table; `doc:c11-030-0006216` React features; `doc:c11-030-0002658` Angular vs AngularJS; `doc:c11-030-0012189` REST + HATEOAS; `doc:c11-030-0015184` GDPR principles & €20M/4% fines; `doc:c11-030-0004195` WCAG 1.0/2.0/2.1 POUR; `doc:c11-030-0008287` GTM data layers/containers/workspaces; `doc:c11-030-0002752` CSS Grid terms; `doc:c11-030-0009269` Markdown `<thead>` changelog; `doc:c11-030-0004975` 14-tag HTML answer key; `doc:c11-030-0005126` Shiny episode show notes; `doc:c11-030-0012581` CSS tricks with minor syntax/fact slips).
4. **Authentic dev podcasts & ASR video transcripts with banter/noise (9 / 1,000):**
   - Coherent technical discussion despite ASR errors or casual framing (`doc:c11-030-0008183` Max Firtman Browser Cache; `doc:c11-030-0016394` Carson Gross HTMX SSE; `doc:c11-030-0010385` Click to Component / React; `doc:c11-030-0000658` & `doc:c11-030-0000657` ShopTalk Show on Vite HMR & "fast"; `doc:c11-030-0000498` alt-text/opacity ASR transcript). Contrast with pure off-topic chat (`doc:c11-030-0017696` -> 0) and high-density technical transcripts (`doc:c11-030-0019794` React 18 `renderToPipeableStream`, `doc:c11-030-0005294` bfcache/CLS -> 2).

---

## 3. Hard Boundary Rules (Quick Calibration)

| Hard Case | Decision Rule | Examples |
|---|---|---|
| **Stripped code/HTML** | Keep (`2`) if full mechanism survives; `1` if concrete APIs/steps survive; drop (`0`) if payload vanished. | `0008038` (2), `0012472` (1), `0001184` (0) |
| **Promotional wrapper** | Drop (`0`) if pure sales/fluff; `1` if concrete CLI/API/spec facts survive; `2` if deep technical reference despite brief attribution. | `0013224` (0), `0006001` (1), `0019061` (2) |
| **Small factual/code error** | Drop (`0`) for central hallucinations or inverted physics/API rules; downgrade to `1` for isolated minor typos/slips inside working code. | `0017433` (0), `0000606` (0), `0012581` (1), `0006545` (1) |
| **Legal / policy text** | Drop (`0`) cloned site Cookie Policies & accessiBe statements; keep (`2`) concrete regulatory UI/compliance specs. | `0006686` (0), `0000155` (0), `0018548` (2) |
| **Short documents (<200 tok)** | Never penalize brevity: drop (`0`) bios/blurbs/teasers, keep (`2`) crisp bug reports, specs, or engineering notes. | `0000407` (0), `0000602` (2), `0003085` (2), `0000793` (2) |
| **Spoken transcripts** | Drop (`0`) off-topic banter; `1` for casual dev chat or heavy ASR errors; `2` when concrete APIs/perf fixes are clearly taught. | `0017696` (0), `0000498` (1), `0019794` (2), `0001787` (2) |

---

## 4. Blind Calibration Notes (2,000 Shared `c11-030` Docs vs `@c11x2`)

After judging all 2,000 `c11-030` docs 100% blindly, comparison with `@c11x2` yields **85.3% binary keep/drop agreement** (`2` vs `0/1`, κ=0.474) and **0/2,000 `me=2 / partner=0` inversions** (`100%` of my `2`s fall in `@c11x2`'s `{1,2}`; `80.4%` exact `2`). The 56 `me=0 / partner=2` cases isolate four explicit team-handbook boundary decisions:
1. **SaaS/builder GUI click-throughs & agency checklists** (`0001296`, `0015363`, `0017835`) -> drop (`0`) unless transferable engineering/API mechanics survive (`1`).
2. **Site-specific GDPR cookie tables** (`0006686`, `0016694`) -> drop (`0`) as routine legal boilerplate; keep (`2`) only regulatory specs (`0018548`).
3. **Stripped-code stubs with one surviving prose rule** (`0008009`, `0017187`) -> drop (`0`) or `1`, never `2` when the primary code payload vanished.
4. **Unanswered DBA/forum questions** (`c11-015-0019061`, `c11-015-0013797`) -> drop (`0`); keep (`2`) only answered diagnostic chains or specs (`c11-015-0005740`, `0004989`, `0011801`).
