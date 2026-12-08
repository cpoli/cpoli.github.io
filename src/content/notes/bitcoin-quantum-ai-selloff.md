---
title: Bitcoin lost half its value in a month. Nothing was broken.
description: The December 2026 sell-off priced in two fears, quantum computers cracking Bitcoin's keys and AI cracking encryption. Neither has happened, and neither is close. Why, with runnable code.
date: 2026-12-08
kit: cybersecuritykit
draft: false
---

Bitcoin fell to **$40,907** on 5 December 2026, about half its price on 4 November and its lowest since January 2024. The trigger was a week of cryptography headlines:

- **1 December.** Anthropic said unreleased Claude models had helped it write theoretical papers on lattice cryptography, the mathematics behind NIST's new post-quantum standards.
- **2 December.** The NSA urged an "immediate" move to post-quantum cryptography, citing "recent discoveries" that frontier AI companies had disclosed to the government.
- **3 December.** Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle backed the call in a joint statement.
- **5 December.** OpenAI and Anthropic said they would migrate their own systems by mid-2027.

Markets read this as "AI and quantum computers can break crypto". Standard Chartered cut its year-end target from $100,000 to $60,000. Binance moved 340,000 BTC (about $15 billion) to fresh addresses, and coins mined in 2009–2010 moved for the first time in 17 years.

