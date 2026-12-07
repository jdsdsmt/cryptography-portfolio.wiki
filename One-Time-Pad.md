# One-Time Pad and LFSR Attack (`otp.py`, `lfsr_attack.py`)

A One-Time Pad is the only cipher that cannot be cracked even if an attacker has unlimited computing power, as long as the keystream is truly random, at least as long as the message, and never used twice. The reason is simple: for any ciphertext of length $N$, there is some keystream that maps it back to every single possible plaintext of length $N$. Without knowing which keystream was used, every message of the same length is equally possible. Because of that, `OneTimePad.can_crack()` returns `False` and `crack()` raises an error.

In `src/cipher_toolkit/otp.py`, I implemented both ways OTP is done in class, and in `src/cipher_toolkit/lfsr_attack.py`, I added the known plaintext attack that breaks an LFSR keystream.

## Mod 26 Text Mode

In text mode (`OneTimePad`), the keystream is a string of letters `a` through `z`, where each letter gives a shift $`k_i \in \{0, \cdots, 25\}`$:

$$
c_i \equiv (p_i + k_i) \pmod{26}, \qquad p_i \equiv (c_i - k_i) \pmod{26}
$$

Other characters pass through untouched, and `pad_key(pad_len)` builds a random lowercase stream of a given length. If you reuse a short stream instead of generating a full pad, it wraps around like Vigenère, which breaks the one time security.

## Binary XOR Mode (PRBG and LFSR)

When working directly on binary strings (`0`s and `1`s), encryption and decryption are the exact same function (`xor_bits`), because bitwise XOR cancels itself:

$$
(m \oplus k) \oplus k = m
$$

Unlike text mode, `xor_bits` requires $`\text{len}(\text{keystream}) \ge \text{len}(\text{bits})`$ so you can never accidentally wrap a short pad.

You can generate the bit keystream in two ways:
- `prbg_bits(length)` pulls bits from Python's `secrets.choice("01")`, which uses the OS cryptographic random generator so seeing earlier bits doesn't help predict later ones.
- `lfsr_bits(seed, taps, length)` simulates a Linear Feedback Shift Register. Starting from a random `seed` bit string, every clock step outputs the leftmost bit `state[0]`, XORs the bits at the 1 based `taps` positions $`t \in T`$ to compute the feedback bit:

$$
\text{feedback} = \bigoplus_{t \in T} \text{state}[t - 1]
$$

and shifts the register left with that feedback bit going into the right end. An all zero seed isn't allowed because it would just output zeros forever. With good taps, an $n$-bit LFSR cycles through all $2^n - 1$ non zero states before repeating (for example, 4 bits with taps `(1, 2)` has period $2^4 - 1 = 15$). An LFSR is nice because both sides only have to share `(seed, taps)`, though it is deterministic rather than truly random.

In the CLI (`8. One Time Pad`), you pick `(t)ext`, `(p)rbg`, or `(l)fsr`. If you leave the key blank when encrypting in text or PRBG mode, it generates a pad matching your message length and prints it out so you actually have it when you go to decrypt.

## Known Plaintext Attack on an LFSR (`lfsr_attack.py`)

While a true random pad (`prbg_bits`) is uncrackable, an LFSR stream cipher is completely linear over $\text{GF}(2)$. Every output bit after the initial $m$ bit seed obeys the linear recurrence:

$$
z_{i+m} \equiv c_0 z_i \oplus c_1 z_{i+1} \oplus \cdots \oplus c_{m-1} z_{i+m-1} \pmod{2}
$$

where each coefficient $`c_j \in \{0, 1\}`$ records whether the 1 based tap $j + 1$ participates in the feedback XOR.

Because the recurrence is linear, knowing just $N \ge 2m$ consecutive bits of plaintext and their matching ciphertext bits is enough to break the entire stream:

