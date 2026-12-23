# Constructions for larger emirpimes

*Project status as of December 23, 2026*

An [emirpimes](https://oeis.org/A097393) is a semiprime whose decimal reversal is a different semiprime. For example, $143=13\cdot11$ and $341=31\cdot11$. Both products share the factor 11. The same principle works at much larger scales. Once the two multipliers are known primes and reversal is established, proving the shared factor prime certifies both numbers.

The [published project benchmark](https://web.archive.org/web/20261223000525/https://github.com/JShweiri/emirpimes) is **495,044 digits per number**. The two searches that could more than double this length face different problems. The million-digit families have explicit proof criteria but no confirmed prime at the target size. The 8,177,208-digit construction has a specific probable prime but no practical proof yet.

| Construction | Digits per number | Current evidence | Remaining problem |
| --- | ---: | --- | --- |
| Extend the benchmark | 495,045 or more | The existing pair uses three proven primes | Find larger factors that preserve reversal |
| FastPairs | 1,000,000 or more | 1,628 candidates survived sieving through $10^{10}$ | Find a prime and verify a witness |
| $Q_m$ | 1,000,000 or more | A proved 290-digit example and four large sieve survivors | Find a prime and verify a Lucas witness |
| Decimal repunit | 8,177,208 | The shared factor passed probable-prime testing | Certify the specific repunit |

## Extending the 495,044-digit construction

The benchmark combines Andersen’s 5,014-digit pair of reversed primes with [Batalov’s 490,031-digit palindromic prime](https://t5k.org/top20/page.php?id=53). Multiplying both primes by the palindrome preserves reversal when no column of the decimal multiplication generates a carry. Reversing the factors then reverses the sequence of column sums.

For a carry-free product of a $k$-digit prime and a $d$-digit palindrome, the length is $k+d-1$. The benchmark therefore has $5{,}014+490{,}031-1=495{,}044$ digits. Holding one factor fixed gives two ways to exceed it.

- A compatible pair of reversed primes needs at least **5,015 digits** per prime.
- A compatible palindromic prime needs at least **490,033 digits**. Every even-length decimal palindrome is divisible by 11, which excludes 490,032 digits.

Compatibility depends on the digit pattern. A longer palindrome can introduce carries that break the reversal.

## FastPairs

### Three blocks without carries

For $m\ge 8$ and $c\in\{3,5,6,8,9\}$, define

```math
P_{m,c}=10^{2m}+c\,10^m+1,\qquad
X=10011101\,P_{m,c},\qquad Y=10111001\,P_{m,c}.
```

The two eight-digit multipliers are primes and reversals of each other. Each contains only zeros and ones, so multiplying by $c$ replaces each one with $c$ without carrying. The shifts by $m$ and $2m$ positions keep the three blocks separate. Each product has $2m+8$ digits.

At $m=8$ and $c=5$, the blocks touch. Spaces mark the block boundaries.

```text
X = 10011101 50055505 10011101
Y = 10111001 50555005 10111001
```

The first million-digit length occurs at $m=499996$. A larger example, $P_{524288,6}=10^{1048576}+6\cdot10^{524288}+1$, would yield **1,048,584 digits** per number if prime.

### Eliminating composites with JumpSieve

For even $m$, let $y=10^{m/2}$. If a prime $q$ divides $P_{m,c}$, then dividing the defining equation by $y^2$ modulo $q$ gives $y^2+y^{-2}\equiv-c$. Hence

```math
(y+y^{-1})^2\equiv 2-c\pmod q,\qquad
(y-y^{-1})^2\equiv -2-c\pmod q.
```

Both right-hand sides must be squares modulo $q$. For example, when $c=6$, the values are $-4$ and $-8$. For an odd prime this requires $q\equiv1\pmod8$.

For each of $c=3,5,6,8$ and primes $q>7$, the two conditions leave 48 of the 192 invertible residue classes modulo 840. JumpSieve can skip the other 75% of classes for that coefficient. This reduces the number of divisor checks without changing the prime density. For even $m$, $P_{m,9}$ is always divisible by 11.

The extended sieve found divisors for **408 of 2,036** queued candidates. The remaining **1,628** had no prime divisor at or below $10^{10}$.

### Screening and proof

Every candidate $P=P_{m,c}$ satisfies $P\equiv1\pmod8$. If $P$ is prime, then 2 is a quadratic residue modulo $P$, so Euler’s criterion gives $2^{(P-1)/2}\equiv1\pmod P$. A failed check rules out the candidate.

FastPairs uses a weighted fast Fourier transform (FFT) to accelerate the repeated modular squaring in this check. Writing $F=10^m$ gives $F^2\equiv-cF-1\pmod P$. This identity lets the multiplication step reduce every term in $F^2$ to a constant and a multiple of $F$.

A candidate that passes the screen still needs an exact check. Since $P-1=10^m(10^m+c)$, the factor $H=5^m$ divides $P-1$. A [Pocklington-type test](https://t5k.org/prove/prove3_1.html) uses an integer base $g$ and the residue $v=g^{(P-1)/5}\bmod P$. For this family, a single base proves primality if

```math
v^5\equiv1\pmod P
\qquad\text{and}\qquad
\gcd(v-1,P)=1.
```

For the three-block example above, $P_{8,5}=10000000500000001$. The base $g=2$ gives $v=3007625031388676$, which satisfies both conditions. A residue $v=1$ would be inconclusive.

<details>
<summary>Why one witness suffices</summary>

For every prime divisor $q$ of $P$, the order of $g$ modulo $q$ divides $P-1$ and does not divide $(P-1)/5$. The order therefore contains the full power of 5 dividing $P-1$. In particular, $q\equiv1\pmod H$.

If $P$ were composite, grouping its prime factors into two nonempty groups would give $P=(uH+1)(wH+1)$ for positive integers $u,w$. Expanding gives

```math
uwH+u+w=4^mH+c\,2^m.
```

Since $c\,2^m < H$, it follows that $uw\le4^m$. Also $u+w\le uw+1\le4^m+1 < H$. Comparing remainders and quotients gives $u+w=c\,2^m$ and $uw=4^m$. Consequently,

```math
(u-w)^2=4^m(c^2-4).
```

For every listed coefficient, $c^2-4$ lies strictly between $(c-1)^2$ and $c^2$. This rules out a composite $P$.

</details>

## The Qm construction with decimal carries

The second million-digit family uses a shared factor that is not palindromic. Set $D=91043627609$ and define

```math
Q_m=10^{2m+11}-D\,10^m-1,\qquad
X=35803\,Q_m,\qquad Y=79147\,Q_m.
```

Both multipliers are prime. For $m\ge5$, let $S$ denote a string of $m-5$ nines. The products have the following decimal expansions, with spaces separating concatenated fields.

```text
X = 35802 S 6740365000714972 S 64197
Y = 79146 S 2794170005630476 S 20853
```

For either multiplier $a$, the leading field is $a-1$. The remaining $2m+11$ digits are the nines’ complement of $aD\,10^m+(a-1)$, padded to that width before taking the complement. Subtracting each digit from nine produces the two runs of nines and the matching central and end fields. Each product has $2m+16$ digits.

### Lucas sequence proof

Here the known power of five divides $Q_m+1=10^m(10^{m+11}-D)$. For $Q=Q_m$, the [Lucas sequence](https://t5k.org/prove/prove3_2.html) used by `Qm` is

```math
V_0=2,\qquad V_1=4,\qquad V_{j+2}=4V_{j+1}-V_j.
```

For $m\ge114$, a sufficient condition for primality is

```math
v=V_{(Q+1)/5}\bmod Q,\qquad v^2+v-1\equiv0\pmod Q.
```

The recurrence can be evaluated by doubling indices using $V_{2j}=V_j^2-2$ and $V_{2j+1}=V_jV_{j+1}-4$. The calculation therefore takes a number of modular steps proportional to the bit length of the index. The residue $v=2$ is inconclusive.

<details>
<summary>Why the Lucas condition rules out composites</summary>

Let $q$ be any prime divisor of $Q$, and take a root $z$ of $Z^2-4Z+1$ in the field with $q^2$ elements. The other root is $z^{-1}$, so $V_j=z^j+z^{-j}$ in this field. For $r=z^{(Q+1)/5}$, the condition on $v$ gives

```math
r^4+r^3+r^2+r+1=0.
```

Since $q\ne5$, the order of $r$ is exactly 5. Thus the order of $z$ divides $Q+1$ and does not divide $(Q+1)/5$, so it is divisible by $H=5^m$. The map $z\mapsto z^q$ permutes the two roots, giving $z^q=z$ or $z^q=z^{-1}$. Therefore $q\equiv\pm1\pmod H$.

Since $Q\equiv-1\pmod H$, a composite $Q$ would split into factors with opposite signs modulo $H$. Writing $A=10^{11}$, $C=A4^m$ and $E=D2^m$ gives

```math
Q=(uH-1)(wH+1),\qquad uwH+u-w=CH-E
```

for positive integers $u,w$. The inequality $C+E < H$ holds at $m=114$, and both $C/H$ and $E/H$ decrease thereafter. Since $|u-w|\le uw-1$,

```math
uw(H-1)\le CH-E-1 < (C+1)(H-1).
```

It follows that $uw\le C$. The multiple $u-w+E$ of $H$ has absolute value below $H$, so $u-w=-E$ and $uw=C$. This would imply

```math
(u+w)^2=4^m(D^2+4A).
```

The integer $D^2+4A$ lies strictly between $(D+2)^2$ and $(D+3)^2$, giving a contradiction.

</details>

### Search results

The Lucas condition proves that $Q_{137}$ is prime, establishing a **290-digit pair**. At the million-digit scale, the sieve covered all 40 exponents from 499,992 through 500,031. The first exponent gives exactly one million digits per product, but $7$ divides $Q_{499992}$. Four candidates had no prime divisor through $10^{10}$.

| Exponent $m$ | Digits per number |
| ---: | ---: |
| 499,993 | 1,000,002 |
| 500,009 | 1,000,034 |
| 500,023 | 1,000,062 |
| 500,029 | 1,000,074 |

None of these four candidates has a completed primality proof.

## The 8,177,208-digit repunit construction

For $n=8177207$, let $R_n$ be the decimal repunit with $n$ ones. Multiplying by 13 and 31 produces the same pattern as the small pair $143$ and $341$.

```math
R_n=\frac{10^n-1}{9},\qquad
13R_n=1\underbrace{44\ldots44}_{n-1}3,\qquad
31R_n=3\underbrace{44\ldots44}_{n-1}1.
```

Batalov and Propper reported $R_{8177207}$ as a [probable prime in May 2021](https://mathworld.wolfram.com/RepunitPrime.html). A proof of primality for this one integer would establish both 8,177,208-digit semiprimes.

### Elliptic curve primality proving

Elliptic curve primality proving (ECPP) uses the order of a point on an elliptic curve to reduce a primality claim to a smaller one. Repeating this step produces a certificate ending with a prime small enough to check directly.

[Enge and Underwood’s proof of the 109,297-digit repunit](https://enge.math.u-bordeaux.fr/blog/ecpp-109297.html) used 6,847 certificate steps and about 220 CPU-years over two years of elapsed time. The target has roughly 75 times as many digits. Applying the approximate fourth-power scaling of fast ECPP to that single result gives

```math
220\left(\frac{8177207}{109297}\right)^4
\approx 6.9\times10^9\ \text{CPU-years}.
```

This extrapolation illustrates the scale of the computation. Actual ECPP costs depend on certificate length, implementation and parallelism. The calculation provides neither a runtime forecast nor a lower bound.

### Cyclotomic restrictions on divisors

Since $n$ is prime, $R_n=\Phi_n(10)$, where $\Phi_n$ is the $n$th cyclotomic polynomial. For a prime divisor $q$ of $R_n$, the order of 10 modulo $q$ divides $n$. Order one would force $q=3$, but $R_n\equiv n\not\equiv0\pmod3$. The order is therefore $n$. Since $q$ is odd and $n$ is odd,

```math
q\equiv1\pmod{2n},\qquad 2n=16{,}354{,}414.
```

The size of this modulus explains why the earlier proofs do not transfer directly. At $m=500000$, the modulus $5^m$ has 349,486 digits. Together with the sparse decimal formulas for $P_{m,c}$ and $Q_m$, it determines the coefficients of a hypothetical factorization. The repunit congruence has an eight-digit modulus and still permits an enormous number of possible divisors below $\sqrt{R_n}$.

The experimental `RepunitTrace` approach combines related algebraic values through traces and uses multiplicative characters to distinguish possible divisor classes. The remaining character checks and the final search over admissible cases are unresolved. No complete certificate or defensible runtime estimate has emerged from this approach.

## Search cost and prime density

The following estimates extrapolate short CPU benchmarks at the million-digit scale. Neither timing comes from a complete run.

| Implementation | Operation | Projected time |
| --- | --- | ---: |
| FastPairs | One FFT screen for a candidate | 4.6 hours |
| Qm | One exact Lucas witness attempt at $m=499993$ | 4.3 days |

The estimates cover different amounts of work. The FFT screen rejects candidates that fail a necessary condition. The Lucas computation can supply a complete proof.

### A reference model for search size

For an integer near $10^L$, the [prime number theorem](https://mathworld.wolfram.com/PrimeNumberTheorem.html) gives a prime density of about $1/(L\ln 10)$. By [Mertens’ product theorem](https://mathworld.wolfram.com/MertensTheorem.html), the fraction of integers with no prime divisor through $B$ is approximately $e^{-\gamma}/\ln B$, where $\gamma$ is the Euler–Mascheroni constant. Dividing the two estimates gives

```math
p\approx\frac{e^\gamma\ln B}{L\ln10}.
```

For $L=10^6$ and $B=10^{10}$, this gives about **one prime per 56,146 survivors**. If each survivor were an independent sample at that density, the chance of at least one prime among $s$ survivors would be $1-(1-p)^s$.

| Survivors tested | Probability under the model |
| ---: | ---: |
| 4 | 0.007% |
| 1,628 | 2.86% |
| 5,916 | 10% |
| 38,917 | 50% |
| 129,280 | 90% |

The structured families may have different prime densities and correlations between exponents. These percentages describe a random-integer model. Neither search has established an empirical success rate at one million digits.

## Reusing primes with existing proofs

An identity that pairs existing proven primes with compatible prime multipliers would avoid the large primality search. The main difficulty is controlling carries across the entire decimal expansion.

### A restriction for separated blocks

Consider a shared factor $M=k10^n\pm1$ with $k>1$ and $10\nmid k$. For distinct prime multipliers $a,b$ with $ka,kb < 10^n$, the leading and trailing blocks are separate. Under these assumptions, $aM$ and $bM$ cannot be reversals.

<details>
<summary>Proof using reversal modulo 11 and the final digit</summary>

Let $t$ be the common width of the leading blocks, which must agree in length if the products are reversals. Write $\operatorname{rev}_t(x)$ for reversal in exactly $t$ decimal positions, including leading zeros.

For $M=k10^n+1$, comparing the leading block of $aM$ with the trailing digits of $bM$ gives $ka=\operatorname{rev}_t(b)$. For $M=k10^n-1$, the leading block is $ka-1$ and the trailing block of $bM$ is $10^n-b$, giving $ka=10^t-\operatorname{rev}_t(b-1)$. The same identities hold with $a,b$ exchanged.

Since $10\equiv-1\pmod{11}$, fixed-width reversal multiplies a residue by $(-1)^{t-1}$ modulo 11. In either case, applying the two identities in succession gives

```math
(k^2-1)a\equiv(k^2-1)b\equiv0\pmod{11}.
```

The distinct primes cannot both be 11, so $k\equiv\pm1\pmod{11}$. This excludes $2\le k\le9$. For $k\ge11$, the leading blocks have more digits than the multipliers. Reversing the padded fields then forces both $ka$ and $kb$ to end in zero. Since $\gcd(a,b)=1$, this forces $10\mid k$, contrary to the normalization.

</details>

### Carry analysis for other decimal forms

A finite-state search tracks the possible incoming and outgoing carries at matching digit positions. A partial assignment can be discarded as soon as the two product digits disagree or no valid carry remains. A bounded search involving the four [1,234,567-digit palindromic primes listed by PrimePages](https://t5k.org/top20/page.php?id=53) found no compatible pair within the tested multiplier ranges. Overlapping blocks and different large factors remain open cases.

## Open research problems

| Approach | Mechanism | Evidence needed |
| --- | --- | --- |
| New reversal identities | Solve the carry equations for overlapping blocks or for two different proven prime factors | A pair of exact reversed products with proofs for all prime factors |
| Higher prime density | Analyze how divisibility varies with the coefficient and exponent, then test promising subfamilies against the same sieve cutoff | A higher rate of primes per screened survivor across independent samples |
| Faster screening | Combine multiplication and reduction in batched or GPU FFT implementations | Complete runs with measured throughput and independent checks of the residues |
| Repunit certification | Strengthen the known divisor congruence using character and trace identities | A checkable argument excluding every composite case that survives the congruences |

A record claim requires exact formulas for both numbers, verification of their decimal lengths and reversal, and a primality proof for every factor in the two semiprime factorizations.
