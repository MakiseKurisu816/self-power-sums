# Finite Self-Power Sums

**Original self-power sum preprint (v2, December 20, 2026)**  
**Elementary Interpolation and Nonexistence Theorems for Finite Self-Power Sums**  
**Author:** ZL · English · 7 pages

[Read the PDF](preprints/Self_Power_Sums_Elementary_Interpolation_and_Nonexistence_ZL.pdf) · [Download the PDF](https://raw.githubusercontent.com/MakiseKurisu816/self-power-sums/main/preprints/Self_Power_Sums_Elementary_Interpolation_and_Nonexistence_ZL.pdf)

This manuscript consolidates and supersedes the two separate v1 preprints. It is a preprint and has not been peer reviewed.

## Main results

- A fixed elementary expression, real analytic on the positive real axis, that agrees with $S_n=\sum_{k=1}^n k^k$ at every positive integer.
- Nonexistence of an elementary solution, analytic on a real tail, to $F(x+1)-F(x)=(x+1)^{x+1}$ on that tail.
- Nonexistence of a fixed elementary interpolant for the narrower function class specified in the paper, which allows trigonometric functions with eventually bounded arguments.

The revision proves the global real-analytic domain of the auxiliary digit-sum interpolant, expands the base and modular arguments, and includes a reproducible exact-integer verification for $n=1,\ldots,5$ without materializing the packed integers. It also explains why unrestricted trigonometric arguments affect the integer-interpolation restriction but do not give a real-variable antidifference. The paper acknowledges assistance from OpenAI's GPT.

The sequence is [OEIS A001923](https://oeis.org/A001923). No priority claim is made.

## Companion preprint: quadratic exponents (v1, December 20, 2026)

**Elementary Interpolation and Antidifference Obstructions for Quadratic-Exponent Self-Power Sums**  
**Author:** ZL · English

[Read the PDF](preprints/Quadratic_Exponent_Self_Power_Sums_ZL.pdf) · [Download the PDF](https://raw.githubusercontent.com/MakiseKurisu816/self-power-sums/main/preprints/Quadratic_Exponent_Self_Power_Sums_ZL.pdf)

This companion constructs a fixed elementary interpolant for $\sum_{k=1}^n k^{k^2}$ using a baseline subtraction that isolates the square-index slice of a packed array. It also proves that the corresponding real-tail difference equation has no analytic differentially algebraic solution and rules out integer interpolation for the restricted trigonometric class specified in the paper. The paper includes Python code for exact integer verification and acknowledges assistance from OpenAI's GPT. It has not been peer reviewed.

## Companion preprint: variable exponents (v1, December 20, 2026)

**A Uniform Elementary Interpolant for Variable-Exponent Self-Power Sums**  
**Author:** ZL · English · 3 pages

[Read the PDF](preprints/Variable_Exponent_Self_Power_Sums_ZL.pdf) · [Download the PDF](https://raw.githubusercontent.com/MakiseKurisu816/self-power-sums/main/preprints/Variable_Exponent_Self_Power_Sums_ZL.pdf)

This companion gives a single elementary interpolation construction for finite self-power sums with positive integer-valued polynomial exponents and with exponent $2^k$. It also rules out real-analytic, differentially algebraic antidifferences on a real tail for every nonconstant entire exponent that is real on the real axis. It acknowledges assistance from OpenAI's GPT and has not been peer reviewed.

## Supplementary note: the Abel–Plana integral

[An Abel–Plana Integral for Finite Self-Power Sums](notes/abel-plana-self-power-sums.md) gives a contour proof of the integral representation and its real-variable difference identity.

## Research note: rational-diagonal exponents

[Elementary Interpolation for Self-Power Sums with Rational-Diagonal Exponents](notes/rational-diagonal-exponent-self-power-sums.md) gives unrestricted interpolation for every positive-integer rational-diagonal exponent sequence, and an exact restricted classification for every exponent sequence satisfying a polynomial-coefficient linear recurrence, including all rational diagonals and algebraic generating functions.

## Research notes beyond rational diagonals

- [Elementary interpolation for factorial exponents](notes/factorial-exponent-self-power-sums.md) treats integer-valued factorial combinations and proves a restricted obstruction for a single polynomial factorial argument.
- [Sparse exponents and two restricted interpolation obstructions](notes/sparse-exponent-self-power-sums.md) gives fixed and variable sparse-exponent constructions and proves the bounded-growth and recurring-value obstructions.

## Preprint: nested factorial exponents (v1, December 20, 2026)

**A Two-Sided Interpolation Theorem for Self-Power Sums with Nested Factorial Exponents**  
**Author:** ZL · English · 5 pages

[Read the PDF](preprints/Nested_Factorial_Exponent_Self_Power_Sums_ZL.pdf) · [Download the PDF](https://raw.githubusercontent.com/MakiseKurisu816/self-power-sums/main/preprints/Nested_Factorial_Exponent_Self_Power_Sums_ZL.pdf)

For positive integer exponent sequences given by a fixed expression using rational operations and factorials, including finitely nested factorials, the paper constructs an unrestricted elementary interpolant and gives the exact eventual-constancy criterion in the restricted class. The construction uses a weighted integer-constraint count; the obstruction uses Gamma definability and independent logarithmic monodromies. The preprint acknowledges assistance from OpenAI's GPT and has not been peer reviewed.

## Preprint: nondefinability of finite self-power sums (v1, December 20, 2026)

**Finite Self-Power Sums Have No Definable Interpolant in the Real Analytic-Exponential Field**  
**Author:** ZL · English · 2 pages

[Read the PDF](preprints/Nondefinability_of_Finite_Self_Power_Sums_ZL.pdf) · [Download the PDF](https://raw.githubusercontent.com/MakiseKurisu816/self-power-sums/main/preprints/Nondefinability_of_Finite_Self_Power_Sums_ZL.pdf)

This short paper rules out every interpolant definable in the real field with restricted analytic functions and exponentiation, not just restricted elementary expressions. The normalized partial sums force a divergent ordinary asymptotic expansion. The result also rules out a definable real-tail antidifference. The preprint acknowledges assistance from OpenAI's GPT and has not been peer reviewed.

## Research note: sharp growth of the asymptotic coefficients

[Sharp Growth of the Asymptotic Coefficients of Finite Self-Power Sums](notes/sharp-asymptotics-of-self-power-coefficients.md) gives a full asymptotic equivalent with its constant and proves Gaussian localization of the contributing shifts around $N/\log N$.

## Research note: optimal truncation at integer inputs

[Optimal Truncation of the Self-Power Sum Expansion](notes/optimal-truncation-of-self-power-sums.md) determines the central error profile and the leading displacement of the best truncation from the least-term position.
