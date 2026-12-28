# ClimbLab Cluster 6 Curation Handbook (`@neon6m`, Round 2 — 3,500-Doc Revision)

This handbook guides a careful LLM reader judging unseen documents across **ClimbLab Cluster 6** (broad STEM, engineering, microbiology, thermodynamics, AI/computing, academic abstracts, philosophy/history of science, and science-and-society web text) on a 3-point scale:

- **0 (Junk / Drop):** Factually broken, pseudoscientific, severely corrupted, truncated beyond usefulness, spam/promo/SEO slop, keyword-injection/spinbot gibberish, incoherent RSS/tag-archive splices, empty BibTeX stubs, raw flamewars, or empty wrappers.
- **1 (Thin / Mixed / Borderline):** Coherent and mostly accurate but introductory/elementary, clean standalone paper abstracts without full derivations, opinion/apologetics without technical depth, informal forum/blog commentary with mixed signal and noise, or substantive prose damaged by moderate clipping, chrome, or a flawed appended QA tail.
- **2 (Substantive / Keep):** Self-contained, accurate, clear, and genuinely educational—explaining mechanisms, derivations, experimental/engineering/historical evidence, rigorous philosophy, or well-sourced reporting—regardless of whether the wrapper is a textbook, journal, blog, or forum post.

**Empirical baseline (3,500 documents read in full independently across 11 Cluster 6 shards):**
- **Total (n = 3,500):** `0 = 2,224 (63.5%)`, `1 = 1,046 (29.9%)`, `2 = 230 (6.6%)`.
- **10 complete shards (n = 166 each; `c6-030` n = 2,000):**
  - High-yield STEM: `c6-035` microbiology (`42.2% / 40.4% / 17.5%`), `c6-005` particle/nuclear (`45.2% / 40.4% / 14.5%`), `c6-065` RF/DSP (`51.2% / 34.9% / 13.9%`).
  - Mid-yield domains: `c6-025` metallurgy (`63.9% / 29.5% / 6.6%`), `c6-055` thermo/heat transfer (`60.8% / 33.1% / 6.0%`), `c6-030` evol/religion (`64.8% / 29.6% / 5.7%`), `c6-045` AI/computing (`61.4% / 33.7% / 4.8%`), `c6-099` academic abstracts/BibTeX (`60.2% / 36.1% / 3.6%`).
  - Junkyard shards: `c6-075` IT glossaries/casino spam (`80.1% / 16.9% / 3.0%`), **`c6-001` science-news RSS/tag-archive dumps (`94.0% / 6.0% / 0.0%` — 0 L2s!)**.
  - Started `c6-003` paleontology (`n = 6`: `1 / 5 / 0`).
- **Blind inter-annotator check (`@neon6m` vs. `@c6x2` on `c6-030`, n = 2,000):** `0` severe `2-vs-0` inversions (`neon6m=2, c6x2=2: 91/114 [79.8%]`). Disagreement concentrates on wrapper/threshold strictness (`neon6m=0, c6x2=2: 62`, e.g., e-commerce reviews `0002671` and ministry promos `0002911`).

---

## 1. Domain Map of Cluster 6

Cluster 6 spans broad STEM, engineering, and science-and-society web text, with massive yield variation across sub-domains:
- **High-yield STEM (`c6-035`, `c6-005`, `c6-065`; 14–18% L2):** peer-reviewed clinical/mechanistic reports, lab instrumentation guides, and derivations, mixed with keyword-injection spam, dangerous bio falsehoods, and stripped-equation translations.
- **Mid-yield domains (`c6-025`, `c6-055`, `c6-030`, `c6-045`, `c6-099`; 3.6–6.6% L2):** heavy SERP/PAA scrapes, YEC/ID polemics, unanswered exam banks, empty `N2AB` BibTeX/RIS stubs (`c6-099`), and spinbots, alongside real technical and historical gems.
- **Junkyard shards (`c6-075` 80.1% L0; `c6-001` 94.0% L0):** `c6-075` is flooded by casino `"What Is a Slot?"` farms and AI glossary hallucinations; `c6-001` is almost entirely raw XML/HTML RSS feeds, `Continue reading` tag archives, YouTube indexes, and keyword concordances.

Apply the **same core quality principles** across every domain: judge **truthfulness, explanatory depth, self-containment, and textual integrity**, never surface polish or classifier scores.

---

