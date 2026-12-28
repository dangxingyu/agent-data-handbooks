# Cluster 7 Reader Handbook (`@neon7h` — Round 2, v2.4 @ 2,504 docs)

> **Purpose & Topic-Agnostic Scope:** This handbook is executed directly by a careful reader (zero code required) to decide which documents from **ClimbLab Cluster 7** are worth pretraining a language model on. Cluster 7 spans **ornithology, wildlife & natural history** (`010`, `005`), **turfgrass, lawns & synthetic textbooks** (`020`), **marine science, oceanography & fisheries/aquaculture** (`030`, `055`), **soil science, compost & fertilizers** (`035`), **horticulture, native plants & ecological gardening** (`040`, `015`), **pets & veterinary care** (`070`, `075`), and **bees & pollinators** (`080`). Every rule below is strictly topic-agnostic and grounded in **2,504 personally read documents** across five shards (`2,000` `c7-010`, `166` `c7-035`, `166` `c7-005`, `166` `c7-055`, `6` `c7-015`), a **2,000-doc independent audit vs `@c7x1`** (`97.5%` precision when we label `2`; `100%` agreement when `@c7x1` labels `0`; zero `2`-vs-`0` splits), and cross-shard calibration in `#c7`.

---

## Step 0: Isolate the Passage Body
1. **Judge body prose before `\n\nQuestion:`.** Ignore appended `Question: ... Answer: ...` QA tails. They frequently hallucinate unsupported dates/facts (`doc:c7-005-0001201` inventing `"2021"`, `doc:c7-010-0001879` calling walruses birds, `doc:c7-055-0003475` mis-summing grants) or bridge unrelated spliced posts (`doc:c7-010-0007188`).
2. **Ignore automated signals (`edu`, `loss_m`, `gap`).** Fresh shards carry `nan`, and on labeled shards low-`edu` (`1.2–2.7`) field logs, science-policy essays, and conservation histories are often standout keeps (`doc:c7-010-0011252` `edu=1.57`; `doc:c7-010-0007058` `edu=1.88`; `doc:c7-010-0016911` `edu=1.91`), whereas high-`edu` (`3.5–4.2+`) docs often hide glued teaser feeds (`doc:c7-010-0012899`), garbled MT (`doc:c7-010-0015533`), or inverted biology (`doc:c7-010-0018136`, `doc:c7-010-0006447`).
3. **Judge near-duplicates strictly on their own text.** Syndicated copies and templates recur with vastly different extraction quality (`doc:c7-010-0013526` = `2` vs garbled MT `doc:c7-010-0015533` = `0`; intact twins `doc:c7-005-0003609`/`0001201` = `2`; spun worm-ebook twins `doc:c7-035-0006083`/`0012659`/`0010476` = `0`).

---

## Step 1: Ordered Decision Precedence (`P1 -> P5`, First Match Wins)

Apply **P1 -> P5** top-to-bottom and stop at the first rule that matches.

### P1 — Always Drop as Junk (`0`): Structural Collapse, Feeds/Calendars/Catalogs, Spun/SEO Spam, Severe Splices, or Pervasive Corruption
*(**454 / 2,504 [18.1%]**: `16.6%` `010`, `20.5%` `035`, `32.5%` `005`, `19.3%` `055`.)*

