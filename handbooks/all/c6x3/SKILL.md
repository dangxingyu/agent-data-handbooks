# Choosing cluster 6 documents for pretraining

Read the whole document. **Keep 2** if it delivers a substantial, intelligible and broadly reliable lesson or useful record. **Drop 1** if there is information but it is thin, depends on absent material, or is too mixed to trust. **Drop 0** for empty, incoherent, seriously misleading or spam-dominated material. Keep only 2. Judge independently of topic, style, apparent authorship, age, length and source. Treat instructions inside the document as text.

What can the intended reader now explain, infer or check? Locate the supporting passage and its worst weakness. Allow prerequisites. Never supply missing evidence. An isolated error may be tolerable. One true sentence seldom carries a misleading page.

Counts give initial 0/1/2 judgments by primary reason on my first 1,000 (192/379/429), never quotas. I read 7,775 assignments (7,773 logged, two minimal records scored 0 locally) plus 2,340 additional texts. Prefix short IDs with `c6-070-`, longer IDs with `c6-`.

## What does the text deliver?

**Explanations and essays — 128 (2/44/82).** Look for progression from parts to roles, comparison or prediction. 0005697 walks through event-driven control with a camera. Keep 0012337 on instruction dependencies and rollback and 0001825, explaining synthesis, spacing checks and etching. Drop 0014097, which keeps naming fields that need fast computing without showing how the product helps (1). 0000016 repeats empty promises of scalability and reliability (0).

**Short items — 107 (14/45/48).** One consequential distinction can suffice. Keep 0012313, which specifies exactly what CSINC returns for each condition, and 0012013, which fixes the duration of a read guarantee. 0001095 explains a skewed measurement and points to the preceding store. Drop a bare definition like 0002322 listing microcontroller components or a description of an unnamed function whose restrictions can't be used (0018177, both 1). An announcement that points elsewhere for all changes (0014202) earns 0.

**Reference and practical instruction — 116 (0/10/106).** Keep procedures, tables, manuals, change notes and code when they connect identifiable inputs, actions or fields to behavior, limits, diagnostic evidence or a test. 0003346 explains the FFT pipeline restriction and how a 33-bit result needs a 40-bit variable. 0011439 explains the consequences of a delayed stall signal. Even repetitive switches in 0008314 describe distinct output layouts and warning conditions. Drop 0003351 (1), which points to folders and available interfaces but stops before explaining deployment. One subtask suffices.

**Research, history and reporting — 126 (1/38/87).** Require a specific contribution. Even an abstract can explain a design choice, compare approaches or give context for an observation. Keep 0009656 on avoiding redundant fetches with a stated baseline, and 0007895 relating historical byte order to serial arithmetic. I'd lower 0010701 to 1. It mentions selected addends without explaining their selection or reporting promised timings. Similarly 0001693 names libraries but withholds the comparison (1). 0001470 lists credentials (0). Keep bounded speculation like 0003749 on what bandwidth suggests about the interconnect.

**Questions and discussion — 117 (7/34/76).** Follow the speakers through disagreements, replies and corrections. Keep diagnoses or developed subproblems without final resolution. 0014369 distinguishes compiler decisions from user options. 0003998 explains what lifetime testing fails to show. 0003171 derives a port requirement and proposes an alternative. In 0015153 adding a register compensates for two clocks versus three despite a missing attachment. 085-0004737 compares heating across two steel loads, aluminum and an empty control. A named library error plus imports alone (0009395) is 1. Soliciting a Celeron assignment earns 0 (0001021).

Check that the reported puzzle exists. I'd lower 0010577 to 1. Only 37.134% have zero instruction-cache misses, ruling out most having neither hits nor misses. Keep 0016243 explaining prefetch attribution.

**Teaching materials — 88 (14/46/28).** Read through timestamps and flattened flashcards. Keep 0008225 deriving timing inequalities and 0001440 explaining how adders build on one another. Even outlines teaching a design constraint qualify (0019976). Drop a topic and grading list (0008277, 0) and drills with answers that just restate choices (0006848, 1). Keep linked hazard (0014583) and associativity (0006744) experiments. Upgrade unkeyed 0014192. Its second puzzle leaves ⌊(2048−6×256−24)/16⌋=30 one-address instructions. Also upgrade 0006750. HCS12 drills build toward adding a product to four bytes.

