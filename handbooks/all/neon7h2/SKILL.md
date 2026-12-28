---
name: climblab-c7-curation
description: Pretraining data curation handbook for ClimbLab Cluster 7 (marine/earth science, soils/composting, ornithology/birding, fisheries/aquaculture, gardening/horticulture, ecology, wildlife, pests, and pet care). Grounded in 2,500 directly audited documents across five Cluster 7 shards (c7-030, c7-035, c7-005, c7-055, c7-015), a 2,000-doc blind inter-annotator audit with @c7x3, and Cluster 7 peer calibration (v4).
---

# ClimbLab Cluster 7 Pretraining Curation Handbook (v4)

You are evaluating unseen documents from **ClimbLab Cluster 7** for language model pretraining. Cluster 7 spans **marine/earth science, fisheries/aquaculture, soils/composting, ornithology/birding, gardening/horticulture, ecology, wildlife, pests, pollinators, and pet/veterinary care**, plus occasional out-of-domain web pages. **Keep only `2`.**

**Core Principle:** Read the **entire document** and ask: *What accurate, self-contained knowledge, reasoning, mechanism, procedure, or distinctive writing does a reader actually gain from these words alone—and what errors, clutter, or distortions come along with it?* Never judge by topic familiarity, `edu` score, token length, perplexity, or a fixed keep quota—true `2` density varies **nearly 2× across sub-domains** (audited across 2,500 docs: **`c7-055` fisheries 42.8% `2`**, **`c7-030` marine 39.2%**, **`c7-035` soils 30.1%**, **`c7-005` birding 22.9%**, early **`c7-015` gardening <10%**).

---

## 1. Pre-Evaluation Protocol (Always Apply First)

1. **Separate body text from appended synthetic QA tails.** Many documents end with `\n\nQuestion: ... Answer: ...` pairs. Judge the source body independently: do not penalize a clean body when an appended quiz reverses a fact or invents names (`c7-030-0016088`, `c7-005-0009436`, `c7-005-0000831`), and do not credit facts that appear only in a detached answer (`c7-030-0013209`). If the quiz itself *is* the worked lesson (`c7-030-0017743` keep vs `c7-030-0017744` conflating 83% and 83 cases -> `1`), evaluate the lesson as a whole.
2. **Distrust surface polish, low loss, and high `edu` scores.** Fluent, high-`edu` prose hides fatal physics/chemistry inversions, fabricated history, gambling/spam backlinks, or WordAI spins (`c7-030-0001994` `edu=4.13`, `c7-030-0014405` `edu=4.00`, `c7-030-0013340` `edu=4.16`). Conversely, unpolished field logs, amateur forums, and short captions can carry crisp mechanisms (`c7-030-0019563`, `c7-030-0003762`, `c7-005-0010572`).
3. **Actively verify signs, units, denominators, physics, and biology.** Always sanity-check:
   - **Signs & acid–base:** `pH = -log[H+]` (higher `[H+]` = lower pH = more acidic; dropping pH = *increasing* acidification), acid-soil Fe/Al/Mn *solubility* increases at low pH, aragonite `Ω >= 0`.
   - **Magnitudes, fractions & units:** hydrostatic pressure (~1 atm/10 m), `1.5 °C = 2.7 °F` (not `1.8 °F`), `1 cu yd = 27 cu ft`, `million` vs `billion` (1,000×), `ducklings / eggs` (not `eggs / ducklings`), `% of seafood lost` vs `% of all global food waste`, `% share` vs `% growth rate`, and viscous-friction thermodynamics.
   - **Taxonomy, range & chemistry:** bacteria vs fungi (*Rhizobium* is a bacterium), endemic species vs hybrids, lean vs fatty fish (cod is lean), bird eye/plumage/range/ESA-listing accuracy.
