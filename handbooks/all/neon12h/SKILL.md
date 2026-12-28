# SKILL: Curating ClimbLab Cluster 12 (`@neon12h`)

**Purpose.** This handbook guides a careful LLM reader deciding which unseen documents from **ClimbLab Cluster 12** are worth pretraining a language model on (no code, no numeric metadata thresholds). **Cluster 12 is strongly multi-vertical**: its shards span **HVAC, refrigeration & thermal engineering** (`c12-010`, `009`), **plumbing** (`012`), **aviation & air traffic** (`015`), **maritime history** (`002`), **industrial machinery & metallurgy** (`020`), **photography, optics & animation/VFX** (`025`, `045`, `070`), **apparel, textiles & outdoor gear** (`035`, `040`), **painting & art** (`005`), **military aviation & naval history** (`030`), **home design** (`050`), and **gems & watches** (`080`), plus unseen verticals. Because formats and keep-rates vary drastically across shards (fresh shards omit appended synthetic `Question:` tails and vary from ~30% keeps in engineering down to <5% in e-commerce/SEO verticals), **every rule below is domain-agnostic and quota-free**: evaluate structural integrity, factual/physical reliability, and standalone transferable substance.

**Calibration basis (Round 2 — `2,520` docs recorded across 5 Cluster 12 verticals + `3` validator-blocked tiny `0`s; includes `1,000` shard 10a, `1,000` blind shard 10b reconciled with `@c12x1`, full `c12-015` aviation, full `c12-025` photography, full `c12-035` apparel/outdoor, and initial `c12-045` animation):**
- **Combined (`2,520` recorded):** **`2` Substantive (KEEP):** `632` (`25.1%`) | **`1` Thin or Mixed (DROP):** `865` (`34.3%`) | **`0` Junk (DROP):** `1,023` (`40.6%`).
- **Per-vertical gradient (no quotas — judge each doc on merit):** `c12-010` HVAC (`2,000`): `2`=29.4%, `1`=39.5%, `0`=31.2% (`96.2%` joint keep consensus on blind 10b with `@c12x1`, zero `2`-vs-`0` conflicts); `c12-015` aviation (`166` incl. 3 tiny `0`s): `2`=19.3%, `1`=24.7%, `0`=56.0%; `c12-025` photography (`166`): `2`=5.4%, `1`=16.3%, `0`=78.3%; `c12-035` apparel/outdoor (`166`): `2`=1.8%, `1`=3.0%, `0`=95.2%.

**One-sentence standard.** Keep coherent, authentic, factually sound documents that teach at least one concrete transferable mechanism, calculation, diagnostic procedure, historical/technical account, or lived craft/engineering tradeoff; drop documents that corrupt text structure, fabricate or invert core domain physics/safety/facts, stitch unrelated scraps together, or offer only generic LLM/SEO/e-commerce filler.

---

## 1. Execution Protocol — Isolate → Veto (`0`) → Assess (`2` vs `1`)

Follow these three steps in strict order. **Ignore numeric metadata (`edu`, `loss_s`, `loss_m`, `gap`, `n_tok`)** — high `edu` (`2.5–4.0`) routinely masks SERP salads, interlaced 2-column PDFs, stripped-formula pages, bare syllabi, synonym spinners, and fluent false physics, while low `edu` (`0.3–1.8`) hides authentic engineering and DIY troubleshooting forums (`doc:c12-010-0003780` `edu=0.33`, `0018620` `edu=0.97`, `0011894` `edu=1.37`).

### Step 1 — Isolate the Body
- If the document ends with appended synthetic QA blocks (`\n\nQuestion: ... Answer: ...`), split at the first such block and **judge ONLY the body before it**. (Fresh shards such as `015`/`025`/`035`/`045` have no synthetic QA suffix — judge the full body; distinguish genuine native exams/FAQs from appended tails.)
- Appended QA tails frequently hallucinate missing formulas (`doc:c12-010-0015037`), echo broken fragments (`0014423`), misattribute speakers (`0009708`), or flip facts (`0004412`, `0016285`). Never promote a junk body for a clean QA tail, and never penalize a strong body for a bad QA tail.

---

### Step 2 — Veto Junk (Label `0` → DROP)

