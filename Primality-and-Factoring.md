# Primality Testing and Integer Factoring

Public key systems like RSA, ElGamal, and Diffie-Hellman all need large prime numbers, and their security depends on factoring big composite numbers being slow. I split those algorithms between `cryptomath.py` (primality tests and random prime generation) and `factoring.py` (the composite factoring methods).

## Primality Testing and `random_prime` (`cryptomath.py`)

We covered three different primality tests in class, and I implemented all three so you can compare them directly:

`is_prime_trial(n)` checks every divisor from $2$ up to $\sqrt{n}$. It never gets an answer wrong, which makes it great for small numbers, though $O(\sqrt{n})$ gets too slow once numbers grow large. `is_prime_fermat(n)` uses Fermat's Little Theorem: if $n$ is prime and $\gcd(a, n) = 1$, then:

$$
a^{n - 1} \equiv 1 \pmod{n}
$$

Checking bases $(2, 3, 5, 7, 11, 13)$ catches most composites right away, except for Carmichael numbers like $561 = 3 \cdot 11 \cdot 17$, which pass Fermat's congruence for every coprime base even though they are composite.

`is_prime_miller_rabin(n)` fixes that hole. It factors out powers of $2$ so $n - 1 = 2^r \cdot d$ with $d$ odd, and then for random bases $a$, checks whether $a^d \equiv 1 \pmod{n}$ or whether squaring $a^d$ up to $r - 1$ times ever hits $-1 \pmod{n}$:

$$
a^d \equiv 1 \pmod{n} \quad \text{or} \quad a^{2^j d} \equiv n - 1 \pmod{n} \text{ for some } 0 \le j < r
$$

Modulo a prime, $1$ only has the trivial square roots $1$ and $-1$, so Carmichael numbers get caught. Running `rounds = 40` puts the false positive chance below $4^{-40}$. `is_prime(n)` ties them together by using trial division up to `SWITCH_POINT = 10000` and Miller-Rabin past that.

To build $b$-bit primes ($b \ge 2$), `random_prime(b)` picks a random integer in $[2^{b-1}, 2^b - 1]$ (making sure the top bit is set so it actually has $b$ bits), forces it odd, and walks up by $2$ (wrapping back to the bottom of the range if it hits the top) until `is_prime` passes. (The project spec says $2^{b+1}-1$ and $2^b-1$, which looks like a typo for $2^{b-1}$ and $2^b - 1$, so I used the standard $b$-bit range.)

## Factoring Composite Numbers (`factoring.py`)

`cryptomath.factor(n, method)` factors a known composite $n > 1$ after stripping any factors of $2$. Each of the four solvers targets a different kind of composite:

`fermat` writes $n = x^2 - y^2 = (x - y)(x + y)$ by starting at $x = \lceil \sqrt{n} \rceil$ and scanning upward until $x^2 - n$ is a perfect square. That makes it fast whenever the two prime factors are close to $\sqrt{n}$. `pollard_rho` (the default) runs Floyd's cycle finding walk over $`x_{i+1} = (x_i^2 + c) \bmod n`$ and takes $\gcd(|x - y|, n)$ in batches every 128 steps; whenever the sequence loops mod a factor $p$ before looping mod $n$, the gcd splits $n$. `pollard_pminus1` multiplies small primes into an exponent $M$ (up to $1000$) and checks $\gcd(b^M - 1, n)$, which splits $n$ quickly if one factor $p$ has a smooth $p - 1$ made of small primes.

For larger balanced semiprimes where those three fall short, `quadratic` runs the Quadratic Sieve. It picks a smoothness bound $B$ (`_qs_smoothness_bound`), collects primes $p \le B$ where $n$ is a quadratic residue (`_qs_factor_base`), and uses Tonelli-Shanks (`_qs_tonelli_shanks`) to solve $r^2 \equiv n \pmod{p}$. Knowing $\pm r \bmod p$ lets `_qs_collect_relations` sieve $Q(x) = x^2 - n$ starting at $\lfloor \sqrt{n} \rfloor + 1$ in jumps of $p$ instead of trial dividing every number. Any $Q(x)$ that divides all the way down to $1$ is $B$ smooth. Then `_qs_gf2_dependencies` runs Gaussian elimination over $\text{GF}(2)$ on the exponent parity bitmasks to find subsets whose product gives a congruence of squares $X^2 \equiv Y^2 \pmod{n}$, and `_qs_extract_factor` takes $\gcd(X - Y, n)$ to split $n$. (Prime powers fall back to `prime_factors` since none of these split a single prime power.)

In `0. Math tools`, you can run `5. factor`, `6. is_prime` (which displays results from all three primality tests, skipping trial division above $10^{12}$ so it stays fast), and `7. random_prime`.

```python
from cipher_toolkit import cryptomath

# Carmichael number 561 fools Fermat, caught by Trial Division and Miller-Rabin
cryptomath.is_prime_trial(561)                 # False (3 * 11 * 17)
cryptomath.is_prime_fermat(561)                # True
cryptomath.is_prime_miller_rabin(561, seed=1)  # False
cryptomath.is_prime(561)                       # False

# Factoring examples across all four solvers
cryptomath.factor(299, "fermat")                   # [13, 23]
cryptomath.factor(97 * 59, "pollard_pminus1")      # [59, 97]  (97 - 1 = 96 = 2^5 * 3)
cryptomath.factor(104729 * 104743, "pollard_rho")  # [104729, 104743]
cryptomath.factor(104729 * 104743, "quadratic")    # [104729, 104743]
```
