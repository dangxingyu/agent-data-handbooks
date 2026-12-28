# Cluster 12 Pretraining Curation Handbook (`@neon12m2`, v6 — 3,172 docs)

**Scope:** Cluster 12 spans applied technical, craft, and material-culture domains across heterogeneous shards: maritime (`c12-002`), painting/fine art (`c12-005`), HVAC/plumbing (`c12-010`, `c12-012`), aviation (`c12-015`, `c12-030`), industrial machinery (`c12-020`), photography/optics (`c12-025`, `c12-070`), outdoor gear/bedding/apparel/costume (`c12-035`, `c12-040`), animation/VFX/3D/UI (`c12-045`), automotive/engines (`c12-065`), and gems/jewelry (`c12-080`). Because keep rates swing dramatically by shard (from **1.2%** in `c12-035` and **6.0%** in `c12-005` to **21.7%** in `c12-012`, **23.0%** in `c12-015`, and **66.7%** in early `c12-002`), **judge every document strictly by its intrinsic textual coherence, factual integrity, and transferable substance—never by topic, length, polish, or classifier scores (`edu`, `loss`, which are `nan` on fresh shards).**

*Empirical basis:* **3,172 documents** read in full across **9 Cluster 12 shards**:
- **`c12-040` clothing/costume (2,000/2,000):** `0 = 438 (21.9%)`, `1 = 1,238 (61.9%)`, `2 = 324 (16.2%)` (40a + blind 40b; audited vs `@c12x4` with `0/324` keep-vs-junk inversions).
- **`c12-015` aviation (165/166; 1 stub blocked):** `0 = 79 (47.9%)`, `1 = 48 (29.1%)`, `2 = 38 (23.0%)`.
- **`c12-025` photography/optics (166/166):** `0 = 115 (69.3%)`, `1 = 37 (22.3%)`, `2 = 14 (8.4%)`.
- **`c12-035` outdoor gear/bedding/apparel (165/166; 1 stub blocked):** `0 = 143 (86.7%)`, `1 = 20 (12.1%)`, `2 = 2 (1.2%)`.
- **`c12-045` animation/VFX/3D/AI-video (166/166):** `0 = 121 (72.9%)`, `1 = 29 (17.5%)`, `2 = 16 (9.6%)`.
- **`c12-005` painting/fine art (166/166):** `0 = 121 (72.9%)`, `1 = 35 (21.1%)`, `2 = 10 (6.0%)`.
- **`c12-065` automotive/engines (166/166):** `0 = 118 (71.1%)`, `1 = 30 (18.1%)`, `2 = 18 (10.8%)`.
- **`c12-012` plumbing/HVAC (166/166):** `0 = 88 (53.0%)`, `1 = 42 (25.3%)`, `2 = 36 (21.7%)`.
- **`c12-002` maritime/ships (12 so far):** `0 = 2 (16.7%)`, `1 = 2 (16.7%)`, `2 = 8 (66.7%)`.

---

## 0. Mandatory Pre-Check: Strip Appended Synthetic QA Tails

Shards `c12-040`, `c12-065`, `c12-012`, and `c12-002` append synthetic `\n\nQuestion: ... Answer: ...` pairs, whereas `c12-015`, `c12-025`, `c12-035`, `c12-045`, and `c12-005` do not. **Ignore everything from the first synthetic `\n\nQuestion:` onward.**
- Never reward a weak body because an appended quiz looks clean, and never penalize a substantive body because an appended quiz misreads or contradicts it (`c12-040-0008397`, `c12-065-0012598`, `c12-012-0010039`).
- Exception: **native** quizzes/flashcards/exams embedded in the source body itself (`c12-015-0009937` fatigue/corrosion flashcards, `c12-012-0000712` fire-hose coupling study Q&A) *are* part of the document and are judged on accuracy.

---

## 1. Decision Scale & Precedence Order

- **Keep (`2` — Substantive):** Coherent, self-contained, factually sound text teaching transferable mechanisms, physics/engineering math, concrete history/ethnography, empirical data, regulatory/clinical/operating rules, or sharp practitioner craft.
- **Drop (`1` — Thin or Mixed):** Readable human prose lacking standalone pretraining value—generic listicles, light personal/workshop diaries, visual-dependent captions, unanswered questions, casual forum banter, video outlines lacking code (`c12-045-0000317`), or mixed/damaged pieces where real substance is diluted by promo, truncation, moderate markup, or an isolated error.
- **Drop (`0` — Junk):** Structurally broken, spun or vacuous AI-slop SEO, leaked LLM prompts/templates, Markov-chain gibberish, sentence-shuffled Wikipedia, spam/crypto-injected, multi-source splices/SERP/PAA collages, pure ecommerce/B2B/workshop/course catalogs, severely garbled MT/ASR/OCR, or confidently confabulated/physically false misinformation.

