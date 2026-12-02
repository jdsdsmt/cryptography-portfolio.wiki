# RSA Encryption (`rsa.py`)

RSA was our main public-key system in class. Instead of sharing one secret key ahead of time like AES or DES, you publish a public key `(n, e)` that anyone can use to encrypt messages to you, while keeping the private key `(n, d)` secret so only you can decrypt them.

## How Key Generation, Encryption, and Decryption Work

In `generate_keypair(bit_size, e=65537)`, we draw two distinct `bit_size`-bit primes $p$ and $q$ using `random_prime`, multiply them to get the modulus $n = p \cdot q$, and compute Euler's totient $\varphi(n) = (p - 1)(q - 1)$. Then we pick an odd public exponent $e > 1$ that satisfies $e < \varphi(n)$ and $\gcd(e, \varphi(n)) = 1$, and solve for the private exponent $d \equiv e^{-1} \pmod{\varphi(n)}$ using `find_mod_inverse`:

$$
e \cdot d \equiv 1 \pmod{\varphi(n)}
$$

Once you have the keys, encryption and decryption are both one modular exponentiation over integers $0 \le m < n$:

$$
c \equiv m^e \pmod{n}, \qquad m \equiv c^d \pmod{n}
$$

Because $e \cdot d = 1 + k \varphi(n)$, Euler's theorem (along with CRT mod $p$ and $q$ for any $m$ sharing a factor with $n$) ensures $c^d \equiv m^{ed} \equiv m \pmod{n}$. An attacker who only sees $(n, e)$ would need $\varphi(n)$ to find $d$, which is just as hard as factoring $n$ back into $p$ and $q$.

Because Python's `int` handles arbitrary size out of the box and `cryptomath` (`random_prime`, `gcd`, `find_mod_inverse`) uses Python ints too, RSA works cleanly on keys larger than 64 bits without needing an external `BigInteger` library.

## CLI Usage and Limitations

In the CLI (`10. RSA`), you can paste an existing key (`n e d`, `n e` for encrypt, or `n d` for decrypt), or leave the key prompt blank to generate a fresh 16-bit-prime keypair. Plaintexts and ciphertexts are passed as non-negative decimal integer strings strictly smaller than $n$.

This module implements textbook RSA with no randomized padding (like OAEP), so encrypting the same integer under the same $(n, e)$ always produces the same ciphertext, and `can_crack()` is `False`. Also, `generate_keypair` requires `bit_size >= 4` and an odd $e > 1$ smaller than the largest possible $\varphi(n)$ for that bit length (so for tiny 4-bit primes you have to pass a small $e$ like $3$ or $5$ instead of $65537$).

```python
from cipher_toolkit import rsa

# Textbook RSA keypair (p=61, q=53 -> n=3233, e=17, d=2753)
pub = rsa.RSAConfig(n=3233, e=17)
priv = rsa.RSAConfig(n=3233, d=2753)

ct = rsa.rsa.encrypt("65", pub)    # 65^17 mod 3233 -> "2790"
pt = rsa.rsa.decrypt(ct, priv)     # 2790^2753 mod 3233 -> "65"

ct2 = rsa.rsa.encrypt("42", pub)   # 42^17 mod 3233 -> "2557"
pt2 = rsa.rsa.decrypt(ct2, priv)   # "42"

# Larger 128-bit modulus (from 64-bit primes)
n, e, d = rsa.generate_keypair(64)
cfg = rsa.RSAConfig.from_keypair(n, e, d)
c_big = rsa.rsa.encrypt("12345678901234567890", cfg)
m_big = rsa.rsa.decrypt(c_big, cfg)  # "12345678901234567890"
```
