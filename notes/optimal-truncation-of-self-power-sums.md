# Optimal Truncation of the Self-Power Sum Expansion

**ZL · Research note**

Let $S_n=\sum_{k=1}^n k^k$, and let $c_N$ be the coefficients of the normalized asymptotic expansion in the [sharp coefficient note](sharp-asymptotics-of-self-power-coefficients.md). Define the signed, unnormalized error
$$
 E_n(N)=n^n\sum_{\ell=0}^{N}c_\ell n^{-\ell}-S_n,\qquad
 N_0=n(1+\log n),\qquad \tau=\sqrt{n(\log n+2)}.
$$
Let $g(y)$ denote the density from the preceding note, with Fourier inversion convention
$$
g(y)=\frac{1}{2\pi}\int_{\mathbb R}
 e^{-\pi|v|/2-iv\log|v|-ivy}\,dv ,
$$
and put $K=\sqrt{2\pi}\,g(0)>0$.

## Result

For every fixed real $x$,
$$
 E_n(\lfloor N_0+x\tau\rfloor)\longrightarrow
 C_*+K\int_0^x e^{t^2/2}\,dt ,
 \qquad
 C_*=\frac12+\int_0^\infty e^{-\pi v/2}\coth(\pi v)\sin(v\log v)\,dv .
$$
The convergence is locally uniform in $x$. The integral converges, and numerical quadrature gives $C_*\approx0.28974672$ and $K\approx0.44832090$. The strictly increasing limit has a unique zero $x_*\approx-0.60688738$. Consequently the first nonnegative error occurs at
$$
 N_{\rm cross}=n(1+\log n)+(x_*+o(1))\sqrt{n(\log n+2)}.
$$
The indices adjacent to this crossing contain a best integer truncation, and its unnormalized absolute error is $O(1/\tau)$. This is an upper bound, not a positive lower bound for the error after optimal rounding.

## Proof

### 1. Row decomposition and a quantitative local limit

Use the probabilities $p_j(r)$ and the logarithmic characteristic exponent
$$
 L(z)=\sum_{q\ge1}\frac{z^q-1}{q(q+1)}
     =(z^{-1}-1)\log(1-z)
$$
from the sharp coefficient note. Thus $c_\ell=\sum_{j=1}^\ell j^{\ell-j}p_j(\ell-j)$ for $\ell\ge1$. For $1\le j<n$, the complete $j$-th row at $1/n$, multiplied by $n^n$, sums to $(n-j)^{n-j}$; the row $j=0$ gives $n^n$ and cancels. Rows $j\ge n$ occur only in the formal truncation, not in $S_n$.

For the moment take $N=\lfloor N_0\rfloor$. Set $R=N-j$, $f(u)=(N-u)\log u$, and $A_j=\exp(f(j)-f(n))$. The signed contribution of a row is
$$
 \begin{cases}
 -A_j\displaystyle\sum_{h\ge1}(j/n)^h p_j(R+h),&1\le j<n,\\[4pt]
 \displaystyle\sum_{r=0}^{N-n}p_n(r),&j=n,\\[4pt]
 A_j\displaystyle\sum_{h=0}^{R}(n/j)^h p_j(R-h),&n<j\le N .
 \end{cases}
$$
These formulas follow by evaluating the $r$-th term of row $j$, whose unnormalized weight is $n^{n-j}(j/n)^r p_j(r)$.

We need the following uniform version of the preceding local limit:
$$
 \sup_{r\in\mathbb Z}
 \left|j p_j(r)-g(r/j-\log j)\right|=O(\log j/j)
 \qquad (j\to\infty).
$$
Indeed, in the Fourier inversion after scaling $v=j\theta$, the centered exponent differs from $-\pi|v|/2-iv\log|v|$ by $O(v^2(1+\log j+|\log|v||)/j)$ for $0<|v|\le\sqrt j$. Both exponentials have modulus at most $e^{-b|v|}$ for a fixed $b>0$, by the estimates of the preceding note. The same bound applies along the straight segment between the two exponents, so their integrated difference on that range is $O(\log j/j)$. The two remaining tails are exponentially small. Fourier inversion then gives the stated uniform error. The integral for $g$ also gives a global Lipschitz bound and boundedness.

### 2. Pairing the rows at the center

Write $\sigma=n/\tau=\sqrt{n/(\log n+2)}$ and $y_j=R/j-\log j=f'(j)$. On $j\in[n/2,3n/2]$, Taylor's theorem and concavity give
$$
 A_j\le C e^{-b(j-n)^2/\sigma^2},\qquad
 |y_j|\le C\left(n^{-1}+|j-n|/\sigma^2\right).
