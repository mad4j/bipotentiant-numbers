# Bipotentiant Numbers

## Abstract

A non-negative integer is called *bipotentiant* if it equals the sum of the positional
powers of its decimal digits plus the product of those same powers. This repository
provides a formal definition, a computer-assisted classification of all such numbers
below $`10^{18}`$, partial analytical results for larger integers, and the Python code
used to reproduce the computations.

## 1. Definition

Let $n \geq 0$ be an integer with decimal representation

```math
n = \sum_{j=0}^{k-1} d_j \cdot 10^{j},
```

where $`d_j \in \{0, 1, \dots, 9\}`$, $`d_0`$ is the units digit and
$`d_{k-1} \neq 0`$ whenever $k > 1$. Define

```math
S(n) = \sum_{j=0}^{k-1} d_j^{\,j+1}, \qquad P(n) = \prod_{j=0}^{k-1} d_j^{\,j+1}.
```

**Definition.** The integer $n$ is *bipotentiant* (in base 10) if

```math
n = S(n) + P(n).
```

Thus the exponents $1, 2, \dots, k$ are assigned to the digits from right to left.

**Example.** The integer $19$ is bipotentiant, since

```math
S(19) + P(19) = (9^1 + 1^2) + (9^1 \cdot 1^2) = 10 + 9 = 19.
```

## 2. Results

**Theorem (computer-assisted).** The bipotentiant numbers $n < 10^{18}$ are precisely

```math
0,\ 19,\ 24,\ 51,\ 1343,\ 1721.
```

**Conjecture.** No bipotentiant number $n \geq 10^{18}$ exists.

The conjecture remains open. The following partial results hold for every
$k$-digit bipotentiant number $n > 0$:

1. no digit of $n$ is equal to $0$;
2. if $k \geq 6$, at least one digit of $n$ is equal to $1$;
3. the number of digits of $n$ different from $1$ is $O(\sqrt{k})$;
4. if $k \geq 28$, the number of digits of $n$ different from $1$ is not exactly one.

Proofs, together with a description of the exhaustive search, are given in the
[formal proof](DIMOSTRAZIONE_FORMALE.md).

## 3. Computational Reproduction

To list the positive bipotentiant numbers not exceeding a given limit (default: 1000):

```bash
python bipotentiant_numbers.py 10000
```

To repeat the exhaustive search over all integers with 2 to 18 digits (the cases
$n = 0$ and $k = 1$ are settled directly in the proof):

```bash
python bound_analysis.py --search
```

The search takes several minutes; reference timings are reported in the formal proof.
