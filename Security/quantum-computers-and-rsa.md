---
layout: post
title: "How a Quantum Computer Picks the Lock on RSA (With Code You Can Run)"
date: 2026-12-19
category: Security
tags:
  - quantum-computing
  - rsa
  - cryptography
  - shor-algorithm
  - post-quantum
  - python
---

Every UPI payment, bank login and browser padlock leans on one idea: some maths is easy to do and almost impossible to undo. RSA is the most famous example of that idea, and quantum computers matter because they undo it.

Most articles on this topic stop at "quantum computers will break encryption" and leave you with a vague worry. This post goes the other way. We will build every piece in Python, run it, and see for ourselves why RSA works, why it is hard to break, and exactly which step a quantum computer speeds up.

By the end you will have written:

- a working RSA implementation with real key sizes,
- a classical factoring attack, and a measurement of why it fails at scale,
- the "hidden rhythm" idea behind Shor's algorithm,
- a small quantum simulator with qubits, gates and entanglement,
- the quantum Fourier transform,
- a full, working simulation of Shor's algorithm that factors 15, 21, 35 and 91,
- a toy post-quantum lock built on lattices.

You only need Python 3 and NumPy:

```bash
pip install numpy
```

Every output shown below was produced by running the code. Where randomness is involved, the numbers you see may differ but the behaviour will match.

## Part 1: Clock arithmetic

All of RSA lives in a strange kind of arithmetic called **modular arithmetic**. You already use it every day: a clock has 12 hours, so 10 o'clock plus 5 hours is 3 o'clock, not 15. You keep only the remainder after dividing by 12.

In Python the remainder operator is `%`:

```python
print(15 % 12)       # 3
print(17 % 5)        # 2
print(-3 % 5)        # 2   (Python always gives a non-negative remainder here)
```

Powers work the same way. `pow(base, exponent, modulus)` computes `base ** exponent` and then takes the remainder, but it does so in a clever way that never builds the huge number:

```python
print(pow(2, 10, 1000))    # 24, because 2**10 = 1024 and 1024 % 1000 = 24
```

This matters a lot. `pow(m, e, n)` with a 2048-bit `n` finishes in a fraction of a millisecond. If Python computed `m ** e` first and reduced afterwards, the intermediate number would have more digits than atoms in the universe.

Keep one more fact in mind. If you start with a number `a` and keep multiplying by it, the remainders repeat. For `a = 7` and a clock of 15 hours:

```python
print([pow(7, k, 15) for k in range(1, 9)])
# [7, 4, 13, 1, 7, 4, 13, 1]
```

The sequence 7, 4, 13, 1 repeats forever. That repetition is the weak spot Peter Shor found in 1994, and we will come back to it in Part 4.

## Part 2: How RSA works

### The padlock picture

Imagine you want strangers to send you secret letters. You make thousands of identical **open padlocks** and hand them out. Anyone can drop a letter in a box and snap a padlock shut. Only you hold the key.

- The open padlock is the **public key**. Everyone gets a copy.
- The key is the **private key**. Nobody else ever sees it.

That is how your phone talks safely to a bank website it has never met before. The site hands over its padlock, and your phone uses it to lock a secret.

### The maths behind the padlock

Key generation has four steps:

1. Pick two secret primes `p` and `q`.
2. Publish `n = p * q` and a public exponent `e`.
3. Compute `phi = (p - 1) * (q - 1)`. This needs `p` and `q`, so only you can do it.
4. Compute `d`, the number with `e * d = 1` on a clock of `phi` hours. This is the private key.

Locking a message `m` is `c = m^e mod n`. Unlocking is `m = c^d mod n`.

Here it is with primes small enough to check by hand:

