# A 495,044-digit reversible semiprime

**Jason Shweiri** · 22 December 2026 · [Decimal data](https://github.com/JShweiri/emirpimes/blob/main/record.md)

Reverse **1313** and you get **3131**. Both numbers are products of two primes, and reversing the digits changes just one factor.

```math
1313=13\times101
\qquad
3131=31\times101
```

A semiprime whose decimal reversal is a different semiprime is called an **emirpimes** (“semiprime” backwards). The same idea works with **495,044 digits**. The two products below share a 490,031-digit prime, and each has just **84 nonzero digits**.

## From 205,014 to 495,044 digits

In March 2011, [Jens Kruse Andersen reported a 205,014-digit record in *Prime Puzzles*](https://primepuzzles.net/puzzles/puzz_020.htm). His construction paired two 5,014-digit reversible primes with a 200,001-digit palindromic prime.

This example keeps Andersen’s two primes and replaces the shared factor with [Serge Batalov’s 490,031-digit palindromic prime](https://t5k.org/primes/page.php?id=138766). The resulting pair is **290,030 digits longer** than Andersen’s published record. What makes this particular palindrome work is the spacing of its nonzero digits.

## The two numbers

Andersen’s two primes are decimal reversals of one another.

```math
\begin{aligned}
A &= 10^{5013}+10^{3296}+10^{1834}+1 \\
B &= 10^{5013}+10^{3179}+10^{1717}+1
\end{aligned}
```

Batalov’s prime $Q$ has a 17-digit palindrome at its center. The other four nonzero digits are all 1s.

```math
\begin{aligned}
Q &= (10^{309648}+1)(10^{180382}+1) \\
  &\quad + 12345678987654321\cdot10^{245007}
\end{aligned}
```

The two products are

```math
N=AQ \qquad R=BQ.
```

## Why reversal works

Multiplying by $A$ adds four copies of $Q$, shifted by the positions of the four 1s in $A$. Counting from the units digit at position 0, reversal sends each shift $s$ to $5013-s$.

| Shift in $A$ | Reflected shift in $B$ |
| ---: | ---: |
| 0 | 5,013 |
| 1,834 | 3,179 |
| 3,296 | 1,717 |
| 5,013 | 0 |

The closest two shifts differ by 1,462 places. The longest nonzero block of $Q$ is only 17 digits wide, and its five blocks start more than 64,000 places apart. The shifts span just 5,013 places, so none of the nonzero digits overlap. **There are no carries.**

Reversing the product now reverses each copy of $Q$ and reflects its shift. Each copy stays the same because $Q$ is a palindrome. The table shows that the new shifts are exactly those of $B$.

The highest occupied position is $490030+5013=495043$, giving **495,044 digits**. Each of the four copies contributes 21 nonzero digits.

## Check every digit

This Python 3 script uses the standard library’s decimal arithmetic to compute both products exactly. Run it with assertions enabled. The precision exceeds the length of either product, and any inexact calculation raises an error.

```python
from decimal import Decimal, Inexact, localcontext

with localcontext() as ctx:
    ctx.prec = 500_000
    ctx.traps[Inexact] = True
    t = Decimal(10)
    A = t**5013 + t**3296 + t**1834 + 1
    B = t**5013 + t**3179 + t**1717 + 1
    Q = (t**309648 + 1) * (t**180382 + 1) + 12345678987654321 * t**245007
    N, R = str(A * Q), str(B * Q)

assert str(A)[::-1] == str(B)
assert str(Q)[::-1] == str(Q)
assert len(N) == len(R) == 495_044
assert N.count("0") == R.count("0") == 494_960
assert N != R and N[::-1] == R
print("Verified all 495,044 digits in both directions.")
```

The script checks the products and their reversal. To establish that both are semiprimes, we also need a primality proof for each factor.

- **$Q$** — [PrimePages entry 138766](https://t5k.org/primes/page.php?id=138766) records the proof by OpenPFGW. This is the external input to the verification.
- **$A$ and $B$** — [Andersen’s report](https://primepuzzles.net/puzzles/puzz_020.htm) gives both primes. The optional check below reproves them from scratch.

<details>
<summary><strong>Optional proof of the two 5,014-digit factors</strong></summary>

Run this block separately with assertions enabled. The modular exponentiations can take a minute.

```python
from math import gcd

def prove(n, k, w):
    F = 10**k
    assert (n - 1) % F == 0
    for ell, base in ((2, w), (5, 2)):
        x = pow(base, (n - 1) // ell, n)
        assert pow(x, ell, n) == 1
        assert gcd(x - 1, n) == 1
    h, r = divmod((n - 1) // F, F)
    assert h + 1 < F
    assert (r*r - 4*h) % 7 == 6

prove(10**5013 + 10**3296 + 10**1834 + 1, 1834, 7)
prove(10**5013 + 10**3179 + 10**1717 + 1, 1717, 19)
print("Proved A and B prime.")
```

For either candidate $n$, put $F=10^k$. For each prime $p$ dividing $n$, the first two checks in the loop force the order of the chosen base modulo $p$ to divide $n-1$ but not $(n-1)/\ell$. For $\ell=2$ and $5$, respectively, this puts the full powers of 2 and 5 dividing $n-1$ into $p-1$. Thus every prime divisor, and hence every divisor, is congruent to 1 modulo $F$. See [Pocklington’s theorem](https://t5k.org/prove/prove3_1.html).

Write $n=hF^2+rF+1$ with $0\le r<F$. A composite $n$ would equal $(aF+1)(bF+1)$ for positive integers $a,b$. Comparing terms gives $ab\le h$, so $a+b\le ab+1\le h+1<F$. Reducing the expansion modulo $F$ after subtracting 1 and dividing by $F$ gives $a+b=r$, and therefore $ab=h$.

It follows that $r^2-4h=(a-b)^2$. But for both candidates the left side is 6 modulo 7, while a square modulo 7 can only be 0, 1, 2 or 4. This proves both candidates prime. The proof for $Q$ comes from PrimePages.

</details>

---

[Related project · A 2,026-digit strobogrammatic emirp](https://github.com/JShweiri/strobogrammatic-emirp)

