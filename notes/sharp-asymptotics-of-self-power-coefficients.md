# Sharp Growth of the Asymptotic Coefficients of Finite Self-Power Sums

**ZL · Research note**

Write $S_n=\sum_{k=1}^n k^k$. The [nondefinability preprint](../preprints/Nondefinability_of_Finite_Self_Power_Sums_ZL.pdf) establishes the ordinary asymptotic expansion $S_n/n^n\sim\sum_{N\ge0}c_N n^{-N}$ and shows that its radius of convergence is zero. This note determines the asymptotic size of $c_N$, including its multiplicative constant.

## Main result

Let $s=s_N>0$ solve $N=s(1+\log s)$, and let $\sigma=\sqrt{s/(\log s+2)}$. Define
$$
g(y)=\frac{1}{2\pi}\int_{\mathbb R}
 e^{-\pi |v|/2-i v\log |v|-ivy}\,dv ,
$$
with $v\log|v|=0$ at zero. Then
$$
c_N\sim \frac{\sqrt{2\pi}\,g(0)}{\sqrt{s(\log s+2)}}\,
            \exp\bigl((N-s)\log s\bigr).
$$
Numerically $g(0)\approx0.1788541607$. The contributions to $c_N$ are centered at $j=s\sim N/\log N$, with Gaussian width $\sigma\sim\sqrt N/\log N$. More precisely, after normalization by $c_N$, the mass of the terms with $(j-s)/\sigma$ in any fixed interval converges to the standard normal probability of that interval.

Equivalently, with $w=W(eN)=1+\log s$, where $W$ here denotes the positive Lambert function,
$$
c_N\sim\sqrt{2\pi}\,g(0)\sqrt{\frac{w}{N(w+1)}}\,
       \exp\!\left(N\left(w-2+\frac1w\right)\right).
$$
In particular $\log c_N=N\log N-N\log\log N-N+o(N)$.

## Proof

### 1. A compound-Poisson coefficient formula

The earlier expansion gives
$$
\sum_{N\ge0}c_Nt^N
 =1+\sum_{j\ge1}t^j\exp\!\left[
 -j+\sum_{r\ge1}\frac{j^{r+1}t^r}{r(r+1)}
 \right]
$$
as a formal series. Put $a_r=1/(r(r+1))$ for $r\ge1$, so that $\sum_r a_r=1$, and let $p_j(k)$ be the probability that the sum of a Poisson($j$) number of independent jumps with probabilities $a_r$ equals $k$. Its generating function is
$$
\sum_{k\ge0}p_j(k)z^k=e^{jL(z)},\qquad
L(z)=\sum_{r\ge1}a_r(z^r-1)
    =(z^{-1}-1)\log(1-z).
$$
The last expression has a removable singularity at zero; the series is absolutely convergent on the unit circle. Substituting $z=jt$ in the $j$-th term yields the exact identity
$$
c_N=\sum_{j=1}^N j^{N-j}p_j(N-j)\qquad(N\ge1).
$$

### 2. A uniform local limit

For $\theta\to0$, $\log(1-e^{i\theta})=\log|\theta|-i\,\operatorname{sgn}(\theta)\pi/2+O(|\theta|)$. Consequently,
$$
L(e^{i\theta})=-\frac{\pi}{2}|\theta|-i\theta\log|\theta|
 + O\!\left(\theta^2(1+|\log|\theta||)\right).
$$
There is an absolute $b>0$ such that $\Re L(e^{i\theta})\le-b|\theta|$ on $[-\pi,\pi]$: the expansion proves it near zero, and away from zero the real series is strictly negative, already by the term $a_1(\cos\theta-1)$. Fourier inversion, then $v=j\theta$, gives
$$
j p_j(k)=\frac1{2\pi}\int_{-\pi j}^{\pi j}
 \exp\!\left(jL(e^{iv/j})-iv\log j\right)
 e^{-iv(k/j-\log j)}\,dv.
$$
The first exponential, extended by zero off the interval of integration, converges pointwise to $\exp(-\pi|v|/2-iv\log|v|)$ and has modulus at most $e^{-b|v|}$. Thus the convergence is in $L^1$, and
$$
\sup_{k\in\mathbb Z}\left|j p_j(k)-g(k/j-\log j)\right|\longrightarrow0.
$$
The same domination in the inversion formula gives $p_j(k)\le C/j$ uniformly for all $k,j\ge1$, also for $k=0$. The integral defining $g$ makes it continuous. Its value $g(0)$ is strictly positive: with $a=\pi/2$, pair the two half-lines and bound $\cos(v\log v)\ge1/2$ on $[0,1]$ and $\cos(v\log v)\ge-1$ thereafter. Then
$$
\pi g(0)\ge \frac{1-3e^{-a}}{2a}>0.
$$

### 3. The saddle and the Gaussian window

Put $f_N(u)=(N-u)\log u$. It is strictly concave and has its maximum at $s$; in fact
$$
 f_N'(u)=N/u-1-\log u,\qquad
 f_N''(s)=-(\log s+2)/s=-\sigma^{-2}.
$$
Uniformly for $|j-s|\le A\sigma$ with $A$ fixed, Taylor's theorem gives $f_N(j)=f_N(s)-(j-s)^2/(2\sigma^2)+o(1)$. The error follows from $f_N'''(u)=2N/u^3+1/u^2$ and $\sigma^3\sup_{[s/2,2s]}|f_N'''|=O(1/\sqrt{s\log s})$. In the same window,
$$
(N-j)/j-\log j=f_N'(j)=O_A(1/\sigma)\longrightarrow0.
$$
By the uniform limit in Section 2, $p_j(N-j)=(g(0)+o(1))/s$ uniformly in the window. The sum there, divided by $e^{f_N(s)}\sigma/s$, converges by a Riemann sum to $g(0)\int_{-A}^A e^{-y^2/2}\,dy$.

For $j\in[s/2,2s]$, the magnitude of $f_N''$ is at least a fixed constant times $\sigma^{-2}$. Its value at the interval endpoints forces $f_N(j)\le f_N(s)-c s(\log s+2)$ for $j$ outside that interval, by concavity and monotonicity on either side of $s$. Hence those outside terms are negligible, using $p_j(k)\le C/j$ and $\sum_{j\le N}1/j=O(\log N)$. Inside $[s/2,2s]$ but outside the central window, the quadratic bound and $p_j(k)\le2C/s$ bound the normalized sum by a constant times a Gaussian tail in $A$. Letting $A\to\infty$ proves the main formula. Restricting the Riemann sum to a fixed interval proves the localization statement.

## Numerical check

The coefficients can be computed without cancellation by the recurrence $q_{j,0}=1$, $q_{j,r}=(j/r)\sum_{k=1}^r q_{j,r-k}/(k+1)$, where $q_{j,r}=e^j p_j(r)$. Dividing the resulting $c_N$ by the claimed equivalent gives approximately 1.00202709, 1.00099558, 1.00049021, and 1.00024188 at $N=50,100,200,400$, respectively. These are checks, not substitutions for the estimates above.

The author thanks OpenAI's GPT for assistance with deriving, checking, and preparing the argument.
