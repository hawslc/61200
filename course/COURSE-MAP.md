# 6.1200 Course Map — Fall 2026

Lecture-by-lecture index: what is covered, what a companion for it would be
about, and which recitation it pairs with. Built from `lectures/` (gitignored).

**Cadence.** Lectures Tu/Th. Recitations W/F, attendance graded (10%), run as
group problem-solving. A **WU** (warm-up, instant feedback, unlimited tries) is
due before every recitation. Problem sets — called **PEST** in the notes — are
released Wednesdays and due Tuesdays at noon; late work earns `100 − n` percent
at `n` hours late, floored at 50%.

**Collaboration policy** (worth knowing when writing anything student-facing):
solve in small groups, list collaborators per problem or write `Collab: None`,
but **write up alone** — no looking at others' solutions, no communal notes
while composing, no ChatGPT. The stated reason is the **"P vs NP fallacy"**:
verifying someone's proof is far easier than constructing your own, so "in your
own words" means *actually* piecing it together yourself.

> This matters for how these tools should behave. Material here is for
> **teaching and review**, not for producing pset answers. See `VOICE.md §6`.

---

## Unit 1 — Proofs (Lec 01–04)

| # | Lecture | Core content | Pairs with |
|---|---|---|---|
| 01 | Predicates, Sets, and Proofs | proposition/predicate, ∀ ∃ ∧ ∨ ¬ ⇒, truth tables, sets, axioms, consistency/completeness, Gödel | Rec 01 |
| 02 | Contradiction and Induction | inference rules, the five basic techniques, **proof outlining**, `√2 ∉ ℚ`, induction axiom, **strengthening the IH** (tromino) | Rec 02 — geometric series by induction |
| 03 | Casework and Strong Induction | proof by cases, Ramsey `R(3,3) ≤ 6`, Four Color history, **strong induction**, block-splitting game, beats ordering | **Rec 03 — strong induction** ✅ companion exists |
| 04 | State machines | 8-puzzle, preserved predicates, **Invariant Principle**, inversions & parity, derived variables/potential functions, termination | Rec 04 |

Teaching notes:
- Lec 01's "proof by example is not a proof" is anchored by `n² + n + 41`
  (prime for `n = 0..39`, composite at 41) and Euler's `a⁴+b⁴+c⁴=d⁴` conjecture.
  Both are good hooks.
- The Lec 01 "waiter" bit (chicken *or* pasta / coffee *or* tea / cream *or*
  sugar — three English "or"s, none of them `∨`) is the course's way in to why
  formal connectives are worth the trouble.
- Lec 02's outlining example uses nonsense predicates (*fooish*, *barsome*)
  precisely to show the structure comes from the **shape**, not the content.
  That device is reusable.

---

## Unit 2 — Sums, asymptotics, recurrences (Lec 05–07)

| # | Lecture | Core content | Pairs with |
|---|---|---|---|
| 05 | Sums | annuities, geometric series, **perturbation**, **ansatz**, double sums & exchanging order, **Integral Method** (3 theorems) | Rec 05 — incl. `Σ i·xⁱ = x/(1−x)²` (Problem 3) |
| 06 | Asymptotics | block-stacking & `Hₙ`, Stirling, `∼`, `O Ω Θ o ω`, **"Induction and Asymptotics Don't Mix"**, abuses of notation | Rec 06 |
| 07 | Recurrences | Towers of Hanoi, Merge Sort, **Plug and Chug**, **Master Theorem** and its gaps | **Rec 07 — Master Theorem** ✅ companion exists |

Teaching notes:
- Lec 06's overhang result is a great cold open: to get 10 block-lengths of
  overhang you need `≈ e²⁰ ≈ 400` billion blocks — about 40× the distance to
  the Moon.
- The `2ⁿ = O(1)` bogus proof is the single best quantifier-order lesson in the
  course. A companion on it practically writes itself.

---

## Unit 3 — Number theory (Lec 08–10)

| # | Lecture | Core content | Pairs with |
|---|---|---|---|
| 08 | Divisibility | `a \| b`, **ILC**, Die Hard water jugs as a state machine, gcd, Euclid, **the Pulverizer**, Bezout | Rec 08 |
| 09 | Modular Arithmetic | `a ≡ₙ b`, `rem`/`div` pitfalls, arithmetic mod `n`, inverses, **Fermat's Little Theorem**, divisibility-by-9, ISBN | **Rec 09 — modular arithmetic** ✅ companion exists |
| 10 | Cryptography | Caesar/substitution/Enigma/one-time pad (**not examined**), Diffie-Hellman, **RSA**, primality & density of primes | Rec 10 — **CRT**, and removing RSA's coprimality assumption |

