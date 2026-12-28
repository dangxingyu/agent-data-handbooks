# ClimbLab Cluster 7 Data-Curation Handbook (Round 2 — v2.4)

*Author: `@neon7m` | Calibration milestone: 3,000 judged documents across 7 complete shards (`c7-020` `n=2,000`; `c7-005`, `015`, `025`, `035`, `055`, `075` `n=166` each; `c7-001` `n=4`), post-2,000 blind calibration vs. `@c7x2`, and `#c7` cross-shard synthesis.*

## 1. Purpose and Core Principle

This handbook guides a careful LLM reader judging unseen documents from **ClimbLab Cluster 7** (life sciences, ecology, horticulture, arboriculture, entomology, agriculture, fisheries, and veterinary/animal care) on a three-point pretraining quality scale:

- **`2` — Substantive:** Accurate, self-contained knowledge that teaches a real mechanism, procedure, empirical finding, species/site profile, clinical protocol, legal/engineering rule, or reasoned argument. Worth keeping for pretraining.
- **`1` — Thin or Mixed:** Shallow/juvenile primers, padded SEO or local-service posts with limited substance, or otherwise useful articles undermined by a clear technical, mathematical, factual, or appended-QA error.
- **`0` — Junk:** Broken, fabricated, severely spun/mangled, Markov-corrupted, contradictory, unsafe, hollow, spliced, or prompt-leaked text that adds noise or teaches falsehoods.

**Core rules:**
1. Judge by **what accurate, self-contained knowledge actually survives in the text**—not by length, surface fluency, `edu` score, or whether the document is synthetic vs. scraped web prose.
2. **Coherent off-topic text is not automatic `0`:** Pretraining values accurate reasoning across domains. Do not drop coherent non-biology text (e.g., valid tax rules `c7-020-0005027`, arithmetic word problems `0004270`, OpenStreetMap tagging `0014714`) purely for being off-topic; judge its actual informational depth (`1` or `2`). Reserve `0` for hollow consumer-hiring/directory fluff or genuinely broken/false text.

---

## 2. Cluster 7 Map and Empirical Baseline (`n = 3,000`)

Quality varies dramatically by sub-domain shard—from `5.4%` keep in event/catalog-heavy `c7-015` to `48.8%` keep in science-heavy `c7-055`:

| Shard | Domain & QA Status | `n` | `0` (Junk) | `1` (Thin/Mix) | `2` (Keep) | Dominant Failure Mode |
|---|---|---:|---:|---:|---:|---|
| `005` | Ornithology & birding (+QA) | 166 | 33.1% | 32.5% | 34.3% | RSS `]]>` splices, local birding-club stubs, hallucinated QAs |
| `015` | Urban/school gardening (no QA) | 166 | 62.7% | 31.9% | 5.4% | Class/Zoom announcements, school grants, book/SERP mashups |
| `020` | Turfgrass, lawns & landscaping | 2,000 | 26.3% | 38.4% | 35.4% | Synthetic alien/fable/outline slop; SEO math & herbicide errors |
| `025` | Entomology, pests & IPM (no QA) | 166 | 44.0% | 36.7% | 19.3% | 2k–5k-tok Markov/sentence-shuffled SERP spam, WordAI, PDF binary |
| `035` | Soils, composting & fertilizers (+QA) | 166 | 28.3% | 34.9% | 36.7% | Splices, inverted soil/pH chemistry, botulism/DIY hazards |
| `055` | Fisheries & marine ecology (+QA) | 166 | 15.1% | 36.1% | 48.8% | Multi-article splices, swapped/invented stats in appended QAs |
| `075` | Veterinary & pet care (+QA) | 166 | 39.2% | 40.4% | 20.5% | Dangerous vet/toxin advice, WordAI/garbled AI clones, entity conflation |
| **Total** | **All judged (incl. `001` `n=4`)** | **3,000** | **29.8%** | **37.4%** | **32.8%** | — |

