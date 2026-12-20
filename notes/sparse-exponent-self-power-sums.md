# Sparse Exponents and Two Restricted Interpolation Obstructions

**ZL · Research note**

As in the companion notes, $S_n=\sum_{k=1}^n k^{a_k}$, the exponents are positive integers, and restricted elementary expressions permit only eventually bounded trigonometric arguments.

## A real-analytic rank function

For a positive real-analytic $u(x)$, set
$$
M(x)=u(x)-\tfrac12+\frac1\pi\arctan
 \frac{\sin(\pi u(x))\cos(\pi u(x))}
 {\sin^2(\pi u(x))+\sin^2(\pi x)}.
$$
The same formula works when $u$ is real-valued, provided the denominator never vanishes. At a positive integer $n$ with $u(n)\notin\mathbb Z$, it equals $\lfloor u(n)\rfloor$ by the principal branch of $\arctan$. In particular, take $u(x)=\log_b(x+1/2)$ for an integer $b\ge2$, or $u(x)=(x+1/2)^{1/d}$ for an integer $d\ge2$. A simultaneous integer crossing would make $x+1/2$ an integer power of $b$, or an integer $d$-th power, while $x$ is an integer. For the logarithmic case negative powers are at most $1/2$, so do not arise for $x>0$. Hence both constructions are analytic on the positive axis and recover the desired geometric or perfect-power rank at integers.

For instance, put $a_k=2$ on the powers of 2 and $a_k=1$ otherwise. Then an interpolant is
$$
\frac{x(x+1)}2+\frac{4^{M(x)+1}-1}{3}-(2^{M(x)+1}-1).
$$
The 2048 initial integer values were checked by exact summation. Fixed changes of exponent on the powers of $b$ or the perfect $d$-th powers follow from geometric or polynomial summation, respectively.

## Variable exponents at sparse positions

At positions $b^j$ replace a fixed baseline exponent $c$ by a positive exponent $P_j$ with a rational-diagonal generating series, using $j\ge0$. The correction is $\sum_{j=0}^{m}(b^{jP_j}-b^{jc})$, with $m=M(n)$.

A useful one-arm version of the variable-exponent formula produces an elementary analytic interpolant for $\sum_{k=1}^N b^{q_k}$ whenever the weighted prefix $\sum_{k=1}^N q_kT^{k-1}$ has the extension used in the [rational-diagonal note](rational-diagonal-exponent-self-power-sums.md). In that packing construction retain only the arm with unit comparison slope, and put the fixed $b$ in the threshold $b^j$. Choose the same row bound $L=2b^J$, separating offset $4b^{J+1}+1$, and binary block scale $2^{8(J+1)b}$. Off the selected row the two sign counts cancel; on $j=q_k$ the number of strictly negative cells is $b^{q_k}-1$. Add $N$. Apply this with $q_{j+1}=jP_j+1$ and divide by $b$. The weighted prefix is still available: multiplication of coefficients by $j$ is obtained by applying $z_1\partial_{z_1}$ before taking the rational diagonal, and adding the constant sequence 1 preserves rational diagonals.

At perfect $d$-th powers the variable-exponent correction instead has terms $j^{dP_j}-j^{dc}$, so the rational-diagonal self-power construction applies directly, with $j\ge1$. Sums requiring input $M(x)+1$ or $M(x)$ can compose the positive analytic factor $s\mapsto \tfrac12+\sqrt{(s-\tfrac12)^2+\sin^2(\pi s)}$, which fixes positive integers; the ranks at positive integers have the required positivity in the respective constructions. This keeps the full expression analytic even if the smoothed rank takes a smaller value between integers.

## Restricted obstructions without a recurrence assumption

Given a candidate restricted interpolant, form the definable tail germ $A(x)=\log(F(x)-F(x-1))/\log x$. Positivity of the difference follows on a tail because it is definable and positive at all large integers. Then $A(n)=a_n$.

1. If $a_n=c$ infinitely often but also $a_n\ne c$ infinitely often, then $A-c$ would have arbitrarily large zeros without vanishing on a tail, contradicting o-minimality. In particular this applies to each sparse example above with genuinely different exponents infinitely often.
2. If $a_n=O(n^m)$ for a nonnegative integer $m$, the definable $(m+1)$-st forward difference of $A$ has eventual fixed sign or is identically zero. If it is not zero, its integer values eventually all have magnitude at least 1. Repeated discrete summation then forces magnitude $\Omega(n^{m+1})$ for $a_n$: the accumulated contributions from the fixed-sign differences have magnitude at least a binomial coefficient of degree $m+1$, while initial differences contribute a polynomial of degree at most $m$. Thus the difference vanishes at all large integers and $a_n$ is eventually polynomial. The [polynomial-recurrence obstruction](rational-diagonal-exponent-self-power-sums.md) forces that polynomial to be constant. Conversely an eventually constant exponent gives a polynomial summation formula plus a constant on the integer tail.

The author thanks OpenAI's GPT for assistance with developing and checking the arguments and preparing this note.