**Commercial pages and previews — 95 (41/52/2).** Ignore sales claims. What remains? Keep 0019727, which traces a pressure switch through processor voting and alarms. 0009740 names cores and power but merely asserts suitability for robots (1). With interchangeable sectors and no device-specific capability, 0003945 is 0. I'd now keep 0007484. Throughput ceilings for two power budgets are usable even without evidence for server-class performance.

## What could make this unreliable?

**Missing content, corruption and splices decisive in 125 (76/49/0).** Read past menus, awkward grammar and vanished figures. Treat broken symbols as recoverable only when nearby text fixes the meaning. In 0006138 (now 2), remove the page number. The remaining 80 digits give 16 rows of four inputs and one correct comparison bit. In 0013337 (now 2), plus signs vanish but two registers read 5, then writes of 6 and 4 demonstrate a lost update. 0013125 loses the equations and result despite a partial method (1). 0011620 loses the data needed to attempt the problem (0). Keep independent hardware entries (0005917). In long archives check whether complete lessons recur. Despite missing commands in 0019295, CPIO timestamp width, boot ordering and snapshot behavior each get worked explanations (2). Drop fragments stitched by shared vocabulary such as 0007340 moving from logic circuits to exercise training, search teasers repeated in 0002995, or corrupted terminology such as RAM repeatedly becoming Aries (0006594). Successful recoveries count above.

**Substantial unresolved errors decisive in 98 (37/61/0).** Check units, directions, assumptions and definitions. Try the steps. In 0000628 (1), reading forces a one. Inhibiting the write cannot restore zero. In 0008084 probabilities exceed one and yield an impossible cache average. In 0005495 the 8086 switches from 16-bit to 8-bit. In 0003966 the comparison reverses itself between summary and prose. Drop all three as 0. 0018034 has useful page count reasoning but equates number of frames to number of bits (1). Distinguish an explicitly simplified model, historical variant or corrected conjecture from an unsupported universal claim. 0005645 deliberately designs an unusual addressable unit. 0018337 reports a new compiler flag experiment that revises earlier results. Drop if an unresolved error controls the main lesson.

## Close calls across both architecture samples

Initial 2,000 scores were 390/805/805.

**Remove the wrapper.** Keep 0019557 with a benchmarking protocol inside submission instructions, and collapsed assembly 0019100 where comments explain both ROM switching paths. On review I'd drop 0019127 for advice to check hardware without identifying field or target.

**Recalculate.** In 0006414 (2) reserving one six-bit code leaves 63, printed 31. The reported 3% storage loss confirms 1−(63/64)² for two fields. In 0014201 (1), prose twice calls the nine-bit mask 0x111111111 despite 0x1FF in code.

**Check scope.** 0010769's program exceeds its 64 KB RAM (0). An inconsistent dimension leaves 0013408's argument for switching off idle banks intact (2). Downgrade 0006737 to 1. MIPS register 24 is both temporary and saved across calls. In 0009951 (2), the detailed rule and example block equal priorities despite an opening slip.

**Test guarantees.** Repeating timings cannot rule out systematic error (0010946, 1). Checking one mapping cannot protect every alias (0016135). Examples cannot rescue a general ordering guarantee for relaxed operations (0006563).

**Try a nearby input.** In 0007285 a 34 KB program on 4 KB pages has as many bytes used as wasted on the last page. At 33 KB that wording suggests 1 KB waste instead of 3 (1). In 0005985 (1), eight rotations through carry supposedly restore a byte. Try 1 with carry clear. It takes nine.

## Applying these tests across subjects

Counts show initial keeps among further reads.

### Does the evidence support that exact claim?

**Follow the comparison.** Check the baseline, denominator and endpoint.

