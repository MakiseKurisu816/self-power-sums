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

## 2. Exact restricted classification for rational generating functions

If $\sum_{k\ge1}a_kt^k$ is rational, a restricted elementary interpolant on sufficiently large integers exists **if and only if** $a_k$ is eventually constant. If analyticity on all of $(0,\infty)$ and interpolation at every positive integer are both required, the condition is $a_2=a_3=\cdots$; $a_1$ is immaterial.

Indeed, for a candidate interpolant $F$, its consecutive differences are positive eventually by definability and positivity at large integers. The eventual analytic germ
$A(x)=\log(F(x)-F(x-1))/\log x$ is definable and satisfies $A(n)=a_n$. A rational generating function makes the eventual sequence a finite sum of terms $p(n)\lambda^n$, with distinct nonzero characteristic roots and polynomial multipliers. Any active negative root or nonreal conjugate pair can be isolated by a real polynomial in the forward shift, annihilating all other active roots and reducing the selected multiplicity to one. Its filtered sequence takes both signs infinitely often. For a nonreal root the phase orbit is either dense on the circle or a finite cycle whose cosine has zero mean and is not identically zero. For a negative root the signs alternate. In either case this contradicts the eventual fixed sign (or vanishing) of the corresponding definable germ obtained by filtering $A$.

The remaining positive real roots give an entire exponential polynomial $P_*(x)$, real on the real axis and definable on the real axis, with $P_*(n)=a_n$ eventually. By o-minimality $A-P_*$ vanishes on a tail. The [variable-exponent antidifference obstruction](../preprints/Variable_Exponent_Self_Power_Sums_ZL.pdf) now implies $P_*$ is constant: otherwise the candidate would give a differentially algebraic analytic real-tail antidifference. Conversely, if the exponent is eventually constant, polynomial summation plus a constant gives eventual interpolation. Under the additional global analyticity requirement this polynomial must equal $F$ everywhere on the positive axis by the identity theorem. For $n\ge2$, consecutive differences then force $a_n$ to be the same constant. That condition is also sufficient.

## 3. A restricted obstruction beyond rational generating functions

For every fixed integer $r\ge2$, take $a_n=\binom{rn}{n}/((r-1)n+1)$, the Fuss–Catalan sequence. Its generating function, including the constant term 1, satisfies $C=1+t C^r$, so Section 1 applies. There is no restricted elementary interpolant even on sufficiently large integers.

To prove this, form $A(x)$ from a candidate interpolant as in Section 2. Let
$$
U_r(x)=\frac{\Gamma(rx+1)}{\Gamma(x+1)\Gamma((r-1)x+2)},\qquad b_r(x)=U_r(x+1)/U_r(x).
$$
The multiplier $b_r$ is rational, and $A(x+1)=b_r(x)A(x)$ on a real tail by o-minimality, because the identity holds at all sufficiently large integers. By Stirling, $U_r(x)\sim c_r\beta_r^x x^{-3/2}$ for positive constants $c_r,\beta_r$. The definable quotient $A(x)/(\beta_r^x x^{-3/2})$ has a limit, which is $c_r$ by restriction to integers. Therefore $A/U_r$ is 1-periodic on a tail and tends to 1; it is identically 1 there.

The rational multiplier has a zero at $-1/r$. Its denominator roots are $-1$ and $-j/(r-1)$ for $2\le j\le r$; none lies in $-1/r+\mathbb Z$. A constant times $f(x+1)/f(x)$ with rational $f$ has total divisor zero on each orbit modulo $\mathbb Z$, so $b_r$ cannot have this form. By Hardouin–Singer, Corollary 3.4, $U_r$ is differentially transcendental over $\mathbb C(x)$. This contradicts the differential algebraicity of the elementary germ $A$, since such a relation on a tail would give the same meromorphic identity for $U_r$.

The restricted classification for all algebraic generating functions is not established here.

## References and acknowledgment

- A. Bostan, L. Dumont, and B. Salvy, [*Algebraic Diagonals and Walks: Algorithms, Bounds, Complexity*](https://arxiv.org/abs/1510.04526), J. Symbolic Comput. 83 (2017), 68–92.
- C. Hardouin and M. F. Singer, [*Differential Galois Theory of Linear Difference Equations*](https://arxiv.org/pdf/0801.1493#page=11), Math. Ann. 342 (2008), 333–377.
- L. van den Dries, A. Macintyre, and D. Marker, [*The Elementary Theory of Restricted Analytic Fields with Exponentiation*](https://www.math.ens.psl.eu/~zchatzid/papiers/o-min-21/DMM.pdf), Ann. of Math. 140 (1994), 183–205.

The author thanks OpenAI's GPT for assistance with developing and checking the arguments and preparing this note.