```python
p, q = 3, 11              # secret primes
n = p * q                 # 33, public
phi = (p - 1) * (q - 1)   # 20, secret
e = 3                     # public exponent
d = pow(e, -1, phi)       # 7, the private key

message = 4
cipher = pow(message, e, n)    # lock with the public key
plain = pow(cipher, d, n)      # unlock with the private key

print(n, d, cipher, plain)     # 33 7 31 4
```

Everyone can run `pow(message, e, n)`. Only someone who knows `phi` can find `d`, and `phi` needs `p` and `q`. So everything reduces to a single question:

**Given `n`, can you find `p` and `q`?**

### Real-size keys

Real RSA needs real primes. We can write a primality test (Miller-Rabin) and a key generator in about 30 lines:

```python
import random
from math import gcd

def is_prime(n, rounds=40):
    if n < 2:
        return False
    for p in (2, 3, 5, 7, 11, 13, 17, 19, 23, 29):
        if n % p == 0:
            return n == p
    d, s = n - 1, 0
    while d % 2 == 0:
        d //= 2
        s += 1
    for _ in range(rounds):
        a = random.randrange(2, n - 1)
        x = pow(a, d, n)
        if x in (1, n - 1):
            continue
        for _ in range(s - 1):
            x = pow(x, 2, n)
            if x == n - 1:
                break
        else:
            return False
    return True

def random_prime(bits):
    while True:
        candidate = random.getrandbits(bits) | (1 << (bits - 1)) | 1
        if is_prime(candidate):
            return candidate

def keygen(bits=512):
    e = 65537
    while True:
        p, q = random_prime(bits // 2), random_prime(bits // 2)
        phi = (p - 1) * (q - 1)
        if p != q and gcd(e, phi) == 1:
            return (p * q, e), (p * q, pow(e, -1, phi)), (p, q)

public, private, (p, q) = keygen(512)

m = int.from_bytes(b"hello UPI", "big")        # turn text into a number
c = pow(m, public[1], public[0])               # encrypt
back = pow(c, private[1], private[0])          # decrypt
print(len(str(public[0])), back.to_bytes(9, "big"))
# 154 b'hello UPI'
```

A 512-bit key gives a 154-digit `n`. Real sites use 2048 bits, which is **617 digits**, the figure you will see quoted everywhere.

Two warnings about this code. First, `random` is not a secure random source; real code uses `secrets` or a vetted library. Second, this is "textbook RSA" with no padding. Real systems add a padding scheme (OAEP for encryption, PSS for signatures) because raw RSA leaks information and is malleable. Use a library such as `cryptography` for anything real. We are here to understand the idea, not to ship it.

## Part 3: Why RSA is safe from normal computers

Breaking RSA means factoring `n`. The obvious method is trial division: try every possible divisor.

```python
def trial_division(n):
    f = 2
    while f * f <= n:
        if n % f == 0:
            return f, n // f
        f += 1 if f == 2 else 2

print(trial_division(33))        # (3, 11)
```

For 33 it finishes instantly. There is a smarter classical method, Pollard's rho, which finds small factors much faster. Let us race the two on growing numbers:

```python
import time

def pollard_rho(n):
    if n % 2 == 0:
        return 2, n // 2
    x = y = 2
    c, d = 1, 1
    while d == 1:
        x = (x * x + c) % n
        y = (y * y + c) % n
        y = (y * y + c) % n
        d = gcd(abs(x - y), n)
    return (d, n // d) if d != n else None

for bits in (20, 28, 36, 44):
    n = random_prime(bits // 2) * random_prime(bits // 2)
    t = time.time(); trial_division(n); t1 = time.time() - t
    t = time.time(); pollard_rho(n); t2 = time.time() - t
    print(bits, n, f"trial {t1:.4f}s  rho {t2:.4f}s")
```

On my laptop this printed:

```
20 461809 trial 0.0000s rho 0.0000s
28 138247787 trial 0.0005s rho 0.0000s
36 42824141887 trial 0.0106s rho 0.0002s
44 15616895564327 trial 0.2421s rho 0.0010s
```

