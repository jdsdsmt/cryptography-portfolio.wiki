# SHA-256 Hash Function (`sha256.py`)

For my second chosen topic, I implemented SHA-256 (from the FIPS 180-4 specification) from scratch in `src/cipher_toolkit/sha256.py`, without wrapping `hashlib`. A cryptographic hash takes a message of almost any length (up to $2^{64} - 1$ bits) and maps it to a fixed 256 bit (64 hex character) digest. You want it to be deterministic, impossible to invert in practice, collision resistant, and have a strong propagation effect so changing even 1 bit completely scrambles the output.

## Constants, Padding, and Compression

SHA-256 builds its starting 8 word state `H0` from the first 32 fractional bits of $\sqrt{p}$ for the first 8 primes ($2, \cdots, 19$), and its 64 round constants `K` from the first 32 fractional bits of $\sqrt[3]{p}$ for the first 64 primes ($2, \cdots, 311$). I used `math.isqrt` for `H0` and wrote an integer binary search cube root `_icbrt` for `K` because floating point `pow(n, 1/3)` or `cbrt` can round wrong near cube boundaries (for instance, `math.floor(pow(64, 1/3))` evaluates to $3$ instead of $4$ in Python).

Before hashing, `_padding_suffix` pads the message to a multiple of 64 bytes (512 bits) by appending `0x80`, as many `0x00` bytes as needed to reach $56 \pmod{64}$, and the original bit length as an 8 byte big endian integer. If the message length mod $64$ is $56$ or higher, those 9 extra delimiter and length bytes don't fit in the current block, so padding spills into a second 64 byte block.

For every 64 byte block, `_fill_schedule` unpacks 16 big endian 32 bit words $`W_0, \cdots, W_{15}`$ and extends them to $`W_{16}, \cdots, W_{63}`$ using:

$$
W_t = \sigma_1(W_{t-2}) + W_{t-7} + \sigma_0(W_{t-15}) + W_{t-16} \pmod{2^{32}}
$$

Then `_compress_blocks` initializes working variables $a, \cdots, h$ from the current state and runs 64 rounds combining $`K_t`$, $`W_t`$, $`\Sigma_0`$, $`\Sigma_1`$, $\text{Ch}(e, f, g)$, and $\text{Maj}(a, b, c)$, masking every value with `0xFFFFFFFF` so Python's ints stay 32 bit unsigned. After the 64 rounds, $a, \cdots, h$ get added back into $`h_0, \cdots, h_7 \pmod{2^{32}}`$.

## Usage and Limitations

You can run SHA-256 from `0. Math tools` -> `12. SHA-256 cryptographic hash digest` on either UTF-8 text or raw hex bytes (`sha256_hex`), or import the one shot helpers (`sha256`, `sha256_bytes`, `sha256_hex`) and streaming `SHA256` class (`update`, `digest`, `hexdigest`, `copy`). `sha256_hex` requires an even number of valid hex characters with no internal whitespace.

```python
from cipher_toolkit import sha256

# NIST FIPS 180-4 vectors: empty string and "abc"
sha256.sha256("")
# "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"

sha256.sha256("abc")
# "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"

# 56 byte message spills into two 64 byte blocks
sha256.sha256("a" * 56)
# "b35439a4ac6f0948b6d6f9e3c6af0f5f590ce20f1bde7090ef7970686ec6738a"

# Hex input and streaming API
sha256.sha256_hex("616263")
# "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"

h = sha256.SHA256(b"ab")
h.update(b"c")
h.hexdigest()
# "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"
```
