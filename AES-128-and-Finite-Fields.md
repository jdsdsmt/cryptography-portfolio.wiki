# AES-128 and Finite Fields (`aes.py`)

AES-128 is a 10-round substitution-permutation network on 128-bit (16-byte) blocks with a 128-bit key. Unlike DES, every byte is treated as an element of the finite field $\text{GF}(2^8)$, which means polynomials of degree less than 8 with coefficients in $\{0, 1\}$.

## Arithmetic in $\text{GF}(2^8)$ and the S-Box

Adding or subtracting two elements in $\text{GF}(2^8)$ is just bitwise XOR, since $1 + 1 \equiv 0 \pmod{2}$. Multiplication is polynomial multiplication modulo the irreducible AES polynomial:

$$
m(x) = x^8 + x^4 + x^3 + x + 1 \qquad (\text{0x11B})
$$

In `aes.py`, `_xtime` multiplies any byte by $x$ (`0x02`) by shifting left 1 bit and XORing with `0x1B` whenever the high bit (`0x80`) overflows.

Because $x + 1$ (`0x03`) generates every non-zero element in $\text{GF}(2^8)$, `_build_gf_tables` multiplies by $3$ (`_xtime(v) ^ v`) 255 times to precompute `exp` and `log` tables. That lets `MULT` precompute the entire $256 \times 256$ multiplication table and gives the multiplicative inverse of any non-zero byte $a$:

$$
a \cdot b = \text{exp}[(\log[a] + \log[b]) \bmod 255], \qquad a^{-1} = \text{exp}[(255 - \log[a]) \bmod 255]
$$

To build `SBOX`, `_build_sbox` takes each byte's $\text{GF}(2^8)$ inverse (mapping $0 \mapsto 0$) and passes it through a bit-mixing affine transform plus `0x63`. That keeps the S-box non-linear and ensures no byte maps to itself or its complement.

## Rounds, State Layout, and Key Schedule

AES stores each 16-byte block as a $4 \times 4$ column-major grid (`4 * row + col`). `_round_keys` expands the 16-byte key into 44 words (176 bytes = eleven 16-byte round keys) by rotating and S-box substituting every 4th word (`_rot_word`, `_sub_word`), XORing in the round constant `RCON`, and XORing with the word 4 slots back.

Encryption starts with `AddRoundKey` (XORing round key 0), runs 9 full rounds of `SubBytes` (lookup in `SBOX`), `ShiftRows` (rotating row $r$ left by $r$), `MixColumns` (multiplying each 4-byte column by the fixed $\text{GF}(2^8)$ matrix below using `MULT` and `np.bitwise_xor.reduce`), and `AddRoundKey`, and then finishes round 10 without `MixColumns`:

$$
\begin{bmatrix}
2 & 3 & 1 & 1 \\
1 & 2 & 3 & 1 \\
1 & 1 & 2 & 3 \\
3 & 1 & 1 & 2
\end{bmatrix}
$$

Decryption runs the inverse operations (`InvShiftRows`, `InvSubBytes`, `AddRoundKey`, and `InvMixColumns` using matrix entries $14, 11, 13, 9$) with the round keys in reverse.

In the CLI (`6. AES`), both the message and the 128-bit key are hex strings. Messages must be exact multiples of 32 hex chars (16 bytes) because AES runs block-by-block without padding, and `can_crack()` is `False`.

```python
from cipher_toolkit import aes

# FIPS 197 Appendix B test vector
key = aes.Config("000102030405060708090a0b0c0d0e0f")
ct = aes.aes.encrypt("00112233445566778899aabbccddeeff", key)
# "69c4e0d86a7b0430d8cdb78070b4c55a"
pt = aes.aes.decrypt(ct, key)
# "00112233445566778899aabbccddeeff"

# All-zero block and all-zero key
ct2 = aes.aes.encrypt("00" * 16, aes.Config("00" * 16))
# "66e94bd4ef8a2c3b884cfa59ca342b2e"
pt2 = aes.aes.decrypt(ct2, aes.Config("00" * 16))
# "00000000000000000000000000000000"
```
