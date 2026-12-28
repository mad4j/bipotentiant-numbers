# Bipotentiant Numbers

Definition (Bipotentiant Numbers).

Let $n$ be a positive integer with decimal representation

```math
n = \sum_{j=0}^{k-1} d_j \cdot 10^{j},
```

where $`d_j \in \{0, 1, \dots, 9\}`$ are its digits, $`d_0`$ is the units digit and $`d_{k-1} \neq 0`$. Define

```math
S(n) = \sum_{j=0}^{k-1} d_j^{\,j+1}
```

and

```math
P(n) = \prod_{j=0}^{k-1} d_j^{\,j+1}.
```

We call $n$ a **bipotentiant number** if

```math
n = S(n) + P(n).
```

Equivalently,

```math
n = \sum_{j=0}^{k-1} d_j^{\,j+1} + \prod_{j=0}^{k-1} d_j^{\,j+1}.
```

The exponents are consecutive positive integers $1, 2, \dots, k$, assigned to the digits from right to left, starting with exponent $1$ for the units digit.

For example, $19$ is bipotentiant because

```math
(9^1 + 1^2) + (9^1 \times 1^2) = 10 + 9 = 19.
```

In base 10, the first six bipotentiant numbers (including $0$) are:

```math
0,\ 19,\ 24,\ 51,\ 1343,\ 1721.
```

## Usage

Run the module directly to list all bipotentiant numbers up to a limit:

```bash
python bipotentiant_numbers.py 1000
```
