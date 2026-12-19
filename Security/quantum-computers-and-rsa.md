---
layout: post
title: "How a Quantum Computer Picks the Lock on RSA (With Code You Can Run)"
date: 2026-12-19
category: Security
tags:
  - quantum-computing
  - rsa
  - cryptography
  - python
---

Every UPI payment, bank login and browser padlock leans on one idea: some maths is easy to do and nearly impossible to undo. RSA is the most famous example. Quantum computers matter because they undo that maths.

This post builds the whole story in small pieces of Python. You need nothing but `python3` and `numpy`.

```bash
pip install numpy
```

## 1. RSA in 15 lines

RSA is a padlock you hand out to everyone. Only you hold the key.

- **Public key**: the open padlock, shared with the world.
- **Private key**: the key, never shared.

The padlock is built from two secret primes. Multiply them and you get the number everyone sees. Here is a toy version with tiny primes:

```python
p, q = 3, 11              # secret primes
n = p * q                 # 33, public
phi = (p - 1) * (q - 1)   # 20, secret
e = 3                     # public exponent
d = pow(e, -1, phi)       # 7, the private key

message = 4
cipher = pow(message, e, n)    # lock it with the public key
plain = pow(cipher, d, n)      # open it with the private key

print(cipher, plain)           # 31 4
```

Anyone can run `pow(message, e, n)`. Only someone who knows `phi` can compute `d`, and `phi` needs `p` and `q`. So the whole security question becomes: **can you split `n` back into `p` and `q`?**

## 2. The brute-force attack (and why it dies)

For 33, splitting is trivial:

```python
def trial_division(n):
    f = 2
    while f * f <= n:
        if n % f == 0:
            return f, n // f
        f += 1

print(trial_division(33))   # (3, 11)
```

A real RSA number has about 617 digits. This loop would need more steps than there are atoms in the universe. That is the whole defence: multiplying is instant, splitting is hopeless.

## 3. The hidden rhythm

In 1994, Peter Shor noticed a back door. Pick a number `a` and keep multiplying by it, keeping only the remainder after dividing by `n`. The values repeat. The length of the repeat is the **period**, or rhythm.

For `n = 15` and `a = 7`, the sequence is 1, 7, 4, 13, 1, 7, 4, 13 and so on. The rhythm is 4.

```python
def find_period(a, n):
    x, r = a % n, 1
    while x != 1:
        x = (x * a) % n
        r += 1
    return r

print(find_period(7, 15))   # 4
```

## 4. Rhythm to secret primes

Once you know the rhythm `r`, the primes fall out with a small trick:

1. Take half the rhythm: `r / 2 = 2`.
2. Compute `7^2 = 49`.
3. Take the gcd of 48 and 15, and of 50 and 15.

```python
from math import gcd

def factor_from_period(a, n):
    r = find_period(a, n)
    if r % 2:                      # need an even rhythm
        return None
    half = pow(a, r // 2, n)
    if half == n - 1:              # unlucky case, try another a
        return None
    return gcd(half - 1, n), gcd(half + 1, n)

print(factor_from_period(7, 15))   # (3, 5)
```

No guessing was involved. We found 3 and 5 purely from the rhythm.

So why does this not already break RSA? Because `find_period` above counts one step at a time. For a 617-digit `n` the rhythm is astronomically long, and counting it would take forever. **Finding the rhythm quickly is the only hard part.** That is exactly the job a quantum computer is good at.

## 5. What is a qubit?

A normal bit is 0 or 1. A qubit is a pair of numbers (called amplitudes) that say how much "0" and how much "1" it holds. Looking at it gives 0 or 1 at random, with probability equal to the amplitude squared.

```python
import numpy as np

ket0 = np.array([1, 0], dtype=complex)        # a definite 0

H = np.array([[1, 1],
              [1, -1]]) / np.sqrt(2)          # the Hadamard gate

spinning = H @ ket0
print(np.round(spinning.real, 3))             # [0.707 0.707]
print(np.round(abs(spinning) ** 2, 3))        # [0.5 0.5]  50/50 blend
```

This is the "spinning coin": half 0, half 1 until you look.

## 6. Cancelling wrong answers

Here is the trick that makes quantum computers more than random guessers. Apply the same gate again to the spinning qubit:

```python
back = H @ spinning
print(np.round(abs(back) ** 2, 3))            # [1. 0.]
```

