# Elementary Interpolation for Factorial Exponents

**ZL · Research note**

Let $a_k$ be a sequence of positive integers and $S_n=\sum_{k=1}^n k^{a_k}$. The unrestricted elementary class permits trigonometric functions with unbounded arguments. The restricted class, as in the other notes, uses eventually bounded trigonometric arguments.

## 1. Construction

**Theorem.** Fix a finite list of polynomials $p_i\in\mathbb Q[X]$ that take nonnegative integer values on positive integers. Let $R(k,\mathbf y)=P(k,\mathbf y)/Q(k,\mathbf y)$ be a fixed rational function with rational coefficients. Suppose $Q(k,(p_i(k)!)_i)\ne0$ and
$$
a_k=R\bigl(k,(p_i(k)!)_i\bigr)\in\mathbb Z_{>0}
\quad(k\ge1).
$$
Then $S_n$ has an unrestricted elementary interpolant analytic on $(0,\infty)$. This includes $a_k=k!$, $a_k=(k^2)!$, and positive-integer factorial quotients.

### Integer quotient lemma

For any integer $J\ge1$, choose $M=16(J+1)^{2J+4}$. For $0\le j\le J$, put $C_j=\binom Mj$. Then
$$
\left\lfloor\frac{M^j}{C_j}\right\rfloor=j!.
$$
For $j=0$ the quotient is 1. Otherwise $M^j/C_j=j!/\prod_{i=0}^{j-1}(1-i/M)$. The denominator is at least $1-J^2/(2M)$; hence the quotient is at least $j!$, and its excess is at most $J!J^2/M<1$. Therefore the two equations
$$
yC_j+u=M^j,\qquad (y+1)C_j-1-v=M^j
$$
have exactly one solution with $y,u,v$ nonnegative integers: $y=j!$ and the two uniquely determined slacks.

### A weighted count with a fixed number of coordinates

Choose $J(n)=K(n+1)^d$ to dominate every $p_i(k)$ for $k\le n$, with fixed positive integers $K,d$. Clear the rational coefficients of $P,Q$ by a common denominator. For integer $n,T>1$, use a rectangular array with coordinates $k$, one quadruple $(j_i,y_i,u_i,v_i)$ per $i$, and a fixed number of further coordinates for $y,r,s$ and their slacks. Impose:
- $1\le k\le n$, $j_i=p_i(k)$, and the two factorial equations for each $i$;
- $yQ(k,\mathbf y)=P(k,\mathbf y)$;
- $r+w=y$, $s+w'=T^{k-1}$, with $r,s\ge1$ and $w,w'\ge0$.

All other coordinates range over nonnegative or positive integer intervals as appropriate. Their bounds can be chosen as fixed elementary functions of $n,T$ that are integers at integer inputs: $j_i\le J$, $y_i\le(J+1)^J$, the factorial slacks are at most $M^J+1$, and $y$ is bounded by the absolute polynomial numerator since the cleared denominator is a nonzero integer. Bound the last labels by the resulting bound for $y$ and by $T^n$. Thus every valid tuple lies within the array. For each $k$, the factorial values, $y$, and all slacks are uniquely determined apart from the labels $r,s$, which give exactly $a_k T^{k-1}$ tuples.

For completeness, this count has a fixed analytic elementary implementation:
1. Write the equations as $E_j=0$. Combine them as $E_1+K_0E_2+\cdots+K_0^{m-1}E_m=0$, choosing an elementary integer majorant $K_0$ with $2|E_j|<K_0$ on the array. This combined condition is equivalent by reduction modulo $K_0$ and iteration. Such a bound follows by replacing each variable in each fixed polynomial by a bound for its absolute value, and using $C_j\le 2^M$ and $M^j\le M^J$.
2. Encode the combined values as consecutive cells in radix $B=4C$, using the usual mixed-radix strides for the rectangular coordinates. Here $C$ is a power of two at integer inputs and exceeds both $2^M$ and the combined-value bound plus 1. The ordinary coordinate moments are finite geometric sums and fixed derivatives in their bases. For a stride base $Y=B^{\text{stride}}$ of $j_i$, the packed binomial coefficients are $\rho((1+Y)^M,Y^{J+1})=\sum_{j=0}^J\binom MjY^j$ at integer inputs. The packed $M^j$ and $T^{k-1}$ are ordinary geometric sums. The equations are linear in each binomial coefficient and multiply it only by other-coordinate variables or constants. Thus multiplying the relevant fixed coordinate moments gives the array without any variable-length summation.
3. In each cell with signed value $e$, the difference between the binary digit sums of $2C+e$ and $C+e$ is 1 for $e<0$ and 0 otherwise. Take this difference for $e-1$ and subtract the difference for $e$. Its result is 1 exactly for the zero cells. The binary blocks are disjoint because $B=4C$ and all four digits lie in $(0,B)$, so four evaluations of the analytic digit-sum interpolant $W$ implement the entire count.