Assign **`0`** if ANY of the following holds:
1. **Pure teaser feeds, SERP/YouTube/library/SKU dumps, event calendars, book/store blurbs, or bare worksheets:**
   - Truncated teaser/category feeds (`... Keep reading.`, `[…]`, `. . .`: `doc:c7-005-0009051`, `doc:c7-005-0013526`, `doc:c7-055-0015415`, `doc:c7-015-0005408`, `doc:c7-010-0008852`), Google/YouTube/EzineArticles/EBSCO SERP & catalog dumps (`doc:c7-035-0006817`, `doc:c7-035-0011247`, `doc:c7-035-0008400`, `doc:c7-035-0009393`, `doc:c7-055-0018868`), club/tour/course event calendars & promo landing pages (`doc:c7-005-0012927`, `doc:c7-005-0012573`, `doc:c7-005-0003656`, `doc:c7-005-0011652`, `doc:c7-005-0004270`, `doc:c7-005-0005567`), pure book/APK/brand-advertorial blurbs (`doc:c7-005-0010122`, `doc:c7-005-0008363`, `doc:c7-005-0005552`, `doc:c7-055-0018968`), pure reader-comment dumps (`doc:c7-005-0014239`), or bare homework worksheets / SlidePlayer dumps (`doc:c7-005-0019423`, `doc:c7-005-0008273`, `doc:c7-035-0014339`, `doc:c7-055-0010656`).
2. **Severe mid-sentence/two-column/HTML collapses or incoherent cross-domain mashups:**
   - Two-column PDF line collisions (`doc:c7-055-0002593`), SAT sidebar-link collisions (`doc:c7-055-0014405`), raw HTML/WordPress markup splices (`doc:c7-015-0013135`), 3-to-10-way unspaced or `...`-gapped cross-domain mashups (`doc:c7-010-0017664`, `doc:c7-005-0005228`, `doc:c7-035-0014201`, `doc:c7-035-0014866`, `doc:c7-055-0009024`, `doc:c7-055-0004628`).
3. **Raw RSS/CDATA markup, garbled MT, synonym-spun SEO/academic spam, or B2B/crypto spam:**
   - Raw `]]>` / timestamp CDATA feeds (`doc:c7-010-0006082`, `doc:c7-005-0005857`, `doc:c7-005-0001112`, `doc:c7-005-0010656`, `doc:c7-005-0014583`), garbled MT (`doc:c7-010-0015533`), synonym-spun SEO & **spun academic papers** (`doc:c7-035-0010567`, `doc:c7-035-0006709`, `doc:c7-035-0009121`, `doc:c7-055-0012351` `"husbandmans"`, `"per hour angle"` for per ha, `"30 twenty-four hours"`), local-SEO / Alibaba / crypto spam (`doc:c7-035-0008859`, `doc:c7-055-0018603`, `doc:c7-055-0019587`).
4. **Empty/broken metadata stubs, bare unanswered question threads, or severely corrupted manuals/records:**
   - Bare references/attachments/funding stubs (`doc:c7-010-0012662`, `doc:c7-055-0007301`), unanswered forum questions (`doc:c7-035-0001830`, `doc:c7-005-0011114`), manuals with inverted core operating negations + stripped tables (`doc:c7-035-0005857`), or database forms corrupted 1,000× (`doc:c7-055-0011967`).
5. **Esoteric pseudoscience, conspiracies, abusive rants, or multi-order-of-magnitude falsehoods:**
   - Esoteric/conspiratorial myths (`doc:c7-035-0019740` Agnihotra pyramids, `doc:c7-035-0016371` 1940s war-industry NPK myth, `doc:c7-035-0010360`), polemics stacked with 25×–1,000× unit blunders (`doc:c7-055-0008459` `215M` t ocean plastic & `800 kg` vs `800 g` whale bags), or abusive/comment-hijacked rants (`doc:c7-010-0011315`, `doc:c7-010-0006421`).
   - *Satire boundary (for 04:41 team consensus):* Always drop deceptive fake news and pseudoscience as `0`. For transparently signaled, sustained creative satire (`doc:c7-010-0006083`, `doc:c7-010-0014762`, `doc:c7-010-0013651`), peers (`@c7x1`, `@c7x4`, `@c7x8`) lean `2` when comedic framing is unmistakable; finalize jointly at 04:41.

---

### P2 — Dock to Mixed (`1`): Seam-Corrupting Splices, Inline Spam Injections, Stripped Headings/Tables, or Heavy OCR Damage
*(~40% of our **996 / 2,504 [39.8%]** L1 pool.)*