Look at the trial-division column. Every 8 extra bits multiplies the time by about 20 to 25. Trial division needs about the square root of `n` steps, so a 2048-bit `n` needs around 2^1024 steps. Pollard's rho is far faster but still grows exponentially in the number of bits.

The best known classical method, the general number field sieve, grows more slowly than either, yet it is still far beyond reach at 2048 bits. Estimates put the work at many billions of years on the fastest machines. That is the whole defence of RSA: multiplying is instant, splitting is hopeless.

It is like mixing paint. Stirring blue and yellow into green is easy. Recovering the exact blue and yellow from the green is not.

## Part 4: The hidden rhythm

In 1994, Peter Shor realised that factoring is secretly a different problem: finding a **repeating rhythm**.

Pick a number `a` that shares no factor with `n`. Keep multiplying by `a`, keeping only the remainder after dividing by `n`. You will always come back to 1, and then the whole sequence repeats. The number of steps to come back to 1 is called the **period** (or order) of `a`.

```python
def find_period(a, n):
    x, r = a % n, 1
    while x != 1:
        x = (x * a) % n
        r += 1
    return r

print(find_period(7, 15))    # 4
```

For `n = 15` and `a = 7` the sequence is 1, 7, 4, 13, 1, 7, 4, 13 and so on. The rhythm is 4.

### From rhythm to secret primes

Suppose the period `r` is even. Then `a^r = 1 (mod n)`, so `(a^(r/2))^2 = 1 (mod n)`. Write `x = a^(r/2)`. We have `x^2 - 1` divisible by `n`, which factors as `(x - 1)(x + 1)`.

So `n` divides the product `(x - 1)(x + 1)` but, as long as `x` is not 1 or `n - 1`, it divides neither factor alone. That forces each of `p` and `q` to hide in one of the two factors, and a gcd pulls them out:

```python
def factor_from_period(a, n, r=None):
    r = r or find_period(a, n)
    if r % 2:                      # need an even rhythm
        return None
    x = pow(a, r // 2, n)
    if x == n - 1:                 # unlucky: gives only trivial factors
        return None
    return gcd(x - 1, n), gcd(x + 1, n)

print(factor_from_period(7, 15))   # (3, 5)
```

For `a = 7`: `r = 4`, `x = 7^2 = 49`. Then `gcd(48, 15) = 3` and `gcd(50, 15) = 5`. The secret primes, found with no guessing.

### It does not always work

Try every valid `a` for 15:

```python
for a in range(2, 15):
    if gcd(a, 15) == 1:
        print(a, find_period(a, 15), factor_from_period(a, 15))
```

```
2 4 (3, 5)
4 2 (3, 5)
7 4 (3, 5)
8 4 (3, 5)
11 2 (5, 3)
13 4 (3, 5)
14 2 None
```

Almost every `a` works. The exception, `a = 14`, has period 2 but `14^1 = n - 1`, the unlucky case. When that happens you simply pick another `a`. In theory at least half of all random choices succeed, so a couple of tries is enough. It also works on other numbers:

```python
print(factor_from_period(2, 21))     # (7, 3)
```

### So where is the catch?

`find_period` above counts one step at a time. For a 2048-bit `n` the period can be astronomically large, so counting is hopeless, which is why RSA is still safe from normal computers.

Everything else in this attack is cheap: choosing `a`, the gcds, the final primes. **Finding the period quickly is the only hard step.** And that is the one job a quantum computer is built to do.

## Part 5: Meet the quantum computer

A quantum computer is not a faster laptop. It follows different rules, the rules tiny things like atoms and light obey.

Your laptop uses **bits**: switches that are either 0 or 1. A quantum computer uses **qubits**. A qubit holds two numbers called **amplitudes**, one for "0" and one for "1". Squaring an amplitude gives the probability of seeing that answer when you look.

