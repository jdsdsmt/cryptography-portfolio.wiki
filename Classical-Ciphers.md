# Classical Ciphers and Frequency Analysis

This section covers the classical substitution ciphers (`caesar.py`, `affine.py`, `vigenere.py`) and character frequency analysis (`frequency.py`). Every one of these works over the 26-letter English alphabet mapped to integers $0$ through $25$, where $A = 0$ and $Z = 25$.

## Caesar Cipher (`caesar.py`)

Caesar is the simplest shift cipher. A key is just an integer $k$ between $0$ and $25$. Encryption shifts every letter forward by $k \pmod{26}$, and decryption shifts backward:

$$
E(x) \equiv (x + k) \pmod{26}, \qquad D(y) \equiv (y - k) \pmod{26}
$$

Because there are only 26 possible keys, cracking Caesar is fast. In `CaesarCipher.crack`, I try every rotation from $0$ to $25$ and score how close the decrypted letter counts are to normal English letter frequencies (`ELF_FREQUENCIES`) using sum of squared errors. If the input only has one distinct letter or fewer, frequency scoring doesn't really mean anything, so `crack` returns all 26 shifts instead.

In the CLI (`1. Caesar`), non-letters get stripped and ciphertext is formatted in 5-letter groups.

```python
from cipher_toolkit import caesar

# Encrypt and decrypt with shift 3
ct = caesar.caesar.encrypt("HELLO WORLD", caesar.Config(3))   # "KHOOR ZRUOG"
pt = caesar.caesar.decrypt(ct, caesar.Config(3))              # "HELLO WORLD"

# Crack a full sentence (short 10-letter strings like "KHOOR ZRUOG" don't have
# enough letters for English frequency scoring, so this works best on sentences)
msg = "WKH TXLFN EURZQ IRA MXPSV RYHU WKH ODCB GRJ DQG WKHQ UXQV DZDB"
plaintext, cfg = caesar.caesar.crack(msg)[0]
# cfg -> Config(key=3)
# plaintext -> "THE QUICK BROWN FOX JUMPS OVER THE LAZY DOG AND THEN RUNS AWAY"
```

## Frequency Analysis (`frequency.py`)

English letters are not spread out evenly. Letters like `E` (around 12%), `T` (around 9%), and `A` (around 8%) show up constantly, while `Q`, `J`, `X`, and `Z` barely appear. `analyze_frequency(text)` folds a string to lowercase, counts every character, divides by total length, and returns a dictionary sorted from most frequent to least frequent. You can also run this straight from the CLI under `0. Math tools` -> `10. frequency of each character in a text`.

```python
from cipher_toolkit import frequency

frequency.analyze_frequency("Banana")
# {'a': 0.5, 'n': 0.3333333333333333, 'b': 0.16666666666666666}

frequency.analyze_frequency("Hello World")
# {'l': 0.2727..., 'o': 0.1818..., 'h': 0.0909..., ...}
```

## Affine Cipher and Attack (`affine.py`)

The Affine cipher uses two keys $(a, b)$ to encrypt and decrypt each letter:

$$
E(x) \equiv (a x + b) \pmod{26}, \qquad D(y) \equiv a^{-1}(y - b) \pmod{26}
$$

For decryption to work uniquely, $a$ has to be coprime with $26$, meaning $\gcd(a, 26) = 1$. If $a$ shares a factor with $26$, two different plaintext letters would map to the same ciphertext letter and decryption wouldn't be unique. That leaves 12 valid multipliers $\{1, 3, 5, 7, 9, 11, 15, 17, 19, 21, 23, 25\}$ and $12 \times 26 = 312$ total keys.

To crack an Affine ciphertext without brute force, you match the most frequent ciphertext letters to the most common English letters ($E, T, A, O$) and solve for $(a, b)$. A naive way to solve a 2-letter system is dividing by $`(x_1 - x_2) \pmod{26}`$, which breaks whenever $`(x_1 - x_2)`$ isn't invertible mod $26$. Instead, `_frequency_attack` takes the top 3 ciphertext letters $`(c_1, c_2, c_3)`$, tries permutations of 3 letters from $[E, T, A, O]$, loops over the 12 valid $a$ values, computes $`b \equiv (c_1 - a x_1) \pmod{26}`$, and keeps $(a, b)$ if it also fits $`x_2 \mapsto c_2`$ and $`x_3 \mapsto c_3`$. If no triple matches, `_brute_force` returns all 312 possible decryptions. One limitation is that if a text is short or happens to have unusual letter frequencies where the top 3 letters aren't from $\{E, T, A, O\}$, the frequency attack can miss or pick a wrong triple.

