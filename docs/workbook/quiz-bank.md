# Quiz bank

**Questions only. No answers in this file** — answers here would turn a retrieval tool into a
reading tool, and re-reading is the thing being avoided.

Used at the start of every session (3–5 questions) and in a larger weekly sweep. Questions are added
at the end of each session. A question answered fluently three times in a row moves to `## Retired`.

## How to answer

**Write the answer down by hand before saying or reading anything.** Closed book, closed laptop, no
asking first. Then compare.

Writing first is not ceremony. A half-formed answer feels complete in your head and only falls apart
once it has to become sentences, so an answer spoken aloud — or recognised as familiar when the real
one appears — hides exactly the gap this exercise exists to find. Committing in writing is what
makes the gap visible, and the gap is the whole point.

If the answer will not come: write **what you would need to know** to work it out. That is a valid
answer and it is the one that tells us what to look at next.

## Open — Phase 1

1. Why would the assays that produced the real negatives have tested almost exclusively 9-mers?
1. Why do the positive peptides peak at length 9?
1. Why should binding depend disproportionately on a few positions rather than all of them? Answer
   from physical structure.
1. Is the 500 nM cutoff a physical constant or a convention? What follows for labels near it?
1. A real binder's letters are shuffled — same amino acids, same length. Should the model still call
   it a binder? What does each answer reveal about what the model learned?
1. Why is a public epitope database overwhelmingly positive, and what is it therefore unsafe to use
   for?
1. Why is the geometric mean, not the arithmetic mean, used to aggregate repeated affinity
   measurements?
1. Why does a random train/test split inflate performance on a peptide dataset?
1. Both ends of the MHC groove are closed. What does that force about peptide length, and what
   must a longer peptide that still binds be doing?
1. Which side chains of a bound peptide touch the MHC protein, and which touch nothing? What
   follows for how much each position can contribute to binding?
1. Suppose one assay reports 5 nM and another 5,000 nM for the same peptide. What is the arithmetic
   mean doing to those two numbers, in log terms?
1. When is a random train/test split the honest measurement of a model, and not a flaw?
1. AUPRC falls from 0.95 on original positives to 0.78 on shuffled positives. What do you conclude?
1. What has to be true about binding for a position weight matrix, which sums one score per
   position, to be a reasonable model? Name a physical situation in the groove where it fails.
1. A PWM column has a zero count for some amino acid. What goes wrong when counts become log
   scores, and what does the fix cost?

## Retired
