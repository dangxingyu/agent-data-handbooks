# Labelling rubric (fixed by the lead before seeing any skill)
Each document is candidate pretraining data for a language model. Label it as a whole (including any appended
"Question: ... Answer:" lines):
- 2 = substantive: a model would learn real knowledge, reasoning, technical detail or well-formed natural language
  from it (informative articles, real technical discussion with specifics, genuine narrative or explanation).
- 1 = thin or mixed: real but low-information text (ad copy, chatty filler, short listings, generic advice), or a mix
  of useful and junk parts.
- 0 = junk: spam, SEO or spun text, machine-generated filler, garbled or stitched fragments, navigation or
  boilerplate, text that is factually broken.
You do not know how any document was selected. Do not look for patterns across documents; judge each on its own.
