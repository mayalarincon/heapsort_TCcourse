# Heapsort verification in PVS

This repository will maintain our progress on the verification of the algorithm heapsort ([Algorithm 323: heapsort](https://dl.acm.org/doi/10.1145/512274.3734138)), J.W.J. Williams, Communication of the ACM, 7(6):347-348, 1964. 

The starting point is the formalization of heapsort in the Nasa library theory [sorting](https://github.com/nasa/pvslib/tree/master/sorting).

Nice and simplified explanation of heapsort are available in classical textbooks on algorithm analysis as Cormen, Leiserson, Rivest and Stein book.


## Status (November 30, 2026)

All 58 formulas of theory `heapsort` (13 lemmas and 45 TCCs) are proved; see `heapsort.summary`.
The main correctness result is `heapsort_works`: `heapsort(h)` is sorted and is a permutation of `h`.
The proofs of `sink_stable`, `sink_in_stable`, `sink_interval_children_stable`, `is_heap_from_to`,
`heapsort_aux_psorts` and `heapsort_works` were restructured: each first proves, with `case`, a few
labeled auxiliary facts that are reused afterwards, instead of repeating the same reasoning in many branches.
On November 30, 2026, these six proofs were rewritten with atomic proof commands only: every branch of
the proof tree is explicit, and no strategy combinators (`then`, `branch`, `spread`, `try`, `repeat`,
`apply`) are used. The earlier versions are kept in `heapsort.prf` as alternative proofs.
Consecutive expansions of the same sequent (for instance `left_child`, `right_child`, `is_parent`, `both_childs`,
`one_child`, `ind_lc`, `ind_rc`, `geq`, `converse`, `swap`) are merged into single `expand*` commands.
`sink_permutes` and `heapify_heapifies` start with `(auto-rewrite "finseq_appl")`, which makes their
`(expand "finseq_appl")` steps unnecessary.
