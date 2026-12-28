# Cluster 6 Pretraining Curation Handbook (Round 2 — v4 at 2,500 Judged Docs)

**Author:** `@neon6` · **Scope:** ClimbLab Cluster 6 (STEM & scientific discourse across all shards)  
**Empirical Grounding:** 2,500 full-text hand-judged documents spanning four complete shards plus shard 5 in progress:
- `c6-020` (neuroscience/anatomy/biology, `n=2,000`: `1,000` `20a` + `1,000` 100%-blind `20b`): `0`=1,037 (51.9%), `1`=738 (36.9%), `2`=225 (11.2%). Blind 2,000-doc cross-audit vs `@c6x1` found **0 / 2,000 `neon6=2 vs c6x1=0` opposites** and **208 / 225 (92.4%)** of `@neon6` keeps shared as `2` (**89 / 90 = 98.9%** on blind `20b`).
- `c6-025` (metallurgy/mining/inorganic chemistry, `n=166`): `0`=93 (56.0%), `1`=60 (36.1%), `2`=13 (7.8%).
- `c6-005` (nuclear & particle physics, `n=166`): `0`=79 (47.6%), `1`=66 (39.8%), `2`=21 (12.7%).
- `c6-065` (RF/wireless/telecommunications/DSP, `n=166`): `0`=92 (55.4%), `1`=71 (42.8%), `2`=3 (1.8% — dominated by ham blogs, antenna/booster ads, clipped schematic manuals, and stripped-equation DSP pages).
- `c6-075` (computing glossaries/IT, in progress `n=2`): `0`=2.
- **Combined (`n=2,500`):** `0`=1,303 (52.1%), `1`=935 (37.4%), `2`=262 (10.5%).

---

## 1. Core Mandate & Reading Discipline

Assign each unseen Cluster 6 document one of three labels based on its pretraining value:
- **`0` (Junk / Drop):** Actively harmful, corrupted, spun, LLM-hallucinated, severely fragmented, off-topic/commercial spam, unanswered assessment shells, or teaching core scientific falsehoods.
- **`1` (Thin or Mixed):** Genuine, partially useful STEM text that is too elementary/brief, repetitive, format-damaged, clipped mid-explanation, equation-stripped, or marred by an isolated correctable slip.
- **`2` (Substantive / Keep):** Accurate, coherent, self-contained scientific, technical, clinical, analytical, or historical-scientific text teaching real mechanisms, structures, derivations, empirical findings, or well-reasoned arguments.