Picture a spinning coin. Lying flat it is heads or tails, like a bit. While spinning it is a blend of both. Or picture an arrow:

```
      0               0               0
      ^               |               |
      |               |               |
      o               o------>        o
      |               |               |
      |               |               v
      1               1               1

 Definitely 0    A blend of both   Definitely 1
 (a normal bit)  (half 0, half 1)  (a normal bit)
```

Pointing up means 0, down means 1, and in between means a blend. Real qubits are made from single atoms held by lasers, or tiny circuits cooled to about -273 degrees Celsius, colder than outer space.

### Qubits and gates in NumPy

A qubit is just a list of two numbers. A **gate** is a small matrix that transforms it. Here are three famous gates:

```python
import numpy as np

ket0 = np.array([1, 0], dtype=complex)            # definite 0
ket1 = np.array([0, 1], dtype=complex)            # definite 1

X = np.array([[0, 1], [1, 0]])                    # NOT gate: swaps 0 and 1
Z = np.diag([1, -1])                              # flips the sign of "1"
H = np.array([[1, 1], [1, -1]]) / np.sqrt(2)      # Hadamard: makes a blend

print(X @ ket0)                                   # [0 1]  now a definite 1
spinning = H @ ket0
print(np.round(spinning.real, 3))                 # [0.707 0.707]
print(np.round(abs(spinning) ** 2, 3))            # [0.5 0.5]
```

The Hadamard gate turns a definite 0 into an equal blend. Each amplitude is 0.707, and 0.707 squared is 0.5, so looking at it gives 0 or 1 with equal probability.

### Why you only get one answer

When you **measure** a qubit, the blend collapses and you see just one outcome, chosen at random using those probabilities:

```python
rng = np.random.default_rng(0)

def measure(state, shots=1000):
    probs = abs(state) ** 2
    outcomes = rng.choice(len(state), shots, p=probs)
    return np.bincount(outcomes, minlength=len(state))

print(measure(spinning))     # roughly [500 500]
```

This is the twist most articles skip. Holding many possibilities at once is useless if you can only peek at one random one. It is like a library with every book ever written where you may pull out a single book, blindfolded. A quantum computer needs a way to make sure the book you pull is the right one. That is where interference comes in.

## Part 6: Interference, the real trick

A quantum computer does not "try every answer at once and pick the best". Its real trick is making wrong answers **cancel each other out**.

Drop two stones in a still pond. Where two wave crests meet, they add into a bigger wave. Where a crest meets a trough, they cancel into flat water. Noise-cancelling earphones use the same idea, playing the mirror image of the noise to produce silence.

Amplitudes can be negative, so they can cancel too. We saw a 50/50 blend. Apply the Hadamard gate a second time:

```python
back = H @ spinning
print(np.round(abs(back) ** 2, 3))      # [1. 0.]
```

The blend collapsed back to a definite 0. There were two paths to "1", one positive and one negative, and they cancelled. Blends are not just randomness. They carry signs, and the signs let answers cancel.

Gates can be combined to build new ones. Sandwiching Z between two Hadamards produces X:

```python
print(np.round(H @ Z @ H @ ket0, 3))    # [0 1] (up to rounding), same as X @ ket0
```

A good quantum algorithm is a carefully built sequence of gates that arranges for wrong answers to cancel and the right answer to add up, so that when you finally look, you almost certainly see the right one.

### Evidence it is real

This is not just theory. In the double-slit experiment, electrons fired one at a time at a wall with two slits pile up on the screen in stripes, with dark gaps where waves cancelled. You would expect two blobs. You get an interference pattern.

## Part 7: Many qubits, and why simulating them is hard

The power appears when you combine qubits. Every extra qubit **doubles** the number of possibilities.

