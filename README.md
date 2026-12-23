# Reasoning Styles Benchmark (4-Way Pure Symbolic Algebra Ablation)

Controlled 4-way benchmark on the exact same model (gemini-4-neon-medium), read-only with **zero tools** (pure hand algebra) across 3 exact-verification tasks:
1. **Task 1:** Symbolic composition g(f(x)) for odd cubics + exact rational expansion of 2-step Newton-Schulz (3/2)x - (1/2)x^3 and h(1/2) = 7117/8192.
2. **Task 2:** Brute-force search for 4 distinct monotone odd cubics on [0, 1] with p(1)=1 and p(1/2) >= 5/8, exact fractions for p(1/2), p(p(1/2)), p(3/4), and ranking.
3. **Task 3:** Non-commutative expansion of (A + B)^4 under B^2 = s*I, A*B + B*A = t*I, verified on concrete 2x2 Pauli matrices.

## Results Summary

| Rank | Style | Exact Accuracy | Total Output Tokens *(Thinking + Answer)* | vs English | Thought Summary Chars | Visible Derivation Chars | Total Visible Chars | Wall Time | Files |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | **BabelTele + Symbolic Hybrid** | 100% | **9,754** | -38.8% | 2,342 | 2,764 | 3,732 | 57.0 s (-32.9%) | [hybrid_prompt.md](hybrid_prompt.md), [hybrid_result.md](hybrid_result.md) |
| 2 | **Dense Symbolic / Telegraphic** | 100% | **11,421** | -28.4% | 2,216 | 3,715 | 4,420 | 64.0 s (-24.7%) | [symbolic_prompt.md](symbolic_prompt.md), [symbolic_result.md](symbolic_result.md) |
| 3 | **Pure BabelTele** | 100% | **11,499** | -27.9% | 2,884 | 2,195 | 3,326 | 64.0 s (-24.7%) | [babeltele_prompt.md](babeltele_prompt.md), [babeltele_result.md](babeltele_result.md) |
| 4 | **Standard English** | 100% | **15,942** | baseline | 3,914 | 7,530 | 8,289 | 85.0 s | [english_prompt.md](english_prompt.md), [english_result.md](english_result.md) |

## Key Takeaways
1. **Winner — BabelTele + Symbolic Hybrid:** Lowest total output tokens (**9,754**, **-38.8%** vs Standard English) and fastest wall time (**57.0 s**, **-32.9%**) at **100% exact accuracy**. Keeping a telegraphic English + math backbone avoided full-CJK translation overhead while 1-token tags (展開, 単調, 条件, 検, 解, 順位) compressed labels cleanly.
2. **Runner-up — Dense Symbolic / Telegraphic English + Math:** **11,421** tokens (**-28.4%**), **64.0 s**, 100% human-readable in-distribution English, and even included two extra independent cross-checks.
3. **Pure BabelTele:** Shortest visible derivation (**2,195** chars, **-70.9%**), but spent more internal thinking (2,886 vs 2,218 summary chars) formatting/translating into CJK — matching the BabelTele paper's space-time trade-off.
4. **Standard English:** Paid a **+4,521 to +6,188 token verbosity tax** (including verbose LaTeX markup) and **+21 to +28 s** extra wall time for the exact same accuracy.

## Honest Caveat (n = 1)
In Task 2, the Hybrid arm also selected a simpler rational candidate (13/9, -4/9) (p(1/2) = 2/3 -> p(2/3) = 202/243) instead of (11/8, -3/8) (41/64 -> 1640533/2097152), which reduced its arithmetic burden independently of dialect compression.
