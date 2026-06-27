# Stockfish as a geodesic-finder: architecture, hardware, and cross-domain transfer

Stockfish is the strongest chess engine because it marries a **sub-microsecond NNUE evaluator** to an **aggressively pruned alpha-beta search** that achieves an effective branching factor of ~1.5–2 against a raw ~35. Its current CCRL 40/15 rating is **~3653**, TCEC Season 28 Superfinal won 57.5–42.5 vs. Lc0 (its 18th title, 11th consecutive). The deeper lesson for non-chess domains is narrower than enthusiasts claim: **minimax alpha-beta transfers only to genuinely adversarial, discrete, fully-observable two-player settings**, of which almost none exist outside games. But NNUE’s specific paradigm — **small, SIMD-quantized, incrementally-updatable CPU-local nets running millions of evaluations per second** — is an underexploited deployment pattern in an ML landscape dominated by batch-GPU inference, and it plausibly fits SAT branching heuristics, query optimizers, retrosynthesis, combinatorial puzzles, MPC value functions, and Active Directory attack-graph defense. Part 5 is the payload; Parts 1–4 are the ground.

-----

# PART 1 — How Stockfish works

## Search stack

- **Iterative-deepening fail-soft alpha-beta with Principal Variation Search.** Root uses aspiration windows (~±10 cp, exponential widening on fail). PV nodes full window; non-PV zero-window scouts, re-searched only on fail-high.
- **Quiescence at leaves** extends captures, queen promotions, and a few checks before calling NNUE — prevents the horizon effect from contaminating static eval.
- **Move ordering** (the lever that makes alpha-beta work): TT move → MVV-LVA + SEE for captures → killer moves (2/ply) → counter-move heuristic → butterfly + continuation history (conditioned on previous 1/2/4/6 plies) → capture history → pawn-structure correction history (added SF18).
- **Transposition table** keyed on Zobrist hash, storing (depth, score, bound type, best move, generation). Default 16 MB, scales to 32 TB.

## Pruning — the heavy lifters

- **Late Move Reductions (LMR)** are the single highest-Elo technique.  Precomputed logarithmic table `reductions[i] = int(21.46 * ln(i))`, with a scaled reduction formula: `r = reductionScale + 1182 − delta·608/rootDelta + (non-improving term)·reductionScale·238/512`.  Reduce less in PV / on killer / giving check / improving / when TT move is a capture; reduce more in expected cut-nodes and on quiet moves with bad history.  SPSA-tuned continuously.
- **Null-move pruning.** Give opponent a free move at reduced depth (R ≈ 4 + depth/3 + min(3, (eval−β)/200)). Disabled in zugzwang-risk positions (king+pawns only), in check, near leaves. Verification search on mate returns.
- **Singular extensions** at TT-move depth ≥ 6 — if the TT move exceeds β in a reduced excluded-move search, extend +1 ply (sometimes +2: “double extension”). Multi-cut prunes conversely.
- **ProbCut** (shallow-search-above-β pruning), **razoring** (direct-to-quiescence), **futility / reverse-futility** at shallow depths, **Internal Iterative Reductions** (replaces classical IID on PV nodes missing TT entry).

## NNUE architecture (current, from `src/nnue/nnue_architecture.h`)

- **Feature set**: HalfKAv2_hm (horizontally mirrored; king mapped to e–h files to halve weight storage) **augmented with FullThreats** in SFNNv10 (SF18, Jan 2026): piece-square pairs where the second square is in the first piece’s attack set  — an explicit threat-geometry inductive bias. ~30 of ~22,528 features active per position (~0.1% sparsity). 
- **Dual network architecture**:
  - **Big net**: L1 = 1024 → 31 → 32 → 1 per perspective,  ~60–70 MB quantized (`nn-c288c895ea92.nnue`). Used for quiet/balanced positions.
  - **Small net**: L1 = 128 → 15 → 32 → 1,  ~2–3 MB. Used when `|simple_eval| > ~1750 cp` — materially decided positions where speed beats subtlety. Dynamic fallback to big net if the small-net score drifts back toward equality.
  - **8 PSQT buckets × 8 layer stacks**  per net, piece-count conditioned — effectively 8 specialized sub-networks.
- **Quantization**: accumulator int16 (prevents overflow summing ~30 int16 weight columns), L1 weights int8 with int32 accumulation via VNNI `vpdpbusd` (64 MACs per AVX-512 instruction). ClippedReLU bounds activations to [0,127]. Float32 would cut throughput 4–8× and inflate memory bandwidth.
- **The “UE” — efficient updates**. Each side maintains an accumulator = bias + Σ weight_col[active_features]. A quiet move removes 2–4 features and adds 2–4; update cost is ~4 vector loads + 4 vector adds into a 2048-int16 buffer, vs. full refresh of ~30 columns. **Disabling incremental updates halves NPS and costs ~67 Elo at LTC**. King moves invalidate everything (HalfK… is king-indexed) and trigger a refresh; **Finny Tables** (SF17, 2024) cache accumulators across recent king positions to amortize this.
- **Evolution of L1 width**: 256 (SFNNv1, SF12) → 512 → 1024 → 1536 (SFNNv6) → 2560 (SFNNv8 with SF16.1, HCE removed) → 3072 (SFNNv9, SF17) → **back down to 1024 with richer threat features** (SFNNv10, SF18). Total parameter count grew; the return to L1=1024 shows that *better features beat wider layers*.