| Qubits | Possibilities | Memory to simulate |
| --- | --- | --- |
| 1 | 2 | 32 bytes |
| 2 | 4 | 64 bytes |
| 10 | 1,024 | 16 KB |
| 20 | 1,048,576 | 16 MB |
| 30 | 1,073,741,824 | 17 GB |
| 50 | about 10^15 | about 18 petabytes |
| 300 | more than the atoms in the universe | impossible |

You may know the old story of the chessboard and the rice. A clever man asks a king for one grain on the first square, two on the second, four on the third, doubling every square. The king laughs and agrees, until the last square alone needs more rice than the world has ever grown. Qubits grow the same way.

The table is also why you can simulate small quantum computers on a laptop, like we are doing, but not big ones. A simulator has to store every amplitude. A real quantum chip stores them in physics.

### A tiny multi-qubit simulator

Let us build a simulator for several qubits. The state is a list of 2^n amplitudes, and a gate acts on one chosen qubit:

```python
def apply(gate, qubit, state, n):
    """Apply a 2x2 gate to one qubit of an n-qubit state."""
    st = state.reshape([2] * n)
    st = np.moveaxis(np.tensordot(gate, st, axes=([1], [qubit])), 0, qubit)
    return st.reshape(-1)

def cnot(control, target, state, n):
    """Flip the target qubit wherever the control qubit is 1."""
    st = state.reshape([2] * n).copy()
    idx = [slice(None)] * n
    idx[control] = 1
    sub = st[tuple(idx)]
    axis = target if target < control else target - 1
    st[tuple(idx)] = np.flip(sub, axis=axis)
    return st.reshape(-1)
```

### Entanglement

With two qubits we can build the most famous quantum state, a **Bell pair**. Start at `00`, put the first qubit in a blend, then use CNOT so the second qubit follows the first:

```python
state = np.zeros(4, dtype=complex)
state[0] = 1                              # |00>
state = apply(H, 0, state, 2)
state = cnot(0, 1, state, 2)

print(np.round(abs(state) ** 2, 3))       # [0.5 0.  0.  0.5]
print(measure(state))                     # roughly [500 0 0 500]
```

The only outcomes are `00` and `11`, each half the time. The two qubits are **entangled**: neither has a definite value alone, yet they always agree. Entanglement is how a quantum computer links qubits so interference can work across the whole register at once. Shor's algorithm relies on it.

## Part 8: The quantum Fourier transform

One last tool. When you tap your foot to a song, you do not count every note; your brain picks out the beat. Apps like Shazam use the **Fourier transform** to find the hidden rhythms in a messy signal.

A quantum computer has its own version, the **quantum Fourier transform (QFT)**. It is the same maths, applied to the amplitudes, but done with only about `n^2` gates for `n` qubits instead of exponentially many operations. It uses interference to make every wrong rhythm cancel and the true rhythm grow.

For a register of `Q` possibilities, the QFT is the matrix with entries `exp(2*pi*i*j*k / Q) / sqrt(Q)`. We can build it and check it against NumPy's FFT:

```python
Q = 8
F = np.array([[np.exp(2j * np.pi * j * k / Q) for k in range(Q)]
              for j in range(Q)]) / np.sqrt(Q)

x = np.random.default_rng(1).normal(size=Q) + 0j
print(np.allclose(F @ x, np.fft.ifft(x) * np.sqrt(Q)))    # True: same as the FFT
print(np.allclose(F.conj().T @ F, np.eye(Q)))             # True: unitary, a valid gate
```

Two things to notice. It matches the classical FFT, so we can use `np.fft` in our simulation. And it is **unitary**, which means it is a legal quantum operation that loses no information. The quantum advantage is not the maths itself but that a quantum chip applies it to 2^n amplitudes using only polynomially many gates.

## Part 9: Shor's algorithm, step by step

Now we can combine everything. The quantum part finds the period `r` of `a mod N`. Here are the steps:

1. **Load every possibility.** Put a register of qubits into an equal blend of every step number `x = 0, 1, 2, ... Q-1`. Use `Q` at least `N^2`, which is enough to see the rhythm clearly.
2. **Play the game on all of them at once.** In a second register compute `f(x) = a^x mod N` for every `x` together.
3. **Measure the second register.** You see one value `v`. Because of entanglement, the first register is now a blend of only those `x` where `f(x) = v`. Those `x` are evenly spaced `r` apart: for example 0, 4, 8, 12.
4. **Apply the QFT.** Interference cancels everything except spikes at multiples of `Q / r`.
5. **Measure the first register.** You get a spike position `c`, so `c / Q` is close to `k / r` for some `k`.
6. **Finish on a normal computer.** Turn the fraction `c / Q` into `r` with continued fractions, then use `factor_from_period` from Part 4.

Only steps 1 to 5 need quantum hardware. Step 6 is school-level maths.

### A full simulation

Here is steps 1 to 5 simulated with NumPy, followed by the classical finish. We use `limit_denominator` from the standard `fractions` module for continued fractions:

```python
from fractions import Fraction

def quantum_period_finding(a, N, rng):
    m = (N * N).bit_length()
    Q = 2 ** m                                        # register size
    fx = np.array([pow(a, x, N) for x in range(Q)])   # step 2
    v = rng.choice(fx)                                # step 3: measure
    state = (fx == v).astype(complex)
    state /= np.linalg.norm(state)
    spectrum = np.fft.ifft(state) * np.sqrt(Q)        # step 4: QFT
    probs = abs(spectrum) ** 2
    c = rng.choice(Q, p=probs / probs.sum())          # step 5: measure
    r = Fraction(int(c), Q).limit_denominator(N).denominator
    return c, Q, r

def shor(N, rng, verbose=False):
    if N % 2 == 0:
        return 2, N // 2
    while True:
        a = int(rng.integers(2, N))
        g = gcd(a, N)
        if g > 1:                                     # lucky guess
            return g, N // g
        c, Q, r = quantum_period_finding(a, N, rng)
        if verbose:
            print(f"a={a}  measured {c}/{Q}  period r={r}")
        for k in (1, 2, 3):                           # the guess may be a divisor of r
            period = r * k
            if pow(a, period, N) == 1:
                result = factor_from_period(a, N, period)
                if result and 1 not in result:
                    return result
                break

rng = np.random.default_rng(3)
for N in (15, 21, 35, 91):
    print(N, shor(N, rng))
```

```
15 (3, 5)
21 (3, 7)
35 (7, 5)
91 (7, 13)
```

All four numbers factored. Here is a look inside two runs on 15:

```
a=13  measured 64/256  period r=4
a=11  measured 128/256  period r=2
```

For `a = 13` the register has `Q = 256` entries and the period is 4, so the spikes sit at multiples of `256 / 4 = 64`. We measured 64, and `64/256 = 1/4`, so the continued fraction gives denominator 4. For `a = 11` the period is 2, spikes at multiples of 128, and 128/256 = 1/2 gives `r = 2`.

Notice what the code never does: it never loops through possible periods. The simulator computes all of `fx` for convenience because it must, but a real quantum computer does steps 1 to 4 with a number of gates that grows only polynomially in the number of digits. That is the exponential speedup. On a classical machine the same job has no known polynomial shortcut.

The simulator itself shows the limits we saw in Part 7. For `N = 91` we built a register of 16,384 entries. For a 2048-bit `N` the textbook version needs a register of about 4096 qubits on its own, far beyond what any simulator can store, so we need real hardware to run it.

## Part 10: How big a machine is needed?

Not today, but the numbers are shrinking.

Running Shor's algorithm on a 2048-bit key needs a few thousand clean "logical" qubits. But real qubits are fragile. A tiny bit of heat or a stray vibration flips them and ruins the calculation. To fix this, engineers use **error correction**: many noisy physical qubits are combined into one reliable logical qubit. That costs hundreds to a thousand physical qubits per logical one, which is why the totals are large.

