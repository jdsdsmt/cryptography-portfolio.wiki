# Diffie-Hellman Key Exchange (`diffie_hellman.py`)

For my first chosen topic outside the mandatory modules, I implemented discrete log Diffie-Hellman key exchange along with SHA-256 key derivation and a Baby-Step Giant-Step discrete log solver.

## How the Exchange Works

Diffie-Hellman lets Alice and Bob agree on a shared secret key over a public channel without sending their private keys across the wire. First, `DHParameters(p, g)` (or `generate_parameters(bit_size, safe=...)`) picks a prime $p \ge 5$ and a primitive root $g$ mod $p$. If `safe=True`, it looks for a safe prime $p = 2q + 1$ where $q$ is also prime, which avoids small prime order subgroups.

Next, `generate_keypair` picks Alice's secret $a$ and computes $A \equiv g^a \pmod{p}$, and Bob picks $b$ and computes $B \equiv g^b \pmod{p}$. They swap $A$ and $B$ publicly, and `compute_shared_secret` calculates both sides' shared secret:

$$
S \equiv B^a \equiv (g^b)^a \equiv g^{ab} \equiv (g^a)^b \equiv A^b \pmod{p}
$$

Finally, since a raw group element $S$ isn't uniformly random across every bit, `derive_key` converts $S$ to big endian bytes and hashes it with our own `sha256_bytes` function to produce $1, \cdots, 32$ symmetric key bytes.

To make sure invalid or trivial keys aren't accepted, `_validate_private_key` keeps private keys in $[2, p - 2]$ excluding $(p - 1) / 2$, and `_validate_peer_public_key` requires received public keys to sit in $[2, p - 2]$ (blocking $1$ and $p - 1$).

## Baby-Step Giant-Step Attack (`discrete_log_bsgs`)

Anyone eavesdropping sees $p, g, A, B$. Recovering $a$ from $A \equiv g^a \pmod{p}$ is the discrete log problem. To show how fast $O(\sqrt{p})$ attacks break small primes compared to brute force, `discrete_log_bsgs(g, target, p)` sets $m = \left\lfloor \sqrt{p - 1} \right\rfloor + 1$ and writes $x = i m + j$, rewriting $g^x \equiv \text{target} \pmod{p}$ as:

$$
g^j \equiv \text{target} \cdot (g^{-m})^i \pmod{p} \qquad (0 \le i, j \le m)
$$

It stores all $m$ baby steps $g^j \bmod p \mapsto j$ in a dictionary, then walks giant steps multiplying `target` by $g^{-m}$ until it hits a value in the table and returns $i m + j$. It is capped at $p$ being 40 bits or less so the table doesn't blow up memory.

In the CLI (`0. Math tools` -> `13. Diffie-Hellman discrete-log key exchange`), you can either automatically generate parameters of any bit size (default `16`) or enter `p g a b` manually.

```python
from cipher_toolkit import diffie_hellman as dh

# Small group textbook exchange (p=23, g=5)
params = dh.DHParameters(23, 5)
alice = dh.generate_keypair(params, private_key=6)    # public key A = 8
bob = dh.generate_keypair(params, private_key=15)     # public key B = 19

s_alice = dh.compute_shared_secret(params, alice.private_key, bob.public_key)  # 2
s_bob = dh.compute_shared_secret(params, bob.private_key, alice.public_key)    # 2
dh.derive_key_hex(s_alice, key_bytes=16)              # "dbc1b4c900ffe48d575b5da5c6380401"

# Recover Alice's private key from A=8 using Baby-Step Giant-Step
dh.discrete_log_bsgs(g=5, target=8, p=23)             # 6

# Safe prime exchange at 32 bits
params32 = dh.generate_parameters(32, safe=True)
a32 = dh.generate_keypair(params32)
b32 = dh.generate_keypair(params32)
assert dh.compute_shared_secret(params32, a32.private_key, b32.public_key) == \
       dh.compute_shared_secret(params32, b32.private_key, a32.public_key)
```
