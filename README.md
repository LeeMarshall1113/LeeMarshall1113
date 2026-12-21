### Lee Marshall

I run AI agents as a research team: many long-running agents on one machine, each result checked by
independent verifiers, formal proofs where possible, negative results kept.

**Selected results**
- **Regular heptagon packing:** density bound at the Kuperberg double-lattice value (claimed, not yet formally verified). [repo](https://github.com/LeeMarshall1113/heptagon-packing)
- **Packing regular polygons:** for 9, 11 and 13 sides, with each copy free to rotate, the proposed upper bounds on packing density match a double lattice (two repeating arrangements fitted together). Computer-assisted; checked by AI referees only; not yet human-refereed. [DOI](https://doi.org/10.5281/zenodo.25474381)
- **Invariant subspace problem on L^p:** one operator that has no non-trivial closed invariant subspace on every L^p[0,1], 1 < p < ∞, and on every separable rearrangement-invariant space (including L^1, Lorentz and Orlicz spaces), with a version on [0,∞). It adapts the ℓ² construction of Claude (Anthropic, 2 Dec 2026). AI-assisted; independent hostile referee reads; not yet peer reviewed. [repo](https://github.com/LeeMarshall1113/isp-lp-reflexive)
  - Companion notes: [transfer](https://github.com/LeeMarshall1113/isp-l2-transfer) (every separable space with a complemented ℓ² carries a transitive operator) · [noncommutative L^p](https://github.com/LeeMarshall1113/isp-noncommutative-lp) (the hyperfinite II_∞ factor and Schatten-valued L^p)
- **Packing Reuleaux triangles:** a repeating pattern of these rounded triangles in three orientations covers about 92.96% of the plane, above a certified bound of 92.83% for every double lattice. Computer-assisted; not yet peer reviewed. [DOI](https://doi.org/10.5281/zenodo.25474566)
  - Atkinson, Jiao and Torquato (Phys. Rev. E 86 (2012) 031302, [arXiv:1405.0245](https://arxiv.org/abs/1405.0245)) studied curved triangles, including the Reuleaux triangle at k = 1/√3. Their main text reports dense packings for nearby members of that family (k measures the curvature of the sides) but gives no density for the Reuleaux triangle itself. We have not consulted their Supplemental Material.
- **Collatz m-cycles:** every nontrivial Collatz cycle has at least 112 local minima; Lean 4, kernel-checked. *Reviewed by a domain expert.* [repo](https://github.com/LeeMarshall1113/collatz-m-cycles) · [DOI](https://doi.org/10.5281/zenodo.23748154). Q. Gu reports an improved bound in the preprint [“Nontrivial Collatz cycles have at least 170 local minima”](https://doi.org/10.5281/zenodo.25225225) (15 Dec 2026; not checked by us).

#### More results

**New (December 2026)**
- **Three-element selection networks:** selecting the three largest of n keys requires at least 2n-6+floor(log2 n) comparisons for n >= 5, within one comparison of Yao's upper bound, with equality at n = 2^j, 2^j+1, 2^j+2 for j >= 3. Computer-assisted checks included; not yet peer reviewed. [DOI](https://doi.org/10.5281/zenodo.25500097) and [results](https://github.com/LeeMarshall1113/ai-math-results#new-december-2026-a-last-merger-bound-for-three-element-selection-networks)
- **Affine orbit collapse:** a negative answer to a question of Frick (2017) and Blagojević–Frick–Sadovek (2026): for every r divisible by 6, 10 or 14 there is an affine map from a join of cycles that collapses no Z/r-orbit. Exact verification scripts included. [repo](https://github.com/LeeMarshall1113/affine-orbit-collapse)
- **Graphs with no triangles or 4-cycles:** raises the lower-bound constant for ex(n, {C3, C4}) from 1.0000452 to 1.0000968 (Erdős problem #573), building on Howe, Huffman, Kohlmeyer and Kruer; full girth check included. [repo](https://github.com/LeeMarshall1113/c3c4-free-bound)
- **Borel graphs and Hedetniemi's conjecture:** for every finite n ≥ 3, Borel graphs whose Borel chromatic numbers are (ℵ₀, n+1, n) for G, H and G × H, extending J. He's n = 3 example (arXiv:2612.03444); impossible for ordinary chromatic numbers by Hajnal's theorem. [repo](https://github.com/LeeMarshall1113/borel-hedetniemi)
- **Zero density for quadratic twists** of a fixed dihedral form over a real quadratic field: a short note. [repo](https://github.com/LeeMarshall1113/zero-density-quadratic-twists)

**Number theory**
- **GRH for Hecke L-functions of real quadratic fields:** extends Alpöge's method, giving a conditional reduction written out on paper. Not yet checked in Lean or by a human referee. Subsumed by later work (AxiomMath, Lean for all totally real fields, and B. Liu, arXiv:2612.00545). [repo](https://github.com/LeeMarshall1113/grh-hecke-real-quadratic)

**Mathematics** (computer-assisted, certificates and checkers included: [ai-math-results](https://github.com/LeeMarshall1113/ai-math-results))
- **Agaev–Chebotarev polygon conjecture, n = 4:** Λ₄ = S₄, an independent proof with exact certificates (D. Z. Liu gave the first). *Reviewed by a domain expert.* [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/polygon-n4)
- **Hadwiger covering in ℝ³:** every convex body is covered by 13 smaller homothetic copies; exact LP certificate, reduction in Lean 4. Since superseded by Aiger–Har-Peled–Zuzic's sharp bound 8 (arXiv:2611.32334). [repo](https://github.com/LeeMarshall1113/hadwiger-h3)
- **PG(3,9):** no set of type (2,5) with respect to lines. [repo](https://github.com/LeeMarshall1113/pg39-type25)
- **PG(3,7):** no projective (75,4,12,5) set, i.e. no two-weight [75,4,63] code over GF(7) with weights 63 and 70. The case proofs were checked by a formally verified checker. [repo](https://github.com/LeeMarshall1113/pg37-two-weight)
- **Hadwiger equality case in ℝ³:** a working note on bodies with seven antipodal points. [repo](https://github.com/LeeMarshall1113/hadwiger-equality-r3)

**Machine learning research**
- [weight-space-lab](https://github.com/LeeMarshall1113/weight-space-lab): LLMs writing, reading and editing neural-network weights, with machine-checked proofs.
- [jetspace-scaffold-rsi](https://github.com/LeeMarshall1113/jetspace-scaffold-rsi): does a self-improving agent scaffold create capability or only recover engineering slack? Tested on ARC-AGI-3.

**Competitions**
- ARC Prize 2026 (ARC-AGI-3, Kaggle): bronze medal
- PRC Data Challenge 2026 (taxi-out time, 10 European airports): 6th in the final ranking, 2nd of 237 on the public leaderboard · [code](https://github.com/LeeMarshall1113/prc2026-taxiout-jolly-lobster)
- Hackathon winner: [Sora2Detector](https://github.com/LeeMarshall1113/Sora2Detector), AI-generated video detection

**Earlier:** [METIL_Open](https://github.com/LeeMarshall1113/METIL_Open), open-source RAG for AI ground truth, built in the METIL QuickStart winternship; [ARGUS](https://github.com/LeeMarshall1113/ARGUS), AI-media forensics with calibrated error rates.