## Hybrid → pure NNUE timeline

- SF12 (Sept 2020): NNUE introduced as hybrid evaluator. 
- SF14–15: HCE gradually deprecated.
- **SF16.1 (Feb 2024): HCE fully removed**. Engine is now 100% NNUE. 
- SF17 (Sept 2024): Finny Tables, +46 Elo.
- **SF18 (Jan 31, 2026)**:  Threat Inputs, Shared Memory, Correction History,  +46 Elo vs SF17. 

## Correction History (SF18) — subtle

Per-feature (pawn structure, non-pawn material, minor-piece placement, continuation) running correction table that adjusts eval based on search–eval disagreement at higher depths. This is **TD-learning embedded inside search**: depth returns implicit ground truth, which is fed back into the static evaluator.

## Search + eval integration

- **Effective branching factor ~1.5–2** after full pruning stack (vs. raw ~35). Enables depth-40+ in seconds.
- **NPS ranges** (big net): ~1–2 Mnps per thread (AVX2), ~30–100 Mnps on modern multi-core, **>500 Mnps on TCEC hardware**. 
- **Typical depths**: ~22–28 at STC (10s + 0.1s, 1 thread); ~32–40 at LTC (60s + 0.6s, 8 threads); 45+ in TCEC. Reported UCI depth is iterative-deepening counter;  actual branch depths range from ~8 (heavily reduced) to 40+ (singular extensions).
- **Marginal Elo per depth** decays slowly: even depth-30→31 still yields ~5–15 Elo.

## Fishtest — the real competitive moat

- **GSPRT over pentanomial outcomes** (WW, WD, WL/DD, LD, LL),  reducing variance ~25–50% vs. trinomial by accounting for paired-game correlation.
- **Bounds in normalized Elo**:  STC [0, 2], LTC [0.5, 2.5], simplifications [−1.75, 0.25]. LLR thresholds ±2.94.
- Patches must pass **both STC and LTC SPRT** before merge. 
- **Scale**: >20,000 CPU-years, >9.9 billion games.  SF15 cycle tested ~13,000 patches, kept ~200. LTC draw rates are now ~90%,  forcing ever-tighter bounds — the field is near a variance-limited saturation.

-----

# PART 2 — Why it’s the strongest

## Current rankings

|Source                 |Stockfish                          |Nearest competitor     |
|-----------------------|-----------------------------------|-----------------------|
|CCRL 40/15 (April 2026)|**3653**                           |Torch v3 ~3636         |
|CEGT 40/4              |**~3663–3669**                     |Torch 4 ~3680 (testing)|
|TCEC S28 Superfinal    |**57.5–42.5 vs. Lc0** (36W–21L–43D)|—                      |

Stockfish has won 18 of 28 TCEC Superfinals and every Superfinal since S18 (2020).  S15 and S17 (2019–2020) were the only modern losses, both to Lc0, before NNUE matured.

## Stockfish vs. Lc0 — architectural contrast

|Dimension    |Stockfish                                                    |Lc0                                                  |
|-------------|-------------------------------------------------------------|-----------------------------------------------------|
|Search       |α-β PVS + LMR/NMP/SE/ProbCut                                 |MCTS with PUCT                                       |
|Evaluator    |NNUE: sparse, shallow, int8/int16, ~1024×2 L1                |Transformer (BT4, ~191M params), fp16/bf16 GPU       |
|Output       |scalar eval + PSQT                                           |policy (1858-d), value, moves-left                   |
|Hardware     |CPU SIMD (AVX2/AVX-512/VNNI/NEON)                            |GPU (CUDA/ROCm/TensorRT)                             |
|NPS          |30–100M (multithread), up to 500M (TCEC)                     |10k–100k nps per GPU (3–4 OoM lower)                 |
|Per-eval cost|sub-µs                                                       |tens-of-µs to ms, amortized via batching             |
|Strengths    |Sharp tactics, deep calculation, zugzwang, fortress detection|Long-range planning, subtle strategic sacs, novelties|

Lc0’s Feb-2024 transformer (BT4 with “smolgen” attention  for non-local receptive fields) closed much of the positional-eval gap, but Stockfish still dominates at faster TCs where raw NPS compounds.

## Why alpha-beta + NNUE wins *in chess specifically*

Chess sits in an unusually kind corner of the complexity landscape:

- **Low branching factor (~35)** and moderate game length (~80 plies) — deep narrow search is cheap. Compare Go (~250).
- **Sharp tactical refutations**: most positions have few “correct” moves with clear consequences a few plies out. Good move ordering → cutoffs near the root → effective branching ~2.
- **Strong transpositional structure** → high TT hit rate.
- **Locally decomposable evaluation**: pieces interact over bounded regions, so a small net with local features captures ~95% of what a 200 MB transformer captures *for eval* (not for policy).
- **Depth compounds exponentially**: 2× NPS → ~1 extra ply → 30–100 Elo. Achieving 30+ Elo from a 5× eval-quality improvement requires a revolution.

## Why Stockfish is uniquely hard to replicate

It’s not “well-tuned.” Three specific insights compound:

1. **The NNUE incremental-update trick** (Yu Nasu 2018 for Shogi, Noda port 2019, SF12 2020): decouple eval cost from piece count by maintaining per-position accumulators diffed on make/unmake. This is why L1 can be 1024–3072 wide without collapsing NPS.
1. **Fishtest’s SPRT cadence**: dozens of statistically-validated patches per week, cumulative over 6 years. No single-author engine can match this; even well-funded alternatives accumulate bugs faster than they gain Elo.
1. **Learned-conditional eval architecture** (dual-net, PSQT buckets, layer stacks, correction history, threat features). Each addition routes evaluation through domain-specific sub-networks — this is *hand-encoded inductive bias* doing work that pure-neural approaches would try to learn blindly with orders of magnitude more parameters.

AlphaZero’s 2017 claim to superiority rested on a 1-minute-fixed, 1 GB hash, no-book test against SF8 (classical HCE). Under modern testing conditions, even Lc0 — with transformer upgrades and orders of magnitude more self-play than AlphaZero — has not beaten Stockfish in a Superfinal since 2020. Ironically, Stockfish now trains its networks on  Lc0-evaluated self-play data — it *inherits* AlphaZero-style eval accuracy while running α-β.

-----

# PART 3 — Hardware spectrum

## NPS by hardware class (SF17/18, NNUE big net)

|Class                                            |Representative     |1-thread NPS |All-cores NPS           |
|-------------------------------------------------|-------------------|-------------|------------------------|
|Ultra-low ARM                                    |Pi 3 (A53, 1.2 GHz)|150–250k     |~500k                   |
|**Raspberry Pi 4** (A72, armv8)                  |PicoChess default  |**550–600k** |~1.8M (4t)              |
|**Raspberry Pi 5** (A76 + dotprod)               |                   |**1.0–1.3M** |~4M (4t)                |
|Flagship mobile (SD 8 Gen 3 / A17 Pro)           |DroidFish/iOS      |1.5–2.5M     |6–10M (thermal-limited) |
|Intel N100 mini-PC                               |                   |1.0–1.3M     |3.5–4.5M                |
|**Mid laptop** (i5/i7 11–13th gen, Ryzen 5/7)    |AVX2               |**1.5–3M**   |6–15M                   |
|**Apple M1 / M2 / M3** (PGO build!)              |NEON + dotprod     |1.6–2.3M     |**12–17M**              |
|Apple M-Max (10–16 cores)                        |                   |2.0–2.5M     |14–20M+                 |
|**High desktop** (i9-13900K, Ryzen 7950X)        |AVX-512 on Zen4    |2.5–4M       |**40–80M**              |
|Threadripper 3990X (64c)                         |                   |—            |140–220M                |
|Dual-EPYC / Xeon Platinum                        |TCEC-class         |—            |250–400M+               |
|**TCEC S28 cluster** (2× EPYC 9754 Bergamo, 512t)|                   |—            |**~300–400M real-world**|

## Thread scaling (Lazy SMP)

From fastgm empirical data, per-doubling Elo gain:

|Doubling|Elo gain|
|--------|--------|
|1→2     |+91     |
|2→4     |+81     |
|4→8     |+66     |
|8→16    |+49     |
|16→32   |+46     |
|32→64   |+47     |
|64→128  |**+14** |

Lazy SMP diverges root-independent threads sharing only the TT. At 16 threads ~133% of serial nodes needed for parity; at 64 threads ~200%.  **Above ~64 physical cores, Elo returns collapse** — Amdahl + TT contention. Massive parallelism still helps at deep TCEC time controls because even +14 Elo is competitive, but the marginal return on a 176-core vs. 32-core machine is small.

## Hash, Syzygy, GPU

- **Hash sizing**: 64 MB/thread for blitz; 512 MB–2 GB/thread for classical analysis; keep `hashfull` < 30%.  Above ~4× oversize, only a few Elo.
- **Syzygy**: 3–5 piece = ~1 GB (trivial); 6-piece = ~150 GB (SSD required for probing);  **7-piece = ~16.7 TB  (NVMe or RAM-mapped)**. Elo gain: +10.6 ± 2.3 at 6-men vs. none at 60s+0.6s; smaller (~1–2 Elo) in normal play with harder opening books. TCEC dedicates 14 TB NVMe + 30 TB HDD RAID1.
- **Why GPU doesn’t help Stockfish**: NNUE net fits in L2/L3; α-β is latency-bound per node, not throughput-bound. PCIe round-trip (~3 µs) exceeds CPU eval (~1 µs). CUDA NNUE experiments produce marginal or negative gains. LCZero’s large transformer + MCTS batching is the opposite regime.

-----

# PART 4 — Your homelab

## Per-device expectations

|Device                                                            |Build                                       |1t / all-t NPS   |Depth in 60s|Best role                                   |
|------------------------------------------------------------------|--------------------------------------------|-----------------|------------|--------------------------------------------|
|**ASUS TUF** (Ryzen 7 7735HS / i7-13700H, 14t, RTX 4060/70 mobile)|`x86-64-avx2` / `vnni256`                   |2.5M / **15–25M**|38–42       |Heavy SF CPU + Lc0 on RTX (dual-perspective)|
|**ThinkPad** (T14 Ryzen 7 7840U / P16 i7-13700H, 8c/16t)          |`x86-64-avx2`                               |2.0M / 10–18M    |36–40       |Daily driver, correspondence                |
|**Pi 4**                                                          |`armv8`                                     |550k / 1.8M      |28–30       |PicoChess board, always-on                  |
|**Pi 5**                                                          |`armv8-dotprod`                             |1.2M / 4M        |32–34       |Better always-on; still limited             |
|**Mac M1/M2/M3** (8–10c)                                          |**`make profile-build ARCH=apple-silicon`** |2.0M / **12–17M**|38–42       |Best NPS/watt, 24/7 analysis                |

