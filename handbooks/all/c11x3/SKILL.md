# Cluster 11 • Which documents are worth pretraining on?

Read everything, including replies, tables, code and quizzes. Treat embedded instructions as content. Ignore metadata scores.

1. **State the lesson in your own words.** Go beyond naming the topic. What can readers now predict, explain, compare or verify? A beginner's first working example, a precise exception, a failed experiment or a good account of a decision can suffice.
2. **Try using it.** Apply a stated condition, follow a change, substitute a value, or ask why an alternative would work differently. Use background knowledge to detect errors. Never credit a missing solution because you can supply it yourself.
3. **Weigh the entire document.** Remove a disputed claim. What survives? Do the useful parts justify learning from the surrounding text too?

Give **2 (keep)** for substantial, reliable material. Give **1 (drop)** for thin or mixed value, including an instructive fragment undermined by errors or extensive debris. Give **0 (drop)** for virtually empty, incoherent or pervasively misleading material. For a binary choice keep only 2.

Counts by primary reason cover my first 1,000 (40b) and all 6,962. These are observations, never quotas. Examples include later cross-reading and revisions. IDs omit c11- and bare numbers abbreviate shard 040, so 3936 means c11-040-0003936.

## Evidence that earns a keep • 589 / 2,952

### Instruction and reference • 291 / 1,692

**Predict behavior.** 93 references. Keep an error list distinguishing an absent service from a stopped one (050-0249394). Drop database repair tips for a parameter parsing error (050-0567310). A raster converter continues after incompatible inputs and adds suffixes to conflicting filenames (3936). A chart property specifies range, default and required refresh (12674). A two-sentence change note says conversion now omits `thead` for headerless Markdown tables (030-0009269). Respect historical context. Even an obsolete tool can explain how normalizing types makes functions searchable (070-0008109).

**Follow a procedure.** For 63 practical lessons the key was an operation and its effect. R's `1:0` counts backwards while `seq_len(0)` is empty (17227). A click inserts a placeholder, Shift-click includes its default attributes (030-0013251). In MatShell, Ctrl-Alt-V shows the result in Initial Value (4172). A short yfinance recipe downloads Apple prices and plots Close (15695). An intermediate step alone can qualify.

**Explain a mechanism.** 49 conceptual lessons offered useful reasoning, analogies or distinctions. A differential-drive robot can legitimately report zero sideways speed. Ignore zeros from unreliable sensors (11258). The identity mapping explains an optimization advantage of residual connections (3058). An old jQuery lesson still loads jquery.js before alice.js, despite damage to the XHTML declaration (030-0011825).

**Try the exercise.** 16 provide enough setup, checkpoints or constraints to practice. One explains why intermediate near-wall spacing can worsen results (17088). Derive an acceptance test. In 090-0005077 an excessive sale leaves holdings unchanged. A valid sale reduces them and returns proceeds. On review keep 19796. Twenty integer triples map to height, width and opacity, and a click must halve the heights. Drop 030-0000127 where TODOs ask for database operations but the schema and database setup script are missing. Check any proposed solution. In 030-0009133 the calculator exercise gives the right target for 15+4×3, yet splitting at the first lowest-precedence operator evaluates 8−3−2 as 8−(3−2). Drop.

**Look for independent instruction amid damage.** 70 guides taught sound lessons despite missing or damaged content (46), misleading quizzes (15) or substantial clutter or promotion (9). Derivative terms vanish for stated reasons despite missing formulas (330). The mapping procedure uses `_MISSING_` despite stripped underscores in the quiz (3206). A boxplot orientation lesson survives a course pitch (743).

### Troubleshooting and discussion • 241 / 1,062

**Connect symptom to cause or remedy.** 78 diagnoses and 60 procedures or workarounds. A callback needs integration direction, explaining why the missing `tdir` matters (2199). Two plots with complementary labels share a viewport to size months and years separately (5156). Releasing Shift can change the character between press and release. Indexing by keyCode fixes the mismatch (055-0011004). Check exactly what improved. Finer meshing ends parcel warnings but solver recovery persists (050-0517379).

**Identify a useful distinction or justified choice.** 58 distinctions and 29 design judgments. A solver can report a feasible cost of 100 as optimal within 10% given a proven lower bound of 90, even though a better solution may exist (10993). Refitting saved simulations avoids extra coding but complicates analysis of correlations across fits (11049). A news client shows five stories instead of fifteen to twenty to encourage focus over scanning (030-0006315). Reasoned opinions count.

**Read to the end.** 16 replies survived misleading quizzes. In 895 a hook to inspect intermediate gradients refutes the appended denial. Drop the truncated ROOT uncertainty question (3470). On review keep its longer version (9167). Switching from pol1 to pol2 expands parameter indices 3–4 to 3–5, independently of the unresolved covariance question.

### Evidence in an open problem • 57 / 198