| | Physical qubits |
| --- | --- |
| Needed to break RSA-2048 (best estimate, 2025) | Just under 1 million, running for about a week |
| Biggest useful machines today | Around 1,000 |

The estimate has fallen steeply. In 2012 it was around a billion qubits. Cleverer circuits and better error-correcting codes keep pulling the number down, and hardware keeps growing, so the gap is closing from both sides.

Nobody can say exactly when the lines cross. That uncertainty is the reason to prepare now.

## Part 11: Why act now? "Harvest now, decrypt later"

A spy does not need a quantum computer today. They can **record** encrypted traffic now, store it cheaply, and decrypt it in 10 or 15 years when the machines arrive.

For a holiday photo, who cares. For medical records, government secrets, long-term contracts or banking data, that is a real risk. If your data must stay secret until 2040, and a machine might exist by 2035, then the lock you use today is already too weak.

This is why the question to ask is not "when will a quantum computer exist?" but "how long does my data need to stay secret?"

### What about symmetric encryption like AES?

Quantum computers do not break everything. Another quantum algorithm, Grover's, searches an unsorted space of `N` items in about `sqrt(N)` steps instead of `N`. That halves the effective key length of symmetric ciphers: AES-256 drops to roughly 128 bits of security, which is still safe. The fix is simply to use AES-256. It is public-key schemes like RSA and elliptic curves, which depend on factoring and discrete logarithms, that Shor's algorithm destroys.

## Part 12: The new locks

Scientists have designed locks that do not depend on prime numbers, so the rhythm trick does nothing to them. In 2024, the US standards body NIST published the first **post-quantum** standards:

- **ML-KEM** (FIPS 203), for establishing shared secrets, the replacement for RSA and Diffie-Hellman key exchange.
- **ML-DSA** (FIPS 204) and **SLH-DSA** (FIPS 205), for digital signatures.

ML-KEM is built on lattices and a problem called **learning with errors (LWE)**. The idea: take a secret vector `s`, publish random equations about it, but add a little noise to every answer. Without the noise you could solve for `s` easily with linear algebra. With the noise it appears to be as hard as breaking a lattice, and no quantum algorithm is known that helps.

Here is a toy version you can run. It encrypts single bits:

```python
q, n, m = 97, 8, 24                        # modulus, secret size, number of samples
rng = np.random.default_rng(5)

s = rng.integers(0, q, n)                  # the secret key
A = rng.integers(0, q, (m, n))             # random public matrix
e = rng.integers(-1, 2, m)                 # small noise: -1, 0 or 1
b = (A @ s + e) % q                        # public key is (A, b)

def encrypt(bit):
    subset = rng.random(m) < 0.5           # pick a random subset of rows
    u = A[subset].sum(axis=0) % q
    v = (b[subset].sum() + bit * (q // 2)) % q
    return u, v

def decrypt(u, v):
    d = (v - u @ s) % q                    # leftover is noise plus bit * q/2
    return int(min(d, q - d) > q // 4)

message = [0, 1, 1, 0, 1, 0, 0, 1]
print([decrypt(*encrypt(bit)) for bit in message])
# [0, 1, 1, 0, 1, 0, 0, 1]
```

Decryption works because `v - u @ s` leaves only the small accumulated noise plus either 0 or `q/2`. An attacker who sees only `A` and `b` cannot strip the noise away. Note that this toy has sizes far too small to be secure; real ML-KEM uses carefully chosen structured lattices, much larger parameters and extra protections.

The trade-off is size. RSA-2048 public keys are 256 bytes. ML-KEM-768 public keys are about 1,184 bytes. The extra bytes are the price of quantum resistance.

## Part 13: What should you do?

**If you are a user,** very little. Chrome, Firefox, Signal and Apple's iMessage have already started using post-quantum key exchange quietly in the background, often combined with a classical method as a belt-and-braces approach. Keep your phone and apps updated.