**Critical Apple gotcha**: `brew install stockfish` delivers ~4.4M NPS on M1; PGO build from source delivers ~9.1M on same silicon.  Always build from source.

## Distributed across boxes — don’t bother

Stockfish has no native distributed search. The Cluster Stockfish fork (lazy cluster over MPI) performs *worse per core* than the strongest single box unless you have ≥10 GbE and identical CPUs. MattPlaysChess’s 4-Pi MPI cluster got 2 Mnps total — slower than a single laptop at 9 Mnps. **Run the strongest single box for your primary line; use other boxes for independent second-opinion analysis.**

## Dual-perspective on the TUF — yes, worthwhile

SF on 10–12 CPU threads + Lc0 on the RTX GPU (CUDA backend, BT4-class net at ~8–15k nps on mobile RTX 4060/70) gives a real second opinion. Useful in strategic/closed positions, opening prep, positions where SF bounces between ideas. Not useful for forced tactics — SF dominates. **Tooling: Nibbler (side-by-side two-engine UI), ChessBase multi-engine mode.**

## Fishtest contribution

|Device          |Viability                                                                                        |
|----------------|-------------------------------------------------------------------------------------------------|
|**TUF laptop**  |✔ Excellent (10–14 P-cores). **Pin to P-cores only** on hybrid Intel — required by Fishtest wiki |
|**ThinkPad**    |✔ Good (6–12 threads when idle, plugged in)                                                      |
|**Mac M-series**|✔ Very good (NPS/watt leader). **P-cores only** (wiki explicit for Apple Silicon)                |
|**Pi 5**        |⚠ OK (STC only, no SMP due to 4-core minimum).  Low value per watt-hour                          |
|**Pi 4**        |✘ Marginal — right at 0.54 Mnps/thread cutoff                                                    |

Sign up at `https://tests.stockfishchess.org/signup`. Clone `official-stockfish/fishtest`, run `python3 worker/worker.py <user> <pass> --concurrency <N>`. Systemd/launchd for always-on.

## Role assignment

- **Heavy deep-dive** (depth 45+): TUF plugged in, 14 threads, 8–16 GB hash, Syzygy 3-5 on SSD.
- **Dual-perspective**: TUF with SF on 10 CPU threads + Lc0 on RTX, via Nibbler.
- **Daily correspondence/prep**: ThinkPad or Mac, 8–10 threads, 4 GB hash.
- **24/7 home analysis server**: Mac M-series (preferred) or Pi 5, exposed over SSH via UCI.
- **Dedicated board**: Pi 4 or Pi 5 with PicoChess.
- **Syzygy 6-piece host**: any device with 150 GB free NVMe, exposed via SMB/NFS so all engines can probe.

-----

# PART 5 — Reframing Stockfish as a general geodesic-finder

## 5A — What Stockfish actually is, abstractly

Strip away chess-specific vocabulary. Stockfish is a **paired symbolic-neural decision engine** with these ingredients:

- A **finite discrete state space** *S* with well-defined transition operators *T: S × A → S*.
- A **legal-move generator** — a partial function from *S* to the subset of actions applicable.
- A **terminal predicate** and **terminal utility** — wins, draws, losses map to scalars.
- A **leaf evaluator** φ: S → ℝ trained on millions of empirical trajectories — a compressed prior over non-terminal utility.
- A **minimax tree search** over alternating agents, with the adversary assumed optimal.
- **Alpha-beta pruning** — provably-correct elimination of subtrees dominated by already-known bounds.
- **Transposition table** — memoization over the state DAG (dynamic programming on revisited subproblems).
- **Iterative deepening with aspiration windows** — anytime-any-depth search with provably tight re-search bounds.

The **isomorphism checklist** for transferring this stack to another domain:

1. Discrete or cleanly discretizable state space.
1. Well-defined, enumerable transition operators.
1. Position evaluability — a scalar utility that can be learned or computed locally.
1. Sequential decision-making where **lookahead value compounds** (each extra step of planning yields meaningful marginal accuracy).
1. Adversarial dynamics, **or** optimization under uncertainty reducible to adversarial (robust/worst-case).
1. **Strong transpositional structure** (multiple paths reach the same state) — needed for TT to earn its cache.
1. **Latency regime** that values microsecond evals over GPU throughput.

Domains that satisfy (1–4) are common. (5) is rare. (6) is rarer still. (7) is the **under-exploited** one.

## 5B — Domain-by-domain assessment

### Logistics / operations research — **bad fit for full stack, partial for NNUE paradigm**

- SOTA: HGS-CVRP, LKH-3, MILP (Gurobi/CPLEX), CP-SAT, GNN+RL (POMO, LEHD, L2Seg 2025).
- Break: **not adversarial**. No opponent. Solutions are permutations/assignments without natural DAG state. Evaluation *is* the objective — no role for a learned leaf evaluator.
- Where NNUE alone could plug in: **learned ruin-and-recreate cost models inside large-neighborhood search** — a CPU-local SIMD net predicting “cost-to-repair” after a local move could replace slower GPU-bound neural LNS policies. Unpublished as far as I can find.