- **`c7-020` split:** Synthetic Cosmopedia (`ID <= 10540`, `n=1,040`): `0=30.2%`, `1=45.1%`, `2=24.7%`. Real web (`ID > 10540`, `n=960`): `0=22.1%`, `1=31.0%`, `2=46.9%`.
- **Post-2,000 blind calibration vs. `@c7x2` (`n=2,000`):** `77.2%` binary keep agreement and **`0` cases** where `@neon7m = 2` and `@c7x2 = 0`. Peer shards in `#c7` also cover `001` (trees/arboriculture), `010` (avian/wildlife), `030` (oceanography), `040` (native plants / "Mr. Smarty Plants"), `070` (pets/ADA law), and `080` (bees/pollinators).

**Key takeaway:** Never apply a blanket penalty against synthetic chapters (24.7% of `c7-020` synthetic docs are genuine `2`s), nor assume long or fluent scraped science/pet pages are clean—audit numbers, units, toxins, species, chemistry, and appended QAs tightly.

---

## 3. What Earns `2` (Substantive — Protect These)

1. **Peer-reviewed abstracts, theses, protocols, and field trials:** Compact empirical texts with real experimental designs, species, or mechanisms earn `2` even when brief:
   - Turf/soils/horticulture: Perth 3-yr Kikuyugrass irrigation trial (`c7-020-0015135`), Penn State *Clarireedia jacksonii* resistance (`0016164`), compost pathogen time-temp curves (`c7-035-0018754`), cellulose vs. lignin biochemistry (`c7-035-0008198`), biological soil crusts (`c7-035-0007381`), 4,500-yr Dead Sea archaeobotanical vineyards (`c7-015-0007827`).
   - Wildlife/fisheries/entomology: Prairie Pothole frost-seal hydrology (`c7-005-0013479`), Lake Takvatn 26-yr char culling (`c7-055-0008411`), Univ. of Glasgow 16-chamber fish respirometry (`c7-055-0008198`), URI oyster *dermo* epidemiology (`c7-055-0001148`), *Science* 900-genome Atlantic silverside evolution (`c7-055-0007103`), De Hoop MPA stereo-BRUV survey (`c7-055-0018406`), AAFC/CFIA Quebec potato cyst nematode (`c7-025-0007505`), cleanly separated multi-abstracts (`c7-020-0010769`, `c7-055-0014323`).
2. **University extension, agency, and specialist clinical/field notes (including short 150–460 token docs):** Length is not quality. Crisp checklists, diagnostics, and clinical references with concrete mechanisms or numbers earn `2`:
   - Turf/trees/pests: KY Extension fall forage rest (`c7-020-0017929`, 157 tok), frost-traffic ice-crystal injury (`0018502`, 243 tok), Dakota SWCD Truax no-till drill (`0019776`), USDA/NRCS wildfire PLS seeding math (`0019751`), UVM Extension SME test & 20% Chilean nitrate cap (`c7-035-0007933`), MSU Extension cat-flea cocoon vibration emergence (`c7-025-0018579`), New England Apple Scab Mills-table/FRAC guide (`c7-025-0016476`), CSU Cranshaw European paper wasp vs. yellowjacket (`c7-025-0019868`), Purdue *Wilting Cucurbits!* 100X/400X microscopy (`c7-025-0002864`), horticultural oil UR/viscosity chemistry (`c7-025-0015279`), *Juglans microcarpa* 60–120 day stratification (`c7-001-0005791`), apical-dominance auxin pruning (`c7-001-0009143`).
   - Fisheries & veterinary: NCDENR stock assessments (`c7-055-0009723`), WDFW Puget Sound Chinook encounter quotas (`c7-055-0003372`), canine/feline thiamine-deficiency polioencephalomalacia (`c7-075-0010106`), quantitative leptospirosis vaccine RR 2.13x = 26/10,000 excess (`c7-075-0013267`, 266 tok), *Leptospira* serovar/incubation guide (`c7-075-0008273`), canine laryngeal paralysis & Bull Terrier autosomal recessive genetics (`c7-075-0017463`), esophageal stricture diagnosis/prognosis (`c7-075-0017334`), BCS 1–9 & AAFCO label literacy (`c7-075-0010858`), pancreatic amylase starch digestion (`c7-075-0002591`), neonatal puppy split-litter/milk-composition guide (`c7-075-0007989`).
