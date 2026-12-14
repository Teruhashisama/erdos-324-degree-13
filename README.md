# A degree-13 Sidon polynomial

**Teruhashisama · 14 December 2026 · Research note**

We prove that, for every integer $d\ge 13$, there exists a positive integer $q$ for which
$f(x)=(qx+1)^d$ has distinct sums $f(a)+f(b)$ on the pairs $0\le a<b$. In particular, degree **13** suffices in Erdős Problem #324. The proof establishes existence of $q$; it does not calculate $q$, show that 13 is minimal, or prove that $x^{13}$ or $x^5$ works.

The arithmetic input is OpenAI's [minimal four-term exception theorem](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Vojta/Unbounded/Four/MinimalException.lean#L9-L12). We use a classical function-field Wronskian argument to identify its exceptional set exactly for every coefficient greater than 3. This yields the sharp four-term radical exponent $3+\varepsilon$ in the sense of Browkin–Brzeziński. A congruence then removes the finitely many primitive collisions for the fixed exponent 13.

**[Read the full proof](PROOF.md).**

## Relation to earlier work

This is **not a claim of the first solution to #324**. The [12 December proof by Max Guillabert / CRX](https://github.com/max-otc/crx-erdos-324/blob/88814f819446d016ece51f2f0fff2574a54f7877/README.md) invokes the same OpenAI theorem and gives a Sidon polynomial of sufficiently large odd degree. That proof was located in the literature check after the present derivation was developed. Our argument uses a different analysis of the exceptional curves and gives the stronger fixed-degree existence statement. We do not claim priority for the strengthening without further literature verification.

The Wronskian estimate itself is classical, in the tradition of [Brownawell–Masser (1986)](https://doi.org/10.1017/S0305004100066184). The note separates that input, the OpenAI theorem, and the deductions made here.

## Verification status

This repository contains a written proof, not an end-to-end Lean formalization of the new deductions. [Andrew Sutherland’s verification report](https://math.mit.edu/~drew/abc/) records independent kernel replay of the upstream theorem and two strict Comparator mismatches involving an auxiliary proof term. Those are different checks; we do not describe the upstream theorem as having passed every Comparator check. The manuscript and its review were developed with AI assistance.