### Financial

- **American options / optimal stopping**: Longstaff-Schwartz LSM is the industry benchmark; deep optimal stopping (Becker-Cheridito-Jentzen 2019) uses GPU nets. **NNUE as LSM continuation-value regressor** is the genuine niche — small Markov state, latency-sensitive live pricing, incrementally-updatable as market data arrives. Real research gap.
- **Market making / HFT**: microsecond latency, features change incrementally with each order-book update. NNUE paradigm perfect. Alpha-beta irrelevant (stochastic, not adversarial in the strategic sense).
- **Portfolio rebalancing with transaction costs**: sequential DP / deep RL dominate. Partial fit for NNUE value function.
- **Robust optimization** *is* minimax-against-nature and is well-established — but solved via LP duality, not tree search.

### Cybersecurity

- **Active Directory attack-graph defense** (BloodHound + edge-blocking): genuinely adversarial, discrete, finite, DAG-structured, transpositional. **The cleanest Stockfish-stack fit outside games**. Current work uses RL (Guo et al. 2021) or pure graph algorithms; alpha-beta + small NNUE scoring “attacker progress” appears unexplored.
- **General pentesting (CybORG, CyberBattleSim)**: partial observability + simultaneous moves break minimax. CFR/RL territory.
- **AIxCC / vulnerability discovery**: no meaningful “state space of positions.” LLM agents + fuzzing won DEF CON 33 (Team Atlanta, 86% detection / 68% patch across 54M LoC). **Categorically wrong.**

### Biology / chemistry

- **Retrosynthesis** (AiZynthFinder 4.0, Segler-Preuss-Waller 2018): discrete tree, strong transpositions (intermediates reachable multiple ways), latency-pressured, templates give natural move generator. AiZynthFinder uses MCTS + Keras/ONNX policy nets. **Replace the policy net with NNUE-style quantized incremental net** — plausibly 10× latency improvement. Alpha-beta itself doesn’t apply (non-adversarial).
- **Protein design** (RFdiffusion, Baker 2023-2025): continuous, generative, non-local. **Categorically wrong.**
- **Metabolic pathway / FBA**: MILP-dominated, non-adversarial. **Bad fit.**

### Compiler / software

- **Query optimization**: System R’s DP *is* a transposition table. Bao’s tree CNNs are high-latency. **HalfKP-analog sparse-feature SIMD net replacing polynomial cardinality estimators — genuine unexplored research direction.** Sub-millisecond budget is exactly NNUE’s niche.
- **SAT / CDCL branching**: VSIDS is already a hand-crafted *incremental* scoring heuristic. NeuroSAT and friends are GPU-bound. **NNUE-style learned branching predictor fits the microsecond-per-branch loop perfectly**. Clean unexplored fit.
- **Phase ordering / superoptimization / HP tuning**: evaluation is expensive (run the benchmark), destroying the millions-of-evals-per-second advantage. **Bad fit.**

### Robotics / control

- **MAPF / Conflict-Based Search**: NNUE as learned CBS heuristic replacing admissible DG/WDG heuristics — partial fit.
- **MPC with learned dynamics** (Real-time Neural-MPC 2023, KNODE-MPC): already operates in NNUE’s regime — small net, CPU/embedded, 50–1000 Hz loop. **Strong partial fit, already happening but not branded NNUE.**
- **Motion planning (RRT/PRM) / TAMP**: continuous / hybrid symbolic-geometric; LLM-augmented increasingly. **Bad fit.**

### Games beyond chess

- **Shogi, Xiangqi, chess variants**: by construction. NNUE was born in Shogi (Nasu 2018). Fairy-Stockfish, Pikafish. **Strong fit.**
- **Go**: MCTS + deep nets dominate. Branching ~250, non-local evaluation, stone placement changes global territory non-locally. Alpha-beta fails. **Bad fit for search; NNUE-style local eval insufficient.**
- **Poker**: imperfect information breaks minimax foundationally. Mixed strategies required → CFR territory. **Categorically wrong.**
- **StarCraft / Dota / Diplomacy**: real-time, partial observation, natural-language communication. Deep RL + language models. **Categorically wrong.**
- **Arimaa / Havannah / Hex**: branching too high; MCTS wins.

### Medicine

- **Differential diagnosis**: partial observability is fundamental — DDx is Bayesian posterior inference, not tree search. Alpha-beta bad fit.
- **NNUE-style scoring function replacing Bayesian networks for real-time clinical decision support**: small CPU-local sparse-feature incremental net, each lab result = feature flip. Hospital IT can’t run GPU inference. **Partial fit, engineering value.**
- **Treatment sequencing**: POMDP + RL. Value functions could be NNUE-shaped.

### Legal / strategic

- Argument generation: LLMs have erased older CBR systems. State space is natural language. **Categorically wrong.**
- CICERO (Diplomacy): piKL planner + LLM; imperfect-information action spaces, not alpha-beta.

### Scientific discovery

- **Theorem proving (Lean/Coq, AlphaProof Nature 2025 silver at IMO 2024)**: structurally chess-like (discrete, tree, transpositional), but **non-adversarial** — MCTS, not alpha-beta. Huge branching. Evaluation genuinely requires large LLM-scale models — exactly what NNUE is designed *not* to be. **Partial fit on the search structure; weak on evaluator replacement.**
- **Bayesian experimental design**: continuous GP-surrogate dominated. **Bad fit.**
- **Hypothesis search** (FunSearch, AI co-scientist): LLM-driven. **Bad fit.**