A 50/50 blend went back to a definite 0. The two paths to "1" had opposite signs and cancelled, like a ripple meeting an opposite ripple in a pond, or your noise-cancelling earphones. This is **interference**. A good quantum program arranges for wrong answers to cancel and the right one to add up.

## 7. Finding the rhythm with a quantum trick

Now we combine everything. The quantum recipe for `a = 7`, `n = 15`:

1. Put a register of qubits into a blend of every step number `x`.
2. Compute `7^x mod 15` for all of them at once.
3. Measure the result. This leaves only the `x` values that share that result, which are evenly spaced by the rhythm.
4. Run the **quantum Fourier transform**. Interference cancels everything except spikes at multiples of `Q / r`.

We cannot run a real quantum chip here, but for a tiny case we can simulate the maths. NumPy's FFT is the same transform:

```python
import numpy as np

a, N, Q = 7, 15, 16                     # Q = number of x values (4 qubits)

# Step 2: the table 7^x mod 15 for every x
f = np.array([pow(a, x, N) for x in range(Q)])
print(f)    # [ 1  7  4 13  1  7  4 13  1  7  4 13  1  7  4 13]

# Step 3: measure the output, say we see the value 1.
# Only x values where f(x) == 1 survive: x = 0, 4, 8, 12
state = np.where(f == f[0], 1.0, 0.0).astype(complex)
state /= np.linalg.norm(state)

# Step 4: Fourier transform makes wrong answers cancel
spectrum = np.fft.fft(state) / np.sqrt(Q)
probs = abs(spectrum) ** 2

peaks = {k: round(float(p), 2) for k, p in enumerate(probs) if p > 1e-9}
print(peaks)    # {0: 0.25, 4: 0.25, 8: 0.25, 12: 0.25}
```

Out of 16 possible readings, only 0, 4, 8 and 12 can ever show up. They are spaced `Q / r = 4` apart, so:

```python
r = Q // 4
print(r)        # 4, the rhythm
```

Measure the qubits once and you get one of these peaks. A few lucky readings give you `r`, and the earlier `factor_from_period` turns `r` into 3 and 5.

On a real quantum computer the same steps work on numbers with hundreds of digits, and the machine never has to count the rhythm one step at a time.

## 8. The whole attack in one function

Only the period step needs quantum hardware. Everything else is ordinary code:

```python
import random
from math import gcd

def shor(n, find_period):
    """find_period(a, n) is the only quantum part."""
    while True:
        a = random.randrange(2, n)
        g = gcd(a, n)
        if g > 1:                       # lucky guess, already a factor
            return g, n // g
        r = find_period(a, n)
        if r % 2 == 0:
            half = pow(a, r // 2, n)
            if half != n - 1:
                return gcd(half - 1, n), gcd(half + 1, n)

print(shor(15, find_period))   # (3, 5) or (5, 3)
print(shor(21, find_period))   # (3, 7) or (7, 3)
```

Here `find_period` is our slow classical version. Swap in a quantum one and the same function breaks real keys.

## 9. Should you worry?

Not today, but plan for it.

| | Qubits |
| --- | --- |
| Needed to break real RSA (best estimate, 2025) | Just under 1 million, running about a week |
| Biggest useful machines today | Around 1,000 |

Qubits are fragile, so engineers bundle many shaky ones into one reliable one. The gap is large, but estimates keep shrinking: in 2012 the figure was about a billion.

**Collect now, open later.** An attacker can record encrypted traffic today and decrypt it years later. For medical records, government data or banking data, that is a real risk.

**The fix already exists.** In 2024, NIST approved the first post-quantum algorithms. They do not depend on prime factoring, so the rhythm trick does nothing against them. Chrome, Firefox, Signal and iMessage already use them. If you build software, check which cryptography libraries you depend on and plan a migration.

## Summary

1. RSA multiplies two secret primes. Splitting the product is hopeless for normal computers.
2. Every RSA number hides a repeating rhythm, and the rhythm gives away the primes (sections 3 and 4).
3. Qubits hold blends of 0 and 1 (section 5).
4. Interference cancels wrong answers and keeps the right one (section 6).
5. The quantum Fourier transform uses this to find the rhythm fast (section 7).
6. Today's machines are roughly 1,000 times too small. Post-quantum locks are already rolling out.

The threat is not science fiction, and it is not here yet. Treat it as a deadline.

*Want the deeper maths? Read the detailed companion guide: [How quantum computers could break RSA](https://claude.ai/artifact/7eTGakyi5yHHYLPKNaaFk7).*