Positive elementary bounds above extend to real $x>0,T>2$ with the same formulas; increase margins if needed. Mixed-radix bases and remainder moduli stay positive and geometric-sum bases exceed 1. The auxiliary $\rho$ and $W$ are analytic on their stated domains in the [original preprint](../preprints/Self_Power_Sums_Elementary_Interpolation_and_Nonexistence_ZL.pdf). Thus the count is an elementary analytic extension of the weighted prefix $H_n(T)=\sum_{k\le n}a_kT^{k-1}$. The same polynomial bound in $(J+1)^J$ supplies the exponent majorant in the [variable-exponent packing formula](../preprints/Variable_Exponent_Self_Power_Sums_ZL.pdf), giving $S_n$.

The quotient lemma was checked exactly in 78 cases. The factorial-pair conditions and factorial-quotient examples were checked in 42 additional cases; these checks do not replace the proof.

## 2. Restricted obstruction for a single factorial argument

**Theorem.** Let $p\in\mathbb Q[X]$ be nonconstant and take nonnegative integer values on positive integers. Let $R(x,y)\in\mathbb Q(x,y)\setminus\mathbb Q(x)$ and suppose $a_k=R(k,p(k)!)$ is defined and is a positive integer for every $k$. There is no restricted elementary expression agreeing with $S_n$ at all sufficiently large integers.

Suppose such an $F$ exists. On a real tail its consecutive difference is positive by definability, and $A(x)=\log(F(x)-F(x-1))/\log x$ is definable in $\mathbb R_{\mathrm{an},\exp}$. It satisfies $A(n)=a_n$ for all large $n$. This smaller structure is contained in the o-minimal expansion by multisummable functions and the exponential function of van den Dries and Speissegger. The latter defines $\Gamma$ on $(0,\infty)$, and thus also $U(x)=\Gamma(p(x)+1)$ on a tail. Clearing the denominator, the definable discrepancy $Q(x,U(x))A(x)-P(x,U(x))$ has arbitrarily large zeros and hence vanishes on a tail.

For all sufficiently large $x$, the polynomial $Q(x,Y)A(x)-P(x,Y)$ is not the zero polynomial. Otherwise a nonzero rational-function minor of the coefficient arrays for $P,Q$, which exists because $R$ depends on $y$, would vanish at such $x$. The rank of $U(x)$ among the distinct real roots is definable in the larger structure and takes finitely many values, so it is eventually constant. Selecting this ranked root makes $U$ definable in the smaller structure. The polynomial $p$ is strictly increasing on a tail and its inverse there is semialgebraic. Consequently $\Gamma$ itself would be definable in the smaller structure on a tail. Its functional equation extends that definability to $(0,\infty)$ by using a single sufficiently large fixed integer shift for the bounded initial interval. This contradicts the theorem of van den Dries, Macintyre and Marker.

The obstruction covers $(k^2)!$ but not arbitrary mixtures of several different factorial arguments. The latter remain outside this reverse theorem.

## References and acknowledgment

- L. van den Dries and P. Speissegger, [*The Field of Reals with Multisummable Series and the Exponential Function*](https://doi.org/10.1112/S0024611500012648), Proc. London Math. Soc. 81 (2000), 513–565.
- L. van den Dries, A. Macintyre, and D. Marker, [*The Elementary Theory of Restricted Analytic Fields with Exponentiation*](https://www.math.ens.psl.eu/~zchatzid/papiers/o-min-21/DMM.pdf), Ann. of Math. 140 (1994), 183–205, Theorem 5.11.

The author thanks OpenAI's GPT for assistance with developing and checking the arguments and preparing this note.