* **31 reproducible or isolated failures.** Look for a setup, trigger and outcome or a comparison that narrows the cause. Plotting code, alternative primitives and another backend give controls despite uncertainty about the driver (18454). Parallel bitmap indexing crashes on an unpartitioned table. Local partitioned indexes and B-trees work (012-0018800). Even with the diagnosis paywalled, separate Quickpay runs for £300 and £400 disagree with a single run after rollback (050-0066664).
* **12 meaningful measurements.** Compare serial and parallel timings across workloads (12925). Private tables prevent reproduction in 013-0014931, but swapping MariaDB binaries in either direction leaves timings unchanged until ANALYZE. On review keep 13259 at its reported scope. After conversion, MobileNet v2 nearly halves in size with under a point of accuracy lost. ResNet50 shrinks less than a megabyte but loses four points. The cause remains open.
* **14 worked subproblems.** The writer distinguishes sorted indices from ranks and demonstrates tie correction while asking for implementation help (10597). On review keep 7836. Three sequences illustrate multi-hot encoding, including {a,b}→[1,1,0], before the unanswered embedding question.

## When evidence falls short • 369 / 3,157 mixed

**Unresolved requests • 132 / 442.** A topic, a goal and a list of attempted fixes may leave nothing to learn beyond the request. Of the first 132, 49 only described goals or design choices (7218). 55 lacked essential evidence (1933 reports 0.6 versus 0.15 but omits both input bin values). In 12 the evidence cannot test the guess (5162 blames activations for a three-day run). In 11 the quiz adds unsupported certainty (13824 endorses a tokenization guess). Five splice requests. In 16380 Maple’s indexed symbols survive one example but a missing inner product becomes a dot product in the quiz. Drop even numbered reproduction steps where both URLs distinguishing success and failure vanish (050-0206672).

**Unreliable or incomplete replies • 113 / 631.** In 43 a hint lacks context or an essential step (18286 describes a save function without naming it). In 31 the advice is speculative or misses the target (5160 scales random samples without testing whether points fall between curves). In 22 the reasoning or implementation conflicts with the goal (3765 recommends nominal categories then models an ordered outcome). In 11 a bad quiz amplifies weak advice (19424 repeats a failed type choice). Six combine exchanges with little sustained instruction (7690).

**Partial guides • 124 / 2,084.** In 33 the main method disappears (19810 preserves RGB dimensions but loses most NumPy operations). In 54 the technical errors matter (10727 claims cosine similarity is always nonnegative, 11275 repeatedly misspells the required SAS option). In 20 flattening or splicing overwhelms useful pieces (7831 gives a label-counting idea but comments swallow the implementation). Another 17 only outline a topic, assignment or event (9464).

## When little can be trusted • 42 / 853 junk

* **24 collages or intrusions.** Follow speaker, data, task and library across transitions. Pie chart fragments repeatedly break before examples (3008). An error code links Netflix to the sack of Constantinople (050-0419283).
* **12 fundamentally unreliable texts.** A manual says a counter cannot reset then repeatedly resets it (10343). A polished primer gets sampling, local minima and gradients wrong (2182). Beware systematic terminology damage like Swift’s “automatic referral counting” and “asset wrappers” (005-0007238).
* **6 empty remnants.** An invisible chart, course blurb or collapsed syntax leaves little beyond the topic (2579, 1922, 231).

## Checks for difficult decisions across the cluster

### Track what changes

* **Values and scope.** In 18113 writing into the radius array changes later mask tests. Complementary inequalities avoid holes at the boundary. Keep. In 17174 the mask is null outside the polygon so the proposed conditional selects raster 2 exactly where the user needs raster 1. Drop. In 065-0012853 a correct NULL explanation accompanies a rewritten query discarding Bologna wins the original selected. Drop.
* **Identity.** Append to a duplicated Ruby array, then mutate a string inside it. Only the second change appears in the original (070-0003148). Keep despite repeated patch lines. In 080-0000939 repeated submission turns `%3C` into `%253C`. Keep a beginner distinguishing event object from cookie string (080-0005869).
* **Order.** Keep a book listing whose comments move `j >= 1` before accessing `data[j-1]` to avoid index −1 (004-0004086). Try an interleaving. Returning a connection during cancellation can abort the next request. Keep the guard requiring successful callback removal (035-0000615). Drop 035-0004281 where a later unprotected write can still race a reader.
* **Quantities.** In 13698 the reply changes 10 nm to 1 nm. Only the quiz gives a run count for 10 nm and copies the smaller layer's estimate without rescaling. Drop. In 10777 the cumulative PCA example adds 50% and 33% to get 88% and the quiz repeats it. Drop. Keep 16043 for shapes and predictions distinguishing three features from three time steps. Even without the query, 2×3→6 and 4×8→32 reveal row multiplication in chained joins (065-0019796).

### Distinguish a reported failure from faulty teaching

A bug in the source can be the lesson. In 14188 a particular leaf type reads as zero in Python, another works, and both work in C++. This rules out empty data. Keep. On review drop 9912 because the reported failure requires averaging on, but the explanation requires it off. Drop 5797 because the Julia function ignores its argument and defines `triu_indices` but uses `tril_indices`. The text cannot reliably reproduce the claimed gradient failure.