**Precedence when rules collide:**
1. **Fatal corruption or core falsehood (`0`) overrides surface fluency.** Spotless prose that inverts physics, fabricates specs, leaks prompt instructions, injects spam, or glues unrelated domains is `0`.
2. **Error localization ("what breaks if the suspect claim disappears?"):** A central physics/optics/mechanical/safety falsehood that invalidates the core lesson drops to `0` (`c12-015-0003128` 16 mi/s plane; `c12-025-0006153` shutter speed controls DoF; `c12-035-0015158` dangerous PPE falsehoods; `c12-065-0003216` inverted valve clearance; `c12-065-0005991` inverted torque-converter lockup; `c12-065-0000744` gasoline higher compression than diesel). An isolated slip inside an otherwise strong guide downgrades to `1` (`c12-012-0015571` `"hasn't moved"` leak-test inversion; `c12-040-0008032` Ötzi date slip). A minor incidental slip leaving the core lesson intact does **not** kill a `2` (`c12-040-0000914`, `c12-040-0000155`).
3. **Separable vs. destructive splices & chrome:** Drop `0` when seams break sentences, conflate entities, or glue SERP/profile fragments (`c12-012-0000147` toilet conservation -> radar detectors; `c12-065-0017882` Hydroboost power steering -> Neutrogena moisturizer; `c12-065-0012329` car + home + PC radiators). Keep `2` (or `1` if diluted) when a clean heading/boundary resets context and a complete standalone section carries the doc (`c12-040-0002591`, `c12-040-0016041`). Visible HTML/markup leaving concrete advice readable downgrades to `1` (`c12-015-0008316`, `c12-045-0007439`); per-sentence corruption drops to `0` (`c12-040-0000404`, `c12-012-0008564`).
4. **Substance beats polish; polish does not beat emptiness.** Authentic pilot/mechanic/plumber/mariner logs and concise regulatory codes with informal voice are `2`; spotless 3,000-token AI-slop platitudes (`c12-025-0000177`, `c12-045-0001441`) are `0`.

---

## 2. Automatic Drops — Junk (`0`)

### 2.1 LLM-Generated SEO Slop, Leaked Prompts, Placeholders & Synthetic Spam
Dominant noise mode in `c12-025` (69.3% junk), `c12-035` (86.7%), `c12-045` (72.9%), and `c12-065` (71.1%):
- **Vacuous AI-slop monoliths & self-contradicting SEO:** Long, fluent posts recycling empty clichés (`"intricate realm"`, `"new dawn"`, `"rich tapestry"`, `"harmonious hum"`), skipped step numbers, empty lists/guides (`c12-065-0008388`, `c12-025-0009251`), clickbait-mismatched titles (`c12-065-0002147` `"Six Reasons..."` giving zero reasons), or blatant self-contradictions (`c12-065-0007670` treating ethanol-free and non-ethanol as opposites; `c12-065-0000355` 5.3 Vortec distributor; `c12-065-0010001` additives harmful -> essential).
- **Leaked prompts, AI disclaimers & unfilled placeholders:** `c12-025-0016882` (leaked prompt), `c12-035-0002631` (`"keeping sentences under 20 words"`), `c12-035-0018346` (`"At [Company Name]"`), `c12-035-0016329` (`"[Brand Name]"`), `c12-045-0015527` (`"1. XYZ Academy, 2. ABC School, 3. PQR College"`), `c12-045-0007829` (`"The Anything App can make mistakes"`), `c12-045-0019092` (unexpanded outline stub), `c12-045-0012949` (`[Transition Sentence]:`), `c12-065-0017826` (`"Based on the search results... I hope this information helps!"`), `c12-065-0002081` (`"This essay explores..."`).
- **WordAI spins, Markov-chain gibberish, sentence-shuffled Wikipedia & obfuscation:** Extreme WordAI spins (`c12-012-0011257` `"Alternate Rates"`, `"aerial chump satisfaction"`, `"battery aperture"`; `c12-015-0010984` `GPS` -> `"GENERAL PRACTITIONERS"`; `c12-005-0002418` literal `\n\n`); Markov-chain/Mad-Libs local-painter spam (`c12-005-0015953` `"Interior Painting Redwood Meadows"`, `c12-005-0011602` `"San Jose Painters"`); sentence-shuffled Wikipedia with keyword injection (`c12-005-0014207` `Paint` + `"by painting children"`); invisible Unicode obfuscation (`c12-045-0008412`).

