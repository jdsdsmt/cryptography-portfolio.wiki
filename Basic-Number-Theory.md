# Basic Number Theory (`cryptomath.py` and `diophantine.py`)

Almost every cipher in the repository leans on modular arithmetic, so I put all the shared number theory helpers into `src/cipher_toolkit/cryptomath.py` instead of calling built-in library shortcuts like `math.gcd` or `pow(a, -1, n)`.

## Euclidean Algorithm, Extended GCD, and Diophantine Equations

`gcd(a, b)` computes the greatest common divisor using the Euclidean algorithm: keep replacing $(a, b)$ with $(b, a \bmod b)$ until $b$ hits $0$, and whatever is left in $a$ is $\gcd(a, b)$. This works because any common divisor of $a$ and $b$ also divides $a \bmod b$.

`extended_gcd(a, b)` runs the same division steps while keeping track of the linear combinations $x$ and $y$ at each step, returning $(g, x, y)$ satisfying Bezout's identity:

$$
a x + b y = g = \gcd(a, b)
$$

That immediately solves two problems we need constantly:

1. **Modular inverses (`find_mod_inverse(a, n)`):** We want $x$ such that $a x \equiv 1 \pmod{n}$. Running `extended_gcd(a % n, n)` gives $g$ and $x$. If $g \neq 1$, $a$ and $n$ share a factor so no inverse exists (and the function raises `ValueError`). Otherwise $x \bmod n$ is the unique inverse in $\{0, \cdots, n - 1\}$ (requires $n \ge 2$).
2. **Linear Diophantine equations (`diophantine.py`):** To solve $a x + b y = c$ over the integers, a solution exists if and only if $g = \gcd(a, b)$ divides $c$. When $g \mid c$, scaling $(x, y)$ from `extended_gcd` by $c / g$ gives a particular solution $`(x_0, y_0)`$, and every other integer solution has the form:

$$
x = x_0 + \frac{b}{g} k, \qquad y = y_0 - \frac{a}{g} k \qquad (k \in \mathbb{Z})
$$

In the CLI (`3. Diophantine`), `encrypt` builds the equation satisfied by a point `"x, y"`, `decrypt` solves for the general solution given $c$, and `crack` parses a full equation string like `"3x + 5y = 29"` and lists small solutions.

## Chinese Remainder Theorem (`solve_crt`)

Given congruences $`x \equiv r_i \pmod{n_i}`$ where all moduli $`n_i \ge 2`$ are pairwise coprime ($`\gcd(n_i, n_j) = 1`$), CRT guarantees a unique solution $x$ modulo $`M = \prod_{i=1}^k n_i`$. For each term, `solve_crt` computes $`M_i = M / n_i`$, finds the modular inverse $`y_i \equiv M_i^{-1} \pmod{n_i}`$, and builds:

$$
x \equiv \sum_{i=1}^{k} r_i M_i y_i \pmod{M}
$$

It checks up front that the lists are non-empty, equal length, all moduli are $\ge 2$, and every pair is coprime.

## Euler's Totient and Primitive Roots

Euler's totient $\varphi(n)$ counts how many integers from $1$ to $n$ are coprime with $n$. Instead of checking $\gcd(k, n) = 1$ one by one, `phi(n)` gets the distinct prime factors from `prime_factors(n)` and evaluates:

$$
\varphi(n) = n \prod_{p \mid n} \left(1 - \frac{1}{p}\right)
$$

An element $a$ is a primitive root mod $n$ if its powers $`a^1, a^2, \cdots, a^{\varphi(n)}`$ hit every coprime residue mod $n$, meaning its multiplicative order is $\varphi(n)$. Not every modulus has primitive roots: $`\mathbb{Z}_n^*`$ is cyclic only when $n \in \{1, 2, 4, p^k, 2p^k\}$ for an odd prime $p$, which `has_primitive_root(n)` checks first. To test `primitive_root(a, n)` without computing all $\varphi(n)$ powers, `_has_order` checks $\gcd(a, n) = 1$ and verifies that:

$$
a^{\varphi(n) / q} \not\equiv 1 \pmod{n}
$$

for every prime factor $q$ of $\varphi(n)$ (with a fast path using $n - 1$ whenever $n$ is prime). `smallest_primitive_root(n)` and `all_primitive_roots(n)` return the smallest generator or all $`\varphi(\varphi(n))`$ generators.

All of these are reachable under `0. Math tools` (`1. gcd`, `2. extended_gcd`, `3. find_mod_inverse`, `4. prime_factors`, `8. primitive_root`, `9. solve_crt`).

```python
from cipher_toolkit import cryptomath, diophantine

# GCD, extended GCD, and modular inverse
cryptomath.gcd(4883, 4369)          # 257
cryptomath.extended_gcd(240, 46)    # (2, -9, 47) since 240*(-9) + 46*47 = 2
cryptomath.find_mod_inverse(5, 26)  # 21 (5 * 21 = 105 ≡ 1 mod 26)

# Linear Diophantine solver
print(diophantine.diophantine.decrypt("29", diophantine.Config(3, 5)))
# Solution (x, y) = (58, -29)
# General solution: x = 58  + 5k,  y = -29  - 3k   (for any integer k)

# Chinese Remainder Theorem
cryptomath.solve_crt([2, 3, 2], [3, 5, 7])  # (23, 105)

# Euler's totient and primitive roots (both prime and composite moduli)
cryptomath.phi(36)                    # 12
cryptomath.primitive_root(3, 7)       # True
cryptomath.all_primitive_roots(7)     # [3, 5]
cryptomath.primitive_root(2, 9)       # True (n=9 is cyclic with phi(9)=6)
cryptomath.primitive_root(4, 9)       # False (4^3 = 64 ≡ 1 mod 9, so order is 3)
```