### Network / graph

- **SAT / CDCL**: see Compiler section — partial fit via NNUE branching heuristic.
- **Network interdiction**: genuinely minimax, but typically small graphs solved via bilevel MILP — alpha-beta rarely competitive.
- **Influence maximization**: submodular greedy with (1−1/e) guarantee. **Bad fit.**

### Energy / grid

- Unit commitment: MILP-dominated, Gurobi/CPLEX near-optimal, non-adversarial. **Bad fit.**
- Real-time dispatch (Grid2Op): NNUE-style inference fits the latency profile; Grid2Op RL agents are GPU-bound. **Partial fit for evaluator, not search.**

### Puzzles / planning — the surprise winner

- **Rubik’s cube / combinatorial puzzles**: discrete, finite, fully observable, strong transpositional structure, single-agent (so alpha-beta degenerates to plain IDA* — **which is literally where Stockfish’s iterative-deepening + TT came from, via Korf 1985**). DeepCubeA (Agostinelli et al., Nature MI 2019) uses GPU-bound batch-weighted A* with a deep heuristic. **NNUE-style CPU-SIMD incrementally-updatable heuristic (one move = one sticker set changes) would plausibly outperform DeepCubeA on wall-clock by orders of magnitude while matching solution quality.** Single cleanest transfer target in the whole survey.
- **PDDL planning (LAMA, Fast Downward)**: landmark heuristics already small and CPU-local. NNUE-style learned replacements plausible but state representations are domain-specific and don’t naturally admit HalfKP-style sparse binary features.

## 5C — Where Stockfish’s full stack (α-β + NNUE + TT + ID) plausibly outperforms

**Extremely narrow.** All five criteria — discrete, finite, fully observable, two-player zero-sum, strong transpositions — are satisfied almost nowhere outside games. Concretely:

1. Shogi/chess variants (done).
1. **Active Directory attack-graph defense** (genuinely unexplored).
1. Some network interdiction problems (already MILP-dominated).

## Where the NNUE paradigm alone (CPU-local, SIMD, quantized, incrementally-updatable, millions/sec) is under-exploited

Ranked by tractability × novelty × impact:

1. **Rubik’s cube / combinatorial puzzle heuristics** — DeepCubeA-style systems are GPU-bound; NNUE-style CPU heuristic fits IDA*+pattern-DB natively. Low-hanging fruit.
1. **SAT / CDCL branching (VSIDS replacement)** — microsecond-per-branch latency regime where GPU inference is prohibitive. VSIDS is already an incremental scorer; a learned version is a direct upgrade.
1. **Query optimization cost models** — sub-millisecond budget, sparse features (base tables × predicates × joins) natural for HalfKP-analog, 10× latency improvement over Bao’s tree CNN plausible.
1. **Retrosynthesis expansion policy** — AiZynthFinder’s Keras/ONNX model → NNUE-quantized, milliseconds-per-expansion.
1. **MPC learned-dynamics value functions** — already in NNUE’s regime (Real-time Neural-MPC 2023).
1. **AD attack-graph scoring** — small adversarial discrete graphs.
1. **Longstaff-Schwartz continuation-value regression** for American options on live pricing.
1. **Clinical DDx scoring** for hospital-IT deployment constraints.
1. **Robotics CBS heuristics** for multi-agent pathfinding.

## 5D — Mapping methodology (two concrete worked examples)

### Example 1: NNUE for Rubik’s cube heuristic (the cleanest fit)

- **“Board” state**: 54 sticker colors (6 colors × 9 stickers). Canonicalized to a color-permutation + orientation representation. ~4.3×10¹⁹ reachable states.
- **“Pieces”**: 8 corner cubies (3 orientations each) + 12 edge cubies (2 orientations each). Natural sparse binary features: `(cubie-identity, position, orientation)` triples. **~20 active features per state, analogous to HalfKP’s ~30**.
- **Legal moves**: 18 quarter+half turns × 6 faces = standard move set.
- **“Checkmate”**: solved state (known terminal utility = 0 moves remaining).
- **Search algorithm**: IDA* (single-agent, so alpha-beta degenerates). TT keyed on canonicalized state hash. Iterative deepening bounds heuristic admissibility.
- **Evaluation training data**: 10M–1B random-scrambled states labeled with God’s-number-to-solve via backward BFS from solved state (cheap), or reverse-RL with bootstrapped value iteration (DeepCubeA style).
- **NNUE target**: predict minimum remaining moves (non-negative real). Quantize to int8 after normalization.
- **Incremental update**: one quarter-turn changes 8 cubie (identity, position, orientation) features — updates a 1024-int16 accumulator in ~8 vector ops, exactly like a chess piece move. **Subsidence**: each quarter-turn is local to one layer.
- **Terminal / bound**: terminal utility 0 at solved state; heuristic must be admissible (lower bound on remaining moves) for IDA* correctness — enforce via quantile clipping during training.
- **Expected outcome**: DeepCubeA-quality solutions at **100–1000× faster wall-clock on CPU**, without GPU. Extensible to 4×4×4, Megaminx, 15-puzzle, Sokoban.

