# Elementary Interpolation for Self-Power Sums with Rational-Diagonal Exponents

**ZL · Research note**

For a sequence of positive integers $a_k$, write $S_n=\sum_{k=1}^n k^{a_k}$. Here an *unrestricted* elementary expression may use trigonometric functions with unbounded arguments. The *restricted* class is the one specified in the original preprint: a finite elementary expression with eventually bounded trigonometric arguments. Its eventual analytic germs are differentially algebraic over $\mathbb C(x)$ and definable in $\mathbb R_{\mathrm{an},\exp}$. The results below concern exact interpolation at integer inputs, not numerical efficiency.

## 1. Existence for rational diagonals

**Theorem.** Suppose $a_k=[z_1^k\cdots z_d^k]P(\mathbf z)/Q(\mathbf z)$ for fixed rational polynomials with $Q(0)\ne0$. Then an unrestricted elementary function, real analytic on $(0,\infty)$, agrees with $S_n$ at every positive integer. In particular this holds whenever $\sum_{k\ge1}a_k t^k$ is algebraic over $\mathbb Q(t)$, by the Furstenberg diagonal representation (see Bostan, Dumont and Salvy below).

**Proof.** Normalize $Q(0)=1$ and put $J=1-Q$, $Z=\prod_i z_i$. The weighted prefix at integer $n$ is
$$
H_n(T)=\sum_{k=1}^n a_k T^{k-1}
=\operatorname{CT}_{\mathbf z} P(\mathbf z)
  \left(\sum_{j=0}^{dn} J(\mathbf z)^j\right)
  \left(\sum_{k=1}^n T^{k-1}Z^{-k}\right).
$$
Here $\operatorname{CT}$ takes the coefficient with all exponents zero. The truncation is exact since every monomial of $J$ has positive total degree and $dk\le dn$. Choose an integer $D\ge1$ clearing the denominators of $P,J$. Multiplication by $D^{dn+1}$ makes this entire Laurent polynomial integral.

For real $x>0,T>2$, take $E=M(x+1)$, where the fixed integer $M$ is large enough that all Laurent exponents at $x=n$ are in $[-E,E]$ in each coordinate. Set $q=2E+2$, $w_i=q^{i-1}$, $s=E\sum_iw_i$, and substitute $z_i=B^{w_i}$ with $B=2(KT)^{c(x+1)}+1$, where $K,c$ are sufficiently large fixed positive integers. At integer $n,T$, distinct exponent vectors in that box give distinct integer powers after shifting by $s$: uniqueness is ordinary radix-$q$ uniqueness for the translated digits $e_i+E$. Thus the coefficient at $B^s$ is exactly $D^{dn+1}H_n(T)$. The absolute values of the coefficients are less than $h=(B-1)/2$, since their sum of absolute values is at most
$$
D^{dn+1}\|P\|_1(1+\|J\|_1)^{dn+1}(1+T)^n .
$$
Here $\|\cdot\|_1$ is the sum of the absolute values of the coefficients; this expression is dominated by $h$ by increasing $K,c$.

For real arguments the shifted evaluation is the elementary expression
$$
V=B^s D^{dx+1}P(\mathbf z)\,\mathcal G_{dx+1}\bigl(J(\mathbf z)\bigr)\,
Z^{-1}G_x(T/Z),\qquad G_y(v)=\frac{v^y-1}{v-1}.
$$
We have $0<T/Z<1$. If $J=0$, its geometric sum is 1. Otherwise the largest monomial of $J$ in reverse lexicographic order dominates uniformly at the above substitution. Indeed its exponent is strictly positive and its separation from each smaller monomial is at least one: the contribution from coordinates below the leading difference is bounded in modulus by the coordinate-degree bound times $1+q+\cdots+q^{i-2}$. Increase $M$ so $q$ exceeds twice that bound, then $K$ so the leading term is larger than twice the total remaining terms and $|J(\mathbf z)|>2$. For positive $v=J(\mathbf z)$, take $\mathcal G_y(v)=G_y(v)$. For negative $v$, use
$$
\mathcal G_y(v)=\frac{(-v)^y\cos(\pi y)-1}{v-1}.
$$
This is real analytic on the relevant domain and equals the geometric sum at positive integer $y$.