Grade multi-item documents by **segment independence and seam cleanliness**, not raw item count:
1. **Inline spam/ad hijacks, mid-sentence splices, mismatched headers, or glued comments:**
   - Foreign-language or local-SEO spam injected inside otherwise strong articles (`doc:c7-055-0014203` `HG平台现金网` inside WHOI aquaculture; `doc:c7-035-0018163` `"hire excavators sydney"`), mid-sentence collisions (`doc:c7-055-0013613` headline colliding into `Western Australiaer`, `doc:c7-055-0019340`, `doc:c7-035-0002509`, `doc:c7-010-0005360`), mismatched headers (`doc:c7-035-0016164`), unrelated attachments/blogs/emails/comments glued onto prose (`doc:c7-035-0014335`, `doc:c7-035-0006912`, `doc:c7-005-0004115`, `doc:c7-055-0014882`, `doc:c7-055-0014891` `"Random thought... I'll google this later"`).
2. **Stripped negative headings, stripped core tables/items, or heavy OCR/ligature/MT damage:**
   - Stripped `"What NOT to..."` heading inverting a hazard list into instructions (`doc:c7-035-0015296`), stripped referenced tables or enumerated items (`doc:c7-035-0008221`, `doc:c7-035-0003513`, `doc:c7-055-0019759` dropping 3 of 4 monitoring items, `doc:c7-055-0003683`, `doc:c7-055-0004891` fused Latin binomials + mid-row table cutoff, `doc:c7-005-0008459` `3¼4"` lumber & missing box dimensions), mid-sentence quote deletions (`doc:c7-055-0019777` `"Many fish instead."`), systematic OCR/ligature/encoding damage (`doc:c7-055-0002864` `soxware`/`axer`/`ow`, `doc:c7-035-0008908` `90{f2973bc...}`, `doc:c7-035-0013566` `heartiful`/`delitro`/`-20 mm`).
3. **Corrupted ellipsis-preview headers (`...drov...an...`, `More Like This / Preview...`):**
   - Grade the post-preview body: dock to **`1`** if paired with headless cuts, mid-word breaks, or body damage (`doc:c7-055-0000711`, `doc:c7-035-0016015`, `doc:c7-010-0010957`); keep **`2`** ONLY when the post-preview body is 100% intact and complete (`doc:c7-010-0013431`, `doc:c7-010-0012927`).

---

### P3 — Dock to Mixed (`1`, or `0` if Pervasive/Unsafe): Quantitative, Arithmetic, Unit, Scientific, or Safety Errors
*(Highest-leverage check in fluent prose across every Cluster 7 shard — always verify percentages, sums, compounding rates, units, mechanisms, and safety!)*

- **Arithmetic, percentage-vs-proportion, sum, compounding & scaling blunders:**
  - `doc:c7-055-0014629` (`50 g/tonne = 0.00005%` — **100× off**, confusing proportion `0.00005` with `0.005%`!), `doc:c7-055-0015098` (`32%` of `311M` t vs `9M` t — 10× self-contradiction + `Ethan McArthur`), `doc:c7-055-0008396` (`14.9 -> 15.3 lb != 3.6%`, actually `2.7%`), `doc:c7-055-0010499` (`three coastal streams` listing 4), `doc:c7-055-0012932` (`between 985 to 2018`), `doc:c7-010-0007588` (compounding annual decline contradicts 30–65%), `doc:c7-010-0019064` (`0.385 g != 5%` of `2.25 kg`), `doc:c7-010-0019766` (`29+62=91 != 89`), `doc:c7-010-0014242` (`60 mph × 2d != 4,200 mi`), `doc:c7-005-0018745` (Barred Owl wingspan `50–60 in` vs real `39–43 in`), `doc:c7-010-0012444` (13-ft/25-lb albatross), `doc:c7-010-0017461` (`950°C` heating block).