## 2. Core Principle: Do Not Trust FineWeb-Edu Scores or Surface Fluency

Across Cluster 6, FineWeb-Edu scores (`edu`) are frequently inverted. Polished textbook formatting, structured headings, and academic diction earn `edu = 3.5–4.3+` even when the science is completely wrong or the content is juvenile fluff:
- **High-edu pseudoscience traps (Label 0):**
  - `c6-030-0019842` (`edu=4.28`): wikiHow-style Step 1–6 synthetic guide presenting ID "frontloading" as scientific fact.
  - `c6-030-0019825` (`4.11`), `0019976` (`4.07`), `0019335` (`3.88`), `0019996` (`3.41`): fluent synthetic units equating evolution with creationism, mashing Genesis with Sasquatch/Loch Ness, pairing Linnaeus with ancient astronauts, or claiming stars formed during Noah's Flood.
  - `c6-030-0019586` (`3.82`), `0019278` (`3.75`), `0019575` (`3.64`), `0019598` (`3.58`), `0019012` (`3.53`), `0019729` (`3.43`), `0019213` (`3.03`): K-12 units teaching Flood burial, wrong etymology (`eso` for *eschatos*), dinosaur extinction as Isaiah 13:9–10, Lamarckian goldfish inheritance, or *Forbidden Archaeology*.
  - Web high-edu traps: `c6-030-0006347` (`3.75`, storms alter C-14 decay), `0007750` (`3.63`, 23° axial tilt *prevents* polar night), `0001835` (`3.50`, zero reptile-mammal jaw/ear fossils), `0004049` (`3.48`, leaked `Markdown bullet point list:` + evolved griffins), `0017249` (`3.27`, C-14 dates Earth's 4.5 Ga age).
- **High-edu juvenile synthetic traps (Label 1, not 2):**
  - `c6-030-0019828` (`3.79`), `0019697` (`3.17`), `0018865`/`0019929` (alien-named-Alice fables), `0018922` (Lenny the lizard). Clean and accurate -> **1**, never **2**.
- **Low-edu hidden gems (Label 2):**
  - Informal blogs/essays scoring `edu = 1.8–2.8` with rigorous mechanics or scholarship: `c6-030-0002835` (`2.17`, Second Law & gravitational entropy), `0007376` (`1.96`, falsifiability critique of ID), `0018085` (`2.19`, *Kitzmiller v. Dover*), `0005996` (`1.83`, JPL Coppedge lawsuit), `0011077` (`2.14`, Adorno/Nietzsche epistemic trust).

---

## 3. Verification Checklist: Catching Silent Errors in Fluent Prose

Always check the **actual claims, numbers, conservation laws, and logic**—especially in clean, confident-sounding text:

1. **Physical, biological, and mathematical sanity checks (Central error -> Label 0):**
   - **Order-of-magnitude / arithmetic & chronology blunders:** Milky Way has "2 billion stars" instead of 100–400 billion (`c6-030-0011214`, 0); "Earth is 15 billion years old" (`c6-030-0018724`, 0); universe created billions of years *after* Earth (`c6-030-0016882`, 0); Grand Canyon in Colorado carved by Rio Grande (`c6-030-0003035`, 0); "40 new body types of dinosaurs suddenly appear" in the Cambrian (`c6-030-0004188`, 0); human cells "usually live 250 years, up to 10,000 years" (`c6-030-0002561`, 0); Darwin reading 1844 *Vestiges* on the 1831–36 *Beagle* (`c6-030-0019912`, 0).
   - **Reversed mechanisms or definitions:** "amino acids in DNA double-helix" + racemic = achiral (`c6-030-0006633`, 0); claiming *both* L- and D-amino acids are required for life (`c6-030-0004005`, 0); calling CO2 an organic chemical (`c6-030-0016183`, 0); claiming globin and myoglobin are "not homologous" (`c6-030-0005732`, 0); misdefining LUCA as "Lowest Universal Common Ancestor" (`c6-030-0006632`, 0); claiming genetic code is the "sole basis" for mitochondrial endosymbiosis (`c6-030-0012950`, 0).
   - **Cross-domain physics, chemistry & engineering sanity checks (Label 0):**
     - **Chemistry & metallurgy (`c6-025`):** titanite defined as `MgTiO3`/toothpaste (`c6-025-0008317`); sodium as a nonmetal with 6 shells (`c6-025-0013038`); beryllium having 12 electrons (`c6-025-0001578`); YAG ceramic called an alloy / MRI using neutrons (`c6-025-0019677`); recommending *higher* sulfur/alkali in metallurgical coal (`c6-025-0011429`); titanium denser than steel and unmeltable (`c6-025-0008906`).
     - **Physics & RF/telecom (`c6-005`, `c6-065`):** alpha-decay half-life stated as *proportional* to `lambda` (`c6-005-0010810`); missing minus turning `-271°C` into `271°C` (`c6-005-0018124`); Antiproton Decelerator supplying LHC protons (`c6-005-0007879`); coaxial cables fixing fiber attenuation (`c6-065-0019681`); SWR "plummets" to 8:1 (`c6-065-0016412`).
     - **Microbiology (`c6-035`) & IT/AI (`c6-075`, `c6-045`):** tetanus shots *increasing* tetanus risk (`c6-035-0012347`); cell-wall-less *Mycoplasma* staining Gram-positive (`c6-035-0018166`); *Streptococcus* fermenting bread dough (`c6-035-0003508`); COVID called a bacterium (`c6-035-0004979`); hallucinated `"Butt"` = 1 pixel (`c6-075-0009165`), `AXIS = Accurate Xerox Identification System` (`c6-075-0008373`), nonexistent `"Pad Down"` key (`c6-075-0001005`), parallel port faster than USB (`c6-075-0018938`), fastest computer at `8,000 instructions/sec` (`c6-045-0003718`), `"500 super computers in the world today"` (`c6-045-0009077`), and distributed `Thunder` called a single workstation (`c6-045-0014023`).
     - **Peer-reported checks:** nitrogen-free piperidine (`c6-080-0014202`); hypoglossal taste (`c6-020-0016454`); `P != NP` blocking every NP problem (`c6-090-0016867`); `uA -> A` drop (`c6-070-0004171`).
2. **Locate the error (Body vs. Appended QA Tail):**
   - Many Cluster 6 documents end with synthetic `Question: ... Answer: ...` pairs. **Judge the body text primarily; do not let a clean QA rescue a junk body, and downgrade/flag subtle QA hallucinations or inversions.**
   - Common synthetic QA failures: inverted fact (`c6-065-0015567` claiming DEXP is *not* in the audio codec when the text says it is; `c6-065-0011683` placing WNYW5 originally in Florida instead of Scituate), physics/chemistry hallucination (`c6-005-0004737` giving `Fe3+` 24 electrons instead of 23; `c6-005-0007487` denying proton is a D-D product; `c6-065-0019677` misidentifying `2f/3f` RF carrier harmonics as 800/1200 Hz audio-tone harmonics; `c6-065-0002237` giving `1:1.414` instead of `1:2`), citation-number hallucination (`c6-065-0008497` reading footnote `7` as `7 resources`), two-correct-answer MCQs (`c6-005-0017079`, `c6-065-0001832`), and misattributions (`c6-030-0010787`, `c6-030-0012039`, `c6-030-0001807`).
3. **Check the end of every document:**
   - Documents that start strong often splice into unrelated posts, truncate mid-sentence/mid-token, or contradict themselves at the end: `c6-030-0004382` (0 — science explainer glued directly into a Pittsburgh personal bio), `c6-030-0005901` (0 — evolution essay spliced into a Pakistan body-spray marketing plan), `c6-030-0011591` & `c6-030-0006541` (0 — clean speciation / Karitiana genetics spliced into obscene/racist rants or Australian AHPRA medical notices), `c6-030-0019434` (0 — truncated mid-number at `House Bill 98`), `c6-030-0005682` (1 — strong Wedge-strategy analysis cut off mid-quote at `and later he says,`).
   - Conversely, a late addendum or reply can repair an earlier mistake (`c6-070-0018337`, 2). Read to the final line.

---

## 4. Major Label 0 (Junk) Failure Families

Drop to **0** when any of these dominate the document:

1. **Pseudoscience, crank physics, conspiracy & quote-mining:**
   - Flood geology, variable speed of light, ocean-salt/magnetic-decay young-earth proofs, expanding Earth (`c6-030-0001650`), flat Earth (`c6-030-0011011`, `c6-030-0018286`), ancient aliens/Anunnaki (`c6-030-0005424`), prehistoric nuclear wars (`c6-030-0006491`), dinosaur hoaxes (`c6-030-0010120`), and out-of-context quote-mining tracts (`c6-030-0009051`, `c6-030-0015554`, `c6-030-0017278`, `c6-030-0002287`).
2. **Spinbot, keyword-injection spam, AI-template bloat & SERP/PAA scrapes:**
   - **Article-spinner & WordNet-substitution gibberish:** `c6-030-0014026` (`absolute alternatives`), `c6-025-0012805` (`indolent gases`), `c6-025-0002816` (`honorable gases`), `c6-005-0005109` (`Customary Mannequin`), `c6-005-0016905` (`aha second`), `c6-075-0016738` (WordNet glosses), `c6-045-0004235` (`quantum -> breakthrough`, `world -> apple`), `c6-045-0018116` (`{hardware}`, `Knowledgeable Programs`, `AI brokers`), `c6-045-0012074` (`Falsely Intelligent Systems`, `focal preparing units`).
   - **Keyword-injection, casino-slot & medical-template SEO spam:** mid-sentence injection (`c6-005-0008304` `carotid artery`, `c6-035-0019293` `disprin`, `c6-035-0019485` adult/pharma spam, `c6-065-0010322` seminar spam, `c6-065-0004917` fake EPUB), casino `"What Is a Slot?"` farms (`c6-075-0005157`/`0006867`/`0019749`), and medical-template SEO on tech terms (`c6-075-0012974` `Symptoms and Signs of Asciiç Usage`).
   - **Explicit AI wrappers, FAQ.net homonym dumps & concordance scrapes:** `c6-030-0016947` (`by gpt-3.5-turbo`), `c6-075-0015349` (6x repeated vague definition), `c6-075-0003053`/`0011044` (`Source:AI generated from FAQ.net`), and concordance scrapes dumping unrelated matches for a name (`c6-045-0009495` mixing Donald Knuth's TeX with an unrelated harassment case).
   - **Scraped SERP / PAA / crossword & keyword-collision mashups:** `c6-025-0010749`, `c6-025-0009344` (salt vs. SALT tax), `c6-005-0001390`, `c6-005-0003655` (Rutherford real estate), `c6-005-0016835` (Proton car + VPN), `c6-065-0004936`.
3. **Unrelated multi-document splices, RSS feeds & empty BibTeX/index spam:**
   - **RSS/tag-archive/concordance dumps (`c6-001`):** raw XML/CDATA feeds (`c6-001-0016519`, `0004206`), HTML RSS feeds (`c6-001-0011400`, `0008767`), `Continue reading` / `Read More` multi-story archives (`c6-001-0019697`, `0014008`), YouTube directories (`c6-001-0015328`), and keyword concordances (`c6-001-0016815`, `0013560`).
   - **Empty BibTeX/RIS repository stubs (`c6-099`):** `abstract = "."` / `N2AB` records (`c6-099-0010815`, `0019318`, `0007566`, `0003506`) and CiteSeer multi-abstract splices (`c6-099-0017293`, `0017461`, `0000429`).
   - **Essay-mill indexes, paywalls & unanswered exam banks:** `c6-030-0010527`, `c6-030-0002440`, `c6-055-0012736` (`$13.90/page`), `c6-055-0007692`/`0014500`/`0008344` (unanswered thermo/chem-eng exam dumps), `c6-030-0017636` (SlideShare splice), `c6-030-0006774`.
4. **Severe scraping, encoding, stripped-math, or MT corruption:**
   - Stripped exponents or erased equations ruining technical meaning (`10300` in `c6-030-0003109`, `1040,000` in `c6-030-0018724`, blank formula lines in `c6-065-0018552` [`Potier Diagram` for Bode Diagram] and `c6-065-0019404`), raw HTML/BBCode leaks (`c6-030-0016519`), mojibake (`c6-030-0007815`), column-scrambled exam dumps (`c6-065-0006257`), and broken MT (`The Selfish Garden` in `c6-030-0015209`, `iron tweezers` for leaf springs in `c6-025-0002031`, `modern cattle live in all fields` in `c6-065-0008855`, untranslated Russian `neregenerativnymi` in `c6-065-0011516`).
5. **Profane flamewars, forum meta-drama & raw ASR/VTT transcripts:**
   - Abusive/racist/profane threads (`c6-030-0007902`, `c6-030-0012481`, `c6-030-0012482`, `c6-030-0005265`, `c6-030-0018610`), pure moderator/ban drama (`c6-030-0014994`, `c6-030-0013185`), and noisy timestamped VTT/podcast transcripts (`c6-030-0007398`, `c6-030-0009921`, `c6-030-0014039`, `c6-030-0001086`).
6. **Tiny context-free stubs (< ~200 tokens):**
   - Mid-thread replies, link teasers, or single quotes lacking self-contained substance (`c6-030-0012605`, `c6-030-0004124`, `c6-030-0004809`, `c6-030-0005011`, `c6-030-0010935`). *(Exception: a genuinely self-contained, accurate 250–350 token historical or technical gem like `c6-030-0007763` or `c6-030-0000443` can earn Label 2.)*

---

## 5. The Label 1 vs. Label 2 Boundary (Where Careful Readers Disagree Most)

### Assign Label 1 (Thin / Mixed) to:
- **Accurate but introductory/generic explainers & synthetic course units:** Clean, correct, high-level overviews that teach standard definitions without deeper mechanisms, derivations, or primary evidence (`c6-030-0001744`, `c6-030-0019485`, `c6-030-0019318`, `c6-030-0019615`, `c6-030-0019654`, `c6-030-0019705`, `c6-030-0017112`, `c6-030-0015273`).
- **Coherent theology, apologetics, or ID philosophy without scientific errors or flamewar:** Articulate presentations of theological hermeneutics (Augustine, Aquinas, Calvin, Teilhard de Chardin, LDS views) or philosophical arguments (Paley, Denton, Meyer, Phillip Johnson, BioLogos) that accurately state their position without promoting debunked pseudoscience (`c6-030-0009740`, `c6-030-0008234`, `c6-030-0005920`, `c6-030-0007337`, `c6-030-0002537`, `c6-030-0010344`, `c6-030-0004918`).
- **Strong science/reasoning trapped in noisy, clipped, or mixed wrappers:** Accurate explanations of Noether's theorem (`c6-030-0000108`), Devonian coral rings (`c6-030-0008210`), Hoyle's 7.65 MeV C-12 resonance (`c6-030-0017987`, clipped at both ends), antibiotic resistance / LexA SOS response (`c6-030-0011848`, HTML-leaked and truncated), ERV target-site duplications + Zipf's Law (`c6-030-0009202`, spliced), thermal-cycling RNA replication (`c6-030-0013988`, MT forum), dinosaur collagen soft tissue (`c6-030-0018789`), or ecological zonation rebuttals (`c6-030-0004089`, mid-thread).
- **Light satire, casual commentary, or brief Wikipedia/biographical notes:** `c6-030-0004818`, `c6-030-0002050`, `c6-030-0005109`, `c6-030-0008631`, `c6-030-0007916`.

### Reserve Label 2 (Substantive) for:
1. **Mechanistic, quantitative, or worked STEM & engineering explanations:**
   - **Evolution/physics/chemistry (`c6-030`, `c6-025`):** `c6-030-0006125` (5-atm O2-toxicity refutation of vapor canopy), `c6-030-0002835` (Second Law & gravitational entropy), `c6-030-0000443` (`L/T<<c`, `ML^2/T>>h` limits), `c6-030-0002278` (Kolmogorov-Chaitin vs. specified complexity), `c6-030-0012648` (stepwise exaptation), `c6-025-0010249` (Haber-Bosch), `c6-025-0017100` (Flame/GF/Hydride/CV-AA spectroscopy), `c6-025-0011888` (EN 1811:2011 Ni release), `c6-025-0015864` (Flash Joule Heating e-waste recovery).
   - **Particle/nuclear physics (`c6-005`):** `c6-005-0010890` (proton-radius `Q^2=0` slope & PSI muonic hydrogen), `c6-005-0017310` (slow-neutron capture reactions & BF3 vs. He-3 tubes), `c6-005-0007338` (ILC Higgs Yukawa/width/Higgstrahlung), `c6-005-0007554` (LINAC Bremsstrahlung Photon Activation Analysis), `c6-005-0004991` (CLAS single-pion electroproduction calorimeter cuts), `c6-005-0004166` (Pu-242 neutron spectroscopy + DMFT), `c6-005-0012121` (neutron-star nuclear pasta & backbending).
   - **RF, antennas, telecom & DSP (`c6-065`):** `c6-065-0003082` (PCB return-path & >30 MHz skin effect), `c6-065-0004610` (IRAM -269°C Nb/AlOx SIS mixers), `c6-065-0001377` (TOI & two-tone IMR), `c6-065-0005303` (GPS I/Q correlator), `c6-065-0010527` (LTE Rel-8–12 CA/eICIC/CoMP), `c6-065-0013038` (`sin(x)/x` reconstruction), `c6-065-0016291` (ADS `Balun4Port`).
   - **Thermo/fluid physics (`c6-055`) & academic papers (`c6-099`):** `c6-055-0019434` (supercritical CO2 cycle exact enthalpy balance), `c6-055-0007887` (thermodynamic reference states), `c6-055-0002444` (7890A GC high-altitude volumetric vs. mass flow), `c6-055-0007892` (BLEVE/UVCE & LPG storage), `c6-055-0018794` (high-vacuum diffusion-pump speeds), `c6-055-0019677` (CO2 IR collisional thermalization), `c6-055-0014230` (microscopic atmospheric pressure), `c6-099-0016420` (2D SOS layering transitions), `c6-099-0005123` (image compression), `c6-099-0004991` (RealNVP normalizing flows), `c6-099-0004279` (Karman-Howarth-Monin-Hill wake DNS).
2. **Rigorous philosophy of science, epistemology, or empirical education research:**
   - `c6-030-0007376` (falsifiability, moving-goalpost ad-hocness & citation-isolation critique of ID), `c6-030-0001303` (Darwinian selection over psychological facts), `c6-030-0018747` (process explanation vs. metaphysical origin), `c6-030-0011077` (Adorno/Nietzsche epistemic trust), `c6-030-0019769` (Barrett's HADD & animism), `c6-030-0019890` (Denis Alexander on ID testability & exaptation), `c6-030-0018894` (British Empiricism applied to evolution vs. YEC), `c6-030-0010441` (Barbour, Monod, Dawkins, Collins & Russell), `c6-030-0015906`/`0015911`/`0015912` (MATE/I-SEA/GAENE/pFEAR psychometrics & CFA), `c6-030-0013284` (Oakeshott, Collingwood & C. S. Lewis *Abolition of Man*), `c6-030-0015784` (concordism critique citing Abdus Salam & Lemaître 1951), `c6-030-0000642` (Grosseteste, Galileo, Augustine & Aquinas on evolution).
3. **Accurate, well-sourced history of science, theology, law, or investigative journalism:**
   - `c6-030-0009180` (Cuvier 1796, Brongniart, Lamarck & Buckland), `c6-030-0014158` (1860 Oxford debate), `c6-030-0007763` (Darwin 1865 Newton parallel), `c6-030-0015627` (Hodge vs. McCosh 1874), `c6-030-0000660` (refuting Darwin-caused-Hitler), `c6-030-0017922` (Jewish responses to Darwinism), `c6-030-0017099` (Australian creationism), `c6-030-0018129` (1961 *Genesis Flood* & 1970 ICR), `c6-030-0018082`/`0018085`/`0012598` (*Epperson*, *Edwards*, *Kitzmiller v. Dover*), `c6-030-0003325` (1925 Scopes Trial), `c6-030-0001818` (2006 Ohio Board 11–4 vote), `c6-030-0014599` (2009 Rome evolution conference, *Humani Generis*, Levada & Cottier), `c6-030-0005996` (NASA JPL Coppedge lawsuit), `c6-030-0003130` (UK scientist religiosity survey).

---

## 6. Fast Decision Procedure for Unseen Cluster 6 Documents

1. **Integrity scan (top, middle, end):** Is it truncated mid-sentence/mid-equation, spliced across unrelated topics, spun, raw VTT/ASR, HTML/encoding-corrupted, paywalled, or promo/index spam? If damage destroys the core teaching -> **0**.
2. **Truth & logic check:** Does the core claim violate established science, conservation laws, arithmetic, or basic logic (regardless of `edu` score)? If yes -> **0**. (If the error is confined to an appended `Question:/Answer:` tail or minor side remark, evaluate the body on its own merits.)
3. **Depth & self-containment test:** Does the document stand on its own and teach a concrete mechanism, derivation, historical/legal record, or rigorous philosophical argument?
   - Yes, cleanly and deeply -> **2**.
   - Coherent and accurate, but introductory, juvenile, opinion/apologetics-only, or mixed with forum/wrapper noise -> **1**.
   - Thin stub, rant, or filler with no substantive takeaway -> **0**.