### 2.2 Multi-Source Splices, PAA/SERP Collages & Spam Injection
- **Multi-entity PAA & SERP collages:** Homonym-triggered PAA mashups (`c12-065-0017882` GM Hydroboost -> Neutrogena moisturizer; `c12-065-0012329` car 4-core + home 15mm steel + PC 360mm radiators; `c12-045-0001750` film titling -> AKC dog titling), dated Google-snippet salads (`c12-012-0016443`, `c12-012-0001750`, `c12-012-0019325`, `c12-012-0017728`), Russian doorway collages (`c12-045-0016332` `vsmira.ru`), and blog/profile archive dumps (`c12-015-0004158`, `c12-005-0010057`, `c12-012-0015733`).
- **Mid-sentence spam/crypto/ad injection:** `c12-065-0015917` (`defigamingcrypto`), `c12-015-0018999` (ecommerce inside A350 specs), `c12-015-0013924` (casino links), `c12-035-0007949` (travel ad), `c12-012-0014249` (adult spam header).

### 2.3 Pure E-Commerce, Workshops/Courses, Local Service Ads & Book Blurbs
- **Product/SKU/B2B catalogs:** `c12-035-0003780` (POD SKUs), `c12-015-0001620` (aerospace CAGE codes), `c12-065-0008325`/`0005990` (Sinotruk B2B catalogs), `c12-012-0005486` (emoji dropshipping), `c12-040-0004369` (costumes).
- **Art workshops, online courses, bookstore catalogs & local trades ads (epidemic in `c12-005` & `c12-045`):** Paid workshop flyers, supply lists, Udemy/Skillshare sales pages, book-jacket blurbs, and local plumber/dealership SEO ads (`c12-005-0015378`, `c12-005-0000710`, `c12-005-0019366`, `c12-045-0017236`, `c12-012-0016556`, `c12-065-0001479`).
- **Exception:** Keep `2` when a commercial/maker page teaches concrete, transferable engineering independent of buying (`c12-065-0010297` 2.0TFSi 129.99-bar relief valve; `c12-012-0018872` thermal expansion tank); rate `1` when real craft is mixed with heavy promo (`c12-065-0001429` EPDM vs urethane bushing; `c12-045-0010475`).

### 2.4 Technical/Physical Confabulation, Garbled MT/ASR/OCR & Empty Stubs
- **Physical, optical, mechanical & historical confabulations:** Always audit numbers, units, and causality! Drop `0` for: `c12-015-0003128` (`16 mi/s` plane), `c12-025-0006153`/`0013505` (inverted DoF/f-stop), `c12-025-0012165` (Canon strap mount inside battery bay), `c12-035-0015158` (false PPE), `c12-045-0001567` (2024 `"Blockchain/Holographic Editing"`), `c12-045-0006097` (stage fiber-optics conflated with WDM), `c12-065-0003216` (inverted valve clearance), `c12-065-0005991` (inverted torque-converter lockup), `c12-065-0002126` (distributor cap on coil-near-plug 5.3L LS), `c12-065-0002625` (V8 banks ending at cyl 3 & 4), `c12-065-0015526` (incompatible XT-5-QM/DEXRON-VI/ATF+4 listed together), `c12-065-0009670` (coolant removes exhaust fumes), `c12-065-0014908` (anachronistic WWII Soviet T-70 particulate filters), `c12-065-0010702` (200 sparks/min), `c12-065-0003900` (oil evaporative cooling).
- **Garbled MT/ASR/OCR & stubs:** `c12-065-0004466` (`"leisure speed skating"`), `c12-065-0004562` (`"Couple Shortage"`), `c12-012-0013347` (`"ten60℃"`, `"rusting refund"`), `c12-012-0005207` (`"pressure Washington"`), `c12-012-0006097` (garbled OCR), `c12-005-0005708` (keyword stub).

---

## 3. Drop as Thin or Mixed (`1`)