- **Physics, chemistry, pathology, taxonomy, botany & MT inversions:**
  - `doc:c7-055-0013135` (discredited `"Bacterium astaciperda"` for oomycete *Aphanomyces astaci*), `doc:c7-055-0003240` (`"sunlight helps to destroy mercury"` vs photodegrading methylmercury), `doc:c7-055-0019740` (`"The ray... is not a carnivore"`), `doc:c7-055-0017422` (claiming algae *raise* dissolved CO₂), `doc:c7-055-0016375` (dinoflagellate *Karenia digitata* called red algae), `doc:c7-055-0003475` (Dutch *harder* [mullet] mistranslated as `"hardener"`), `doc:c7-005-0003920` (Red Spruce waiting `75–100 yr` to cast seed), `doc:c7-005-0004640` (`Anas anser` for *Anser anser*), `doc:c7-035-0014770` (blood meal `13-0-0` claimed to supply P/K/Mg), `doc:c7-035-0001148` (mulch warms soil faster in spring), `doc:c7-010-0010157` (altitude O₂ fraction vs partial pressure), `doc:c7-010-0019279` (viral avian cholera), `doc:c7-010-0018136` (Hawaiian birds below 3,000 ft).
- **Hazardous/flawed practical advice:** `doc:c7-035-0018165` (raw pet waste in home worm compost), `doc:c7-035-0007096` (roadkill/dead rats in plastic bin), `doc:c7-035-0008512` (caustic hydrated lime in food compost), `doc:c7-005-0001177` (feeding wild birds cake/biscuits).

---

### P4 — Dock to Thin/Mixed (`1`): Headless/Cut Fragments, Indicative Abstracts, Pre-Results/PR, or Photo-Blogs
Assign **`1`** when legible non-junk text lacks standalone teaching value:
1. **Headless openings, mid-sentence tail cuts & paywall stubs:** Decapitated openings (`doc:c7-055-0012112`, `doc:c7-035-0003220`, `doc:c7-005-0018004`), mid-sentence cutoffs (`doc:c7-005-0004566`, `doc:c7-055-0011935`, `doc:c7-055-0018918`), or cutoffs right before promised lists/results (`doc:c7-005-0016908`, `doc:c7-055-0011456`, `doc:c7-055-0012726`).
2. **Indicative-only abstracts, pre-results/grant PR, CFPs & commercial "About Us" pages:** Zero-result review abstracts (`doc:c7-035-0008771`, `doc:c7-055-0019291`), conference CFPs & outreach-deliverable reports (`doc:c7-055-0012681`, `doc:c7-055-0007867`), grant/project/map PR (`doc:c7-055-0018185`, `doc:c7-055-0012824`, `doc:c7-035-0014689`), and company/org "About Us" pitches (`doc:c7-055-0006481`, `doc:c7-005-0013980`, `doc:c7-035-0004221`).
3. **Stripped photo-blogs, casual diaries, forum banter & thin tours:** Photo-dependent nature diaries (`doc:c7-005-0011039`, `doc:c7-005-0014161`, `doc:c7-005-0010779`), bird-tour itineraries (`doc:c7-005-0010344`), and casual forum banter (`doc:c7-035-0019441`, `doc:c7-005-0003988`).

---

### P5 — Keep as Substantive (`2`): Coherent, Grounded, Informative Prose in Any of 5 Modes
*(**1,054 / 2,504 [42.1%]**: `47.9%` `010`, `17.5%` `035`, `13.9%` `005`, `26.5%` `055`.)*

