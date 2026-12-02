# Basic Number Theory (`cryptomath.py` and `diophantine.py`)

Almost every cipher in the repository leans on modular arithmetic, so I put all the shared number theory helpers into `src/cipher_toolkit/cryptomath.py` instead of calling built-in library shortcuts like `math.gcd` or `pow(a, -1, n)`.

## Euclidean Algorithm, Extended GCD, and Diophantine Equations

`gcd(a, b)` computes the greatest common divisor using the Euclidean algorithm: keep replacing `(a, b)` with `(b, a % b)` until `b` hits `0`, and whatever is left in `a` is the gcd. This works because any common divisor of `a` and `b` also divides `a mod b`.

`extended_gcd(a, b)` runs the same division steps while keeping track of the linear combinations `x` and `y` at each step, returning `(g, x, y)` such that `a*x + b*y = g = gcd(a, b)`. That immediately solves two problems we need constantly:

1. **Modular inverses (`find_mod_inverse(a, n)`):** We want `x` such that `a*x ≡ 1 (mod n)`. Running `extended_gcd(a % n, n)` gives `g` and `x`. If `g != 1`, `a` and `n` share a factor so no inverse exists (and the function raises `ValueError`). Otherwise `x % n` is the modular inverse in `0 .. n - 1`. (Requires `n >= 2`.)
2. **Linear Diophantine equations (`diophantine.py`):** To solve `a*x + b*y = c` over the integers, a solution exists only if `g = gcd(a, b)` divides `c`. If it does, scaling `(x, y)` from `extended_gcd` by `c // g` gives a particular solution `(x0, y0)`, and every other integer solution is `(x0 + (b // g)*k, y0 - (a // g)*k)` for any integer `k`. In the CLI (`3. Diophantine`), `encrypt` builds the equation satisfied by a point `"x, y"`, `decrypt` solves for the general solution given `c`, and `crack` parses a full equation string like `"3x + 5y = 29"` and lists small solutions.

## Chinese Remainder Theorem (`solve_crt`)

Given congruences `x ≡ r_i (mod n_i)` where all moduli `n_i >= 2` are pairwise coprime (`gcd(n_i, n_j) == 1`), CRT guarantees a single solution `x` modulo `M = n_1 * n_2 * ... * n_k`. For each term, `solve_crt` computes `M_i = M // n_i`, finds `inv = find_mod_inverse(M_i, n_i)` (which acts as `1` mod `n_i` and `0` mod every other modulus), adds `r_i * M_i * inv`, and reduces mod `M`. It checks up front that the lists are non-empty, equal length, all moduli are `>= 2`, and every pair is coprime.

## Euler's Totient and Primitive Roots

`phi(n)` counts how many integers from `1` to `n` are coprime with `n`. Instead of checking `gcd(k, n) == 1` one by one, it gets the distinct prime factors from `prime_factors(n)` and multiplies `n` by `(p - 1) / p` for each distinct prime `p`.

An element `a` is a primitive root mod `n` if its powers `a^1, a^2, ..., a^phi(n)` hit every coprime residue mod `n` (meaning its multiplicative order is `phi(n)`). Not every modulus has primitive roots: `Z_n*` is cyclic only when `n` is `1`, `2`, `4`, `p^k`, or `2 * p^k` for an odd prime `p`, which `has_primitive_root(n)` checks first. To test `primitive_root(a, n)` without computing all `phi(n)` powers, `_has_order` checks `gcd(a, n) == 1` and verifies that `a**(phi(n) // q) != 1 (mod n)` for every prime factor `q` of `phi(n)` (with a fast path using `n - 1` whenever `n` is prime). `smallest_primitive_root(n)` and `all_primitive_roots(n)` return the smallest generator or all `phi(phi(n))` generators.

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