Coverage: [CNBC](https://www.cnbc.com/2026/12/05/bitcoin-ai-encryption-quantum-risk.html), [CNBC](https://www.cnbc.com/2026/12/08/binance-bitcoin-quantum-fears.html), [The Register](https://www.theregister.com/security/2026/12/01/phew-ai-hasnt-broken-encryption-and-thrown-the-world-into-chaos/5313561), [The Register](https://www.theregister.com/security/2026/12/02/nsa-pushes-post-quantum-cryptography-but-quantum-computers-not-the-cause/5314095), [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-04/bitcoin-hovers-around-two-year-low-after-ai-quantum-panic).

Now read what was actually said. Anthropic: the results "do not have practical, real-world consequences for today's security systems". The NSA, CISA and the White House cyber office: AI advances "do not present an immediate and widespread threat". The AI result concerns lattices, which Bitcoin does not use. No one claimed a break of Bitcoin's signatures or of SHA-256.

The sell-off priced in two claims. Both are wrong.

## Claim 1: a quantum computer will soon steal your coins

Shor's 1994 algorithm does break the elliptic-curve signatures that protect Bitcoin. It turns the discrete logarithm into a period that a quantum Fourier transform reads off. [cybersecuritykit](https://cpoli.github.io/cybersecuritykit/) simulates it on a laptop:

```python
from cybersecuritykit import pqc

result = pqc.shor_factor(21, base=2, seed=1)
print(result.period, result.factors)
# 6 (3, 7)
```

It works. It also stops at numbers below 64, because a classical simulation must store $2^{\text{qubits}}$ amplitudes. That gap is the entire reason for building a quantum computer. The [Shor example](https://cpoli.github.io/cybersecuritykit/api/gallery/pqc/quantum/plot_02_shor_period_finding.html) shows the interference peaks.

Now compare what Bitcoin's curve needs with what exists:

| | Needed for secp256k1 | Best demonstrated, 2026 |
|---|---|---|
| Error-corrected (logical) qubits | about 2,330 | about a dozen |
| Largest number factored by Shor on real hardware | a 256-bit key | 15 |

The left column is from Roetteler and colleagues (2017), whose circuit also runs about $10^{11}$ gates without a single uncorrected fault. The right column comes from the 2026 records by Quantinuum and Microsoft. Each logical qubit also costs hundreds to thousands of physical ones. The most aggressive estimate, Alice & Bob's 29,588 "cat qubits" running for 62 minutes, is the company's own, unreviewed, and describes hardware nobody has built.

Bitcoin's design adds two more layers:

- **Most coins are behind a hash.** Modern addresses publish only a hash of the public key, and a hash has no period for Shor to find. The key appears only when you spend, for about ten minutes. Even the 62-minute estimate is too slow to exploit that.
- **The exposed coins are known.** Old pay-to-public-key outputs, reused addresses and Taproot outputs show their keys on chain. Galaxy Research counts under 7 million BTC. That figure fell 3.7% in the week, as holders like Binance moved coins to hash-locked addresses. Nine Bitcoin developers have made post-quantum signatures their top priority and plan to draft proposals by the end of January 2027.

The risk is real, it is years away, and fixing it is an engineering task that has already started. It does not call for a fire sale.

## Claim 2: AI solves the math, so encryption falls

This is the bigger mistake. Breaking encryption is not like solving a math problem. A proof can be true and still useless as an attack.

**A faster algorithm on paper can be slower in practice.** Anthropic's algorithm is asymptotically faster than known attacks, but only at key sizes far larger than anyone uses. At real sizes, Anthropic says it is "dramatically slower" than existing methods. The Cryptography Incident Review Group called its cost "galactic", and it still needs a large quantum computer. "Faster as $n \to \infty$" is a theorem, not an attack.

**Security lives in the parameters, not the theorem.** The lattice attack on Learning With Errors (LWE), the problem behind ML-KEM, rests on the LLL lattice reduction, public since 1982. Here it is in cybersecuritykit, run at growing dimension:

```python
from cybersecuritykit import pqc

for n in [8, 12, 16, 20, 24]:
    keys = pqc.lwe_keygen(n, 2 * n, 97, eta=3, seed=0)
    found = pqc.lwe_lattice_attack(keys.public).secret == keys.secret
    print(n, found)
# 8 True
# 12 True
# 16 True
# 20 False
# 24 False
```

The method is identical in every row, and so is the math. Between dimension 16 and 20 the attack simply stops finding the key: the noise grows past what lattice reduction can see. ML-KEM-768 works in dimension 768. Knowing *how* an attack works was never the hard part. The [LWE lattice attack example](https://cpoli.github.io/cybersecuritykit/api/gallery/pqc/lwe/plot_10_lwe_lattice_attack.html) plots the cliff.

**Real breaks come from engineering, not from new math.** No one has ever stolen bitcoin by solving the elliptic-curve discrete logarithm. Thieves did steal it in 2013, when a bug in Android's random number generator made wallets sign two transactions with the same nonce. Two equations, one unknown, and out comes the key. With [blockchainkit](https://cpoli.github.io/blockchainkit/):

```python
import blockchainkit as bk

c = bk.crypto
private = 0xC0FFEE                                 # the secret key
public = c.public_key(private)                     # a point on secp256k1
first = c.sign(b"pay Bob", private, nonce=17)      # a broken RNG repeats
second = c.sign(b"pay Carol", private, nonce=17)   # the same nonce twice
c1 = c.challenge(b"pay Bob", first.commitment, public)
c2 = c.challenge(b"pay Carol", second.commitment, public)
print(hex(c.recover_reused_nonce_key(first, second, c1, c2)))
# 0xc0ffee
```

It is high-school algebra on the real curve. The same mistake leaked Sony's PlayStation 3 signing key in 2010. The [nonce reuse example](https://cpoli.github.io/blockchainkit/api/gallery/crypto/signatures/plot_04_nonce_reuse.html) shows the fix, deterministic RFC 6979 nonces, which every serious wallet now uses.

**There is no single lock to pick.** NIST standardised more than one family on purpose. If lattices weaken, there are hash-based signatures (SLH-DSA, FIPS 205), whose security rests only on the hash function, and the code-based backup HQC. The AI result is a reason to keep migrating on schedule. It is not a skeleton key.

## Reading the next headline

Three questions sort news from noise:

1. **Which system?** A result on lattices says nothing about secp256k1, and a result on secp256k1 says nothing about coins behind a hash.
2. **At what size, and at what cost?** "Asymptotically faster" and "galactic" both mean *not at real key sizes*.
3. **On what machine?** If the attack needs a quantum computer, check the logical-qubit count against the dozen that exist.

In December 2026 the answers were: lattices, not Bitcoin; slower at real sizes; and a quantum computer that does not exist. The cryptography held. The price did not.

The full chronology, from Shor and LLL to Kyber and SPHINCS+, is on cybersecuritykit's [post-quantum history page](https://cpoli.github.io/cybersecuritykit/history/pqc_breakthroughs.html), and every entry has a runnable example.