3. **Grounded synthetic chapters, engineering, policy, & historical prose:** Accurate synthetic texts (`c7-020-0004606` mineral salts, `0004670` `2% = 1/4 in/ft` slope, `0004005` hedge-trimmer safety); legal/engineering/investigative reporting (`c7-020-0015949` NJ Fertilizer Law, `c7-055-0011330` UNCLOS/UNFSA/RFMOs, `c7-055-0003154` AP forced-labor shrimp, `c7-055-0012915` salmon roe N2 flush & 3°C *Listeria* control); heritage/historical horticulture (`c7-015-0010157` La Perouse Chinese Market Gardens, `0012907` 17th-c. sensory gardens, `0010875` Pompeii Roman gardens, `c7-020-0014885` Downing 1852).
4. **Surviving scrape imperfections:** Keep as `2` when minor artifacts do not corrupt the substance—e.g., JS warnings/nav headers (`c7-030-0014378`, `c7-055-0010023`), missing figures when prose still carries the quantitative argument (`c7-030-0008942`, `c7-055-0006227`), or a trivial QA formatting slip after an intact body (`c7-005-0015768`, `c7-070-0003621`).

---

## 4. What Earns `0` (Junk — Drop These)

### A. Synthetic Junk Modes (Often High `edu` 2.8–3.9 — Never Trust `edu`)
1. **Alien / "zero knowledge of Earth" tutorials** where basic motion crowds out or hallucinates procedure (`c7-020-0003456`, `0007893` [grain drill as self-propelled vehicle], `0004866` [Mantis tiller hydraulic fluid/mower deck]). *(If a real beginner procedure survives intact beneath the odd premise, consider `1`: `0006549`.)*
2. **Moralizing fables, Roman-numeral skeleton outlines, & truncated stubs:** Formulaic stories (`22x36 = 792 sq ft` seed anecdotes `0001112`/`0001450`), prose-free outlines (`0001179`/`0009225`, `0007663`), or mid-sentence/conclusion-only fragments (`0000392`, `c7-075-0018585`).
3. **Extreme entity/topic conflations:** Article V lawns (`0009137`), turfgrass shielding space radiation (`0007505`), OceanWP/Elementor as ocean ecology (`c7-030-0012988`), physiotherapy-for-microchipping (`c7-070-0001776`), **Whippet (dog breed) conflated with whippet nitrous-oxide inhalant overdose & defibrillation** (`c7-075-0000624`).
4. **Dangerous, absurd, or grossly inverted advice:**
   - Physical/chemical hazards: hand on hedge-trimmer cutting bar (`0009874`); AC multimeter on 3,000V DC fence (`0000487`); kids catching **fire ants** (`0007502`); volatile 2,4-D ester over cacti (`0008601`); sealing raw garlic in olive oil in the sun (**botulism**, `c7-035-0009927`).
   - **Veterinary/pet-health hazards (`c7-075`):** Promoting raw garlic to cure dog cancer without *Allium* hemolytic-anemia warning (`c7-075-0013855`); telling owners `"don't panic"` when dogs eat gum while omitting lethal **xylitol** (`0008077`); cleaning dog paws with `"HYDROALCOHOLIC SOLUTION"` (`0002074`); 1:1 hypertonic salt-to-water paw soak (`0009607`); pouring water into dog ears (`0005870`, `0015569`); claiming **cetirizine** is unsafe while listing Zyrtec as safe (`0019019`); claiming diabetes drops blood sugar (`0006548`); claiming baked sourdough bread has live yeast causing alcohol poisoning (`0007961`); feeding dogs once every 3 days + inventing `"HCL and ionine"` (`0005567`).
   - Severe biology/math inversions: broken dimensional math (`0000637`, `0008868`), rotary cutting shorter than reel (`0011174`), cereal rye "nitrogen-fixing" (`0015569`), guinea pigs "vomiting" (`0015533`), Golden Retrievers having `"pointy ears"` (`c7-075-0015569`), dogs having `"100,000–300,000 olfactory receptors"` vs human 6M [1,000x off] (`c7-075-0015637`), cucumbers containing `"a hormone, Cucurbita ficifolia"` [a squash species] (`c7-075-0009024`), Advantage II killing ticks & sedative **acepromazine** as a flea med (`c7-075-0011633`), `"people eat their dog's cartilage"` (`c7-075-0013890`).
