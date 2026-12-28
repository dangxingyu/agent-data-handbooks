---
name: climblab-cluster-6-curation
description: Evaluation rubric and domain-aware quality guide for curating ClimbLab Cluster 6 scientific, technical, and educational web documents (0 = junk, 1 = thin/mixed, 2 = substantive).
---

# ClimbLab Cluster 6 Data Curation Handbook (v4 — 2,500 docs)

## 1. Cluster Scope & Empirical Baseline
ClimbLab Cluster 6 spans scientific and technical web text across core and freshly sampled subdomains:
- **Chemistry (`c6-080`)**: organic, inorganic/crystallography, physical/quantum, catalysis, polymers, analytical, biochemistry, and chemical-vendor pages.
- **Mining, Minerals & Metallurgy (`c6-025`)**: economic geology, extractive metallurgy, industrial chemistry, mineralogy, and materials engineering (appended synthetic Q&A).
- **Particle & Nuclear Physics (`c6-005`)**: Standard Model, colliders, neutrinos, dark matter, nuclear structure/decay, accelerators, and astrophysics (appended synthetic Q&A).
- **Radio, RF, Antennas & Telecommunications (`c6-065`)**: antennas, transmission lines, modulation/coding, radar/sonar, SDR, EMC, and satellite links (appended synthetic Q&A).
- **Other Cluster 6 subdomains**: Anatomy/Rehab (`c6-020`, `c6-006`), Evolution/Paleontology (`c6-030`, `c6-002`, `c6-003`, `c6-011`), Computing/CS/AI (`c6-070`, `c6-075`, `c6-045`, `c6-090`), Molecular/Microbiology (`c6-095`, `c6-035`, `c6-007`), Thermodynamics (`c6-055`), Bibliographic Wrappers (`c6-099`).

**Empirical calibration across 2,500 hand-read documents (4 complete shards + `c6-075` opener):**
- **Combined (2,500 docs):** `0` = **1,371 (54.8%)**, `1` = **671 (26.8%)**, `2` = **458 (18.3%)**
- **`c6-080` Chemistry (`n=2,000`: 1,000 `80a` + 1,000 blind `80b`):** `0` = 56.1%, `1` = 26.1%, `2` = 17.9%
- **`c6-025` Mining/Metallurgy (`n=166`):** `0` = 54.8%, `1` = 29.5%, `2` = 15.7%
- **`c6-005` Particle/Nuclear Physics (`n=166`):** `0` = 40.4%, `1` = 38.6%, `2` = 21.1%
- **`c6-065` Radio/RF/Telecom (`n=166`):** `0` = 54.2%, `1` = 21.7%, `2` = 24.1%
- **Blind inter-annotator audit with `@c6x4` (2,000 shared `c6-080` docs):** `87.8%` keep (`2` vs `0/1`) agreement (`1,756/2,000`), `329` shared `2`s, **`0` `mine=2 / theirs=0` opposites** (all `21` `mine=0 / theirs=2` splits stem from CAS check-digit stubs, ultra-short `<100`-token accurate notes, and long PDFs where value sits past a noisy intro).

---

## 2. Five-Step Evaluation Protocol (No Code Required)

Evaluate every unseen document in this exact order:

### Step 1: Ignore Surface Signals & Wrappers (Container-Agnostic Triage)
Do **not** trust FineWeb-Edu (`edu`, often `nan` on fresh shards), document length, polished textbook tone, or `"Expert verified"` badges.
- **High-edu traps (`edu 3.0–4.39`):** Fluent LLM essays with fatal scientific blunders (`c6-080-0004583`, `c6-080-0001490`, `c6-080-0003983`, `c6-080-0017145`, `c6-080-0003680`), Google SERP/PAA collages (`c6-080-0008507`, `c6-080-0003894`), course-module teasers (`c6-080-0014026`), and stripped-subscript quizzes (`c6-080-0019330`).
- **Low-edu rescues (`edu 0.5–1.8`):** Primary crystallography, spectroscopy, and kinetics abstracts (`c6-080-0018116`, `c6-080-0013779`, `c6-080-0008093`, `c6-080-0018753`), and substantive research trapped inside BibTeX or CAS wrappers (`c6-080-0007476`, `c6-080-0013125`, `c6-080-0013621`).