Set $A=V+hG_{s+1}(B)$. The added term shifts each signed digit through position $s$ into $[0,B-1]$; positions above $s$ do not affect the residue modulo $B^{s+1}$. The analytic remainder $\rho$ from the original preprint therefore yields an elementary analytic extension of the weighted prefix:
$$
H_x(T)=D^{-(dx+1)}
\left(\frac{\rho(A,B^{s+1})-\rho(A,B^s)}{B^s}-h\right).
$$
All its moduli are positive. At integers $n,T$ it gives exactly $H_n(T)$. The coefficient bound also gives $a_k\le L^{n+1}$ for $1\le k\le n$, with an integer $L$ depending only on the fixed polynomials (use the bound at $T=3$ before radix encoding). Use $L^{x+1}$ as the exponent majorant in the [variable-exponent packing formula](../preprints/Variable_Exponent_Self_Power_Sums_ZL.pdf), substituting the $H_x$ just constructed. That formula needs only its exact weighted-prefix values at integer inputs, the majorant, and its joint analyticity for $x>0,T>2$. This proves the theorem.

Integer extraction was checked in 26 cases, including the Catalan diagonal, signed coefficients, rational coefficients requiring denominator clearing, and the four-variable product of two central-binomial diagonals.

## 2. Exact restricted classification for polynomial recurrences

**Theorem.** Suppose the positive integers $a_n$ satisfy an eventual nontrivial linear recurrence with polynomial coefficients. A restricted elementary interpolant for $S_n$ at every sufficiently large integer exists **if and only if** $a_n$ is eventually constant. If analyticity on all of $(0,\infty)$ and interpolation at every positive integer are both required, the condition is $a_2=a_3=\cdots$.

Consequently the positive theorem in Section 1 and this obstruction give a two-sided classification for the whole rational-diagonal class. Such diagonals are D-finite by Lipshitz, and a univariate D-finite series has polynomially recursive coefficients by Stanley.

### Extending the recovered exponent toward the left

Let $F$ be a candidate, and put $A(x)=\log(F(x)-F(x-1))/\log x$ on a real tail. The consecutive difference is positive there, because it is definable and is positive at all sufficiently large integers. The analytic germ $A$ is definable and $A(n)=a_n$. Remove any leading zero coefficients and translate the recurrence to write it as $\sum_{i=0}^r p_i(n)a_{n+i}=0$ with $p_0\not\equiv0$. The same identity holds with $n$ replaced by $x$ and $a_{n+i}$ by $A(x+i)$ on a real tail: the definable discrepancy has arbitrarily large zeros, so its zero set contains a tail.

The recurrence defines the exponent successively to the left by
$$
 A(z)=-\frac{\sum_{i=1}^r p_i(z)A(z+i)}{p_0(z)}.
$$
More precisely, if $A$ has a meromorphic germ at each real point in $(b,\infty)$, define those at points in $(b-1,\infty)$ by this expression. All shifts on the right are already defined; division by the nonzero polynomial creates at most a pole. On the overlap the new germs equal the old ones, by the recurrence. Beginning with the holomorphic germs of the original real-analytic tail and iterating gives a compatible meromorphic germ at every real point. These germs patch on small complex disks centered on the real axis: intersecting disks meet the real axis and agree there as meromorphic germs. Thus $A$ is single valued and meromorphic on a connected complex neighborhood of $\mathbb R$, not necessarily on all of $\mathbb C$.

### The obstruction on a neighborhood of the real axis

The monodromy proof from the variable-exponent preprint works on this neighborhood. For clarity, suppose $A$ is nonconstant. For fixed $m$, use the component containing the real axis of the common domains of $A(z+j)$, $1\le j\le m$. Let $K$ be its field of single-valued meromorphic functions and put $\ell_j=\log(z+j)$, $g_j=\exp(A(z+j)\ell_j)$ as germs at a positive real ordinary point. Choose a nearby generic complex base point $u$ at which every $\Im A(u+j)\ne0$, avoiding the poles of the finitely many coefficients of any proposed polynomial relation. This is possible by the open mapping theorem. A loop enclosing just $-j$ among the $m$ logarithmic branch points fixes the other pairs and the meromorphic coefficients, while
$$
(\ell_j(u),g_j(u))\longmapsto
(\ell_j(u)\pm2\pi i,\ q_jg_j(u)),\qquad
q_j=\exp(\pm2\pi i A(u+j)).
$$
The loop and its access path avoid all poles, including any poles at the branch points themselves. Choose the orientation giving $0<|q_j|<1$. Each discrete orbit is Zariski dense in its two coordinates: in a polynomial vanishing on the orbit, divide by the least power of $q_j^k$ occurring; its coefficient polynomial at $\ell_j(u)\pm2\pi i k$ cannot tend to zero unless it vanishes identically. Independent repetitions of the loops give density in all $2m$ coordinates, and variation of $u$ proves algebraic independence over $K$.