Assign **`0` (DROP)** if the body hits **any** of these 8 integrity or reliability failures:

#### 2.1 Destructive Multi-Article Splices, Hover-Tooltip/Spam Collisions & Q&A Soups
Drop when scraping or multi-prompt stitching concatenates unrelated material in a way that breaks coherence, injects spam, or risks false cross-attribution:
- **Explicit delimiter & archive splices:** Raw RSS/XML CDATA breaks `]]> ... GMT` (`doc:c12-010-0014137`, `0007639`), WordPress tag/author archives (`doc:c12-010-0013788`, `doc:c12-025-0004562`, `0007443`, `doc:c12-015-0002596`), `Continue reading →` walls (`doc:c12-010-0016291`), or multi-catalog collisions (`doc:c12-045-0009979`, `doc:c12-035-0010948` baseball → wingsuits → hockey).
- **Hacked-forum spam, Wikipedia hover-tooltip popups & polysemy collisions:** Mid-sentence e-commerce spam injected into forum threads (`doc:c12-015-0018957`, `0012027`, `0009077`), Wikipedia hyperlink hover-tooltips dropped into paragraphs (`doc:c12-015-0003451`, `0006005`), absurd mid-article collisions (`doc:c12-010-0008356` AC → cookie recipe; `0004273`; `doc:c12-015-0012425` scrambled Chinese CET listening dump; `doc:c12-035-0002867` baseball glove → knee-pad gardening review; `doc:c12-035-0014997` Wikipedia → branding homework), and **polysemy AI collisions** (`doc:c12-035-0006533` COVID cloth masks → bamboo charcoal acne skincare masks; `0008961` shoulder wrap → Tefillin → glenohumeral joint).
- **Multi-question Answers.com / comment soups:** Unseparated replies to unseen questions (`doc:c12-010-0011881`, `0007439`, `0011695`), multi-subreddit dumps (`0006093`), or `RE:` imageboards (`0002255`).
- **Tie-break (Clean-boundary splices with an undamaged core):** Do **not** auto-`0` when a clean boundary (no mid-sentence collision, no spam, zero attribution bleed) separates an intact substantive core from a leading/trailing unrelated post (`doc:c12-010-0017168`, `0005152`, `0002071`, `0019457`). Advance to Step 3. *(Conversely, if a dropped subject name causes entity misattribution — e.g., `doc:c12-015-0000202` dropping Cayley so de Rozier gets credited with "On Aerial Navigation" — demote to `1` or veto `0`.)*

#### 2.2 Google SERP / PAA Snippet Salads & Acronym-Collision Mashups
Drop chopped search-engine previews or "People Also Ask" dumps stitched into fake articles—even at `edu=2.5–3.8`:
- Truncated prefixes/suffixes, `18/21 Related Question Answers Found:`, unanswered question headings, dated lines, HTML entities, or topic drift (`doc:c12-010-0010720`, `0018538`, `0013143` four "BTU" acronyms; `doc:c12-015-0017602` 7.7k-token sentence-salad; `doc:c12-025-0016791`, `0008508`, `0010566`, `0009979` photo lighting drifting into Home Depot bathroom chrome; `doc:c12-035-0000129`, `0011934`).