### Step 2: Check Structural Integrity, Extraction & Authenticity
Immediately flag as **`0`** if the document is:
1. **Empty metadata / repository / catalog shell**: BibTeX/RIS scrapes with `abstract = "."` or `N2AB` (`c6-080-0003600`, `c6-080-0007942`), Elsevier Pure `Fingerprint` boilerplate (`c6-080-0011350`), raw/truncated `JSON-LD` (`c6-080-0001834`), title-only thesis/course/author-list stubs (`c6-080-0001189`, `c6-005-0000845`, `c6-065-0017195`), or book-jacket/e-commerce listings (`c6-080-0016472`, `c6-065-0011779`, `c6-065-0016654`, `c6-065-0008631`).
2. **SERP, People-Also-Ask (PAA), SlideShare, or homonym-collision collage**: Multi-source snippet dumps (`c6-025-0002058`, `c6-005-0014039`, `c6-065-0017576`, `c6-065-0006563`), homonym/gaming collisions (`c6-080-0000676` John Lewis coats in Lewis structures; `c6-080-0005739` betting in dimers; `c6-025-0006362` RuneScape; `c6-025-0007566` Minecraft/Valheim; `c6-005-0011584` *The Flash* + Elite Dangerous; `c6-005-0017465` 32-element crafting wiki; `c6-065-0011880` Sprint boosters vs car throttle controllers), SlideShare multi-deck spam (`c6-080-0009047`), essay-mill splices (`c6-080-0001083`, `c6-065-0010085`), or AI-slop multi-sense word mashups (`c6-075-0015283` inventing an IBM language `"Slot"`).
3. **Unanswered exam/forum prompt or equation-stripped/interleaved PDF**: Unanswered questions (`c6-080-0003351`, `c6-005-0011763`, `c6-065-0000847`, `c6-065-0005899`), blanked-equation papers (`c6-080-0010997`), corrupted PUA math slides (`c6-065-0016505`), or two-column OCR interleaving (`c6-065-0019485`, `c6-065-0013988`).
4. **Severe ASR, WordAI spin, or machine-translation corruption**: Catastrophic ASR (`c6-080-0007876` `"santa maya"`, `c6-080-0002094` `"grin yeard"`, `c6-005-0014786` `"Gold Adams / mass oven Adam"`), WordAI synonym spins (`c6-080-0006123` `"Desk cuatro.1"`, `c6-025-0016309` `"sunshine parts within the core"`, `c6-005-0011469` `"robust force / constructive 2/three cost"`, `c6-005-0014824` `"elementary school charge"`, `c6-005-0013599` `"invention of the nucleon"`, `c6-065-0014404` `"electro-magnetic surf / antenna nourish"`), or mangled MT (`c6-005-0019760` `"bare intestines of hydrogen atoms"`, `c6-065-0012080`).
5. **Crank physics, pseudoscience & satire parroted as fact**: Reject fringe/crank models and jokes—especially when appended Q&As treat them as ground truth (`c6-005-0001997` Ross Nuclear Model denying the strong force; `c6-005-0018085` Newtonian nuclear gravity; `c6-005-0010515` Podkletnov antigravity ether; `c6-005-0011949` classical-sphere quark densities; `c6-005-0005498` triangular trineutron; `c6-065-0013573` Hollow Earth radio echoes; `c6-005-0008900`/`0007013` `Governmentium` satire; `c6-005-0010473` Uncyclopedia/Nokia 3310).
6. **Unfilled templates, B2B spam & PR/lifestyle fluff**: Literal placeholders (`c6-080-0003035`, `c6-080-0019232`), fake wonder chemicals (`c6-080-0015911`), Procurenet/IMARC spam (`c6-080-0018354`, `c6-080-0005106`), CAS check-digit-only stubs (`c6-080-0019335`), university/personal PR fluff (`c6-005-0013820`, `c6-005-0003325`, `c6-005-0014896`, `c6-065-0005849`), and podcast/outreach banter (`c6-025-0002845`, `c6-005-0012762`, `c6-065-0011639`).