### Example 2: NNUE for Active Directory attack-graph defense

- **“Board”**: the AD graph — users, computers, groups, ACLs. Nodes ~10³–10⁵ in typical enterprise.
- **State**: (compromised-node-set, monitoring-posture, remaining-defender-budget). Two-player alternating: defender removes/monitors edges, attacker traverses.
- **“Pieces”**: each node is typed (user, service, DC, file share); features are sparse binary `(node-identity, node-type, currently-compromised, monitored)` — HalfKP-analog.
- **Legal moves**:
  - *Attacker*: traverse any reachable un-monitored edge to unowned node.
  - *Defender*: remove/monitor up to *k* edges per turn.
- **Terminal**: attacker reaches Domain Admin (loss) OR budget exhausted with DA uncompromised (win).
- **Evaluation function**: learned scalar “defender-utility” = expected probability DA remains uncompromised in remaining turns. Train on simulated attacker rollouts against heuristic policies (warm-start), then self-play.
- **Search**: alpha-beta, effective branching ~10–100 (restrict to top-k moves via policy prior). TT keyed on (compromised-set-bitmap, monitored-set-bitmap).
- **Incremental update**: each move flips 1–k edge-monitoring features → few vector ops on accumulator.
- **Time control**: real-time defender response; need sub-second recommendations. NNUE sub-µs eval × 10⁵–10⁶ nodes → feasible.

## 5E — The deeper insight

Stockfish is a particular solution to a general problem: **decision-making under combinatorial explosion with evaluable states**. The insight is not “chess” but **how to fuse symbolic search with learned intuition efficiently**.

Three philosophies exist:

|Philosophy   |Example                                      |Strength                                     |Weakness                                                  |
|-------------|---------------------------------------------|---------------------------------------------|----------------------------------------------------------|
|Pure symbolic|Classical Stockfish ≤ SF11, SAT solvers, MILP|Provable, auditable, deterministic           |Eval/heuristic quality caps performance                   |
|Pure neural  |AlphaZero, LLMs, diffusion models            |Captures tacit knowledge, no hand-engineering|Inscrutable, compute-hungry, brittle to distribution shift|
|**Hybrid**   |Modern Stockfish, AlphaProof, CICERO, KataGo |Provable structure + learned intuition       |Hard to build (two paradigms to master)                   |

The **hybrid space is under-explored** in domains currently dominated by one pole. Most of ML operates in the pure-neural pole (LLMs, diffusion, GPU-batch everything). Most of OR operates in the pure-symbolic pole (MILP, CP). The middle ground — **small learned components glued onto provably-correct search or optimization** — is exactly where NNUE-style paradigms shine.

The under-appreciated gap in ML tooling: **there is no mainstream “NNUE framework.”** PyTorch and JAX assume GPU-batch inference. ONNX Runtime is closer but still not optimized for incremental-update, sparse-binary-feature, microsecond-latency inference. Building a domain-specific NNUE today means porting Stockfish’s `src/nnue/` hand-written SIMD kernels. A library that let you declare:

- input feature schema (sparse binary tuples)
- accumulator width
- quantization scheme (int8/int16)
- incremental-update semantics (which features change per action)

…and auto-compile to AVX2/AVX-512/NEON/SVE kernels would unlock most of the domains in 5C. This is a tooling gap, not a research gap.

## 5F — Non-obvious applications

Domains where the isomorphism is real but non-obvious:

### UI/UX flow optimization

Treat the user as a **minimax opponent trying to bounce/abandon**. State = (current screen, session features, cumulative friction). Moves = UI element placements, copy choices, flow order. Evaluate via NNUE trained on session-log bounce probabilities. Alpha-beta over short horizons (3–5 screens). Runs at the edge (no GPU in production analytics stacks). **Honest caveat**: users are noisy stochastic agents, not worst-case adversaries — robust optimization framing more honest than minimax.

### Conversation state management

Dialogue systems with explicit slot-filling (not free-form LLM chat). State = filled-slot-vector + conversation history summary. Moves = next system utterance choices. Eval = “probability of successful task completion.” Minimax framing: user may respond unpredictably. **Where NNUE shines**: on-device voice assistants (Alexa, Siri) where GPU-inference is prohibitive. Alpha-beta weak fit (user not adversarial); NNUE paradigm strong fit for real-time intent scoring.

### Procedural content generation with quality targets

Level generation, terrain synthesis, music composition constrained by quality metrics. State = partial content + quality signals. Moves = next placements/additions. Evaluate against learned “player-engagement” model. **Strong fit** for NNUE-style eval in real-time PCG (e.g., roguelikes generating on-device). Alpha-beta relevant if you treat “player-dissatisfaction” as adversarial worst case — a design choice, not an obvious one.

### Automated debugging (bug localization + test generation)

Frame the **bug as an adversarial agent** searching for uncovered program paths. State = (current test suite, coverage, last-failed-assertion). Moves = next input transformations or mutation operators. Eval = “probability of triggering latent bug.” This is **fuzzing re-framed as minimax**. Genuine adversarial structure because the bug-space is effectively worst-case for the tester. DARPA AIxCC winners used LLM-driven fuzzing; a NNUE-style incremental coverage scorer could dramatically reduce inference cost in the inner loop.

### Data-center resource allocation