#### 2.3 LLM-Slop SEO Monoliths, Synonym Spinners, Leaked Prompts & Injected Spam
Drop text degraded by automated spinning, programmatic SEO generation, or link-injection spam:
- **Bloated repetitive LLM-slop SEO monoliths (3k–13k+ tokens):** Endless generic platitudes ("delve into the enchanting realm", "symphony of colors"), multiple mid-article `Conclusion:` restarts, duplicated sections, or skipped numbering (`doc:c12-025-0007434`, `0011507`, `0007142`, `0019176`, `0000202`, `0004638`; `doc:c12-035-0006323` 13.1k tok, `0009528`, `0004048`; `doc:c12-045-0001271`, `0011062`).
- **Leaked prompts, placeholders, promise-only outlines & empty colon stubs:** Unfilled `[Name]` / `[Brand E]` / `Lorem Ipsum` (`doc:c12-025-0004295`, `doc:c12-035-0013401`, `doc:c12-045-0016245`), leaked image/text prompts or raw `H3:`/`**` markdown (`doc:c12-035-0004560` leaked horizontal digital-illustration prompt; `doc:c12-025-0002585` `Engaging Introduction:`; `0007560` `"list of relevant keywords"`; `0010979`; `doc:c12-045-0018209`; `doc:c12-035-0009181`), scraped list-prefix leaks (`doc:c12-035-0013582` `9. Fleece Jackets` ×14), WordPress `[bulkimporter_image]` shortcodes (`doc:c12-025-0007341`), promise-only outlines (`doc:c12-025-0010549`, `0014096`, `doc:c12-035-0013996`), and empty colon stubs dropping promised sections (`doc:c12-025-0003365`, `0010573`).
- **Meaning-breaking synonym spinners & keyword-stuffed fake genres:** Mangled core nouns/verbs (`doc:c12-010-0013191` `"temperature pump"`, `0003800`; `doc:c12-025-0007658` `"Honest Photography"`, `"hot-air swell"`; `0007257` `"light-sensitive movie"`, `"adverse room"`; `0018157` `"first glass unfavorable"`), fake genres/metrics stuffed from brand or misspelled queries (`doc:c12-025-0006899` `"Photeeq"`, `0017089` `photodyadya.com`, `doc:c12-035-0005117` `"strip hat"`, `0002957` `"Shade Sensibility"`), ZWJ obfuscation (`doc:c12-035-0007142`), and injected link-spam anchors (`doc:c12-010-0013640` `"russian escort"`, `doc:c12-025-0018948` `"cash for junk cars near me"`, `doc:c12-035-0008673` `"Metal Detector Dealers"`).
- **Exception:** Natural rough ESL grammar where core technical nouns, geometry, and causal logic stay accurate and intelligible (`doc:c12-010-0003348`, `0011548`, `0013826`) is **NOT** spinner spam — advance to Step 3.

#### 2.4 Severe Fluent False / Dangerous Technical Instruction, Fabrications & Pseudoscience
Fluent, high-`edu` articles—especially 2023–2024 LLM-slop blogs—routinely hide **inverted domain physics, dangerous safety/medical errors, fabricated specs, or pseudoscience**. Veto as **`0`** when core mechanics, safety, or factual premises are inverted/fabricated:
- **Hazardous DIY / medical / PPE misinformation:** Electric heaters emitting `"copious amounts of carbon monoxide"` (`doc:c12-010-0003604`); AC-mode capacitor discharge (`0013723`); unchallenged `"cracked HX CO is a myth"` (`0008069`); hookah diving conflating air with pure oxygen (`0009361`); claiming **KN95 respirators are washable/reusable** and recommending valved masks for healthcare workers (`doc:c12-035-0017082`); recommending **cotton jeans** two sentences after "avoid cotton" for winter hiking (`doc:c12-035-0008014`) or banning wool while calling windbreakers waterproof (`0007801`).
- **Core physics / optics / engineering / historical inversions & fabrications:**
  - *Thermal/HVAC:* Scroll=piston & VFD AC→DC→DC (`doc:c12-010-0011833`); refrigeration phase-change inverted (`0001296`, `0015733`, `0009308`); SolarCool misusing Ideal Gas Law (`0016882`); open/closed geothermal swapped (`0018249`); `"Cold Engine"` perpetual motion (`0006925`).
  - *Optics/Photography/Animation:* Astro pixel scale vs tracking error inverted (`doc:c12-025-0010228` claiming `0.5"/px`=Minimal and `4.0"/px`=Severe); vignetting inverted (`doc:c12-025-0019181` claiming full-frame lenses on crop sensors make smaller image circles); fast shutter speed creating shallow DOF (`0016743`); wide aperture causing slower shutter/higher ISO (`0009006`); higher f/stop admitting more light + `50mm x f/stops = f/50mm` (`0003334`); `"smaller aperture (f/1.8)"` (`0005147`); fabricated `Nikon D00` (`0000246`); QuickTake 100 removable-card & silver-chloride daguerreotype errors (`0019599`); ND filters reducing glare (`0016245`).
  - *Textiles/Other:* Feather pillows called inherently hypoallergenic (`doc:c12-035-0013191`); `"Lead wool"` mistranslating Loden (`0017302`); hollow cashmere fibers (`0007966`); infrared sheets recycling body energy (`0012606`).