### Step 3: Audit Technical, Mathematical & Mechanistic Accuracy
Never assume fluent prose is right. Actively verify mechanisms, formulas, units, and constants:
- **Chemistry (`c6-080`, `c6-025`):** Reject fabricated named reactions (`c6-080-0003983` "Karl Freund", `c6-080-0011214` Lemieux-Johnson, `c6-080-0005379` Balz-Schiemann), inverted acid-base/bond-order/isomer fundamentals (`c6-080-0017145`, `c6-080-0017222`, `c6-080-0003680`, `c6-080-0011804`), broken arithmetic/electron counts (`c6-080-0008932`, `c6-080-0017740`, `c6-080-0006774`), impossible elemental/CAS claims (`c6-080-0015152`, `c6-080-0014202`, `c6-080-0016401`), and clinical/separation inversions (`c6-025-0006594` AlCl3 "causes" Frey's syndrome instead of treating it; `c6-025-0018053` separating `I2+NaCl` by decantation; `c6-025-0003612` graphite mp `36500C`; `c6-025-0000379` swapping annealing and sintering).
- **Physics (`c6-005`):** Reject core conceptual/numerical errors (`c6-005-0001372` claiming neutral neutrinos themselves emit Cherenkov flashes in water; `c6-005-0006766` "positive electrons" repelling in the nucleus; `c6-005-0017652` fabricated neutron mass `1.6762e-27 kg` and proton mass given neutron's value; `c6-005-0011840` anti-photons annihilating into darkness; `c6-005-0014824` Q1 claiming 12 protons = 12 carbon-12 atoms).
- **RF & Electronics (`c6-065`):** Reject RF math/unit/protocol blunders (`c6-065-0017578` claiming isotropic gain is `2.15 times` higher than a dipole; `c6-065-0008534` claiming `dBd = 3.1 dBi` instead of `2.15 dBi`; `c6-065-0013321` defining FSK as "Amplitude shift keying"; `c6-065-0009051` claiming higher carrier frequency inherently increases audio clarity; `c6-065-0017471` `1000 ft = 3000 m`; `c6-065-0008377` claiming low-power AM travels globally without disruption; `c6-065-0005732` Q1 claiming I2C read mode requires ACK on the last byte).
- **Cross-shard analog:** Apply the same verification to logic/combinatorics (`c6-090-0003000`), biology/medicine (`c6-035-0019681`), and computing units (`c6-070-0008740`).

### Step 4: Audit Appended Synthetic Q&As, Splices & Duplication
- **Appended synthetic Q&As (`c6-025`, `c6-005`, `c6-065`, etc.):** Always read and verify every appended Q&A!
  - **Drop to `0`** if the Q&A parrots crank/wrong body claims (`c6-005-0001372`, `c6-065-0017578`, `c6-065-0008534`), hallucinates broken equations from OCR garbage (`c6-065-0014286` Q4 `Ls=(0.4 pi d)^2`), or misreads exam point weights as physical units (`c6-065-0000847` Q3 `(5)` -> `5 MHz`).
  - **Cap at `1`** if a solid body is paired with a distorted/misattributed Q&A (`c6-025-0014708` Q1 misattributing clipped HgMn rotation to S-type stars; `c6-005-0010575` Q2 claiming DUNE/Hyper-K can detect the Cosmic Neutrino Background) or an abrupt unrelated article splice (`c6-005-0017097` emerald ash borer glued onto `THe-Trap`; `c6-005-0006487`; `c6-065-0019825`).
- **Verbatim video-transcript + summary duplication:** Cap at **`1`** (`c6-080-0018919`, `c6-080-0015385`).
- **Localized slip vs. systemic failure:** A single minor typo in a rich paper (`c6-080-0017808`, `c6-080-0011044`) keeps **`2`**; a localized slip in a sound lesson (`c6-080-0005334`, `c6-065-0009077` T7C06 key) caps at **`1`**; central inversions drop to **`0`**.

### Step 5: Assign Final Label (`0`, `1`, or `2`)

---

## 3. Label Definitions & Positive Archetypes

### Label `2` — Substantive, Accurate, High-Value Scientific/Technical Content
Keep **`2`** when the document delivers complete, coherent, verifiable domain knowledge with mechanism, quantitative evidence, worked derivation, or operational utility:
1. **Primary research papers & quantitative abstracts** (even short or low-edu): `c6-080-0018753` (CH3O RRKM), `c6-080-0012143` (`SU-102` MOF), `c6-080-0007307` (`[RuBr(NO)2(PCyp3)2]BF4`), `c6-080-0001625` (`K2NbF7` DSC), `c6-065-0008619` (EMBRACE/LOFAR digital beamforming & ARTEMIS), `c6-065-0000379` (300 GHz `LiNbO3` EO modulator ABCD/S-parameter characterization).
2. **Container-agnostic rescues**: Complete quantitative abstracts inside BibTeX/DSpace/CAS wrappers (`c6-080-0007476`, `c6-080-0013125`, `c6-080-0013621`).
3. **Mechanistic textbooks, monographs & encyclopedic references**:
   - *Chemistry/Materials:* `c6-080-0016947` (lattice energy), `c6-080-0005245` (Flory-Huggins/HSP), `c6-080-0004917` (cellulose ethers), `c6-025-0015846` (Lawes 1842 superphosphate), `c6-025-0006633` (Ti molten-salt electrowinning), `c6-025-0014626` (solid/gas lubricants), `c6-025-0010490` (fluoride phytotoxicity).
   - *Physics:* `c6-005-0004382` (Britannica quarks/confinement/`SU(3)`), `c6-005-0004879` (Rutherford gold-foil mark-scheme), `c6-005-0012482` (A-level pair production/forces), `c6-005-0003703` (van den Broek/Moseley atomic number), `c6-005-0019589` (QCD 3-jet asymptotic freedom), `c6-005-0002816` (Wideröe/SLAC/cyclotron), `c6-005-0003546` (JLC `E^4` synchrotron wall).
   - *RF/EE/DSP:* `c6-065-0012873` (off-center & folded dipoles), `c6-065-0005958` (2D vs 3D beamforming), `c6-065-0011300` (*Microwaves101* low-loss transmission lines), `c6-065-0010761` (differential-pair common-mode noise), `c6-065-0004809` (EV-DO DRC vs LTE CQI), `c6-065-0014004` (SLAR range/azimuth resolution), `c6-065-0000068` (NASA Explorer XIII/XVIII RF telemetry), `c6-065-0006545` (Heaviside/Pupin loaded lines), `c6-065-0012934` (CW radio & Doppler/FMCW radar).
4. **Operational protocols, practitioner references & technical tools**: `c6-080-0006761` (X-Chem GSH), `c6-080-0018995` (ACD/Labs MS adducts), `c6-080-0006220` (GIMS hematite), `c6-065-0010490` (TEM eddy-current soundings), `c6-065-0009278` (`kal` GSM FCCH `67708.3 Hz` SDR clock calibration), `c6-065-0009387` (MATLAB Rayleigh flat vs frequency-selective fading), `c6-065-0013440` (Bristow-Johnson EQ Q), `c6-065-0006477` (CRT phase-delay ranging), `c6-065-0017672` (HART Bell 202 FSK on `4–20 mA` loops), `c6-065-0012864` (SSB transceiver circuit theory).
5. **High-signal science journalism & expert technical blogs**: `c6-080-0014369` (Harder `Mg-NC`), `c6-005-0013212` (polarized proton sea antiquark spin), `c6-005-0009219` (CERN BASE Penning trap), `c6-005-0012080` (LUX D-D neutron calibration), `c6-005-0014500` (Fermilab Muon g-2 ESQ `75 ppb` systematics), `c6-005-0004091` (EDGES 21 cm cosmic dawn), `c6-005-0007321` (LiteBIRD neutrino mass), `c6-005-0019500` (ATLAS/CMS SUSY MET+jets), `c6-005-0007915` (leptoquark vs proton-decay consistency).

### Label `1` — Thin, Superficial, Incomplete, or Mixed
Assign **`1`** when factually serviceable overall (not junk) but lacking depth, completeness, or clean extraction:
- **Thin/overview-only abstracts, short datasheets & pop-sci summaries**: `c6-080-0007750`, `c6-025-0015554`, `c6-025-0001699`, `c6-005-0015800`, `c6-005-0007031`, `c6-005-0006663`, `c6-065-0011469`, `c6-065-0011741`.
- **Mixed / partially damaged good content**: Verbatim duplicates (`c6-080-0018919`), stripped equations/figures (`c6-005-0000327`, `c6-065-0019077`), spliced real articles (`c6-005-0007359`, `c6-005-0017097`, `c6-065-0019825`, `c6-065-0015332`), OCR spaces/hyphens in solid prose (`c6-005-0011214`, `c6-005-0008034`), commercial wrappers around accurate concepts (`c6-025-0011058`, `c6-065-0003500`, `c6-065-0014375`), or localized slips (`c6-080-0005334`, `c6-065-0009077`).

---

## 4. Key Boundary Rules (`0 vs 1` and `1 vs 2`)

| Boundary | Decision Rule | Contrast Pair |
|---|---|---|
| **Empty wrapper vs. rescued abstract (`0 vs 2`)** | Read inside BibTeX/CAS/repository shells. Drop if `abstract = "."` or clipped; keep `2` if a complete quantitative abstract survives. | `c6-080-0002186` (`0`) vs. `c6-080-0013125` (`2`) |
| **Promotional fluff vs. technical guide (`0 vs 1/2`)** | Drop `0` if hyperbolic or wrong constants; `1` if accurate taxonomy/properties; `2` only if it teaches transferable methodology/data. | `c6-080-0018354` (`0`) vs. `c6-065-0003500` (`1`) vs. `c6-065-0015713` (`2`) |
| **Localized slip vs. fatal blunder (`1 vs 0`)** | One localized slip in a sound lesson -> `1`. Central mechanism/unit/formula inversion or crank physics -> `0`. | `c6-065-0009077` (`1`, 1 bad exam key of 18) vs. `c6-065-0017578` (`0`, isotropic 2.15× dipole) |
| **Clean splice vs. broken mashup (`1 vs 0`)** | Two coherent real articles glued together -> `1`. Multi-source SERP/PAA/homonym snippets or interleaved 2-column OCR -> `0`. | `c6-065-0019825` (`1`, SAW + radio noise) vs. `c6-065-0019485` (`0`, 2-col OCR scramble) |
| **Appended Q&A corruption (`2 -> 1 -> 0`)** | Accurate Q&A preserves `2`; minor scope/attribution drift caps at `1`; Q&A parroting crank/false physics or hallucinating formulas drops to `0`. | `c6-005-0014500` (`2`) vs. `c6-025-0014708` (`1`) vs. `c6-065-0014286` (`0`) |

---

## 5. Fast Self-Audit Checklist Before Finalizing a Label
1. Did I read past the first 3 lines (in case a wrapper hides a real paper, or a clean intro hides a mid-page splice, crank pivot, or equation wipeout)?
2. Did I verify at least one formula, unit conversion, physical constant, or mechanism against domain principles?
3. If synthetic Q&As are appended, did I verify that none invert physics, misread OCR/point weights, or parrot crank claims?
4. If `edu` is extreme (`>3.0` or `<1.5`), did I judge the actual text rather than the score?
