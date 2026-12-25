### Lee Marshall

I run AI agents as a research team: many long-running agents on one machine, each result checked by
independent verifiers, formal proofs where possible, negative results kept.

All my Zenodo records in one place: [zenodo.org/communities/lee-marshall-math](https://zenodo.org/communities/lee-marshall-math) · ORCID [0009-0002-3071-6328](https://orcid.org/0009-0002-3071-6328)

**Selected results**
- **Selection networks:** the fewest comparators in a network that picks out the three largest of n inputs is exactly 2n - 6 + ceil(log2(n-2)) for every n >= 4, settling a question of Yao (Tomar had proved it for n <= 18). Written proof, no computer search needed; checked by AI referees only; not yet human-refereed. [DOI](https://doi.org/10.5281/zenodo.25642118) · [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/yao-selection-networks)
- **Face numbers of 6-polytopes:** every convex 6-polytope has f2 - f1 >= 14, so its f-vector is unimodal (known up to dimension 5, false from dimension 8); a second argument gives f1 < f2 in every dimension from 6 and settles Björner's outer-quarters conjecture up to dimension 9. Checked by AI referees only; not yet human-refereed. [DOI](https://doi.org/10.5281/zenodo.25638065)
- **All odd regular polygons:** a conditional argument that a double lattice is the densest packing of every regular polygon with an odd number of sides n >= 7, building on the 7-, 9-, 11- and 13-gon bounds. Several hypotheses are still open; computer-assisted; AI-reviewed only, not peer reviewed. [DOI](https://doi.org/10.5281/zenodo.25554414)
- **Regular heptagon packing:** density bound at the Kuperberg double-lattice value (claimed, not yet formally verified). The proof is not peer reviewed, and no human referee has checked the geometric lemmas. [repo](https://github.com/LeeMarshall1113/heptagon-packing) · [DOI](https://doi.org/10.5281/zenodo.24451167)
  - A [third party](https://github.com/bochencs/pc854-regular-heptagon-packing-proof) reports that an independent clean-room re-sweep closed all 99 of 99 roots with none stuck.
- **Packing regular polygons:** for 9, 11 and 13 sides, with each copy free to rotate, the proposed upper bounds on packing density match a double lattice (two repeating arrangements fitted together). Computer-assisted; checked by AI referees only; not yet human-refereed. [DOI](https://doi.org/10.5281/zenodo.25474380)
- **Invariant subspace problem on L^p:** one operator that has no non-trivial closed invariant subspace on every L^p[0,1], 1 < p < ∞, and on every separable rearrangement-invariant space (including L^1, Lorentz and Orlicz spaces), with a version on [0,∞). It adapts the ℓ² construction of Claude (Anthropic, 2 Dec 2026). AI-assisted; independent hostile referee reads; not yet peer reviewed. [repo](https://github.com/LeeMarshall1113/isp-lp-reflexive) · [DOI](https://doi.org/10.5281/zenodo.24990977)
  - Companion notes: [transfer](https://github.com/LeeMarshall1113/isp-l2-transfer) (every separable space with a complemented ℓ² carries a transitive operator) · [DOI](https://doi.org/10.5281/zenodo.24990975) · [noncommutative L^p](https://github.com/LeeMarshall1113/isp-noncommutative-lp) (the hyperfinite II_∞ factor and Schatten-valued L^p)
- **Packing Reuleaux triangles:** a repeating pattern of these rounded triangles in three orientations covers about 92.96% of the plane, above a certified bound of 92.83% for every double lattice. Computer-assisted; not yet peer reviewed. [DOI](https://doi.org/10.5281/zenodo.25474566)
  - Atkinson, Jiao and Torquato (Phys. Rev. E 86 (2012) 031302, [arXiv:1405.0245](https://arxiv.org/abs/1405.0245)) studied curved triangles, including the Reuleaux triangle at k = 1/√3. Their main text reports dense packings for nearby members of that family (k measures the curvature of the sides) but gives no density for the Reuleaux triangle itself. We have not consulted their Supplemental Material.
- **Collatz m-cycles:** every nontrivial Collatz cycle has at least 112 local minima; Lean 4, kernel-checked. *Reviewed by a domain expert.* [repo](https://github.com/LeeMarshall1113/collatz-m-cycles) · [DOI](https://doi.org/10.5281/zenodo.23748153). Q. Gu reports an improved bound in the preprint [“Nontrivial Collatz cycles have at least 170 local minima”](https://doi.org/10.5281/zenodo.25225225) (15 Dec 2026; not checked by us).

#### More results

**New (December 2026)**
- **Three-element selection networks (superseded by the exact formula above):** selecting the three largest of n keys requires at least 2n-6+floor(log2 n) comparisons for n >= 5, within one comparison of Yao's upper bound, with equality at n = 2^j, 2^j+1, 2^j+2 for j >= 3. Computer-assisted checks included; not yet peer reviewed. [DOI](https://doi.org/10.5281/zenodo.25500096) and [results](https://github.com/LeeMarshall1113/ai-math-results#new-december-2026-a-last-merger-bound-for-three-element-selection-networks)
- **Affine orbit collapse:** a negative answer to a question of Frick (2017) and Blagojević–Frick–Sadovek (2026): for every r divisible by 6, 10 or 14 there is an affine map from a join of cycles that collapses no Z/r-orbit. Exact verification scripts included. [repo](https://github.com/LeeMarshall1113/affine-orbit-collapse)
- **Graphs with no triangles or 4-cycles:** raises the lower-bound constant for ex(n, {C3, C4}) from 1.0000452 to 1.0000968 (Erdős problem #573), building on Howe, Huffman, Kohlmeyer and Kruer; full girth check included. [repo](https://github.com/LeeMarshall1113/c3c4-free-bound) · [DOI](https://doi.org/10.5281/zenodo.24990979)
- **Borel graphs and Hedetniemi's conjecture:** for every finite n ≥ 3, Borel graphs whose Borel chromatic numbers are (ℵ₀, n+1, n) for G, H and G × H, extending J. He's n = 3 example (arXiv:2612.03444); impossible for ordinary chromatic numbers by Hajnal's theorem. [repo](https://github.com/LeeMarshall1113/borel-hedetniemi)
- **Zero density for quadratic twists** of a fixed dihedral form over a real quadratic field: a short note. [repo](https://github.com/LeeMarshall1113/zero-density-quadratic-twists)

**Number theory**
- **Zero density for unramified Hecke characters over number fields:** a companion to an unpublished paper. The scripts check the exponent arithmetic only. The analytic proofs are in the paper. [repo](https://github.com/LeeMarshall1113/hecke-zero-density-number-fields)
- **GRH for Hecke L-functions of real quadratic fields:** extends Alpöge's method, giving a conditional reduction written out on paper. Not yet checked in Lean or by a human referee. Subsumed by later work (AxiomMath, Lean for all totally real fields, and B. Liu, arXiv:2612.00545). [repo](https://github.com/LeeMarshall1113/grh-hecke-real-quadratic) · [DOI](https://doi.org/10.5281/zenodo.25133044)

**Mathematics** (computer-assisted, certificates and checkers included: [ai-math-results](https://github.com/LeeMarshall1113/ai-math-results))
- **Agaev–Chebotarev polygon conjecture, n = 4:** Λ₄ = S₄, an independent proof with exact certificates (D. Z. Liu gave the first). *Reviewed by a domain expert.* [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/polygon-n4) · [DOI](https://doi.org/10.5281/zenodo.23748158)
- **Hadwiger covering in ℝ³:** every convex body is covered by 13 smaller homothetic copies; exact LP certificate, reduction in Lean 4. Since superseded by Aiger–Har-Peled–Zuzic's sharp bound 8 (arXiv:2611.32334). [repo](https://github.com/LeeMarshall1113/hadwiger-h3) · [DOI](https://doi.org/10.5281/zenodo.24451161)
- **PG(3,9):** no set of type (2,5) with respect to lines. [repo](https://github.com/LeeMarshall1113/pg39-type25) · [DOI](https://doi.org/10.5281/zenodo.24451165) · [certificates DOI](https://doi.org/10.5281/zenodo.24259948)
- **PG(3,7):** no projective (75,4,12,5) set, i.e. no two-weight [75,4,63] code over GF(7) with weights 63 and 70. The case proofs were checked by a formally verified checker. [repo](https://github.com/LeeMarshall1113/pg37-two-weight) · [DOI](https://doi.org/10.5281/zenodo.24990986)
- **Hadwiger equality case in ℝ³:** a working note on bodies with seven antipodal points. [repo](https://github.com/LeeMarshall1113/hadwiger-equality-r3) · [DOI](https://doi.org/10.5281/zenodo.25028835)
- **Karp’s evasiveness conjecture, n = 10 (partial):** Eight of the nine Angel–Borja types are excluded. Type 5 remains open, and only the authors have replayed the checks. [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/karp10-partial)
- **Lonely runner, 6 and 7 speeds:** Classifies all speed sets that attain the bound. Two independent implementations agree. [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/lonely-runner-tight-6-7)
- **Erdős problem #580 (vertex form):** Verified for n ≤ 21, with new cases n = 20 and 21. [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/erdos-580)
- **X-ray numbers in ℝ³:** Six incompatible points force a prism. Conjecture C holds for 3-polytopes with at most 8 vertices. [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/xray3-convex) · [DOI](https://doi.org/10.5281/zenodo.24890822)
- **Tori with convex quadrilateral faces:** No such torus has exactly 10 faces. Two independent encoders agree. [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/torus-quad10) · [DOI](https://doi.org/10.5281/zenodo.23842783)
- **Geometric thickness of K₁₄:** The thickness is 4, completing the known values for Kₙ through n = 16. [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/thickness-k14) · [DOI](https://doi.org/10.5281/zenodo.23842785)
- **Ulam’s packing conjecture near the ball:** Holds for origin-symmetric convex bodies within Banach–Mazur distance 1 + 6·10⁻⁸ of the ball. [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/ulam-explicit-radius)
- **Lonely runner, 8, 9 and 10 runners:** Formally checked certificates for cases already proved in the literature (not new theorems). [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/lonely-runner-8-10)
- **Turán density of K₄⁻:** The bound π(K₄⁻) < 0.28674302 was superseded by Lidický–Volec’s 0.2865. Kept as an exact rational certificate. [result](https://github.com/LeeMarshall1113/ai-math-results/tree/main/results/turan-k4minus)

**Machine learning research**
- [weight-space-lab](https://github.com/LeeMarshall1113/weight-space-lab): LLMs writing, reading and editing neural-network weights, with machine-checked proofs. [DOI](https://doi.org/10.5281/zenodo.24461265)
- [jetspace-scaffold-rsi](https://github.com/LeeMarshall1113/jetspace-scaffold-rsi): does a self-improving agent scaffold create capability or only recover engineering slack? Tested on ARC-AGI-3.
- [gated-reuse-injection](https://github.com/LeeMarshall1113/gated-reuse-injection): adding a digit operation to small character language models using gates that contribute exactly zero on other inputs.
- [weight-space-demos](https://github.com/LeeMarshall1113/weight-space-demos): four interactive demos of editing neural-network weights directly. [live site](https://leemarshall1113.github.io/weight-space-demos/)
- [jetspace-imitation-learning](https://github.com/LeeMarshall1113/jetspace-imitation-learning): imitation learning and reinforcement learning on a frozen JEPA latent world model.

**Competitions**
- ARC Prize 2026 (ARC-AGI-3, Kaggle): bronze medal
- PRC Data Challenge 2026 (taxi-out time, 10 European airports): 6th in the final ranking, 2nd of 237 on the public leaderboard · [code](https://github.com/LeeMarshall1113/prc2026-taxiout-jolly-lobster)
- Hackathon winner: [Sora2Detector](https://github.com/LeeMarshall1113/Sora2Detector), AI-generated video detection

**Earlier:** [METIL_Open](https://github.com/LeeMarshall1113/METIL_Open), open-source RAG for AI ground truth, built in the METIL QuickStart winternship; [ARGUS](https://github.com/LeeMarshall1113/ARGUS), AI-media forensics with calibrated error rates.