$$
Here $f'(n)=O(1/n)$ and $-f''(u)\asymp\sigma^{-2}$ throughout the interval. Outside it, $A_j\le e^{-c n\log n}$ by concavity and the loss at the two endpoints. Those outside rows contribute $o(1)$, since each geometric factor in its own sum is at most one and the probabilities sum to one.

Pair the two rows $j=n+m$ and $j=n-m$ for each $1\le m\le n/2$. Replace their probabilities using the quantitative local limit. The two geometric sums have the exact normalizations
$$
 \frac{1}{n+m}\sum_{h\ge0}\left(\frac{n}{n+m}\right)^h
 =\frac1m
 =\frac{1}{n-m}\sum_{h\ge1}\left(\frac{n-m}{n}\right)^h.
$$
Accordingly the total error of the probability replacement is $O((\log n)/n\sum_{m\le n/2}1/m)=o(1)$. In the positive row the upper limit $h\le R$ may now be extended to infinity: since $R\gg n\log n$ and $\log(j/n)\gg m/n$ on these rows, the added geometric tail is $O(n^{-c m}/m)$, summable to $o(1)$.

Subtract $A_j g(y_j)/m$ from each unsigned row after the replacement. The resulting term is bounded by $C A_j/m^2$, from the Lipschitz bound and the first moment of its geometric weights. For the two leading terms, replacing $g(y_j)$ by $g(0)$ produces total $o(1)$: sum $C A_j|y_j|/m$ and use the displayed Gaussian bound. Finally
$$
 \sum_{1\le m\le n/2}
 \frac{|A_{n+m}-A_{n-m}|}{m}
 =O(\sigma/n)=o(1).
$$
For this last estimate, the difference of the logarithms is $O(m/n+m^3/(n\sigma^2))$ by Taylor's theorem and $\sup|f'''|=O(1/(n\sigma^2))$. The difference of the exponentials is bounded by the maximum of their Gaussian bounds times that logarithmic difference. Summation gives the estimate.

For each fixed $m$, $A_{n\pm m}\to1$ and $y_{n\pm m}\to0$. The row sums with the replaced probabilities become Riemann sums on the $h/j$ scale, with a dominating geometric tail. The limits of the positive and unsigned negative rows are respectively
$$
 \int_0^\infty e^{-mu}g(-u)\,du,\qquad
 \int_0^\infty e^{-mu}g(u)\,du.
$$
The paired residuals are dominated by $C/m^2$ after removal of the leading terms, which cancel in the sum up to $o(1)$. The center row converges to $G(0)=\int_{-\infty}^{0}g(y)\,dy$, by the characteristic-function convergence used to obtain the local limit and continuity of the limiting density. Hence
$$
 \lim_{n\to\infty} E_n(\lfloor N_0\rfloor)
 =G(0)+\int_0^\infty\frac{g(-u)-g(u)}{e^u-1}\,du .
$$
To reduce this to the stated $C_*$, Fourier inversion for the distribution at zero gives $G(0)=\tfrac12+\pi^{-1}\int_0^\infty e^{-\pi v/2}\sin(v\log v)\,dv/v$. It may be justified by integrating the density with an exponential damping factor and letting the damping decrease to zero. Also $\int_0^\infty\sin(vu)/(e^u-1)\,du=\sum_{m\ge1}v/(m^2+v^2)=(\pi\coth(\pi v)-1/v)/2$, by the usual partial fraction expansion for the hyperbolic cotangent. Substituting the inversion formula for $g(-u)-g(u)$ cancels the $1/v$ term. Interchange is valid because the Fourier weight decays exponentially in $v$, $|\sin(vu)|\le vu$ near $u=0$, and the kernel is integrable away from zero. This gives the displayed integral for $C_*$.

### 3. Moving the cutoff

The sharp coefficient asymptotic gives, uniformly for $x$ in a fixed compact interval and $N=\lfloor N_0+x\tau\rfloor$,
$$
 n^{n-N}c_N=\frac{K}{\tau}e^{x^2/2}(1+o(1)).
$$
Indeed the continuous saddle $s_N$ solves $N=s_N(1+\log s_N)$, so the derivative with respect to $N$ of the saddle value $(N-s_N)\log s_N$ is $\log s_N$, and its second derivative at $N_0$ is $1/\tau^2$. The linear term cancels the normalization $n^{n-N}$, and the prefactor tends to $K/\tau$. Summing the increments $E_n(N)-E_n(N-1)=n^{n-N}c_N$ in either direction from $\lfloor N_0\rfloor$ gives the stated locally uniform limit by Riemann sums. Positivity of $c_N$ makes the errors increasing in $N$; the two adjacent errors straddling zero differ by $O(1/\tau)$. This proves the crossing and the best-truncation bound.

The author thanks OpenAI's GPT for assistance with deriving, checking, and preparing the argument.