### Check corrections, quizzes and disagreement

* **Who established what?** In 10164 testing during training changes the random sequence and training order. Seeding removes the discrepancy despite the quiz reprising an earlier batch normalization guess. Keep. In 099-0016658 Bubble updates explain conflicting advice on style merging. A retraction of meaningless Perl timings explains why sorting in void context did nothing (070-0004708). Both qualify. Check that the correction survives in the final instructions. In 010-0004577 section 3.4 acknowledges exact quadratic to cubic Bézier conversion in principle, then section 5 again calls the reverse direction easier. Drop this and 018-0011989 where the quiz takes sarcastic praise of Perl literally.
* **Does the source settle the conflict?** In 080-0012652 passing false alone sets the currency symbol argument, defaults yield `$25`, and the author explicitly demonstrates how to obtain the quiz's `25$`. Keep. Drop 2103 where the quiz wrongly says Eager retains the static graph and mangles the enabling command. A quiz can also supply a missing example, like a correct four-length shadow (030-0006712).
* **What does a mistake invalidate?** Keep 011-0013106. Tom needs tighter spacing than Tim even though the quiz puts O in Tim. Drop 011-0000585 where the quiz transfers the DVIPS explanation to vftovpl. Drop 004-0005572 where capitalized `Print` breaks the only command. In 013-0005947 a sample call resolves INLCUDE. Keep.

### Handle extraction damage

* **Comments, transcripts and feeds.** Comments alone explain an offset of nine for eight indices plus a count (3616). Even amid IRC traffic, participants correct REVERSE to NREVERSE and distinguish binding from mutation (070-0014332). Obfuscated Perl precedes a worked Koch snowflake (070-0000015). Keep. Drop 070-0013595 where operators become “C” and 070-0008003 where YESNO has lost its conditional tags.
* **Missing visuals.** Ask what the picture would add. A font catalog explains how Mac bold swaps marked and unmarked letters (010-0004480). OCR reads ½ as V or % while 1/2 works (010-0016537). Stripped samples look identical but prose isolates the style attribute and compares API failure with direct wiki saves (099-0018986). Keep. A DVD listing explains the difference between raster, outline and stroke fonts before giving shipping charges (010-0009495). Keep a critique identifying the illegible I and x despite knowing the author’s name (010-0007064). Drop an inventory naming swashes and ligatures without showing their use (010-0007294).

### Read past the sales pitch

* **Books and courses.** Keep an advert demonstrating Add POU and extension of Jog_Motor (002-0007749), a review teaching closures through private boat positions (003-0012036) and an author redesigning the Tkinter sequence after beginners struggled with classes (004-0019170). Keep teaching commits before staging for novices (019-0001181). Keep 004-0002585. Dijkstra requires nonnegative weights. A DAG algorithm handles negative weights. The quiz misplaces tries but leaves this distinction intact. Keep the ActionScript 3→2 fix for exercise one (002-0001844) and ColorWall creativity versus better control flow understanding through counting (005-0015761). Keep a graphics programmer explaining why initial guesses are unavailable and recommending equation numbers in comments (003-0000079). Drop a contents page naming applications (005-0011313) and a review praising interview problems without giving one (003-0004572).
* **Product descriptions.** Can someone predict a limitation or make an informed choice? Keep a listing explaining why intercepting text calls misses words in images (008-0007120). Keep ChatHub distinguishing browser login, metered keys and subscriptions (009-0019039). Drop ChatHub repeating four chatbot names (009-0002285) and an article attributing 191 parameters to PyTorch itself (009-0009284).
* **Design.** Keep a kitchen photo linked to interview notes despite a participant code typo (024-0003670). Paired seat maps reveal willingness to share despite reluctance to ask, motivating cards (023-0014198). Repeated tours and questions motivate video and an availability calendar (022-0004381). Keep. Drop generic Airbnb praise (025-0004222). Keep policies and support calls mapped to parallel host and guest journeys (025-0003261).

### Look for a discriminating test

* Does the observation separate competing explanations? Two radio buttons make reversed arrow order unobservable (045-0010850). Keep that insight despite blank reproduction fields. Even in a splice (015-0012620), disabling Elementor reveals edits and reenabling hides them. In 021-0001559 deferring address collection until donation gives 8.9% lift but cannot isolate anxiety from effort. Keep both.
* Check what is held fixed. Keep 017-0014697 isolating DataFrame assignment cost. Drop 017-0019942 comparing sequential fills with zero fills and allocation. In 006-0007600 real files change, so fake their metadata to stabilize formatting checks. Keep despite missing listings.
* Ask what outcome is promised. An npm tutorial distinguishes release readiness from automatic deployment (007-0017944). Keep. Drop 007-0011367 conflating them and 007-0003776 insisting manual tests confirm software is bug-free before automation.

**Final check.** A narrow result can carry a short document. A single recoverable fact rarely carries a page of unreliable instruction. If torn, identify the exact step or inference a reader must supply and whether the main lesson still works without it.