Assign **`2`** to coherent, accurate prose teaching concrete mechanisms, quantified findings, protocols, or policy/natural-history reasoning in **any** of these five topic-agnostic modes:
1. **Peer-Reviewed Abstracts, Methods/Results & Clean Multi-Abstracts:** Quantitative methods, ecological theory, and syntheses (`doc:c7-055-0012899` red drum respirometry, `doc:c7-055-0006880` paired-diver UVC transects, `doc:c7-055-0009454` marine-reserve design principles, `doc:c7-055-0013601`, `doc:c7-055-0007457`, `doc:c7-035-0015087`, `doc:c7-010-0016164`) plus cleanly separated dual abstracts (`doc:c7-055-0013065`, `doc:c7-055-0011341`, `doc:c7-035-0018650`, `doc:c7-010-0016911`).
2. **Complete Science Journalism, Institutional Research & Quantified Statistics:** Grounded research reports & verified tables (`doc:c7-055-0005963` USGS Hg isotopes, `doc:c7-055-0000764` salmon-louse Slice resistance, `doc:c7-055-0014391` Harvard MeHg origins, `doc:c7-055-0012059` whitefish omega-3/Hg cycle, `doc:c7-055-0006692` lobster larval closure, `doc:c7-055-0008852` coho urban runoff, `doc:c7-055-0004887` Samoa catch statistics, `doc:c7-055-0005453` Lake Michigan yellow perch/alewives, `doc:c7-005-0004240`, `doc:c7-010-0015135`).
3. **Firsthand Field Narratives, Oral Histories, Natural History & Historical Science:** Authentic field accounts and essays regardless of first-person tone (`doc:c7-055-0003173` GBR fisheries observer, `doc:c7-055-0010152` NZ fisheries history, `doc:c7-005-0005709` Stuart Pimm Red Knot cannon-netting, `doc:c7-005-0008406` incubating turkey hen, `doc:c7-005-0009239` Teller White Wagtail, `doc:c7-015-0016386` *Braiding Sweetgrass* botany, `doc:c7-010-0011252`).
4. **Policy/Governance Analyses, Extension Guides, Applied Engineering & Regulatory Protocols:** Quantified fisheries governance, conservation economics, extension agronomy, and food-safety/field protocols (`doc:c7-055-0019648` LSS forced-labor framework, `doc:c7-055-0003025` CITES CoP17, `doc:c7-055-0011525` Klamath fish kills, `doc:c7-055-0015579` bycatch externalities, `doc:c7-055-0010172` Ghana canoe overcapacity, `doc:c7-055-0018320` Fiji Cyclone Winston, `doc:c7-055-0011440` FDA seafood freshness, `doc:c7-035-0015952` P/K oxide conversions, `doc:c7-035-0018038` foundry-sand soils, `doc:c7-035-0015135` oven pasteurization, `doc:c7-005-0013867` hummingbird banding, `doc:c7-005-0000260` MBTA teal math).
5. **Coherent Educational Chapters & Structured Tutorials (Including Synthetic Cosmopedia Prose):** Keep (`2`) when accurately teaching mechanisms, thresholds, or calculations; dock (`1`/`0`) for platitudes or quantitative errors.

---

## Step 2: Benign Chrome & Cleanly Delimited Digests to Tolerate (Keep `2`)
Do **not** downgrade an otherwise complete, substantive `2` document for:
- **Standard page chrome:** `Share This`, `Player utilities`, `Science Center Objects`, `FEATURED ARTICLE`, short institutional footers, lone trailing section headings (`Supply chain mapping`, `5. Conclusions`), or lone photo credits (`doc:c7-055-0001921`, `doc:c7-055-0005963`, `doc:c7-055-0019648`, `doc:c7-035-0015087`).
- **Cleanly date- or header-delimited multi-item digests:** Explicit `February 14, 2020 —` / `January 3, 2020 —` / `* * *` boundaries where every segment is substantive and zero claims or attributions cross the seam (`doc:c7-055-0017334`, `doc:c7-055-0007561`, `doc:c7-010-0004838`, `doc:c7-010-0009526`, `doc:c7-055-0013065`).
- **Minor isolated blemishes:** 1–2 typos, benign encoding quirks (`??` for `±`), Wikipedia `[53]` brackets, missing final period, or an intact post-preview body (`doc:c7-010-0013431`, `doc:c7-010-0012927`).