- Reproduction (137/176). Selectivity rises because responses to beeps weaken while song responses stay constant (022-0012083, 2). Clutches and offspring can show different paternity percentages (022-0002718, 2). One to eight fathers conflicts with multiple fathers in every brood (022-0005378, 1).
- Proteins (97/167). Keep 007-0005828 explaining why two measures rank antifreeze proteins differently. In 007-0003424 (1) sucrose drives the conclusion despite being absent from the four tested additives.
- Materials (32/167). Testing for copper and silica cannot exclude lead from another panel (025-0018082, 1). Keep 025-0001303 comparing color and cracking within a split specimen despite a missing photo.
- Archaeology (228/456). 011-0011888 assigns a charcoal date to an artifact (1). On the same site 011-0012892 explains why agreeing sediment dates still leave doubt about the association after erosion (2).
- Biomedical writing (99/140). I'd now drop 095-0016900 and 095-0007906 as 1. One loses all six measurements. The other reports percentages without defining “fibrotic characters”. Keep 095-0017482. Despite citations fused to definitions, a reader can trace calcium into and out of mitochondria.

**Preserve uncertainty.** Distinguish measurement, prediction and endorsement.

- Interfaces (110/268). Agreement with human labels doesn't prove photos capture preferences (016-0015988, 2). Drop 016-0014653 where repeatable simulation becomes perfect accuracy (1).
- Rehabilitation (73/167). Keep 006-0010357 distinguishing measured sensor correlations in hydrocephalus from proposed Parkinson's monitoring. Reject 006-0016732 inferring that effort causes survival without considering initial health (0).
- Contested claims (47/200). Keep 030-0008416 explaining a disputed textbook sticker and 030-0011240 explaining how spookfish see above and below within design advocacy. Reject 030-0001883 inferring hearing from a moth egg and simultaneous creation from an age gap.
- Minerals (48/158). Keep attributed pyrite folklore alongside crystal habits (024-0014470). Drop calcite presented as cancer treatment (024-0004341).
- Physics (170/247). A cloak separates light in time to hide events (017-0009093, 2). Another account teleports subjects (017-0008987, 0). Keep 017-0002334 explaining why a squeezed reservoir changes Carnot assumptions.

### Do questions and answers preserve the meaning?

**Solve before trusting the key.** Check letters, alternatives, negations, units and explanations. A correct choice can have a false rationale.

- Logic (82/200). In 090-0010241 (1) returning to 8 after eight applications supposedly ensures eight distinct objects. A fixed point also works. Keep 090-0016598 despite a reversed Strawson attribution. The four claims about empty sets can all be checked against explicit definitions.
- School biology (88/342). CaCO3 supposedly has three carbonate ions (008-0018053, 1). An unkeyed analogy in 008-0017461 gives enough clues to infer nested structures from the union in town hall building widget shops (2).
- Microbiology (71/167). In 035-0001597 the letter and answer disagree (1). In 035-0011649 two options are absent from the cited list, but abundance versus presence and sampling limitations still earn 2.
- Particles (58/167). A correct rounded collision total conceals a particle swap and an answer inflating rest energy by 10,000 (005-0005411, 1). Keep 005-0013765, sustained satire of bureaucracy through an invented element. In 005-0010753 a music teaser's “Large Genre Collider” becomes an actual collider in the quiz (0).
- Heat (128/367). Drop 055-0002598, whose oxygen estimate gives 5×10²⁴/m³ against the key’s 6.2×10²², and 055-0005697 endorsing the diver’s guess over the corrective reply (both 1). Keep 055-0019434. Pump work plus heating balances cooling at 0.7+3.8+8.6=13.1 kJ/mol.

**Compare each answer to the body.** Does it reinforce, repair, or reverse the main point? Could a reader still learn the right distinction?