**If you build software,** here is a practical checklist:

1. **Inventory your cryptography.** Find every place you use RSA, elliptic curves or Diffie-Hellman: TLS, JWT signing, SSH keys, code signing, VPNs, stored backups.
2. **Rank by secrecy lifetime.** Data that must stay secret for 10+ years is the first priority because of harvest-now-decrypt-later.
3. **Prefer libraries over home-grown code.** Use maintained libraries and move to versions that support hybrid key exchange (a classical method combined with ML-KEM).
4. **Use AES-256** for symmetric encryption and keep hashes at 256 bits or more.
5. **Plan for key size.** Post-quantum keys and signatures are larger, which can affect protocols with strict packet limits.
6. **Stay agile.** Design systems so the algorithm can be swapped without a rewrite. This idea is called **crypto agility**, and it is the biggest lesson from the whole migration.

A quick way to see what a certificate uses today, with plain OpenSSL:

```bash
openssl s_client -connect example.com:443 </dev/null 2>/dev/null \
  | openssl x509 -noout -text | grep -E "Public Key Algorithm|Public-Key"
```

If it says `rsaEncryption` or `id-ecPublicKey`, that certificate relies on the kind of maths Shor's algorithm breaks.

## Common questions

**Can a quantum computer try every password at once?**
No. It cannot read out every possibility, because measuring collapses the blend to one random answer. It only wins where an algorithm like Shor's can steer interference toward the right answer.

**Will quantum computers break everything, including Bitcoin and HTTPS?**
They break public-key schemes based on factoring and discrete logarithms: RSA, Diffie-Hellman and elliptic curves. That includes the signature schemes many cryptocurrencies use, and the key exchange in older HTTPS. Symmetric encryption and hash functions survive with larger parameters.

**Has anyone already factored a big number with Shor's algorithm?**
Only tiny ones. Demonstrations have factored numbers like 15 and 21 on small machines, and they often use shortcuts. Nothing close to a real key has been factored.

**Is the 617-digit number really safe from normal computers?**
For now, yes. The largest RSA challenge number factored by classical methods is 829 bits, well short of 2048. The danger is a different kind of machine, not a faster normal one.

**Why not just use bigger RSA keys?**
Shor's algorithm scales polynomially: doubling the key size makes the quantum attack only about eight times more work, not impossibly more. Keys would have to grow to absurd sizes to keep ahead, which is impractical. That is why we switch to different maths instead.

## The whole story in one minute

1. **RSA** is a padlock built by multiplying two secret prime numbers.
2. It is safe because splitting a 617-digit number back into those primes takes normal computers far too long (Part 3).
3. But every padlock number hides a **repeating rhythm**, and the rhythm gives away the primes (Part 4).
4. **Qubits** hold blends of many possibilities, like spinning coins (Part 5).
5. A quantum computer makes wrong answers **cancel out**, like ripples in a pond, so the hidden rhythm is what is left when you look (Part 6).
6. The **quantum Fourier transform** finds that rhythm with a polynomial number of gates (Parts 8 and 9).
7. Today's machines are roughly 1,000 times too small. Estimates keep falling (Part 10).
8. Recorded traffic can be decrypted later, so long-lived secrets are at risk now (Part 11).
9. New post-quantum locks are already standardised and rolling out (Part 12).

The quantum threat to RSA is not science fiction, and it is not here yet. Think of it as a deadline, and the world has already started getting ready.

## Further reading

- Peter Shor, "Algorithms for quantum computation: discrete logarithms and factoring" (1994), the original paper.
- NIST post-quantum standards: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA).
- Oded Regev, "On lattices, learning with errors, random linear codes, and cryptography" (2005), where LWE was introduced.

*Want the shorter overview? Read the companion guide: [How quantum computers could break RSA](https://claude.ai/artifact/7eTGakyi5yHHYLPKNaaFk7).*