The coefficient $g_j^{(r)}/g_j$ is a polynomial in $\ell_j$ of degree $r$ with leading coefficient $A'(z+j)^r$. This follows by differentiating and using $g_j'/g_j=A'(z+j)\ell_j+A(z+j)/(z+j)$. For $0\le r<m$, the leading total-degree part of the determinant of this coefficient matrix is the Vandermonde in $A'(z+j)\ell_j$, and is nonzero. Thus the first $m$ derivatives, counting order zero, of $\sum_{j=1}^m g_j$ are algebraically independent over $\mathbb C(z)$.

On the real tail the definition of $A$ gives $F(x+1)-F(x)=\exp(A(x+1)\log(x+1))$. Telescoping gives $F(x+m)-F(x)=\sum_{j=1}^m g_j(x)$. The derivatives of a differentially algebraic germ generate a field of finite ordinary transcendence degree, say $D_0$: beyond the first algebraically dependent derivative, implicit differentiation of its separable minimal polynomial generates further derivatives without increasing transcendence degree. Translation preserves this bound. The compositum for $F(x+m)$ and $F(x)$ has transcendence degree at most $2D_0$, contradicting the preceding independence for $m>2D_0$. Hence $A$ is constant and $a_n$ eventually constant.

Conversely, eventual constancy gives polynomial summation plus a constant on the integer tail. If $F$ is analytic on all of $(0,\infty)$, o-minimality forces equality with that polynomial on a tail, and the analytic identity theorem forces equality on the whole positive axis. Consecutive differences for integers $n\ge2$ then require $a_n$ to equal the eventual constant; $1^{a_1}=1$ imposes no condition on $a_1$. That condition is also sufficient.

## 3. Example: Fuss–Catalan exponents

For every fixed integer $r\ge2$, take $a_n=\binom{rn}{n}/((r-1)n+1)$, the Fuss–Catalan sequence. Its generating function, including the constant term 1, satisfies $C=1+t C^r$, so Section 1 applies. There is no restricted elementary interpolant even on sufficiently large integers.

For an independent first-order proof of the obstruction, form $A(x)$ from a candidate interpolant as in Section 2. Let
$$
U_r(x)=\frac{\Gamma(rx+1)}{\Gamma(x+1)\Gamma((r-1)x+2)},\qquad b_r(x)=U_r(x+1)/U_r(x).
$$
The multiplier $b_r$ is rational, and $A(x+1)=b_r(x)A(x)$ on a real tail by o-minimality, because the identity holds at all sufficiently large integers. By Stirling, $U_r(x)\sim c_r\beta_r^x x^{-3/2}$ for positive constants $c_r,\beta_r$. The definable quotient $A(x)/(\beta_r^x x^{-3/2})$ has a limit, which is $c_r$ by restriction to integers. Therefore $A/U_r$ is 1-periodic on a tail and tends to 1; it is identically 1 there.

The rational multiplier has a zero at $-1/r$. Its denominator roots are $-1$ and $-j/(r-1)$ for $2\le j\le r$; none lies in $-1/r+\mathbb Z$. A constant times $f(x+1)/f(x)$ with rational $f$ has total divisor zero on each orbit modulo $\mathbb Z$, so $b_r$ cannot have this form. By Hardouin–Singer, Corollary 3.4, $U_r$ is differentially transcendental over $\mathbb C(x)$. This contradicts the differential algebraicity of the elementary germ $A$, since such a relation on a tail would give the same meromorphic identity for $U_r$.

## References and acknowledgment

- A. Bostan, L. Dumont, and B. Salvy, [*Algebraic Diagonals and Walks: Algorithms, Bounds, Complexity*](https://arxiv.org/abs/1510.04526), J. Symbolic Comput. 83 (2017), 68–92.
- L. Lipshitz, [*The diagonal of a D-finite power series is D-finite*](https://doi.org/10.1016/0021-8693(88)90166-4), J. Algebra 113 (1988), 373–378.
- R. P. Stanley, [*Differentiably finite power series*](https://math.mit.edu/~rstan/pubs/pubfiles/45.pdf), European J. Combin. 1 (1980), 175–188.
- C. Hardouin and M. F. Singer, [*Differential Galois Theory of Linear Difference Equations*](https://arxiv.org/pdf/0801.1493#page=11), Math. Ann. 342 (2008), 333–377.
- L. van den Dries, A. Macintyre, and D. Marker, [*The Elementary Theory of Restricted Analytic Fields with Exponentiation*](https://www.math.ens.psl.eu/~zchatzid/papiers/o-min-21/DMM.pdf), Ann. of Math. 140 (1994), 183–205.

The author thanks OpenAI's GPT for assistance with developing and checking the arguments and preparing this note.