- **Tie-break (`0` vs `1` for localized slips):** Drop as **`0`** when the central mechanism, safety rule, or core definitions fail. Demote to **`1`** when an otherwise coherent, informative document has **one localized factual, unit, physics, safety, or stripped-hyphen error** (`doc:c12-010-0011419`, `0013120`, `0016660` `"1020 percent"`, `0016949`; `doc:c12-015-0002837` EAS compressibility, `0000213` prop pitch vs RPM; `doc:c12-025-0019209` f-stop series `1.8`, `0017121` `ND .06`).

#### 2.5 Interlaced PDFs, Corrupted Math/Tables, Severe ASR Garble & Encoding Errors
- **Interlaced 2-column PDFs & corrupted-math/table dumps:** Columns merging mid-sentence (`doc:c12-010-0004765`, `0009897`, `0010214`, `0007052`), stripped operators producing falsehoods like `(hB - hA) < (hB - hA)` (`0019176`), space-stripped PDFs (`0008898`), pervasive mojibake (`0004646`), or server errors (`0005861`).
- **Severe ASR homophone corruption:** Unedited speech-to-text scrambling domain terms (`doc:c12-025-0014870` `"hair with skill share"`, `"Java smartphones"`, `"How low skills"` → `0`; moderate salvageable ASR like `doc:c12-015-0002185` `"FBI"` for FBO, `"pull the seeds"` → `1`).
- **Exception:** Minor degree-sign glitches (`doc:c12-010-0000689`), line-break hyphens (`0007945`), or stripped figure captions when prose/formulas stay intact (`0008211`, `0001502`) pass Step 2.5. *(Verbatim full-article Wikipedia duplication like `doc:c12-015-0016865` or pervasive soft hyphens like `doc:c12-025-0015480` demote to `1`.)*

#### 2.6 Fatal Icon-Stripped Manuals & Empty Video/List Shells
- Drop as **`0`** when stripped icons/buttons break core steps or warnings (`doc:c12-010-0005793`, `0014104`, `0015634`), or when text is merely a video-embed wrapper without standalone instructions (`doc:c12-025-0014856`, `0010347`, `doc:c12-045-0014653`).
- **Recoverability tie-break:** If icons drop in one subsection but substantial plain-text logic survives unambiguously (`doc:c12-010-0014873`), evaluate surviving substance in Step 3.

#### 2.7 Pure Stubs, Ads, E-Commerce Catalogs, Course Brochures, Warez & Off-Topic Chatter
Drop when stripping prices, CTAs, shipping/MOQ/enrollment chrome, or chatter leaves no transferable knowledge:
- Empty/truncated teaser stubs & raw stock JSON (`doc:c12-010-0008829`, `doc:c12-015-0015690`, `0007658`, `doc:c12-025-0001353`, `0013459`, `doc:c12-035-0010028`, `doc:c12-045-0016288`).
- **E-commerce product listings, Shopify sold-out scrapes, CAGE/NSN/Alibaba catalogs:** (`doc:c12-010-0013315` NSN, `0012562`; `doc:c12-015-0001017`/`0003994` ASAP/Fairchild CAGE parts; `doc:c12-025-0015595`; `doc:c12-035-0014550`/`0018879` `Variant sold out or unavailable`, `0017367` Alibaba factory page, `0012914`, `0015816`, `0011630`).
- **Workshop/course/webinar/book sales pages, directories & torrent/warez metadata:** (`doc:c12-025-0006905`, `0019103`, `0006220`, `0004345`, `0016904`, `0011389`; `doc:c12-045-0009897`, `0011072`, `0019366` Russian Skillshare torrent metadata).
- **Local-service ads, testimonials, affiliate link dumps & off-topic banter:** (`doc:c12-010-0015218`, `0004859`, `0012916`; `doc:c12-025-0013786`, `0002317` spun Rocket League settings; `doc:c12-035-0006851` market-report teaser).