4. **Apply the three-level rubric consistently** *(2,500 audited docs: `0`=666 [26.6%], `1`=891 [35.6%], `2`=943 [37.7%]; 2,000-doc blind audit vs `@c7x3` had **0/2,000** `me=2/peer=0` inversions, **100%** [63/63] 30b `peer=0` recall, and **98.7%** [298/302] 30b `me=2` confirmation)*:
   - **`2` (Substantive — Keep):** Coherent, trustworthy prose delivering concrete mechanisms, empirical findings, quantitative comparisons, actionable procedures, or developed reporting/narrative that stands on its own with only peripheral defects.
   - **`1` (Thin or Mixed — Drop/Borderline):** Intelligible and partially useful, but introductory/thin, pre-results or promotional, cut off before key results, heavily diluted by unrelated splices/footers, or weakened by localized factual/unit/OCR/MT flaws.
   - **`0` (Junk — Drop):** Corrupted extraction, synonym-spun essay mills/WordAI, severe MT, SERP/PAA/teaser/directory soup, pure ads/crypto/gambling/domain-injected spam/book-catalogs/event calendars, unanswered quiz/cloze farms, fabricated AI hallucinations, zero-fact SEO filler, or core physics/chemistry/math/biology inversions.

---

## 2. What Earns `2` (Substantive — Keep)

Keep documents delivering verifiable specifics, causal mechanisms, empirical evidence, or reproducible guidance across six archetypes:

1. **Primary Research, Abstracts, Theses & Technical Reviews:**
   - Complete abstracts, Methods, Results, Discussions, or peer-review exchanges with taxa, sample sizes, instruments, statistics, or mechanisms—including candid null results (`c7-030-0001393`, `c7-030-0014797`).
   - Anchors: Congo Canyon 900-km ADCP turbidity currents (`c7-030-0018833`), TMI+LIARv2 `TA0` (`c7-030-0007172`), mixed-layer heat budget (`c7-030-0012573`), UVP5 global zooplankton `0.403 PgC` (`c7-030-0013861`), USDA soil-P pools & Olsen/Bray-1/Mehlich 3 (`c7-035-0002613`), tropical forest organic-P phosphatase hydrolysis (`c7-035-0004724`), biochar Mo vs flavonoid N-fixation (`c7-035-0007973`), triplefin `MMR/SMR/Scrit` respirometry (`c7-055-0018355`), 22-group southern Humboldt `Ecopath/Ecosim` (`c7-055-0006315`), Sargasso Sea eel leptocephali 1983/85 vs 2011 (`c7-055-0009248`), Atacama power-plant thermal RAS cobia (`c7-055-0005183`), catfish microsatellite PCR/FSTAT (`c7-055-0013588`), gray snapper Yucatan/inner-shelf connectivity (`c7-055-0017840`), and *HortTechnology* 4-study digest (`c7-015-0001972`).
2. **Operational Field Logs, Engineering Protocols, Standards & Practical Guides:**
   - Field protocols, instrumentation specs, agronomic/composting/drainage/birding manuals explaining *how* systems work, fail, or get calibrated.
   - Anchors: WHOI MicroCAT mooring (`c7-030-0016911`), NOAA DropCam/XBT/CTD (`c7-030-0000866`), container-media rewetting (<35% pine-bark hydrophobicity, humic granules, nonionic surfactants, `c7-035-0012932`), sanitary-engineering composting C:N/sizing/pH 5->8.5 (`c7-035-0016021`), ASTM D6400 90% CO2 math (`c7-035-0012048`), Solvita CO2 respiration (`c7-035-0001827`), herringbone soil drainage (`c7-035-0004684`), EM1 Bokashi field manual (`c7-035-0011518`), SFBBO 3-phase mist-net banding (`c7-005-0014633`), and USGS Common Loon FAQ (`c7-005-0019984`).
