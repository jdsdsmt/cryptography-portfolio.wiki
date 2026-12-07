# CSC 412 Cryptology Portfolio

## About This Project (`cipher-toolkit`)

For this portfolio I built [`cipher-toolkit`](https://github.com/jdsdsmt/cryptography-portfolio), a Python library and interactive command line tool that implements the ciphers, attacks, number theory helpers, and hash functions from class. Everything follows a shared `Cipher` interface in `src/cipher_toolkit/ciphers.py` and gets registered in `src/cipher_toolkit/register.py`, so adding a new cipher automatically hooks it into the menu in `src/cipher_toolkit/cli.py`. The math functions that multiple algorithms share live together in `cryptomath.py`, `factoring.py`, and `frequency.py`.

Looking ahead, the main things I would want to add next (if I continue the project outside of class), are a real padding scheme like OAEP for RSA instead of textbook RSA, and digital signatures.

## Running and Testing the Code

You do not need to compile anything. The project uses Python 3.12+ and `uv` to manage the virtual environment and `numpy` dependency:

```bash
git clone https://github.com/jdsdsmt/cryptography-portfolio.git
cd cryptography-portfolio
uv sync                  # creates .venv and installs numpy
uv run cipher-toolkit    # opens the interactive CLI
uv run tests             # runs all 325 unit and CLI tests
```

You can also run the tests straight with Python's `unittest`:

```bash
python -m unittest discover -s tests -v
```

When you launch `uv run cipher-toolkit`, you pick either one of the 10 registered ciphers (`1` through `10`) or `0` to open the Math tools menu (`gcd`, `extended_gcd`, `find_mod_inverse`, `prime_factors`, `factor`, `is_prime`, `random_prime`, `primitive_root`, `solve_crt`, `analyze_frequency`, `differential`, `sha256`, `diffie_hellman`, and `lfsr_attack`). Leaving most key prompts blank picks a builtin default or generates a keypair for you.

## Portfolio Pages

- [Classical Ciphers](Classical-Ciphers) (`caesar.py`, `affine.py`, `vigenere.py`, `frequency.py`)
- [One-Time Pad and LFSR Attack](One-Time-Pad) (`otp.py`, `lfsr_attack.py`)
- [Basic Number Theory](Basic-Number-Theory) (`cryptomath.py`, `diophantine.py`)
- [DES and Differential Cryptanalysis](DES-and-Differential-Cryptanalysis) (`simple_des.py`, `full_des.py`, `differential.py`)
- [AES-128 and Finite Fields](AES-128-and-Finite-Fields) (`aes.py`)
- [Primality and Factoring](Primality-and-Factoring) (`cryptomath.py`, `factoring.py`)
- [RSA Cryptosystem](RSA-Cryptosystem) (`rsa.py`)
- [ElGamal Cryptosystem](ElGamal-Cryptosystem) (`elgamal.py`)
- [Diffie-Hellman Key Exchange](Diffie-Hellman-Key-Exchange) (`diffie_hellman.py`)
- [SHA-256 Hash Function](SHA-256-Hash-Function) (`sha256.py`)
