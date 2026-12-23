The following is a <SYSTEM_MESSAGE> not actually sent by the user. It is provided by the system as important information to pay attention to.

<SYSTEM_MESSAGE>
[Message] timestamp=2026-12-23T12:25:59Z sender=874bd1bd-f9a6-4555-99d8-c1a5a50e3f61 priority=MESSAGE_PRIORITY_HIGH content=Pure symbolic algebra benchmark. Do NOT call any tools (no file reads, no web searches). Solve all 3 tasks purely by hand.

### STYLE CONSTRAINT (STRICT): **BabelTele + Dense Symbolic / Telegraphic Hybrid**
Conduct your entire derivation and response in a **hybrid of BabelTele + Dense Symbolic/Telegraphic English & Math**:
- Use terse telegraphic English + math/logic symbols (`->`, `=>`, `:=`, `|=`, `∀`, `∈`, `∴`, `≠`) as your backbone so you stay fast and natural on algebra.
- Selectively mix ultra-compact BabelTele tokens (short CJK/omnilingual 1-token roots like `検`, `解`, `単調`, `展開`, `順位`, `条件` instead of multi-word English phrases) ONLY where they strictly compress meaning without translation overhead. Zero filler prose or full sentences.
End with a clean ASCII `FINAL_ANSWERS` block so an automated grader can check your exact answers.

### BENCHMARK TASKS
**Task 1 (Exact Composition & Rational Expansion):**
Let `f(x) = a*x + b*x^3` and `g(x) = c*x + d*x^3`.
1a) Expand `h(x) = g(f(x))` into `c1*x + c3*x^3 + c5*x^5 + c7*x^7 + c9*x^9` with exact symbolic coefficients in `a, b, c, d`.
1b) Plug in `a = 3/2, b = -1/2, c = 3/2, d = -1/2`. Compute exact reduced rational fractions for `c1, c3, c5, c7, c9`, verify `c1 + c3 + c5 + c7 + c9 = 1`, and compute `h(1/2)` as an exact reduced fraction.

**Task 2 (Algebraic Search — Monotone Odd Cubics):**
Find **4 distinct** odd cubics `p(x) = a*x + b*x^3` with exact rational `(a, b)` satisfying ALL of:
- `p(1) = 1`
- `p'(x) >= 0` for all `x in [0, 1]`
- `p(1/2) >= 5/8`
For each of the 4 candidates, compute exact reduced fractions for `p(1/2)`, `p(p(1/2))`, and `p(3/4)`, and rank them by how close `p(1/2)` and `p(3/4)` get to `1`.

**Task 3 (Non-Commutative Algebra Expansion):**
Let `A, B` be non-commuting matrices with `B^2 = s*I` and `A*B + B*A = t*I` (scalars `s, t` commute with everything).
Expand `(A + B)^4` into a fully simplified sum using ONLY `A^k`, `A^k*B` (`k >= 0`), `s`, and `t` (eliminate all `B^2` and `B*A` terms). Verify on `A = [[1,0],[0,-1]]`, `B = [[0,1],[1,0]]` (`s=1, t=0`).

End with a concise `FINAL_ANSWERS` block listing exact answers for 1a, 1b, 2 (all 4 candidates + values), and 3.
</SYSTEM_MESSAGE>
