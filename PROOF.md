# The sharp four-term bound and a degree-13 Sidon polynomial

Teruhashisama · 14 December 2026

## 1. Arithmetic input

We use the [minimal four-term exception theorem of OpenAI](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Vojta/Unbounded/Four/MinimalException.lean#L9-L12), and the [definitions of its exceptional locus and height estimate](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Vojta/Unbounded/Four/ExceptionalLocus.lean#L24-L52). Put $K=\overline{\mathbf Q}$. In the plane $H\subset\mathbf P^3_K$ given by $Z_0+Z_1+Z_2+Z_3=0$, let $U$ be the complement of the four coordinate lines. For an irreducible curve meeting $U$, let $m$ be its plane degree, $g$ the genus of its normalization, and $r$ the number of points of the normalization above the four coordinate lines. The exceptional locus at slope $\lambda>1$ is the union in $U$ of the curves with either
- $g=0$ and $m\ge\lambda(r-2)$, or
- $g=1$ and $m\ge\lambda r$.

For each fixed $\lambda$, the upper-estimate clause of the theorem, specialized to $\mathbf Q$ (and with its auxiliary parameter fixed to 1), gives a constant $C_\lambda\ge0$ such that off this locus the logarithmic height is at most $\lambda$ times the logarithmic projective radical plus $C_\lambda$. For an integer representative $\mathbf a$ of coordinate gcd 1, these two quantities are $\log\max_i|a_i|$ and $\log\operatorname{rad}(\prod_i a_i)$: at each prime the minimum coordinate valuation is zero and contact occurs exactly when some coordinate is divisible by that prime. No effective value of $C_\lambda$ is used.

## 2. The exceptional locus for every slope greater than 3

**Proposition.** For every $\lambda>3$, the exceptional locus in $U$ consists exactly of the three lines $Z_0+Z_1=0$, $Z_0+Z_2=0$, and $Z_1+Z_2=0$.

**Lines.** The four coordinate lines of $H$ have no triple intersection. A line meeting $U$ therefore has at least two distinct marked points. There are exactly three lines with two marked points, one for each pairing of the four boundary lines into two pairs of concurrent intersections. They are precisely the three displayed lines. Each has $g=0$, $m=1$ and $r=2$ and so passes the exceptional-curve test. Every other line has $r\ge3$ and fails it.

**Nonlinear curves.** Work in the function field $F$ of the normalization. Let $f_0=1$ and $f_i=Z_i/Z_0$ for $i=1,2,3$, so $\sum_i f_i=0$. Since the curve is not a line, $f_0,f_1,f_2$ are linearly independent over $K$. Choose a nonconstant $t\in F$ and form their Wronskian $W$ using derivatives of orders $0,1,2$ with respect to $t$. It is nonzero in characteristic zero, and any three of the $f_i$ give the same determinant up to sign.

At a place $P$ choose a local parameter $u$. Write $v=v_P$, $e_P=v_P(dt/du)$, and $\mu_P=\min_i v(f_i)$. Changing from $d/dt$ to $d/du$ multiplies the Wronskian by $(dt/du)^{-3}$; replacing each $f_i$ by $u^{-\mu_P}f_i$ removes a common factor $u^{3\mu_P}$ from the original local Wronskian. Omit an index with $v(f_i)=\mu_P$. If $P$ is marked, differentiation of the other three regular functions loses at most $0+1+2=3$ in the valuation of each determinant term. If $P$ is unmarked, all normalized functions have valuation zero and every derivative is regular. Thus, writing $S$ for the marked places,
$$
v_P(W)\ \ge\ -3e_P-\mu_P+\sum_{i=0}^3v_P(f_i)-3\mathbf 1_{P\in S}.
$$
Here $\sum_P(-\mu_P)=m$: the coordinates define the normalization map to the plane curve, so their projective height is the degree of the pullback of a line. The canonical divisor has degree $\sum_P e_P=2g-2$. Every nonzero rational function has divisor of degree zero. Summing gives the classical Wronskian bound
$$
m\le 3(2g-2+r).
$$
This is incompatible with the exceptional test for a nonlinear curve of either genus 0 or genus 1 when $\lambda>3$. Indeed $m>0$ forces $2g-2+r>0$, and multiplying that quantity by $\lambda$, rather than 3, gives a strictly larger lower bound for $m$. This proves the proposition. $\square$

## 3. The sharp four-term radical inequality

**Theorem.** For every $\varepsilon>0$ there is a constant $C_\varepsilon\ge0$ with
$$
\max_i |a_i|\ \le\ \exp(C_\varepsilon)\operatorname{rad}(a_0a_1a_2a_3)^{3+\varepsilon}
$$
for every gcd-one quadruple of nonzero integers with sum zero and no proper nonempty zero subsum.

**Proof.** A proper nonempty zero subsum can only have two terms: a singleton would be zero, as would the complementary singleton of a triple. For a quadruple with no cancelling pair, the point $[a_0:a_1:a_2:a_3]$ lies in $U$ and is off all three lines above. Apply the upper estimate at $\lambda=3+\varepsilon$ and exponentiate. $\square$

The lower bound 3 for the limiting quality was already established by Browkin and Brzeziński in [Some remarks on the abc-conjecture (1994)](https://doi.org/10.1090/S0025-5718-1994-1218343-8). The adjective *sharp* refers to the limiting exponent, not a bound at exactly 3 with a uniform constant.

## 4. Fixing the degree at 13

**Theorem.** For each integer $d\ge13$, there exists $q\in\mathbf Z_{>0}$ such that $f(x)=(qx+1)^d$ is a Sidon polynomial on the nonnegative integers.

**Proof.** Choose $0<\varepsilon<1/4$. If positive integers $a,b,c,e$ satisfy $a^d+b^d=c^d+e^d$ with different unordered pairs, first divide by their common gcd. In the resulting primitive solution the four signed powers have gcd one and no cancelling pair: a common base on opposite sides forces the unordered pairs to agree. Let $M$ be the largest primitive base. Applying the theorem above and using
$$
\operatorname{rad}(abce)\le M^4
$$
for the primitive bases gives $(d-12-4\varepsilon)\log M\le C_\varepsilon$. Its coefficient is positive, so all primitive nontrivial positive collisions form a finite set.

Choose $q$ greater than every coordinate difference in absolute value among those finitely many quadruples (if there are none, take $q=1$). If two distinct pairs collided for $f$, the four bases, each of the form $qx+1$, would all be 1 modulo $q$. Their common gcd is coprime to $q$, so after primitive reduction they remain all congruent modulo $q$. But at least two primitive coordinates differ, and their difference has absolute value less than $q$. This is a contradiction. $\square$

For $d=13$ one may take $\varepsilon=1/8$; the proof bounds $M$ by $\exp(2C_{1/8})$, and any integer $q$ above that bound suffices. Since this argument does not determine $C_{1/8}$, it does not supply a concrete polynomial with computed coefficients.

## References and comparison

- W. D. Brownawell and D. W. Masser, [Vanishing sums in function fields](https://doi.org/10.1017/S0305004100066184), *Math. Proc. Cambridge Philos. Soc.* 100 (1986), 427–434. The function-field Wronskian estimate is classical; Section 2 adapts the argument to the four-term exceptional locus.
- J. Browkin and J. Brzeziński, *Some remarks on the abc-conjecture*, *Math. Comp.* 62 (1994), 931–939.
- Max Guillabert / CRX, [12 December 2026 proof of Erdős Problem #324](https://github.com/max-otc/crx-erdos-324/blob/88814f819446d016ece51f2f0fff2574a54f7877/Solution.lean#L22-L27). The [exception analysis there](https://github.com/max-otc/crx-erdos-324/blob/88814f819446d016ece51f2f0fff2574a54f7877/FourOffLines.lean#L123-L146) obtains some sufficiently large slope and does not need the sharp threshold. The main claim here is a refinement, not priority for solving #324.