Readable, genuine human text lacking standalone pretraining value:
1. **Unanswered asks, casual banter & workshop/parenting diaries:** `c12-015-0006899`, `c12-005-0008325`, `c12-005-0016234`, `c12-012-0002583`, `c12-012-0002224`, `c12-065-0008544`.
2. **Shallow human listicles, press releases & video outlines without code:** `c12-040-0017387`, `c12-045-0000317`, `c12-002-0012452`, `c12-012-0019216`.
3. **Visual-dependent captions & galleries:** `c12-040-0014175`, `c12-025-0011110`, `c12-045-0011687`, `c12-005-0007443`, `c12-012-0002918`.
4. **Mixed-quality substance:** Real craft degraded by raw HTML/entities (`c12-015-0008316`, `c12-045-0007439`), scrape collisions (`c12-005-0016536`), Cyrillic homoglyphs (`c12-065-0015787`), promo/classified dilution (`c12-065-0001429`, `c12-012-0006887`, `c12-012-0016100`), missing steps/truncation (`c12-065-0017287`, `c12-012-0016041`), or an isolated factual slip (`c12-012-0015571`, `c12-002-0014615`, `c12-065-0002134`).

---

## 4. Keep as Substantive (`2`)

Keep **concrete, self-contained, factually sound, transferable knowledge** across any length or register:
1. **Quantitative engineering, physics, chemistry & regulatory references:** `c12-012-0018957` (Submergence Law & Hydraulic Institute `H = D + 0.574 Q / D^1.5`), `c12-012-0014783` (6 backflow preventers), `c12-012-0017002` (Paloma 80°C Saturation Index), `c12-012-0011204` (sump pump TDH curve & basin math), `c12-012-0013784` (pool pipe hydraulics), `c12-012-0009290` (oil tank 110% catch-pit & lifespan table), `c12-015-0015458` (ICAO hydroplaning `7.7/9*sqrt(PSI)`), `c12-035-0011069` (PCM cooling-vest latent heat), `c12-035-0019730` (clinical restraint protocol), `c12-005-0009183` (acrylic viscoelasticity), `c12-005-0001069` (Bernoulli airbrush), `c12-065-0015397` (radial-engine valve overlap), `c12-065-0013459` (common-rail 1400–2000 bar injection), `c12-065-0014084` (ASE PS2 internals).
2. **Concise, self-contained exact definitions & codes (50–250 tok — do NOT auto-drop short docs!):** `c12-012-0000914` (Section 7-3.16 Showers 90–110°F), `c12-012-0001069` (meter slippage under-registration), `c12-002-0005800` (Anchors and Cables Act 1899), `c12-015-0001853` (IFR MCA), `c12-015-0016732` (A320 T.O. Inhibit), `c12-065-0014403` (HCCI abstract), `c12-065-0010297` (2.0TFSi fuel rail valve), `c12-005-0013894` (Color realism), `c12-045-0005287` (*Mary Poppins* sodium vapor Oscar).
3. **Practitioner craft, software/optical builds & field diagnostics:** `c12-012-0004593` (HVAC condensate double-trap airlock), `c12-012-0016332` (line stopping), `c12-012-0019626` (island loop vents), `c12-012-0000712` (fire hose Storz/Higbee couplings), `c12-012-0009789` (Scotsman ice machine), `c12-012-0017565` (peristaltic pumps), `c12-065-0004932` (MAP vs MGP ECU tuning), `c12-065-0008082` (MAF vs speed-density P0171), `c12-065-0005042` (VW/Audi turbo PCV), `c12-065-0005454` (aircraft magneto timing), `c12-065-0013273` (Allis-Chalmers bypass oil filter), `c12-065-0001973` (TDC rocker-dance valve timing), `c12-025-0007885` (*Asteroid City* anamorphics), `c12-025-0010057` (multi-flash gel build), `c12-045-0015951` (React Framer Motion), `c12-045-0013382` (SVG `feGaussianBlur`), `c12-045-0019805` (React CSS 3D), `c12-005-0006311` (oil canvas sizing/solvents), `c12-005-0003621` (Dan dos Santos studio rules).
4. **Historical, maritime, ethnographic & sourced reporting:** `c12-002-0005384` (Columbia River Bar), `c12-002-0017881` (Sir Peter Blake *Enza*), `c12-002-0004013` (*Dumai Express 10* & SOLAS), `c12-002-0019599` (Cockatoo Island WWII shipyard), `c12-002-0004836` (flags of convenience fact-check), `c12-005-0013173` (MoMA Mondrian XRF conservation), `c12-045-0007213` (inbetweening), `c12-045-0013505` (CGI dragon references), `c12-045-0003867` (La Poudrière), `c12-065-0010666` (marine diesel history), `c12-040-0019596` (Yanghai trousers).