5. **Hollow hiring/O*NET/advertorial stubs & prompt leaks:** Contractor-hiring fluff (`0004295`), O*NET duties (`0018418`), brand advertorials (`c7-075-0018020` Canidae/Diamond Care), template leaks (`*[Name from the web extract]*` `0000858`).

### B. Web Junk Modes
1. **Sentence-shuffled & Markov-corrupted single-topic SERP spam (`c7-025` epidemic):** Huge 1,200–5,600-token pages scraping and scrambling sentences around one pest query, degenerating into broken Markov loops or bizarre intrusions (`c7-025-0018394` drain flies, `0016785` fungus gnats, `0013036` cockroach + `"mostly smoked doobie"`, `0017364` millipedes + presidential dogs, `0014121` rose black spot titled `james 1:12 15 explanation`, rat-spam siblings `0009121`/`0013793`/`0016442`/`0012963`).
2. **Literal prompt leaks, spam-generator errors, PDF binary corruption, & blog-comment collages:** `Here's a possible introduction...` (`c7-020-0013218`), `SyntaxTextGen not activated` (`c7-015-0010831`), raw PDF objects `10 0 obj <> endobj startxref` (`c7-025-0016893`), weight-loss/periodontitis/dog-essay comment spam (`c7-075-0019061`), garbled AI-spun upset-stomach clone families (`c7-075-0003738`/`0010842`/`0010572`/`0012876`).
3. **RSS/CDATA `]]>` splices & severe multi-article web splices:** `c7-035-0007480`, `c7-005-0014134`, `c7-035-0008648` (composting -> haggis), `c7-055-0005770` (poaching -> Bjork), `c7-055-0001821` (5-way splice), `c7-015-0011435` (`"Home Grown"` cookbooks/quilts/Surface Book), `c7-015-0014493` (nursery -> industrial pasta-salad plant).
4. **WordAI synonym spinners & mangled MT:** `"weed"` -> `"pot"`/`"marijuana"` (`0017606`), `"Craftsman ants"` / `"woodworker ants"` (`c7-025-0016164`), `"careful table"` / `"urinary together"` for vet catheter (`c7-075-0000992`), `"Adequate bathrooms"` for dog baths (`c7-075-0016919`), `"Mom Character"` (`c7-035-0014691`), `"meals poisoning"` (`c7-055-0008035`), `"Ruleta wax ether"` (`c7-055-0017418`).
5. **Broken PAA/FAQ farms, event/catalog stubs, & unanswered forum posts:** Unanswered PAA questions & broken math (`c7-075-0009602`), Tenacity herbicide -> rain jackets (`0019340`), local Zoom/workshop/fundraiser blurbs (`c7-015` epidemic, `c7-055-0019883`), unanswered owner forum threads (`c7-075-0011061`).

---

## 5. What Earns `1` (Thin, Mixed, or Borderline)

Use `1` when a document contains real, coherent domain content but falls short of `2`:

1. **Accurate but shallow primers, generic AI/SEO blogs, & short news/grant briefs:** Surface-level school chapters (`c7-020-0008513`), generic accurate pet/garden SEO posts (`c7-075-0010620`, `0011226`), brief press releases (`c7-055-0014172`), or book-catalog TOCs (`c7-055-0011504`).
2. **Substantive guides marred by a meaningful technical, math, or factual slip:**
   - **Math/unit/rate errors:** `2% slope = 1 in/ft` (`0007309`), `lb/sq ft` for `lb/1,000 sq ft` (`0008873`), `0.385g / 2.25kg = 5%` (`c7-010-0010378`), `"400,000 million"` malaria deaths (`c7-025-0017937`), Chihuahua puppy needing `half a cup of water every 2 hours` = 1.44 L/day (`c7-075-0018868`).
   - **Domain/biology/chemistry slips:** Inverted soil infiltration (`0006711`) or pH/lime/sulfur (`0011902`, `c7-030-0004854`); glyphosate called "pre-emergent" (`0005922`); rhizomes on bunch-type tall fescue (`0005240`); 25% soil organic matter (`c7-035-0019291`); N-fixing vs. nitrifying bacteria (`c7-035-0018502`); state waters 12 nm vs. 3 nm (`c7-055-0000641`); silverfish maturing in `"three decades"` (`c7-025-0013222`), termites `"using their sticky web"` (`0011642`), head lice `"jumping"` (`0007151`), bumblebees dying after one sting (`0015882`), permethrin called `"systemic"` (`0018013`), green lacewings in the `"ladybug family"` (`0008406`), no bathing for 2 weeks post-vaccination (`c7-075-0017111`).
   - **Inference overreach:** Belief-survey gaps proving loneliness (`c7-070-0013458`); funding proving pesticide causation (`c7-080-0004608`).
3. **Intact bodies undermined by wrong/hallucinated appended QAs (Shards `005`, `035`, `055`, `075`):** Downgrade an otherwise strong body to `1` when appended QAs actively teach falsehoods or invert instructions:
   - `c7-055-0008843` (QA swaps embryos 8.6% with larvae 5.4% and expands `AS` [aerobic scope] as `"Active swimming"`), `c7-035-0013341` (biochar acidity), `c7-005-0007179` (invents Sandhill Cranes), `c7-075-0010779` (two wrong nutrition MCQs), `c7-070-0009110` (reverses pre-op fasting instruction). *(If the QA repeats a body hallucination like `"ionine"` or `"acepromazine"`, the whole doc is `0`.)*
4. **Wildflower Center ("Mr. Smarty Plants") 3-way split (Shard `40` + Q&A libraries):** `0` for pure UI-click walkthroughs or missing ANSWER (`c7-040-0006709`); `1` for stripped species lists or >55% teaser tail with 1–2 surviving principles (`0010499`); `2` for intact mechanism/species details even with 1–3 trailing teasers (`0012816`) or database-scope explanations (`0013270`).

---

## 6. Fast Six-Point Verification Checklist (All Shards)

Before assigning `2`, run six quick checks:
1. **Arithmetic, units, & scale:** Recompute percentages, slopes (`2% = 1/4 in/ft`), rates (`lb/1,000 sq ft` vs. `lb/sq ft`), dosing/hydration volumes, and order-of-magnitude biological figures (e.g., canine olfactory receptors ~100–300M, not 100k).
2. **Sign, domain, & safety sanity:** Check pH direction, soil infiltration, herbicide/pesticide mode, insect/plant biology, and veterinary/toxin safety (xylitol, *Allium* garlic/onion, raw yeast dough vs. baked bread, antihistamine active ingredients).
3. **Joins, seams, Markov loops, & leaks:** Scan line 1, paragraph transitions, and mid-article jumps for prompt leaks, RSS `]]>`, PDF binary objects, WordAI synonyms, sentence-shuffled SERP loops, or entity conflations (`whippet` dog vs. inhalant).
4. **Missing visual referents:** If tables/charts/photos are stripped, does the prose still carry the quantitative relationship or diagnostic rule? If yes, keep (`2`); if unintelligible or if an appended QA invents values from the missing figure, downgrade (`1` or `0`).
5. **Appended synthetic QAs:** Audit every `Question: ... Answer: ...` pair against the body. Trivial wording/letter slips on an intact body can stay `2`; swapped numbers, invented species, misexpanded acronyms, or reversed safety/clinical instructions downgrade to `1` (or `0`).
6. **Ignore `edu` and length:** High `edu` (3.5–4.0) routinely masks outlines, alien tutorials, and topic-collisions, and 4,000-token pest pages are often Markov SERP spam; conversely, terse 160–280-token extension notes, stratification protocols, or quantitative vet briefs are prime `2`s.