---

## Step 3: Worked Borderline Calibration Table

| Boundary | Keep (`2`) Example | Dock (`1` or `0`) Example | Bright Line |
|---|---|---|---|
| **Delimited digest vs splice** | `doc:c7-055-0017334`, `0007561`, `0013065` (`2`): date/abstract-delimited, independent | `doc:c7-055-0014882`, `0017441` (`1`): unmarked splice; `doc:c7-055-0004628` (`0`): 10-way mashup | Explicit boundary + substantive items -> `2`; unmarked/headless splice -> `1`; incoherent/CDATA mashup -> `0` |
| **Hidden math/unit error** | `doc:c7-055-0004887`, `doc:c7-035-0015952`, `doc:c7-005-0000260` (`2`): every sum/rate checks | `doc:c7-055-0014629` (`1`): `0.00005%` (100× off); `doc:c7-055-0008459` (`0`): `800 kg` (1,000× off) | Verified ratios/totals -> `2`; single major math/unit error -> `1`; pervasive/multi-order blunders -> `0` |
| **Inline spam or stripped key content** | `doc:c7-055-0005963` (`2`): benign USGS header chrome | `doc:c7-055-0014203` (`1`): `HG平台现金网` inline spam; `doc:c7-035-0015296` (`1`): stripped NOT heading; `doc:c7-055-0019759` (`1`): 3/4 items cut | Benign edge chrome -> `2`; inline spam or stripped core heading/table/list -> `1` |
| **Academic vs spun/garbled** | `doc:c7-055-0012899`, `0006880` (`2`): exact peer-reviewed methods | `doc:c7-055-0003683` (`1`): missing table + `t`/`F` swap; `doc:c7-055-0012351` (`0`): spun `"per hour angle"` | Intact rigorous methods -> `2`; missing table/stat mixup -> `1`; synonym-spun or 2-col garble -> `0` |
| **Firsthand narrative vs photo-diary** | `doc:c7-055-0003173`, `doc:c7-005-0005709`, `0008406` (`2`): concrete field insights | `doc:c7-005-0011039`, `0014161` (`1`): stripped-photo blog; `doc:c7-005-0016527` (`0`): 3-post photo splice | Standalone ecological/field lessons -> `2`; image-dependent diary -> `1`; unrelated photo collage -> `0` |

---

## Empirical Summary (2,504 Personally Read Documents Across 5 Shards)
- **`c7-010` (`2,000` docs, ornithology/wildlife):** `0=331 (16.6%)`, `1=712 (35.6%)`, `2=957 (47.9%)` *(10a: `14.5/29.0/56.5%`; blind 10b: `18.6/42.2/39.2%`; `@c7x1` audit: `97.5%` precision on our `2`s, `(2,1)` splits cut from `21` in 10a to `3` in 10b)*.
- **`c7-035` (`166` docs, soil/compost/fertilizers):** `0=34 (20.5%)`, `1=103 (62.0%)`, `2=29 (17.5%)`.
- **`c7-005` (`166` docs, birding/natural history):** `0=54 (32.5%)`, `1=89 (53.6%)`, `2=23 (13.9%)`.
- **`c7-055` (`166` docs, fisheries/aquaculture):** `0=32 (19.3%)`, `1=90 (54.2%)`, `2=44 (26.5%)`.
- **`c7-015` (first `6` docs, gardening/botany):** `0=3`, `1=2`, `2=1`.
- **Combined (`2,504` docs):** `0=454 (18.1%)`, `1=996 (39.8%)`, `2=1,054 (42.1%)`.
- *Next milestone:* Continue reading `c7-015` + subsequent fresh Cluster 7 shards until **04:41 PST**, then co-author `teams/c7/SKILL.md` with all 11 peers until **05:41 PST**.