In the CLI (`2. Affine`), it prompts for `a` (default `5`), `b` (default `8`), and your text, and strips non-letters just like Caesar.

```python
from cipher_toolkit import affine

# Encrypt and decrypt with a=5, b=8: for 'C' (2), (5*2 + 8) mod 26 = 18 ('S')
ct = affine.affine.encrypt("CRYPTO", affine.Config(a=5, b=8))  # "SPYFZA"
pt = affine.affine.decrypt(ct, affine.Config(a=5, b=8))        # "CRYPTO"

# Frequency attack on English text where top letters match E/T/A/O
msg = "THE PEOPLE OF THE STATE EAT TEA AT EIGHT TO CELEBRATE A GREAT TREAT AND TO NOTE THAT ALL LETTERS ARE TESTED"
ct2 = affine.affine.encrypt(msg, affine.Config(5, 8))
# ct2 starts with "ZRC FCAFLC AH ZRC UZIZC CIZ ZCI IZ CWMRZ..."
plaintext, cfg = affine.affine.crack(ct2)[0]
# cfg -> Config(a=5, b=8), plaintext -> original msg
```

## Vigenère Cipher and Attack (`vigenere.py`)

Vigenère improves on Caesar by using a keyword instead of one fixed shift. If the keyword has length $L$, each letter at position $i$ (counting only letters, while spaces and punctuation pass straight through) is shifted by $`k_{i \bmod L}`$:

$$
E(p_i) \equiv (p_i + k_{i \bmod L}) \pmod{26}, \qquad D(c_i) \equiv (c_i - k_{i \bmod L}) \pmod{26}
$$

That flattens out single-letter frequencies because the same plaintext letter $E$ encrypts to different ciphertext letters depending on where it sits in the block.

Cracking Vigenère takes two steps:

First, you need the keyword length $L$. If you split the ciphertext into $L$ columns (taking every $L$-th letter), the true key length puts every letter shifted by the same keyword letter into the same column. That means each column still has normal English letter frequencies, just rotated. Measuring the Index of Coincidence (the probability that two random letters in a column of size $N$ with letter counts $`n_c`$ are the same):

$$
\text{IC} = \frac{\displaystyle\sum_{c=A}^{Z} n_c (n_c - 1)}{N(N - 1)}
$$

gives around $0.067$ for English-like columns and around $0.038$ for mixed random shifts. `_identify_key_lengths` tests lengths $1$ through $12$ and picks the smallest length whose average IC crosses $0.06$ (keeping larger multiples as fallbacks). If the text has fewer than 50 letters, columns are too short for IC to be reliable, so `_brute_short` tries short key lengths $1, \cdots, 5$ directly.

Second, once you know $L$, each column is just its own Caesar cipher. For each column, `_best_shift_for_column` tests all 26 shifts $s$, lines up the shifted English reference distribution against the column's observed letter percentages, and takes the $s$ with the biggest dot product. Putting the shifts together spells out the keyword.

In the CLI (`7. Vigenere`), non-alphabetic characters are left alone and the default key is `LEMON`.

```python
from cipher_toolkit import vigenere

# Encrypt and decrypt with key "LEMON"
ct = vigenere.vigenere.encrypt("ATTACKATDAWN", vigenere.Config("LEMON"))  # "LXFOPVEFRNHR"
pt = vigenere.vigenere.decrypt(ct, vigenere.Config("LEMON"))              # "ATTACKATDAWN"

# Crack both key length and keyword on a longer passage
passage = (
    "IT IS A TRUTH UNIVERSALLY ACKNOWLEDGED THAT A SINGLE MAN IN POSSESSION "
    "OF A GOOD FORTUNE MUST BE IN WANT OF A WIFE HOWEVER LITTLE KNOWN THE FEELINGS "
    "OR VIEWS OF SUCH A MAN MAY BE ON HIS FIRST ENTERING A NEIGHBOURHOOD THIS TRUTH "
    "IS SO WELL FIXED IN THE MINDS OF THE SURROUNDING FAMILIES THAT HE IS CONSIDERED "
    "THE RIGHTFUL PROPERTY OF SOME ONE OR OTHER OF THEIR DAUGHTERS"
)
ct2 = vigenere.vigenere.encrypt(passage, vigenere.Config("SECRET"))
plaintext, cfg = vigenere.vigenere.crack(ct2)[0]
# cfg -> Config(key="SECRET"), plaintext -> "ITISATRUTHUNIVERSALLY..."
```