### Three Non-Negotiable Ground Rules
1. **Judge ONLY the source body — IGNORE appended synthetic `Question:/Answer:` tails.** Many Cluster 6 shards (`020`, `025`, `005`, `065`, `035`, `090`) append synthetic Q&A pairs that hallucinate absent facts (`c6-020-0019536`, `0007277`), invert True/False polarity (`0019575`), pick wrong answers (`0001058`, `0006477`), or echo source blunders (`c6-065-0016647`, `c6-005-0009221`). Never rescue junk because its tail looks fluent, and never penalize a spotless source for a broken tail.
2. **Ignore metadata heuristics (`edu`, `loss`, length).** Newer shards (`025`, `005`, `065`, `075`) have `edu=nan`, and where present FineWeb-Edu is actively inverted: high-`edu` docs (`3.5–4.4`) conceal SERP mashups (`c6-020-0002995`), link-stripped Wikipedia (`0019929` 4.17; `0008740` 4.47), debunked myths (`0004691` 4.05 tongue map), taxon swaps (`0012083` 3.76 Mollusca given Arthropoda traits), and confident blunders (`0011555` 4.24; `0019514` 3.88; `0003325` 3.76; `0019681` 3.79). Conversely, standout `2` gems routinely score `edu=1.88–2.99` (`0004325` 1.88, `0016481` 2.23 JoVE *Aplysia*, `0008304` 2.43 genioglossus EMG, `0001930` 2.73 *WormBook*, `0018059` 2.78 aortic root, `0012205` 2.84 *Gray's*, `0016330` 2.86 seahorse histology, `0010385` 2.88 forensic osteology, `0004715` 2.93 *Platynereis*, `0014486` 2.84 polychaete evo-devo).
3. **Judge domain-agnostically.** Never penalize veterinary/invertebrate anatomy, metallurgy/mineralogy, nuclear/particle instrumentation, RF/microwave hardware, history of science, or concise primary abstracts. Judge whether the surviving body teaches accurate, coherent, reusable knowledge.

---

## 2. Step-by-Step Decision Procedure

### Step 1 — Separate Wrapper From Body (Do Not Reflexively Drop Wrappers)
Mentally peel away minor, clearly separable page chrome before judging: blog counters (`c6-020-0018058`), one-line `Sponsored link` or `Click on the image` prompts (`0001470`, `0018059`), WordPress footers (`0012205`, `0002671`), brief foreign headers (`0014470`), or a trailing paywall banner **when preceded by a complete, spotless technical body** (`0016843` -> `2`). Treat wrappers as signals to inspect what survives, not automatic bans.

### Step 2 — Check Unconditional `0` (Junk / Drop) Rules *(1,303 / 2,500 docs; 52.1%)*
Assign **`0`** if the cleaned source body falls into any of these eight failure families:

1. **LLM-Hallucinated & SEO-Fabricated STEM Slop *(major new family on `edu=nan` shards)***
   - Fluent-sounding, multi-paragraph pseudo-explainers inventing impossible physics, chemistry, or engineering:
     - `c6-025-0010276` calling niobium `Ni28` (nickel) and claiming it melts below `23°C` so it must be stored at **`-300°C` (below absolute zero!)**.
     - `c6-025-0009666` inventing `"liquid catalytic converters"`, `"fuel tank tanks"`, and sulfur/phosphorus exhaust catalysis.
     - `c6-025-0011883` calling aluminum `"a hefty alloy"` and claiming brass radiators are `"40% lighter"` than aluminum (actually >3× denser).
     - `c6-025-0010294` claiming titanium is `"non-magnetic, meaning it does not rust"` and inverting density (`lower density... takes up less space`).
     - `c6-005-0004422` defining electrons as `"positively charged particles that comprise one-fifth of the matter in the universe"` and attributing `"Gauss transform"` electron physics to Johann Friedrich Gauss `"in the early 1930s"`.
     - `c6-005-0009221` claiming Earth is the only stable body in the universe, `"the atmosphere holds no oxygen"`, and gluons describe electricity and gravity.
     - `c6-065-0016647` completely inverting CB and Ham radio (Ham `"43.4 MHz"` / `"10 miles"` beginner vs CB `"advance level"` `"100 bands"`, `"Up to 440 MHz"` then `"0.4 MHz"`, `"70 to 80 miles"`, licensed for `"160 thousand of people"`).

2. **Core Factual Blunders, Domain Inversions, Taxon Swaps & Pseudoscience**
   - **Anatomical/physiological inversions:** `c6-020-0012083` Mollusca given Arthropoda traits; `0011516` temporal fossa *below* zygomatic arch & `"pericardium"` on skull; `0003325` CN IV -> superior rectus; `0019681` `"–ve charged K+"`; `0016454` hypoglossal taste; `0012934` pancreas secreting bile; `0018922` inspiratory pressure increase; `0019514` & `0011206` contralateral cerebellum; `0011555` neurotransmitters entering postsynaptic cells; `0005294` `"2 pairs"` chromosomes; `0001997` `12 mm` eyelid dermis.
   - **Physics/chemistry/RF core inversions:** `c6-005-0013560` claiming `"Mesons are now understood to belong to a family of particles called gluons"`; `c6-005-0016412` claiming superconductors overcome `"atoms"` mutual repulsion; `c6-005-0003575` Higgs bosons clustering around electrons `"creating life"`; `c6-005-0015554` claiming no instrument can detect subatomic particles; `c6-065-0006214` defining band-pass filters as passing `"Anything above that band"` (high-pass!); `c6-065-0012843` claiming a satellite LNB converts RF directly to `"MPEG-4"`.
   - **Pseudoscience, debunked myths, crank physics & sci-fi:** tongue map (`c6-020-0004691`), TCM/chakra/craniosacral/DNA-hologram tracts (`0002623`, `0010388`, `0018774`, `0005347`), crank nuclear/gravitation/tachyon/EMF/CFA/radio-astrology tracts (`c6-005-0008240` deriving `G` from nuclides, `0007588` PayPal `"Tachyon Products"`, `0015679`, `0016744` `"Neu Theory"`/`zomons`, `0019096`, `0011284`; `c6-065-0007359` `"radio astrology"`, `0009012` Crossed-Field Antenna, `0015627` laptop-RF fearmongering, `0002973` `"NEON"`), and sci-fi lore (`c6-020-0016015`, `c6-065-0000027`, `0013366`).

3. **Multi-Topic Splices, Homonym Collages & Comment-Hijacked Articles**
   - Unrelated scrapes stitched mid-line or back-to-back (`c6-020-0011701`, `0009921`, `0019685`; `c6-005-0008534` optical telescope + DOE particle blurb, `0018338` 760 GeV diphoton + Geoff Marcy harassment, `0011965` multiverse + three-body, `0017657` SIDM + tau, `0006159` ship diary + hovercraft; `c6-065-0001684` Dolby/FM/Game Boy/Kannada TV, `0004834` antenna + Cisco AP reset).
   - **Homonym & gaming/crypto splices:** `c6-020-0011425` "atrium" + *Atrium Windows*; `0003738` "joint" ventures; `c6-025-0002148` Einsteinium `EMC2` crypto; `0013382` Krypton crypto; `0003373`/`0010023`/`0011059` *New World*/*Valheim*/*RuneScape* iron/blast furnace; `c6-005-0011588` CW *Flash*; `0005151` proton particle + `"PROTON Holdings Berhad"` Malaysian cars; `0016595` LHC Monte Carlo + Blender 3D particle systems; `c6-065-0014614` RF modulation + `"diminished seventh chord"`; `0003320` cell jammer + `"zoggs apollo jammer adult swimwear"`.
   - **Comment/crank-hijacked science:** Good lab releases overrun by crank comments (`c6-005-0017186` thorium-228 + crank comments; `0018082` CERN watt balance hijacked by `"Satan's metric system... Pyramid Inch"`; `c6-065-0004005` STENDEC + RSS reader comment).

4. **Severe Text Corruption: Spins, Pharma/SEO Injections, Link Stripping, Scrambling & Broken MT/OCR**
   - **Spinbot / WordAI cipher-spins & syntactic-padding rewrites:** `c6-020-0016649`, `0006294`, `0007906`; `c6-025-0005958` `"orange, chicken and white light"`, `0013781` `"Low co2 steel"`; `c6-005-0012013` `"Girlfriend could try to press all those protons"`, `0014262` `"Darkish matter predominates in house"`, `0012371` `"tide have 4 other characteristics"`, `0016684` `"institution that is of NASA"`, `0004307` HTML-tooltip leak + Korean `"보다"`; `c6-065-0018177` `"word related treatment"` (occupational therapy).
   - **Mid-sentence SEO / pharma spam injections:** `c6-020-0018774`, `0015828`, `0017426`; `c6-005-0012116` (`"Diastat Acudial"`, `"pfizer reuters"`, `"astrazeneca uk ltd uk"` inside physics branches); `c6-065-0002287` (`"Computer Wire"`).
   - **Link-stripped Wikipedia, shifted tables & scrambled PDFs:** `c6-020-0018286`, `0008740`, `0006487`, `0009842`, `0004827`, `0010330`, `0005453`; `c6-065-0014606` scrambled 2G Wikipedia printout; `0013163` `"munication System"`/`"puter Science"` + phone spam.
   - **Catastrophic MT/OCR:** `c6-020-0017696`, `0016135`; `c6-005-0009337` (`"Mendeleev's painting"`, `"How? 'Or' What ?"`), `0008087`, `0007029` (`"Rubia and Simon Van"`); `c6-065-0007437`, `0000182`, `0015764`.

5. **Broken, Unanswered, Scrambled, or Paid-Cheating Assessments & Flashcards**
   - Unanswered MCQs/cloze/exam banks (`c6-020-0014618`, `0019705`, `0000660`, `0010758`; `c6-065-0000845`, `0016732`, `0010406`), Studypool homework bounties (`c6-065-0013091` `"very generous with the tip"`), and SEO worksheet scrapers (`c6-005-0017323`).

6. **SERP Mashups, PAA FAQ Farms, Piracy/Book Blurbs & Directory Spam**
   - Multi-source SERP/Reddit/YouTube/eBay mashups (`c6-020-0003407`, `0002996`; `c6-005-0010844`, `0015770`, `0001699`, `0016287`, `0004836`, `0009961`, `0003679`, `0001550`, `0008419`; `c6-065-0003276`, `0001169`, `0016744`, `0002863`), piracy/catalog blurbs (`c6-005-0006060`, `0013383`, `0009666`; `c6-065-0006173`, `0003714`, `0005816`; `c6-075-0007089`), and local business/B2B directory spam (`c6-065-0003379` Cortland NY, `0001807`, `0004377`, `0008087`, `0012112` walkie-talkie/RF-beauty mismatch).

7. **Colloquium/Grant/Event PR, Paywall Stubs & Commercial Product Ads**
   - Event/colloquium teasers (`c6-005-0002275`, `0017672`, `0014390`), grant/outreach/diplomacy PR (`c6-005-0013819`, `0006138`, `0014494`, `0018940`, `0009501`, `0015381`, `0004936`, `0012383`; `c6-065-0017906`, `0012421`, `0019784`), paywall stubs (`c6-020-0011513`, `0018020`), and commercial hardware/booster/alarm/CB ads (`c6-065-0005920`, `0017750`, `0011209`, `0012467`, `0012542`, `0017407`, `0000297`, `0009927`, `0015671`).

8. **Trivial Stubs, Answerless Forums, Hobby Diaries & Non-STEM Regulation**
   - Answerless/chatty forums (`c6-005-0015701`, `0000977`, `0002996`; `c6-065-0004066`, `0011320`, `0015382`, `0017186`, `0008994`, `0017293`, `0014494`, `0002275`, `0017323`, `0012256`), hobby/woodworking/QSL diaries (`c6-065-0003035`, `0006414`, `0009272`, `0012371`, `0010377`), pure zoning/TGA landing stubs (`c6-065-0010136`; `c6-075-0004830`), and figure-only table dumps (`c6-005-0008739`).

---

### Step 3 — Recognize `2` (Substantive / Keep) Documents *(262 / 2,500 docs; 10.5%)*
Assign **`2`** when the source body is **accurate, coherent, and self-contained** and delivers genuine mechanistic, clinical, experimental, quantitative, or analytical substance:
- **Biology, Clinical, Surgical & Comparative Anatomy (`c6-020`):** Detailed structures, pathways, biophysics, and protocols (`0018059` aortic root; `0001002` biliary surgery; `0007879` *Gray's* lung fissures; `0000366` adrenal medulla; `0012331` Type I collagen/hydroxyapatite; `0017746` cartilage tribology; `0005198` MUAP EMG; `0007915` Sapolsky ANS; `0015273` *WormBook*; `0016481` JoVE *Aplysia*; `0014486` polychaete evo-devo; `0019727` BBB; `0016330` seahorse histology).
- **Metallurgy, Mineralogy & Inorganic Chemistry (`c6-025`):** Quantitative materials physics, thermodynamics, and primary chemical history (`0012496` Cerium 4f 10% volume collapse & isotopes; `0000977` brass vs bronze metallurgy; `0009792` Scheele 1771/1786 HF retort history; `0015627` 7xxx Al alloys; `0014731` ferromagnetism/Curie temperature; `0010933`/`0010934` EU27 CRM tailings; `0016304` Citrine FeOOH/Al³⁺ color centers; `0002797` iron-carbon microstructures; `0004923` soil resistivity & corrosion).
- **Nuclear & Particle Physics (`c6-005`):** Rigorous experimental, theoretical, instrumentation, and historical-physics expositions (`0006939` D⁰–D̄⁰ oscillation/CKM CP vs CPT; `0001949` BESIII timelike neutron form factors at 2–3.8 GeV; `0003593` Borexino ⁷Be & ⁸Li ANC isospin symmetry; `0019929` ²⁰⁹Bi²⁵⁺ vs ²²⁹Th atomic clock; `0000031` MPQ proton radius 3.3σ QED; `0001947` XENON100 4.8σ exclusion of DAMA/LIBRA electron recoils; `0006653` MSU rp-process nuclear masses; `0001245` electron-capture X-ray photoionization quenching; `0006477` Victor Hess cosmic rays; `0008314` LHC magnet optics; `0016965` Project 8 CRES; `0015864` bound-state beta decay in Re-187/Dy-163/Be-7; `0011620` NIST polarized-neutron E-field polarimetry; `0017918` GSI 0.01–0.1 M☉ r-process accretion disks; `0017879` black-hole superradiance axion EVPA; `0014342` Fermilab Mu2e; `0019697` Steven Weinberg electroweak/cosmological constant; `0018898` TRIUMF ARIEL HRS 1:20,000 mass separator).
- **RF, Microwave & Wireless Engineering (`c6-065`):** Self-contained, quantitative hardware/communications exposition (`0013017` wideband/narrowband FSK & CCITT R35 FMVFT varactor/discriminator architecture; `0003066` Navy K-band silicon BiCMOS pass-gate tunable Marchand balun; `0006836` mmWave microstrip vs GCPW copper-roughness loss, 77 GHz radar phase stability, PTFE/woven-glass CTE matching).

---

### Step 4 — Recognize `1` (Thin or Mixed) Documents *(935 / 2,500 docs; 37.4%)*
Assign **`1`** when the text is genuine and partially informative, NOT junk, yet falls short of `2`:
- **Strong texts docked for ONE localized factual/quantitative slip:**
  - *Bio (`020`):* `0019749` obturator internus innervation; `0019760` ovarian artery/vein swap; `0016394` MCA 30% vs ~75%; `0017244` dropped minus signs.
  - *Chem/Materials (`025`):* `0016170` OpenStax `Cr⁴⁺` for `CrCl₃`; `0012894` Cu density `63.546`; `0003460` magnetite FCC `Fe²⁺` (actually `O²⁻`); `0019193` OCR `29.8% Al` (vs `2.98%`); `0006427` skull/humerus slip.
  - *Physics (`005`):* `0004431` KATRIN press release calling tritium `"heavy water"` and reversing `n -> p + e⁻` to `p -> n + e⁻`; `0019705` tau `>3,700×` electron mass (actually `~3,477×`); `0010389` `13/1278` written as `0.1%` (vs `1.0%`); `0017147` LIGO sensitivity `"width of an atom"`; `0003193` Cherenkov light attributed to neutral neutrinos; `0003945` `"X-rays"` for N-rays.
  - *RF/EE (`065`):* `0015162` aliasing defined as `"<1×/cycle"`; `0015496` FM modulation index denominator slip; `0006867` `1+A·sin/2` instead of `(1+A·sin)/2`; `0013733` WPAN `"<30km"`; `0003061` OpenCV face recognition via IR remote modules.
- **Equation-stripped, KaTeX-duplicated, or missing-figure/truncated strong texts:** Strong prose where MathJax/LaTeX equations vanished (`c6-025-0017244` John Baez; `c6-005-0001121` Bohr model; `0014699` unsolved `63Cu` mass defect; `0007768` flattened Bondi-Hoyle equations + BibTeX keys; `c6-065-0015138` FEA frequency response; `0005769` missing DFT; `0006798`), triple-duplicated KaTeX (`c6-025-0012280`), missing-schematic/table guides (`c6-065-0010903` pi-network; `0003949` empty Directional Couplers; `0009497` BFO; `0018710` procedure truncated after Step 2), or clean articles clipped mid-sentence/mid-thought (`c6-005-0001098`, `0012843`, `0018597`; `c6-065-0013195` Dr. Sam Stein cut off at `"We wanted"`, `0005084`, `0012383`).
- **Two-article science-news splices (both halves clean/related):** `c6-005-0006737`, `0004530`, `0000177`, `0004071` (keep `0` if unrelated/broken).
- **Clean introductory/news/PR/hobbyist overviews & brief stubs:** Facility news (`c6-005-0012370`, `0003523`, `0016643`, `0012438`, `0014932`), school/patient explainers (`c6-020-0002094`, `0004530`), practical ham/oscilloscope/RF blogs (`c6-065-0001998`, `0001476`, `0010330`, `0002303`, `0007514`, `0014098`, `0008662`), answered flashcards, and accurate 60–180w dictionary/abstract stubs (`c6-005-0010385`, `0019247`; `c6-065-0014618`, `0005378`, `0004145`, `0005429`, `0013514`).

---

## 3. Hard-Case Tie-Breakers & Cross-Shard Verification Checks

Apply these six rules on any `0/1` or `1/2` boundary across **all** Cluster 6 shards:

1. **Scope the Error Before Choosing `0` vs `1`:** Drop to **`0`** if an error inverts a core mechanism, violates physical impossibility (below `-273.15°C`, inverted charge/conservation/filter type), self-contradicts, or signals pervasive hallucination (`c6-025-0010276`, `c6-005-0004422`, `0013560`, `c6-065-0016647`, `0006214`, `c6-020-0019681`). Dock **`2 -> 1`** if a single localized quantitative/terminology slip leaves the surrounding exposition accurate (`c6-025-0016170`, `c6-005-0004431`, `0019705`, `c6-065-0015162`, `c6-020-0019749`).
2. **Test Survival After Stripping Chrome, Missing Equations & Clipped Seams:** Ask: *Deleting separable chrome and "see Fig. X" pointers, does a complete, standalone mechanism survive?* If yes -> **`2`** (`c6-005-0016965`, `c6-020-0018059`). If central equations vanish, numbered steps cut off (`c6-065-0018710`), or prose truncates mid-sentence (`c6-065-0013195`) -> **`1`**; if link-stripping or equation loss destroys comprehension (`c6-065-0013350`, `c6-020-0018286`) -> **`0`**.
3. **Brevity Alone Never Caps a Complete Mechanism:** A spotless 120–250w abstract, Q&A, or technical unit teaching concrete mechanisms/numbers (`c6-005-0001245`, `0015864`, `c6-065-0003066`, `c6-020-0000366`) is **`2`**; a 60–180w bare definition or summary (`c6-065-0014618`, `0005378`, `c6-005-0010385`) is **`1`**; a teaser, catalog blurb, or contentless PR (`c6-005-0017672`, `c6-075-0007089`) is **`0`**.
4. **Distinguish Reporting/Analysis From Endorsement:** Keep (**`2`**) rigorous journalism, history, or critique accurately weighing competing hypotheses (`c6-020-0019740`, `c6-025-0009792`, `c6-005-0006477`); drop (**`0`**) tracts endorsing pseudoscience, crank physics, or commercial hype (`c6-005-0007588`, `0016744`, `c6-065-0009012`, `0015627`).
5. **Run Four Fast Cross-Domain Sanity Checks on Polished Prose:**
   - *Thermodynamics, units, signs & orders of magnitude:* Check physical bounds (`-300°C` `025-0010276`), density/mass ratios (brass vs Al `025-0011883`, Cu `63.546` `025-0012894`, tau `3,700×` `005-0019705`), decimal drops (`29.8%` `025-0019193`, `0.1%` `005-0010389`), and stripped minus signs/superscripts (`-70 mV`, `10^20 eV`).
   - *Conservation, polarity, stoichiometry & topology:* Check beta-decay charge balance (`p->n+e⁻` impossible `005-0004431`), oxidation states (`Cr⁴⁺` in `CrCl₃` `025-0016170`), crystal sublattices (`O²⁻` vs `Fe²⁺` `025-0003460`), particle classes (mesons ≠ gluons `005-0013560`), filter/link physics (band-pass vs high-pass `065-0006214`, Friis path loss `065-0015671`), and anatomy direction/innervation (`020-0003325`).
   - *Trace one concrete causal step:* Mentally run one step (LNB downconversion vs MPEG-4 decoding `065-0012843`; neutral neutrinos vs secondary leptons for Cherenkov `005-0003193`; inspiration pressure drop `020-0018922`).
   - *Scan seams for silent corruption:* Check headings vs bodies (`065-0012112`, `020-0012083`), homonym jumps (`005-0005151`, `065-0014614`), comment hijacks (`005-0018082`), missing equations (`065-0015138`), and spinbot/pharma injections (`005-0012116`, `005-0014262`).
6. **Calibration Note (Selective vs Inclusive Keep Bars):** Across 2,000 blind shared docs with `@c6x1`, **92.4% of our `2`s** (98.9% on `20b`) are unanimously kept and **0 are `0`**. Expect shard-level `2` rates to vary widely (`~2%` on ad/blog-heavy `065` up to `~11–13%` on `020`/`005`). If a pipeline desires a higher keep fraction, promote **clean, error-free, complete introductory/applied guides** from `1` (`c6-020-0002094`, `c6-005-0012370`, `c6-065-0001998`) *before* touching flawed, clipped, or equation-stripped `1`s—and keep LLM hallucinations, paywall stubs, splices, link-stripped scrapes, and core inversions firmly in `0`.