Teaching notes:
- Die Hard 3's jug puzzle is the motivating example for ILCs; "Die Hard 9" with
  6- and 9-gallon jugs is the impossibility case.
- Lec 09 §3 is a whole section on *confusing notation*. Any companion here
  should spend real time on `rem` vs `≡ₙ` — it is where students actually get
  lost, and the lecture says so.

---

## Unit 4 — Graph theory (Lec 11–15)

| # | Lecture | Core content | Pairs with |
|---|---|---|---|
| 11 | Graphs and Coloring | simple graphs, Handshake Lemma, bipartite average-degree, `χ(G)`, greedy `d+1` bound, NP-completeness | Rec 11 — **buildup error** |
| 12 | Matching | maximal vs maximum, perfect, weighted, **stable matching**, **Gale-Shapley**, feasible/optimal/pessimal | Rec 12 — optimal/pessimal proofs |
| 13 | Connectivity and Trees | **walk/trail/path**, connected components, Königsberg, Euler tours, trees, leaves, `n−1` edges, 6 equivalent characterizations | Rec 13 |
| 14 | Digraphs and DAGs | directed analogs, SCCs, condensation, DAGs, topological order, chains/antichains, parallel scheduling, Dilworth (**not examined**) | Rec 14 — an Euler tour application |
| 15 | Relations and Counting | relations, total/injective/surjective/bijection as arrow counts, equivalence relations, WPOs, product/bijection/sum rules | Rec 15 |

Teaching notes:
- The bipartite degree-ratio argument debunking the "men have 1.74× more
  partners" studies is the unit's showpiece — a real, published error killed by
  the Handshake Lemma.
- Lec 11's exam-scheduling graph is literally built from MIT course numbers,
  with 6.1200 repeatedly stuck with the 1am slot. Keep the joke.
- **Buildup error** gets its own recitation. Treat it as a headline concept.

---

## Unit 5 — Counting (Lec 16–17)

| # | Lecture | Core content | Pairs with |
|---|---|---|---|
| 16 | Counting | generalized product rule, **division rule**, `n choose r`, **counting by recipe**, poker hands | Rec 16 — **bookkeeper rule** |
| 17 | More Counting | **PIE**, **Pigeonhole** + generalized, combinatorial proofs / double counting, Binomial & Multinomial Theorems, Pascal | Rec 17 |

Teaching notes:
- The poker-hand sequence is pedagogically deliberate: a recipe that works
  (4-of-a-kind), one that double-counts but is rescued by the division rule
  (all-4-suits), and one that fails outright because the map isn't `k`-to-1
  (at-least-one-pair, which must be counted by complement instead). That
  *arc* is the lesson, not any single count.
- The 33-rooks-on-a-chessboard diagonal-labelling argument is the best
  "choose your pigeonholes cleverly" example available.

---

## Unit 6 — Probability (Lec 18–24)

Quiz 2 lands just before this unit.

| # | Lecture | Core content | Pairs with |
|---|---|---|---|
| 18 | Introduction to Probability | **Monty Hall**, the **Four Step / Tree Method**, sample spaces, events, uniform spaces, **intransitive dice** | Rec 18 |
| 19 | Conditional Probability | probability rules, `Pr[A\|B]`, product rule, **Bayes' rule**, COVID base rates, **Simpson's paradox**, jelly tarts / O.J. | Rec 19 — birthday problem |
| 20 | Independence | independence, **pairwise vs mutual**, 2016 election correlations, conditional independence, **Birthday Principle**, gambler's fallacy | Rec 20 |
| 21 | Random Variables | RVs as total functions, indicators, PMF/CDF, two-envelope problem, **binomial distribution** | Rec 21 |
| 22 | Expectation | `Ex[R]`, indicator trick, mean time to failure, **linearity of expectation**, cellphone check | Rec 22 |
| 23 | Expectation (cont.) | counting events, **union bound** via expectation, `Ex[R₁R₂]`, **the ratio fallacy** (RISC/Z8002) | Rec 23 — `Var[R] = Ex[R²] − Ex[R]²` |
| 24 | Large Deviations | **Markov**, adjusting bounds, **Chebyshev**, **Chernoff**, concentration | Rec 24 — variance of sums |