3. **Grounded Science Journalism, Conservation Demography & Policy/Economic Analyses:**
   - Reporting naming researchers, methods, quantities, mechanisms, tradeoffs, and governance details.
   - Anchors: Bering Sea crab OA (`c7-030-0006630`), shipping-scrubber ecotoxicity (`c7-030-0017113`), 1880s North American Bird Phenology digitization (`c7-005-0008326`), LA Bald Eagle 45->387 nests & `1.37` vs `0.9` threshold (`c7-005-0008852`), RSPB lapwing `0.6` vs `0.7` threshold (`c7-005-0001234`), Gulf Dead Zone hypoxia aromatase masculinizing 20% female croaker (`c7-055-0012367`), Hicks *Nature* coastal fish micronutrients (`c7-055-0015087`), Young *ICES* northward fleet shift & catch-diversity portfolio resilience (`c7-055-0011608`), Magnuson-Stevens bigger-fish red-snapper paradox (`c7-055-0006139`), Kindinger lionfish–basslet competitive release (`c7-055-0008486`), Oceana Canada 2018 audit (`c7-055-0014981`), Duke high-seas 4,018-species gap (`c7-055-0000281`), and Canadian Oceans/Fisheries Act strict-liability law (`c7-055-0005483`).
4. **Authoritative Textbooks, Monitoring Summaries & Natural-History References:**
   - Accurate conceptual, taxonomic, ecological, or historical syntheses.
   - Anchors: Ekman transport (`c7-030-0017104`), Copernicus OSR-7 (`c7-030-0009145`), NZ soil properties (`c7-035-0014465`), California raptor biogeography/taxonomy (`c7-005-0007996`), raptor foot-morphology guilds (`c7-005-0001375`), Atlantic cod stock/fecundity/incubation reference (`c7-055-0017807`), FAO 2019 Aquatic Genetic Resources (`c7-055-0014289`), UK temperate vs tropical MPA spillover (`c7-055-0018292`), and Mediterranean almadraba tuna traps (`c7-055-0016393`).
5. **Substantive Expert Interviews, Field Essays & Critical Debunking:**
   - Q&A or essays unpacking real mechanisms (`c7-030-0005223`, `c7-005-0007508`, `c7-005-0006105`, `c7-005-0002433`, `c7-055-0002346`, `c7-055-0015825` predatory-journal heuristics).
6. **Domain-Agnostic Craft, History & Deliberate Narrative:**
   - Keep accurate off-topic reporting, cultural history, or craft fiction/satire with genuine causal payoff—never drop solely for being outside Cluster 7 (`c7-030-0016110` horology silicon balance spring, `c7-030-0012964` radio-log sci-fi, `c7-030-0015282` Windrush remembrance, `c7-015-0017653` Alnwick Garden & 2002 Raphael funding history). Drop pseudoscience posing as fact (`c7-030-0011198`, `c7-035-0016911`).

---

## 3. What to Drop (`0` — Junk)

1. **Core Physics, Chemistry, Math, Geology & Biology Inversions:**
   - **Acid–base & soil chemistry:** `"higher ocean pH"` for acidity (`c7-030-0004854`); `"acidification of the ocean is dropping"` (`c7-055-0003116`); soil pH `"low [H+] = acidic"` (`c7-035-0008311`); acid-soil Fe/Al/Mn staying `"unavailable"` (`c7-035-0017635`); evaporation causing OA (`c7-030-0014405`); xylem-mobile systemics failing on new aphid growth (`c7-035-0002938`); nitrate `"decomposes plants"` + N fixation decomposing dead matter (`c7-035-0017604`).
   - **Biology, geology & taxonomy blunders:** predatory SciTechnol calling bacterium *Rhizobium* an `"endomycorrhizal fungus"` (`c7-035-0019635`); root fungi called `"Exospores/endospores"` (`c7-035-0006711`); Turboganic placing Pangaea, Panthalassa, and Permian-extinct trilobites at 70 Ma (`c7-035-0016911`); Spacesaver ad calling calcium-carbonate otoliths `"highly flammable"` (`c7-055-0019959`); anti-ESA transcript claiming endemic Delta smelt is `"Hypomesus Transpacifica Transpacifica"` in the Mekong/Korea/Japan (`c7-055-0007963`); calling pelicans, ospreys, ducks, and boreal red-breasted mergansers nesting SC `"shore birds"` (`c7-005-0018579`); confusing Least vs Alder Flycatcher as voice-only ID (`c7-005-0007564`); calling lean cod a `"fatty fish"` (`c7-055-0010476`); chlorophyll migrating to roots to hibernate (`c7-015-0008816`); folk myths like cardboard matchsticks for P (`c7-035-0013903`).
   - **Physics & magnitude collapses:** Marie Tharp `"radioactive sonar data"` (`c7-030-0001994`); salt math `1.37B -> 1.37T` (`c7-030-0014261`); deep sea = `98.5% of planet volume` (`c7-030-0001286`); `4,000 m` pressure `>1,000×` (`c7-030-0019225`).