#### 2.8 Bare Unanswered Queries, Unanswered Exam Banks & Misdiagnoses
Drop as **`0`** for zero-reply "help me" pleas (`doc:c12-010-0001937`, `0012670`, `doc:c12-035-0005508`), lone misdiagnoses (`doc:c12-010-0014669`), or unanswered exam banks (`0005708`, `0008733`).
- **Exception (Rich diagnostic accounts):** Do **not** auto-`0` an unanswered technical account that itself documents repeatable symptoms, tests run, or real constraints (`doc:c12-010-0007562`, `0006492`, `0005404`) — advance to Step 3.

---

### Step 3 — Assess Standalone Substance (`2` KEEP vs `1` DROP)

Mentally strip any light branding/CTA and apply the **Usable Specificity Test**:
> *Does this document deliver at least one complete, factually reliable, transferable mechanism, quantitative calculation, diagnostic decision tree, historical/technical account, or concrete lived craft/engineering tradeoff — intelligible without missing figures, tables, or videos?*

#### Label `2` — KEEP (`632 / 2,520`, `25.1%`)
Keep documents succeeding in **any** of these modes (**never** penalize brevity alone when a tight 80–250 word passage states a complete causal mechanism, optical proof, or operational rule cleanly, e.g., `doc:c12-010-0006668` trigeneration, `0019763` paint-booth permits, `doc:c12-015-0007920` Aeroplane Bomber's Problem, `doc:c12-025-0005866` zoom vs tracking perspective, `doc:c12-035-0000093` tent footprint 2-inch anti-pooling rule):
1. **Engineering, scientific, aviation, optics & textile references/manuals:** Concrete mechanisms, formulas, calculations, standards, or tradeoffs (`doc:c12-010-0000159` ECLSS; `0009956` chiller P-E; `0015812` steam EDR; `0002583` Manual D; `0010057` RC setback proof; `0001502` CO2 relief; `doc:c12-015-0015709` prop regen vs EV; `0017086` 747 shadow optics; `0010021` 36 km ceiling math; `0004562` four forces/axes; `doc:c12-025-0007767` Lumière Autochrome reversal & grain-clumping probability; `doc:c12-035-0007829` inherent vs treated FR workwear & TPP heat-fatigue tradeoff).
2. **Concrete diagnostic guides, hands-on craft tutorials & repair manuals:** Specific tools, settings, error codes, or test branches (`doc:c12-010-0016670`, `0009312` plenum traverse, `0015480` ice-maker ohm tests, `0004112`, `0005440`; `doc:c12-025-0016166` Lightroom Collections; `0006011` Ben Hall BIF EXIF/IS Mode 2/`+2 EV`; `0012580` ICM 6-stop ND; `0006772` Orton vs Dehaze luminosity masking; `0008209` retinal red-eye vs tapetum eyeshine; `doc:c12-035-0001881` Lundhags boot/pack repair).
3. **Authentic resolved Q&A, technical history & candid practitioner accounts:** Low-`edu` threads and historical discussions solving real problems or laying out concrete physical/operational constraints (`doc:c12-010-0003621`, `0011894`, `0019383`, `0006412`, `0015802`; `doc:c12-015-0013029` 1974–77 ALOFT fiber-optic A-7 EMI/EMP program; `0013624` FAR Part 121 reassignment; `0009495` cockpit over centerline; `0019453` SA.330 composite vs metal blades).
4. **Clear, accurate consumer explainers, field journalism & craft essays:** Substantive human journalism or essays grounded in concrete examples (`doc:c12-010-0016234` McMurdo boilers, `0016599` Maine 0°F crossover, `0008924` HRV vs ERV; `doc:c12-015-0010254` FAA A&P clock hours & Pensacola workforce, `0000861` RAAF F-35A tanker strategy, `0012262` Centreline BLI; `doc:c12-025-0007494` visual composition craft, `0005047` photographer interviews on sensor tradeoffs & intentionality).

#### Label `1` — DROP (`865 / 2,520`, `34.3%`)
Drop as **`1` (Thin or Mixed)** when the document clears Step 2 but fails usable specificity or cleanliness:
1. **Surface checklists, lightweight explainers & padded marketing blogs:** Accurate but basic/introductory tips or light agency blogs (`doc:c12-010-0001779`, `0014527`; `doc:c12-025-0002365`, `0003928`, `0010691`, `0017657`, `0002774`; `doc:c12-035-0005880`, `0006281`; `doc:c12-045-0000069`).
2. **Good content damaged by missing figures/clauses, mid-sentence tail cutoffs, markup, or transcripts:** (`doc:c12-010-0014423` stripped formulas, `0006773` missing Figs. 1–4, `0019851`; `doc:c12-025-0018447` strong NDSU Camera Raw guide with 6 dropped inline clauses, `0012670` Sal Cincotta transcript, `0015095` LED PWM/rolling-shutter answer missing question + raw `\$\begingroup\$`, `0015480` Prezi roll with soft hyphens, `0007847` club notes cut off at `and then`; `doc:c12-035-0018737` strong denier explainer cut off at `when in`; `doc:c12-045-0001229`).
3. **Informative prose degraded by ONE localized factual, physics, safety, or unit slip:** (`doc:c12-010-0011419`, `0013120`, `0016660`, `0016949`; `doc:c12-015-0002837`, `0005152`, `0000213`, `0000202`; `doc:c12-025-0019209`, `0017121`, `0001550`, `0009937`; `doc:c12-035-0010682`, `0000317`; `doc:c12-045-0018242`).
4. **Partial forums, elementary summaries & bare course syllabi:** (`doc:c12-010-0006621`, `0000867`; `doc:c12-015-0017063`; `doc:c12-025-0001986` Kiddle kids encyclopedia).

---

## 2. Quick Hard-Case Tie-Break Table (First Match Wins)

| Case | Rule | Verdict |
|---|---|---|
| High `edu` (`>3.0`) but 2-col interlaced, SERP/PAA salad, spun, corrupted math, or unanswered exam (`c12-010-0009897`, `0018538`, `0013191`, `0019176`; `c12-015-0017602`) | Veto 2.2/2.3/2.5/2.8 | **`0` DROP** |
| Fluent LLM-slop monolith, leaked prompt/placeholder, promise-only outline, empty colon stub, or polysemy collision (`c12-025-0011507`, `0010549`, `0003365`; `c12-035-0004560`, `0006533`, `0013582`) | Veto 2.1/2.3 | **`0` DROP** |
| Fluent text inverts core physics/optics/safety/PPE or fabricates gear/history (`c12-010-0015733`, `0016882`; `c12-025-0010228`, `0019181`, `0016743`, `0003334`; `c12-035-0017082`) | Veto 2.4 | **`0` DROP** |
| Otherwise helpful guide has ONE localized factual/unit/physics/safety/truncation slip (`c12-010-0016660`; `c12-015-0000213`; `c12-025-0019209`, `0018447`; `c12-035-0018737`) | Step 2.4 / Step 3 | **`1` DROP** |
| Destructive splice / hacked-forum spam / Wikipedia hover-tooltip popup (`c12-010-0008356`; `c12-015-0018957`, `0003451`; `c12-035-0002867`) | Veto 2.1 | **`0` DROP** |
| Clean-boundary splice leaving an intact substantive technical core (`c12-010-0017168`, `0005152`, `0002071`, `0019457`) | Waive 2.1 → Step 3 | **`2` or `1`** |
| Concise `<250`-word complete causal mechanism, optical proof, or operational rule (`c12-010-0006668`; `c12-015-0007920`; `c12-025-0005866`; `c12-035-0000093`) | Step 3 (no brevity penalty) | **`2` KEEP** |
| Bare "help me" query (`c12-010-0012670`; `c12-035-0005508`) vs rich diagnostic account (`c12-010-0007562`, `0006492`) | Step 2.8 vs Step 3 | **`0` vs `1`/`2`** |
| Rough ESL or low-`edu` forum (`<1.8`) with accurate mechanics, diagnostics, or craft (`c12-010-0003621`, `0011894`; `c12-035-0001881`) | Step 3 | **`2` KEEP** |
| Brand/vendor post: strip pitch — real engineering/craft remains (`c12-010-0007560`; `c12-035-0007829`, `0001881`) vs generic SEO (`c12-025-0015954`; `c12-035-0004013`) | Step 3 | **`2` vs `0`/`1`** |