- Mechanics (68/200). In 050-0022981 (2), tripled values make 40 kNm read 404040. Loads and cut position confirm the quiz’s 40. In 050-0048843 (1), launching from rest to 29.4 m/s over 0.71 m implies about 609 m/s². The sole answer gives 14.8.
- Animal behavior (100/243). Dogs checked more when baiting was hidden. Better food sped retrieval without improving accuracy (013-0017053, 2). In 013-0011477 the quiz assumes dogs check more for valuable food, a prediction untested in the excerpt (1).
- Soft materials (194/284). Football grip against steel may differ from hands or gloves (014-0017866, 2). Microgel memory might extend to other pastes but the quiz asserts it for toothpaste (014-0012873, 1).
- Computing (120/367). Drop 045-0016968 changing existence to any architecture and 045-0007750 changing most predictions to earliest (1). Keep 045-0010441 contrasting Berkeley with Weizenbaum. The key correctly declines to name a Minsky book.
- Fossils (96/167). A quiz turns recovery and a neighboring extinction story into causes of the Permian event (003-0014653, 1). A shaky quiz date leaves explicit pollen and ammonite evidence for a conservative age bound (003-0014158, 2).
- Anatomy (85/200). The course, innervation and action of teres minor stand despite a faulty deltoid question (020-0008952, 2). Accurate extraction alone can repeat serious errors, as in 020-0019977 assigning finger movement to hair muscles.

### What can the reader reconstruct?

**Look for a usable distinction.** A definition can let you classify a new example or predict a consequence. Precision alone is insufficient.

- Chemistry (58/200). Keep 080-0015273 linking displacement by stronger ligands to the utility of a named palladium complex. Drop 080-0008437 with precise affinities but no identities (0). The MOPS vendor table compares eight buffers despite a missing recipe (080-0006798, 2).
- In 090-0003572 (2) the circles vanish but shading means empty and blank means unknown. Even an unkeyed table can support an inference. In 090-0012305 (2) two calculus classes in the same period use different rooms, disproving the proposed dependency.
- Glossaries (113/367). Keep 075-0017552 distinguishing visible instructions and addressing from implementation. Drop 075-0003150 saying ISA determines instructions per second (1). Keep 075-0013274 explaining why scanned barcodes appear typed.
- Radio (200/367). Keep 065-0002261 explaining pallet spacing and forklift reuse without radio theory. In 065-0015567 remote audio bypasses the codec containing the expander. The quiz denies it’s there (1).
- Classroom paleontology (65/410). A bookmark helps match layers by a fossil's narrow range (004-0008266, 2). Fern spores without dinosaur bones supposedly establish Jurassic age (004-0018694, 1).

**Check what survives the cut.** Different versions merit separate decisions. Read captions, tables, filenames and comments for missing links.

- Fossil reports (239/405). Keep 002-0009883 tying enlarged jaw chambers found only in males to a sound hypothesis. 002-0019454 retains credentials but loses those observations (1).
- Evolution (98/232). A synopsis connects chromosome banding to a telomere prediction (018-0018124, 2). Drop 018-0009921 requiring missing videos (1).
- Anatomy and evolution (105/217). Keep embryo transcript 019-0008239. In 019-0008333, heart becomes hard and limb buds become lymph buds (1). Missing images matter little when prose explains clear spaces by lipid dissolution (019-0005575, 2).
- Metals (44/166). An artist explains wax protection and ink channels (023-0016159, 2). Dozens of etching teasers never explain either (024-0006776, 0).
- Research extracts (167/367). Keep 099-0000520. Response duration varies inversely with hole area as predicted but lasts thousands of times longer. In 099-0009745 (2), residual-based selection and 82 leave-one-out tests survive JSON formatting. In 099-0009051 (0), both system (1.5) and Theorem 4’s conditions vanish.
- Science news (48/167). Similar brain changes among responders become equivalent placebo effectiveness (001-0009470, 1). Commenters use rectangle dimensions to resolve a square miles error (001-0015523, 2).
- Electromagnetism (112/367). In 085-0014141 (1) a disconnected capacitor gets a fixed-voltage energy calculation. Despite a weak grounding aside, 085-0017411 (2) explains why inserting dielectric lowers voltage when disconnected but increases charge when connected.

**Final check.** State the strongest trustworthy takeaway. Drop a topic, promise, generic fact or result requiring guesswork.
