# An Abel–Plana Integral for Finite Self-Power Sums

Let \(f(z)=\exp(z\operatorname{Log}z)\) on the right half-plane, with the principal logarithm. For real \(x>0\), define
\[
F(x)=\int_0^\infty \tanh(\pi t)\,\operatorname{Im} f(x+it)\,dt.
\]
Then for each integer \(n\ge 0\),
\[
\sum_{k=1}^{n}k^k=F\!\left(n+\tfrac12\right)-F\!\left(\tfrac12\right).
\]
This is an application of the midpoint form of Abel–Plana summation. The contour argument also shows that the right-hand side, with \(n\) replaced by a real variable, is an antidifference.

## Convergence and analyticity

For \(z=u+iv\) with \(0<a\le u\le b\),
\[
|f(z)|=|z|^u e^{-v\arg z}
   =O_{a,b}\!\left((1+|v|)^b e^{-\pi |v|/2}\right)
   \quad (|v|\to\infty).
\]
Indeed, for \(v\ne0\), \(v\arg z=|v|(\pi/2-\arctan(u/|v|))\ge \pi |v|/2-b\). The integral is absolutely convergent. On the real axis its imaginary-part factor equals \((f(x+it)-f(x-it))/(2i)\), by conjugation. Replacing the imaginary-part factor by that expression gives a holomorphic extension in \(x\) to \(\Re x>0\) by locally uniform convergence.

## A unit-step contour

Fix a real \(a>0\). Integrate
\[
-f(z)\tan(\pi(z-a))
\]
counterclockwise over a rectangle with vertical sides at \(a\) and \(a+1\) and horizontal sides at imaginary parts \(\pm R\). The only pole inside is \(z=a+\tfrac12\), with residue \(f(a+\tfrac12)/\pi\). The horizontal integrals vanish as \(R\to\infty\), by the decay estimate and the boundedness of the tangent on those sides for large \(R\).

On each vertical side \(z=c+it\), the tangent is \(i\tanh(\pi t)\), so the upward integral tends to
\[
\int_{-\infty}^{\infty}\tanh(\pi t) f(c+it)\,dt = 2iF(c).
\]
The right side is traversed upward and the left side downward. The residue theorem gives
\[
F(a+1)-F(a)=f(a+\tfrac12).
\]
Taking \(a=k-\tfrac12\) for \(k=1,\ldots,n\) and summing proves the formula. More generally,
\[
G(x)=F(x+\tfrac12)-F(\tfrac12)
\qquad\text{satisfies}\qquad
G(x+1)-G(x)=(x+1)^{x+1}
\]
for all real \(x>0\). This integral representation is distinct from a finite elementary expression: it gives an analytic real-variable antidifference and does not contradict the nonexistence of an elementary analytic antidifference.

## Reference

G. V. Milovanović, *Methods for the computation of slowly convergent series and finite sums based on Gauss–Christoffel quadratures*, Jaén Journal on Approximation **6** (2014), 37–68, [p. 43 (midpoint summation formula)](https://www.mi.sanu.ac.rs/~gvm/radovi/Galleys-2-Milovanovic.pdf#page=7).