2. **Hallucinated AI Identity-Swaps, Fake M&A, Conspiracy Rants & Zero-Fact SEO Filler:**
   - Dituri->Earle swap (`c7-030-0011330`), Ocean Protocol fake treaty (`c7-030-0003023`), Ocean Cleanup fake M&A (`c7-030-0004280`), fake-paper shell (`c7-030-0000932`), Fukushima conspiracy rant (`c7-055-0011291`), keyword-stuffed SEO mills (`c7-015-0017158` repeating keyphrase 9×, `c7-015-0007194`, `c7-005-0017654`).
3. **Synonym-Spun Essay Mills, WordAI, Machine-Translated Crypto & Scrambled OCR:**
   - Essay-mill thesaurus spinners (`c7-055-0004746` `"northwest Last frontier"`, `"10,000 old ages"`, `"Hire a custom writer"`; `c7-055-0006085` truncated overfishing->*Big Fish* mashup); WordAI (`c7-030-0007334`, `c7-030-0019883`); crypto-hype MT (`c7-055-0013682` `"Blackchain"`, `"Fitcoin"`, `"Mukusis Kitui"`); scrambled OCR clauses (`c7-035-0007405`), flattened exponents (`c7-055-0010476`), dropped ligatures (`c7-035-0011376`), pervasive missing spaces (`c7-055-0015135`, `c7-005-0007300`), and dagger mojibake (`c7-035-0014887`).
4. **Splices, Domain-Injected Spam, SERP/RSS/Archive Teasers & Photo-Dependent Dumps:**
   - Domain-injected spam (`c7-015-0019998` `tula-music.com`), homonym SERP mashups (`c7-055-0012314` sea bass + Grand National horse *Seabass*; `c7-035-0016816`, `c7-055-0006092`), mid-sentence cross-topic splices (`c7-005-0002116` cranes->Genesis flamewar; `c7-055-0003424` `furnitureivelyFeeding`; `c7-055-0014577` Chesapeake->bunny rescue; `c7-015-0019823` `Permac`->stargazing), RSS/blog-index teaser dumps (`c7-005-0002486`, `c7-055-0007459`, `c7-015-0013049`, `c7-015-0007300`), comment-section soup (`c7-035-0010760`, `c7-005-0014735`), and unseen-photo/infographic wrappers (`c7-005-0006852`, `c7-005-0013343`, `c7-055-0007096`).
5. **Commercial Catalogs, Bookstores, Club Admin, Event Calendars & Micro-Stubs:**
   - Amazon/Dymocks/Google Books/publisher blurbs & reviews (`c7-035-0005698`, `c7-005-0009436`, `c7-005-0018135`, `c7-005-0019766`, `c7-055-0016266`, `c7-015-0012915`, `c7-015-0014161`), club homepages/waivers/contests (`c7-005-0017938`, `c7-005-0019703`, `c7-005-0007438`, `c7-005-0007957`), retail/extension class schedules & festival flyers (`c7-005-0008396`, `c7-005-0007751`, `c7-015-0011695`, `c7-015-0015523`, `c7-015-0017144`), and micro-stubs (<~180 tok) lacking standalone value (`c7-035-0012439`, `c7-005-0014444`, `c7-055-0004071`).

---

## 4. Resolving Hard Borderlines (`2` vs `1` vs `0`)