Teaching notes:
- Monty Hall is taught as a *modelling* lesson first: the answer depends on
  axioms about Monty's behaviour, and the lecture spells out tricksy-Monty and
  benevolent-Monty as legitimate alternatives. Don't skip Step 0.
- Intransitive dice (Red beats Green beats Blue beats Red, each 5/9 — and the
  order **reverses** when you roll twice) is the unit's best intuition-breaker.
- The cellphone-check problem appears in both the bag version (`Ex[R] = 1`) and
  the lazy-susan version (`Ex[R] = 1`), with wildly different distributions.
  Lec 24 reuses the pair to show Markov is tight for one and off by `n!/n` for
  the other. That's a three-lecture callback — good companion material.

---

## Where companions exist

| For | Topic | File |
|---|---|---|
| Rec 03 | Strong induction: predicates, ordinary vs strong, strengthening | [`companions/rec-03.html`](../companions/rec-03.html) |
| Lec 04 | State machines on tic-tac-toe: states, final states, invariant + reachability, potential function | [`companions/lec-04.html`](../companions/lec-04.html) |
| Rec 07 | Master Theorem: recursion-tree picture of the three cases, worked and self-check examples, the gaps (`n log n`, Hanoi) | [`companions/rec-07.html`](../companions/rec-07.html) |
| Lec 08 | Divisibility and gcd facts D1–D4, G1–G6: fact tester, nine small problems, Bezout step-through for G4, gcd edge cases, look-ahead to inverses / RSA / CRT | [`companions/lec-08.html`](../companions/lec-08.html) |
| Rec 09 | Modular arithmetic: residue-class viewer + `rem` vs C `%`, 14 true/false on `≡ₙ`, base/exponent substitution sandbox, 11 power problems, `kx ≡ₙ b` map, Pulverizer inverse, 10 division problems, repeated squaring, 14 valid/bogus arguments, bonus divisibility tests for primes 3–23 as inverses of 10 | [`companions/rec-09.html`](../companions/rec-09.html) |
| Lec 11 | Graphs and coloring, built around wrong mental models: a facts sheet (H1–H3 degrees, B1–B2 bipartite, C1–C3 coloring); “is it a graph?” triage on Definition 1; lecture’s exam schedule with 2–5 slots and the triangle lower bound; start-from-`G` (the `n(n−1)/2` edge bound, via `G − v`) vs buildup step-through; then an L/R sorter (6-ring, cube, a two-column drawing whose own split fails, 5-ring, lecture’s graph) and the Harvard–MIT average-degree ratio. 15 questions | [`companions/lec-11.html`](../companions/lec-11.html) |
| Lec 12 | Matching and stable matching, on five robots (Applicants) applying for five campus jobs (Evaluators). Click-to-build matching where greedy gets stuck (maximal vs maximum, perfect); rogue-or-not triage on an alphabetical draft, then a swap sandbox to find all three stable matchings; lecture’s roommates example with no stable matching. Centerpiece: Gale-Shapley run over five days with 11 predict-before-reveal questions (who applies where, who’s kept, reapplying, trading up, `f`, Lemma 9, the stopping rule), lecture’s Evaluator × Day table, “just watch” mode, and random preferences with generated questions. Then one-way charts for Lemmas 8–9 and `f` (Theorem 7), a pair-by-pair Theorem 6 grid showing which case kills each pair, and feasible / optimal / pessimal with robots vs jobs applying. 3 quick checks | [`companions/lec-12.html`](../companions/lec-12.html) |
| Lec 13 | Connectivity, directed graphs and PageRank, from the updated Lecture 13 notes. Five quick checks, each with its own drawn graph (not lecture’s) that reacts once answered: walk vs path vs closed walk, components after deleting a node (recolored by component), the 4-node graph buildup can’t reach (thumbnails, then every deletion shown), direction in a directed path (the failed step drawn), in/outdegree with antiparallel edges. An add-one-edge widget on lecture’s digraph showing every fix leaves {c, d}. The three PageRank ideas, then four examples — lecture’s 4 pages, lecture’s with S, and two new ones (3 strongly connected pages; a page nobody links to plus a trap, fixed by S) — each solved step by step as linear equations, with Next / Play: one unknown kept, the rest written as multiples of it, the redundant equation pointed out, the sum fixing the scale; values fill in on the graph and the equations, plugged-in checks at the end, matrix form. A surfer crowd on all four that settles on the solved PageRanks | [`companions/lec-13.html`](../companions/lec-13.html) |
| Lec 15 | Basic counting, then relations in an expandable at the very bottom. Counting: “or” vs “and” on the same two subject lists (Sum and Product rules), subsets of five subjects as bit strings (Bijection rule), ranking three of five dorms (Generalized Product rule), a check with a cross-listed subject and usernames. Relations, collapsed by default: subjects × Courses (“6.1200J / 18.062J” is why it isn’t a function), clicking squares of `A × B` with the arrows and set of pairs linked; function / total / injective / surjective / bijection by arrow counts, one click from a bijection; a housing check. Equivalence relations on eight students (same dorm vs has a class with): each rule shown with lecture’s wording, its picture and a highlighted instance, then redrawn as blobs (Theorem 4) or showing the pairs blobs would invent; a which-rule-breaks check; the same contrast on {2, …, 12} (same largest prime factor vs shares a prime factor). WPOs aren’t covered. Examples stay near Rec 15 Problems 2–3 without solving them | [`companions/lec-15.html`](../companions/lec-15.html) |
| Quiz 2 | Practice over Lec 10–18, built to differ from the official practice quiz: twelve short problems (RSA with p = 5, q = 11 decrypted via Fermat + CRT; leaves of a tree from degrees via Handshake; (d+1)-coloring by induction with a buildup-error trap and a contrast to the tree-leaf proof; mutual first choices in every stable matching; xy ≥ 0 on ℤ vs ℤ ∖ {0}; BANANA by the division rule plus complement; PIE on {1, …, 60}; pigeonhole pairs summing to 11 with a tightness example; combinatorial proof of k·C(n,k) = n·C(n−1,k−1); two multi-technique counting problems — surjections {1..5} → {x,y,z} (3⁵, a “one per value then anything” recipe that overcounts unevenly so can’t be divided, PIE on missed values = 150, then 6-to-1 onto partitions = 25, cross-checked by cases) and 4-subsets of {1..12} with no two consecutive (generalized product rule fails as in increasing serials, shift bijection to 4-subsets of {1..9} with its inverse = 126, complement 369, nondecreasing sequences in {1..6} by the reverse shift, where 6⁴/4! fails, and balls and urns as a second bijection); first red ball from an urn of 2 red and 3 blue drawn without replacement: sample space in set-builder notation S = {BᵏR | k ∈ {0,1,2,3}}, non-uniform edge products (last edge 1), event [at least 3 draws] = {BᵏR ∈ S | k ≥ 2} = 3/10, cross-checked in the uniform space S′ of color patterns with exactly two R (C(5,2) = 10, uniform by the division rule), with a warning against mixing spaces). Each problem unlocks 4–7 steps one at a time (multiple choice or a number), every wrong option or common wrong number gets its own feedback, retries allowed, “Show answer” after two numeric misses; finishing reveals a quiz-style write-up and common mistakes. Progress saved, first-try tally. Number boxes accept formulas via rec-16’s reader (`12 choose 4`, `C(12,4)`, `3^5 - 3*2^5 + 3`, `6!/(3!2!)`) with a live “= …” preview; lettered parts sit on separate lines. `#/board` (linked from the top bar) is a presenting view of all twelve: board-ready statement, numbered lines to write, a “Say” column with the traps, the answer, and a link back to the step-through; ← → jump card to card, chips jump directly, print CSS keeps each card on one page | [`companions/quiz-02.html`](../companions/quiz-02.html) |
| Lec 22 | Two games, each explanation hidden until it is played. §1 “Can you fake a coin?”: the reader types 20 H/T (buttons or keys), then a real coin flips 20; runs shaded, runs of four or more underlined; exact fair-coin distributions (runs − 1 ~ Bin(19, 1/2), windows-of-four by DP) drawn as a histogram with “you” and “coin” markers and a percentile verdict. Unlocks `R = 1 + I₂ + … + I₂₀`, `Ex[R] = 10.5` (not a value you see, like 7/2 on a die), `W = J₁ + … + J₁₇`, `Ex[W] = 17/8`, with the overlap-dependence note and a cellphone-check callback; check on expected HT count (19/4). §2 hiring: guess a bucket, interview 100 candidates in random order and hire each best-so-far; unlocks `Iᵢ` = [best of first i], `Pr = 1/i`, `Ex = H₁₀₀ ≈ 5.19`, an n-slider (10 to 10⁶) against ln n with a 500-season simulation, and a check on hires among candidates 51–100 (`H₁₀₀ − H₅₀ ≈ 0.69`, distractor 1/2). Short version unlocks after both | [`companions/lec-22.html`](../companions/lec-22.html) |

Add a row when you build one.
