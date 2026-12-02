# ElGamal Encryption (`elgamal.py`)

ElGamal is the discrete-log public-key cipher I implemented to cover the discrete logarithm requirement. While RSA gets its security from factoring $n = p \cdot q$, ElGamal works inside the multiplicative group $`\mathbb{Z}_p^*`$ mod a prime $p$ and relies on the Discrete Logarithm Problem being hard.

## How It Works

To generate keys (`generate_keypair(bit_size)`), you pick a `bit_size`-bit prime $p$ using `random_prime`, find a primitive root $g$ mod $p$ using `primitive_root`, pick a random private exponent $x \in \{1, \cdots, p - 2\}$, and compute $h \equiv g^x \pmod{p}$. The public key is $(p, g, h)$ and the private key is $x$.

When encrypting a message $M$, `ElGamal.encrypt` maps it into the group with $m = M \bmod p$, picks a brand new random ephemeral exponent $y \in \{1, \cdots, p - 2\}$, and outputs a two-part ciphertext `"c1=...,c2=..."`:

$$
c_1 \equiv g^y \pmod{p}, \qquad c_2 \equiv m \cdot h^y \pmod{p}
$$

The nice thing about picking a fresh random $y$ every time is that encrypting the same message twice gives two completely different ciphertexts, unlike textbook RSA. To decrypt, `ElGamal.decrypt` uses the private key $x$ to rebuild the same masking secret $`s \equiv c_1^x \equiv (g^y)^x \equiv h^y \pmod{p}`$, computes $s^{-1} \bmod p$ with `find_mod_inverse`, and recovers $m$:

$$
m \equiv c_2 \cdot s^{-1} \pmod{p}
$$

Without knowing $x$ or $y$, recovering $m$ requires solving the discrete log problem, so `can_crack()` is `False`.

## CLI Usage and Limitations

In the CLI (`9. ElGamal`), you can paste `p g h x` or leave the prompt blank to generate a 16-bit keypair. `ElGamalConfig` checks that $p$ is prime and $g$ is a primitive root mod $p$. Messages are passed as non-negative decimal integers, and since `encrypt` reduces $m = M \bmod p$, any integer $M \ge p$ wraps around mod $p$. Notice also that ElGamal ciphertexts are twice as big as the message because every encryption outputs both $`c_1`$ and $`c_2`$.

```python
from cipher_toolkit import elgamal

# Small-group example (p=23, g=5, x=6 -> h=8)
# With ephemeral y=8: c1 = 5^8 mod 23 = 16, h^8 = 8^8 mod 23 = 4, c2 = 14*4 mod 23 = 10
cfg = elgamal.ElGamalConfig(p=23, g=5, h=8, x=6)
ct = elgamal.elgamal.encrypt("14", cfg)        # outputs "c1=...,c2=..." (changes each call)
pt = elgamal.elgamal.decrypt(ct, cfg)          # "14"
pt_fixed = elgamal.elgamal.decrypt("c1=16,c2=10", cfg)  # "14"

# Generated 32-bit keypair
p, g, h, x = elgamal.generate_keypair(32)
pub = elgamal.ElGamalConfig(p=p, g=g, h=h)
priv = elgamal.ElGamalConfig.from_keypair(p, g, h, x)
ct2 = elgamal.elgamal.encrypt("123456", pub)
pt2 = elgamal.elgamal.decrypt(ct2, priv)       # "123456"
```
