# CSC 412 Cryptology Portfolio

## About Me

I was born and raised in Jamestown, North Dakota, with parents who both work as educators in our public schools, so I spent most of my childhood learning about different topics both inside and outside of the classroom. I always had a drive for mathematics. I learned simple algebra in second grade, took Calculus 1 my junior year of high school, helped teach it my senior year while teaching myself Calculus 2, and finished Calculus 3 early in college.

Even though I love math, I also fell in love with STEM and programming. I started coding in middle school and quickly began building projects that helped the people around me. I wrote a program that saved my math teacher days of work with sampling data, a phone app to help my mother organize music for her athletic classes, and a website, API, and database for my economics class to manage stocks. Now I am pursuing a Computer Science degree at South Dakota Mines (SDSMT) because I want to build solutions that actually make people's lives better, while also broadening my weaknesses in classes outside of STEM. Cryptography sits right at the intersection of math and programming for me, which made building this portfolio really fun.

## About This Project (`cipher-toolkit`)

For this portfolio I built [`cipher-toolkit`](https://github.com/jdsdsmt/cryptography-portfolio), a Python library and interactive command-line tool that implements the ciphers, attacks, number theory helpers, and hash functions from class. Everything follows a shared `Cipher` interface in `src/cipher_toolkit/ciphers.py` and gets registered in `src/cipher_toolkit/register.py`, so adding a new cipher automatically hooks it into the menu in `src/cipher_toolkit/cli.py`. The math functions that multiple algorithms share live together in `cryptomath.py`, `factoring.py`, and `frequency.py`.

Looking ahead, the main things I want to add next are Elliptic Curve cryptography (both over prime fields and binary fields), a real padding scheme like OAEP for RSA instead of textbook RSA, and digital signatures.

## Running and Testing the Code

You do not need to compile anything. The project uses Python 3.12+ and `uv` to manage the virtual environment and `numpy` dependency:

```bash
git clone https://github.com/jdsdsmt/cryptography-portfolio.git
cd cryptography-portfolio
uv sync                  # creates .venv and installs numpy
uv run cipher-toolkit    # opens the interactive CLI
uv run tests             # runs all 307 unit and CLI tests
```

You can also run the tests straight with Python's `unittest`:

```bash
python -m unittest discover -s tests -v
```

When you launch `uv run cipher-toolkit`, you pick either one of the 10 registered ciphers (`1` through `10`) or `0` to open the Math tools menu (`gcd`, `extended_gcd`, `find_mod_inverse`, `prime_factors`, `factor`, `is_prime`, `random_prime`, `primitive_root`, `solve_crt`, `analyze_frequency`, `differential`, `sha256`, and `diffie_hellman`). Leaving most key prompts blank picks a built-in default or generates a keypair for you.

## Portfolio Pages

- [Classical Ciphers](Classical-Ciphers) (`caesar.py`, `affine.py`, `vigenere.py`, `frequency.py`)
- [One-Time Pad](One-Time-Pad) (`otp.py`)
- [Basic Number Theory](Basic-Number-Theory) (`cryptomath.py`, `diophantine.py`)
- [DES and Differential Cryptanalysis](DES-and-Differential-Cryptanalysis) (`simple_des.py`, `full_des.py`, `differential.py`)
- [AES-128 and Finite Fields](AES-128-and-Finite-Fields) (`aes.py`)
- [Primality and Factoring](Primality-and-Factoring) (`cryptomath.py`, `factoring.py`)
- [RSA Cryptosystem](RSA-Cryptosystem) (`rsa.py`)
- [ElGamal Cryptosystem](ElGamal-Cryptosystem) (`elgamal.py`)
- [Diffie-Hellman Key Exchange](Diffie-Hellman-Key-Exchange) (`diffie_hellman.py`)
- [SHA-256 Hash Function](SHA-256-Hash-Function) (`sha256.py`)