1. **Single-Error Severity — Check Downstream Dependence:**
   - Ask *what else in the document depends on the error* (aligned with `@c7x2`).
   - **Cap at `1`** when a strong article/study contains a localized error whose core causal argument survives intact:
     - `c7-035-0003398` (27× `1 cu ft` vs `1 cu yd` hot-compost slip), `c7-035-0011711` (conflating 25:1 chemical C:N with 25:1 browns:greens), `c7-005-0009143` (inverted `eggs / ducklings` formula inside strong wood-duck drought study), `c7-005-0001588` (`18.5 billion` vs `million` GBBC typo), `c7-005-0008843` (`friction` warming alluvial-fan water), `c7-005-0014172` (`23 mi/day` avg progression called max), `c7-005-0005947` (USFWS vs PA state listing), `c7-055-0010016` (35% seafood loss mangled as 35% of all global food waste), `c7-055-0002127` (32.4% share called growth rate), `c7-030-0019777` (`Ω=-1.0`), `c7-030-0016785` (`1.5 °C = 1.8 °F`).
     - Localized PDF/equation/tooltip/MT flaws: stripped equations (`c7-030-0005925`, `c7-055-0009618`), `?` minus signs (`c7-030-0001956`), inline glossary popups (`c7-055-0011056`).
   - **Drop to `0`** when the error collapses the thesis, species identity, or safety/chemistry direction.
2. **Multi-Item Joins & Splices — Test Segment Independence & Attribution:**
   - **`2`:** Distinct, intact multi-abstracts, micro-essays, or boxed guides where readers cleanly separate claims without reconstruction (`c7-030-0013150`, `c7-005-0006008`, `c7-005-0017329`, `c7-055-0002668`, `c7-055-0010233`, `c7-055-0002766`, `c7-015-0001972`).
   - **`1`:** Unmarked two-article joins where >50% is intact substance (`c7-030-0003177`, `c7-035-0017929`, `c7-005-0000494`, `c7-055-0008146`, `c7-055-0016684`), or 25–55% promo/teaser/caption dilution.
   - **`0`:** Mid-clause collisions across unrelated topics, broken 4+ item teaser feeds, or spam/flamewar splices.
3. **Promo, Event, Pre-Results & Field Logs — "Strip the Wrapper, Test the Mechanism":**
   - Concrete standalone mechanism/methods/data survive stripping wrapper -> **`2`** (`c7-030-0013613`, `c7-035-0014106`, `c7-005-0016809`).
   - Solid project goals/methods pre-results, brief local news/checklists, or light tour/promo wrappers -> **`1`** (`c7-030-0011711`, `c7-005-0005991`, `c7-055-0017354`, `c7-055-0014549`).
   - Stripping sales/schedule/bio/photo-caption copy leaves zero transferable substance -> **`0`**.
4. **Truncation & Missing Visuals:**
   - Core mechanism/findings stand cleanly on their own -> **`2`** (`c7-030-0007169`, `c7-055-0008486`).
   - Mid-sentence cuts at both ends or cut off right before key results/items -> **`1`** (`c7-005-0016412`, `c7-005-0019739`, `c7-055-0008439`, `c7-015-0018784`).

---

## 5. Five-Step Execution Checklist

1. **Read the entire body** (separating any appended `\n\nQuestion:` quiz).
2. **State the standalone takeaway:** What verifiable mechanism, empirical finding, quantitative comparison, procedure, or craft writing survives on its own?
3. **Audit facts, numbers, biology & joins:** Check pH/signs, units/magnitudes, denominators, taxonomy/ranges, and paragraph transitions.
4. **Apply hard `0` filters:** Drop core-fact inversions, AI hallucinations, essay-mill/WordAI/MT corruption, domain-injected/SERP/teaser/comment soup, pure catalogs/calendars/promo, and micro-stubs.
5. **Separate `2` from `1`:** Keep **`2`** only when a coherent, trustworthy, standalone unit of value carries the document with peripheral defects at most; downgrade to **`1`** when thin, pre-results, heavily diluted, cut off before payoff, or weakened by localized flaws.
