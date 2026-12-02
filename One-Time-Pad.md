# One-Time Pad (`otp.py`)

A One-Time Pad is the only cipher that cannot be cracked even if an attacker has unlimited computing power, as long as the keystream is truly random, at least as long as the message, and never used twice. The reason is simple: for any ciphertext of length $N$, there is some keystream that maps it back to every single possible plaintext of length $N$. Without knowing which keystream was used, every same-length message is equally possible. Because of that, `OneTimePad.can_crack()` returns `False` and `crack()` raises an error.

In `src/cipher_toolkit/otp.py`, I implemented both ways OTP is done in class.

## Mod-26 Text Mode

In text mode (`OneTimePad`), the keystream is a string of letters `a` through `z`, where each letter gives a shift $`k_i \in \{0, \cdots, 25\}`$:

$$
c_i \equiv (p_i + k_i) \pmod{26}, \qquad p_i \equiv (c_i - k_i) \pmod{26}
$$

Non-letters pass through untouched, and `pad_key(pad_len)` builds a random lowercase keystream of a given length. If you reuse a short keystream instead of generating a full-length pad, it wraps around like Vigenère, which breaks the one-time guarantee.

## Binary XOR Mode (PRBG and LFSR)

When working directly on binary strings (`0`s and `1`s), encryption and decryption are the exact same function (`xor_bits`), because bitwise XOR cancels itself:

$$
(m \oplus k) \oplus k = m
$$

Unlike text mode, `xor_bits` requires $`\text{len}(\text{keystream}) \ge \text{len}(\text{bits})`$ so you can never accidentally wrap a short pad.

You can generate the bit keystream in two ways:
- `prbg_bits(length)` pulls bits from Python's `secrets.choice("01")`, which uses the OS cryptographic random generator so seeing earlier bits doesn't help predict later ones.
- `lfsr_bits(seed, taps, length)` simulates a Linear Feedback Shift Register. Starting from a non-zero `seed` bit string, every clock step outputs the leftmost bit `state[0]`, XORs the bits at the 1-based `taps` positions $`t \in T`$ to compute the feedback bit:

$$
\text{feedback} = \bigoplus_{t \in T} \text{state}[t - 1]
$$

and shifts the register left with that feedback bit going into the right end. An all-zero seed isn't allowed because it would just output zeros forever. With good taps, an $n$-bit LFSR cycles through all $2^n - 1$ non-zero states before repeating (for example, 4 bits with taps `(1, 2)` has period $2^4 - 1 = 15$). An LFSR is nice because both sides only have to share `(seed, taps)`, though it is deterministic rather than truly random.

In the CLI (`8. One Time Pad`), you pick `(t)ext`, `(p)rbg`, or `(l)fsr`. If you leave the key blank when encrypting in text or PRBG mode, it generates a pad matching your message length and prints it out so you actually have it when you go to decrypt.

```python
from cipher_toolkit import otp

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
```
