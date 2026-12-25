# Square Root Multiplicities of Order-Preserving Transformations with Interval Image

Jin Xu · [Preprint v1.0 on Zenodo](https://doi.org/10.5281/zenodo.25619454) · [Concordance](RESULTS.md)

This independent Lean 4.37.1 project contains all 281 named theorem statements
and their proofs from the preprint's companion archive. An additional proof of
closure under arbitrary composition (Roots.Path.comp) checks the introductory
statement for two different maps, bringing the total to 282. The 22 groups in the
concordance include the examples and Table 1. Both modules import only Std.
Run `lake build` from this directory.

The modules share the definitions as text. Challenge.lean omits proof bodies,
using the statement placeholders expected by Comparator. Solution.lean contains
the proofs. Each module is self-contained. The released files were combined in
import order, with definitions collected first and made available to the module
system. All 95 local lemmas have been made public for individual comparison,
including Roots.scan_clip_valid, the pointwise truncation in Lemma 5.1.
Theorem names, hypotheses and conclusions are retained. The full map
to the files in proofs.zip and the supplemental closure declaration is in [theorems.json](theorems.json).
The SHA-256 of proofs.zip is `924110a13a7f2def7e9ab59a8d8cc08c73755e3e217823833b44443124c8fc81`.

A map on the chain is extended constantly beyond its final point. Multiplicity
is the cardinality of an exhaustive duplicate-free list. The polynomial and limit
results use exact finite differences and strict rational comparisons.
The metadata records the role of AI in the research and formalization.
Mechanical preflight checks the Lean statements and their proofs. It leaves
the interpretation of the prose, novelty and peer review to readers.

The proof code is distributed under the [MIT license](LICENSE).