1. `recover_keystream(known_plaintext, known_ciphertext)` XORs the known plaintext prefix with the matching ciphertext prefix to isolate the keystream prefix $z = P_{\text{known}} \oplus C_{\text{known}}$.
2. Each consecutive window of $m$ keystream bits gives one linear equation predicting the next bit $`z_{i+m}`$, forming an $(N - m) \times m$ system over $\text{GF}(2)$:

$$
\begin{pmatrix}
z_0 & z_1 & \cdots & z_{m-1} \\
z_1 & z_2 & \cdots & z_m \\
\vdots & \vdots & \ddots & \vdots \\
z_{N-m-1} & z_{N-m} & \cdots & z_{N-2}
\end{pmatrix}
\begin{pmatrix}
c_0 \\ c_1 \\ \vdots \\ c_{m-1}
\end{pmatrix}
\equiv
\begin{pmatrix}
z_m \\ z_{m+1} \\ \vdots \\ z_{N-1}
\end{pmatrix}
\pmod{2}
$$

3. `solve_gf2(matrix, rhs)` packs the augmented matrix into a `uint8` NumPy array and runs full Gauss Jordan elimination using vectorized XOR row operations, rejecting inconsistent or underdetermined systems.
4. `recover_lfsr_parameters(keystream, degree=None)` turns the solved coefficient vector into 1 based tap positions and pairs them with the initial seed `keystream[:m]`. When `degree` is omitted, it scans $m = 1 \dots \lfloor N / 2 \rfloor$ and returns the smallest consistent LFSR that reproduces the full known keystream (which recovers the minimal equivalent LFSR whenever tap `1` was inactive).
5. `attack_lfsr(known_plaintext, ciphertext, degree=None)` regenerates the entire keystream with `lfsr_bits` and XORs it with `ciphertext` to recover the complete plaintext.

You can run this attack in the CLI under `0. Math tools` -> `14. lfsr_attack`. Both inputs must be nonempty binary strings of `0` and `1` with $`\text{len}(\text{known\_plaintext}) \le \text{len}(\text{ciphertext})`$, and you can leave the degree prompt blank to auto detect $m$.

```python
from cipher_toolkit import lfsr_attack, otp

# 1. Text mode with the classic "HELLO" / "xmckl" pad
cfg = otp.Config("xmckl")
ct = otp.otp.encrypt("HELLO", cfg)   # "EQNVZ"
pt = otp.otp.decrypt(ct, cfg)        # "HELLO"

# 2. Binary XOR with a PRBG keystream
msg = "11010010"
pad = "01101101"                     # e.g. from otp.prbg_bits(8)
ct_bits = otp.xor_bits(msg, pad)     # "10111111"
pt_bits = otp.xor_bits(ct_bits, pad) # "11010010"

# 3. Binary XOR with an LFSR keystream
msg2 = "10110011"
ks = otp.lfsr_bits(seed="1001", taps=(1, 2), length=len(msg2))  # "10011010"
ct2 = otp.xor_bits(msg2, ks)                                    # "00101001"
pt2 = otp.xor_bits(ct2, ks)                                     # "10110011"

# 4. Known plaintext attack on a 4 bit LFSR (auto detecting degree from 8 known bits)
full_pt = "110100101110010100110101"
full_ks = otp.lfsr_bits("1001", (1, 2), len(full_pt))
full_ct = otp.xor_bits(full_pt, full_ks)     # "010010000001010000000000"
res = lfsr_attack.attack_lfsr(full_pt[:8], full_ct)
# res.degree == 4, res.seed == "1001", res.taps == (1, 2), res.plaintext == full_pt

# 5. Known plaintext attack on a 5 bit LFSR with explicit degree=5
full_pt2 = "011010011110001010101100110011"
full_ks2 = otp.lfsr_bits("10110", (1, 3), len(full_pt2))
full_ct2 = otp.xor_bits(full_pt2, full_ks2)  # "110110100000000111011001110001"
res2 = lfsr_attack.attack_lfsr(full_pt2[:10], full_ct2, degree=5)
# res2.degree == 5, res2.seed == "10110", res2.taps == (1, 3), res2.plaintext == full_pt2
```