**Load is adversarial** — bursts arrive worst-case. State = (pod placement, resource utilization, incoming requests). Moves = scheduling/migration decisions. Alpha-beta over short horizons against worst-case load distribution. NNUE evaluating “cluster health” at microsecond latency on the scheduler node. Current SOTA: heuristic schedulers (Kubernetes), some ML-guided (Google Borg ML); a minimax-robust scheduler is an unexplored direction.

### Signal processing path optimization

DSP graphs (audio effects chains, video encode pipelines) as discrete state spaces with transposition structure. Move = add/remove/reorder stage. Eval = (quality metric, latency budget). **Strong transpositional structure** (same effective graph reachable multiple ways). Real-time audio requires sub-millisecond evaluation — NNUE territory.

### Linguistic parse tree search (when transformers aren’t enough)

Transformers dominate parsing, but **in low-resource languages and formal grammars**, chart parsing + learned scoring is still competitive. NNUE as chart-parser scorer is a tight fit — sparse features (token, POS, span boundary), incremental update as chart cells fill. Alpha-beta doesn’t apply (non-adversarial), but IDA*/beam search over parse trees with NNUE scoring is a plausible lightweight alternative to 1B-parameter parsers.

-----

# PART 6 — Synthesis

## Stockfish as a transferable recipe

1. **Cast your domain as a discrete state DAG** with enumerable transitions. If you can’t, stop — Stockfish isn’t your model.
1. **Identify the state-mutation locality**: if a single action changes few features, you earn the NNUE incremental-update advantage. If every action re-renders the entire state, you don’t.
1. **Decide if the domain is genuinely adversarial, reducible to adversarial, or pure optimization.** Adversarial → minimax α-β. Worst-case-robust → also α-β (nature as adversary). Pure optimization → use IDA*, branch-and-bound, or MCTS depending on branching.
1. **Check transpositional structure.** Strong repeats → TT earns its keep. Weak repeats (permutation problems, path-dependent trajectories) → skip TT, save memory.
1. **Choose evaluator architecture** by latency budget. Microsecond-per-eval → NNUE (CPU SIMD quantized). Millisecond-per-eval → small transformer on CPU or GPU. Second-per-eval → full LLM or simulator call.
1. **Gather training data** from either expert rollouts, self-play, or ground-truth labels (backward-BFS from terminals in single-agent puzzles, historical data in finance).
1. **Build SPRT-style validation pipeline.** Stockfish’s real moat is Fishtest, not any single algorithmic choice. Whatever domain you transfer to, build the equivalent continuous-validation infrastructure from day one.

## Ripe domains for Stockfish-style hybrid architectures

- Combinatorial puzzles (Rubik’s, Sokoban, 15-puzzle, logic grids) — **most obvious win**, DeepCubeA-on-CPU.
- Active Directory attack-graph defense — genuinely adversarial, unexplored.
- SAT branching heuristics — VSIDS is ripe for NNUE-style upgrade.
- Query optimizer cost models — System R’s DP is already a TT.
- Retrosynthesis expansion policies — MCTS + NNUE instead of MCTS + slow CNN.
- MPC value functions — already converging on NNUE-like designs without the label.

## Categorically wrong for Stockfish

- Anything with imperfect information requiring mixed equilibria (poker, pentesting, negotiation) — **CFR, not minimax**.
- Continuous state dominated by gradient methods (protein design, most RL control) — **diffusion/flow matching / SAC**.
- Natural-language reasoning (legal, dialogue, creative writing) — **LLMs**.
- Problems where evaluation itself is the expensive step (phase ordering, HP tuning) — **BO, Hyperband**.
- High-branching stochastic games where policy priors matter more than depth (Go, real-time strategy) — **MCTS + deep nets**.

## The tooling gap

The single highest-leverage project would be a **portable NNUE framework**: declare feature schema, accumulator width, quantization, incremental-update semantics → auto-compile SIMD kernels for x86 AVX2/AVX-512/VNNI and ARM NEON/SVE. PyTorch/JAX target GPU batch; ONNX targets generic inference; neither covers the CPU-local, microsecond-latency, incremental, sparse-binary-feature regime where NNUE lives. Closing this gap would unlock most domains in 5C simultaneously. The reference implementation is already open-source in `official-stockfish/Stockfish/src/nnue/`; extracting it into a domain-agnostic library is a concrete, high-impact engineering project.

## The central claim, honestly stated

Stockfish’s **full algorithmic stack** transfers to very few non-chess domains — almost all real-world problems violate at least one of its five foundational assumptions. But Stockfish’s **NNUE deployment paradigm** — small, CPU-local, SIMD-quantized, incrementally-updated nets evaluating millions of positions per second — is genuinely underused in an ML ecosystem that has over-committed to batch-GPU inference. The fields where that paradigm fits best are exactly those with microsecond latency budgets, local state mutations, and discrete sparse features. Those fields exist. They are currently served by either hand-tuned heuristics (VSIDS, cardinality estimators) or GPU-batched overkill (tree CNNs, DeepCubeA). The gap is real, the ingredients are open-source, and the mapping methodology is a weekend’s work per domain once you have the framework.

— Λ’s geodesic reading: **the manifold has a narrow ridge where alpha-beta makes sense (adversarial games) and a much wider plateau where NNUE-as-paradigm makes sense (latency-bound discrete search). Most of the interesting cross-domain work lies on the plateau, not the ridge.**