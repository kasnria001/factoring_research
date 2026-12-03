# Applying the semiprime factorization algorithm to RSA-1024

## Abstract

For the public RSA-1024 challenge integer, the three new high-bit branches perform **zero lattice reductions**. The shared startup work actually executed on the challenge used **10.185 single-core CPU seconds** and returned no factor. The strongest fixed-input lower bound obtained here applies to one randomized exponent branch, which needs more than **$5.914\times10^{11}$** modular multiplications or squarings in expectation when run by itself. For nearly equal factor sizes, an explicitly scheduled portfolio has a **conditional budget of approximately $3.30\times10^{27}$** such operations through its one-stage elliptic-curve branches. The last figure is a smoothness-model estimate for the first verified factor. The factor sizes, actual group orders and end-to-end completion cost are unknown. [Fixed-input audit, §179][s179] · [Kernel benchmarks, §180][s180] · [Scheduled cost model, §181][s181]

## 1. Input and finite applicability

The input is the complete 309-digit challenge integer beginning `13506641086599522334` and ending `77236890927563`. The source text has SHA-256 digest `0c4c03f2defeb0755144b1ab7c6c9a02113c13b3ca1766ee61e4be063a07581a`. It is an odd nonsquare with bit length $n=1024$. Set $X^2=2^{1023}$ and $R=2^{\lceil n^{1/4}\rceil}=64$. Exact integer comparisons give

```math
\frac{N}{X^2}=1.50266369990159491514\ldots,\qquad
\lfloor n^{2/3}\rfloor=101,\qquad
\left\lceil\sqrt{n\lceil\log_2(n+2)\rceil}\right\rceil=107.
```

The decimal ratio is for display. The tests used the full input and integer interval endpoints. [Challenge integer][input] · [All finite parameters, §179][s179]

| Branch or theorem | Consequence for this input |
| --- | --- |
| Three high-bit routes in §177 | Their guard requires $1.220X^2\le N\lt 1.223X^2$. Each exits before its first lattice reduction. |
| The two first-band routes in §161, including the direct jump to round 64 | Every permitted first band has $N/X^2\lt 1.221$. In the separate forward continuation, the first compatible offset index is at least $2.82\times10^{82}$. |
| Calibrated moduli in §§159, 160 and 166 | Their allowable prime-power products miss the required interval $[2^{268},2^{269})$. These finite menus are empty. |
| The low-bit route in §174 | $N\bmod R^3=180683$. Its 19 offsets give two eligible prime labels, 442831 and 442843. The two sizes for the small factor are $s=110$, which gives $D=1/2$, and $s=2225\gt n$. Neither gives a valid integer window. |
| Real windows in §§164, 169 and 170 | The empty local modulus in §164 leaves a valid real window. The right-shift variant of §169 has a valid 727-bit shift. The §170 scale $T=1/8$ still defines an integer center by dividing the integer square root by eight and rounding down. These windows were tested. |
| Earlier asymptotic slow-input theorem | Its balanced box requires $N/X^2\le85/64$. Its probability bound for genuinely slow inputs therefore supplies no bound for this challenge. |

The finite exclusions above cover their stated guards, menus or certified windows. For example, being outside the proof interval for the modular graphs in §§168, 171 and 173 does not exclude all their candidates. The audit ran the first four labels each in §§168 and 171. The general algorithm still has a tight worst-case expected bit-time bound of $\exp(\Theta(\sqrt{n\log n}))$, and the fourth-root bound established for particular input families yields no runtime estimate merely by substituting $R=64$. [Full algorithm, §178][s178] · [Window and label certificates, §179][s179]

## 2. Work actually executed

The timings below are single-core CPU seconds for one execution on an AMD EPYC 9V74. The lattice tests used python-flint 0.9.0 and rechecked integer reconstruction and the reduced-polynomial norm before looking for integer roots. The modular arithmetic tests used GMP. The total covers the four startup runs shown. Separately measured validation and calibration experiments are outside this total. [Execution and accounting details, §§179–181][s181]

| Executed startup work | CPU seconds |
| --- | ---: |
| Nonhomogeneous inversion, right-shift and intersection windows, first labels in the two fixed-61-power branches, and associated square tests | 2.916 |
| All 98 distinct variable-degree windows of §150 | 3.866 |
| Three public-exponent tests with base 2, including 4,194,304 cross-table shifts | 2.657 |
| First 64 reproducible unit bases in the randomized squaring chain of §172 | 0.746 |
| **Total** | **10.185** |

In the variable-degree tests, 84 windows used certified lattice reductions. The final 14 had radius one and were checked by 28 exact divisibility tests. None returned a factor. The base-2 phase exercised all 1,024 indices of the original and smooth exponents, as well as all $1024\cdot64^2$ cross-table shifts. Its batch gcds were all 1. The entire synchronized discrete-log phase of §172 is excluded on this input because entry at any index requires every tested base to become 1 modulo $N$. Base 2 also rules out the complete group-annihilation promises in §§167 and 172. Other bases can still produce a factor by an incidental gcd. [Window, shift and entry certificates, §§179–180][s180]

The normalized short-scalar curve kernel was also executed on this exact modulus. Its separate measurement used the same seeded curve sequence at every scale. None of the curves returned a factor. [Curve measurements, §181][s181]

| Smoothness bound $W$ | Curves | Scalar bits | Modular multiplications | Modular squarings | CPU seconds |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 64 | 16 | 84 | 127,136 | 88,896 | 0.220 |
| 4,096 | 16 | 5,913 | 966,512 | 555,216 | 1.046 |
| 65,536 | 8 | 94,433 | 6,856,696 | 3,818,408 | 6.223 |
| 1,048,576 | 1 | 1,512,546 | 13,620,104 | 7,567,866 | 13.176 |

The Dixon sampler independently drew 1,048,576 in-range bases, with one gcd and one modular square per base. It found no factor. Trial division by all 82,025 primes up to $2^{20}$ also found none. A later batch-smoothness test used 8,192 genuine squared representatives. At factor-base bound $2^{20}$, the batch filter matched exact trial division for each of the 4,096 representatives used for the cross-check. At that measured scale, amortized filtering took about 76 microseconds per representative with a remainder tree and 3.12 milliseconds with trial division, including setup of the two product trees in the batch figure. None of the measured small-base batches yielded a fully smooth row. This experiment does not determine the smoothness rate at a production factor-base bound. [Sampling, §179][s179] · [Batch filtering, §180][s180]

## 3. An input-specific lower bound for the randomized exponent branch

Let $L=\prod_{\ell\le64,\ \ell\ \mathrm{prime}}\ell^{1024}$, and let $E=2L\prod_{j=0}^{1023}(N-2^j)$. The audit raised $2^E\bmod N$ successively to the maximal prime powers not exceeding $B_0=64{,}000{,}000$. The resulting difference from 1 had gcd 1 with $N$. For either hidden prime $r$, the order of $2^E\bmod r$ therefore exceeds $B_0$. The order is odd because $2^{1024}\mid L$. Consequently $r\ge 2B_0+3=128{,}000{,}003$. The witness used 3,785,086 primes. It is a separate certificate from the startup runs. [Order certificate, §179][s179]

A successful §172 squaring chain requires its base to lie in the kernel of the $E$-power map on at least one side, or to yield a factor at the initial nonunit check. The order witness bounds the kernel fraction on each side by $1/(B_0+1)$. Including the initial check, the per-round success probability is bounded by $2/(B_0+1)+1/(2B_0+3)+1/\sqrt N\lt 3.90625\times10^{-8}$. The measured implementation uses 19,949 squarings and 3,154 other modular multiplications per unit round. Its standalone expected cost exceeds $5.914\times10^{11}$ such operations. A faster return from a different branch can stop the full algorithm earlier. [Batch end checks and exact per-round counts, §180][s180]

## 4. Conditional first-factor cost of the scheduled portfolio

### 4.1 Curve cost and success assumptions

The principal priced route uses curves with a marked two-torsion point. Scaling the horizontal coordinate by the unit coordinate of the original difference point leaves the gcd readout invariant and reduces a Kummer ladder bit to nine modular multiplications and five modular squarings. The high-power version can truncate each odd prime exponent at the largest exponent permitted by a public Hasse bound and retain the same readouts. The priority route uses the shorter scalar $K_W$.

```math
K_W=\prod_{3\le\ell\le W,\ \ell\ \mathrm{prime}}
\ell^{\lfloor\log_\ell W\rfloor}.
```

This is the odd part of $\operatorname{lcm}(1,\ldots,W)$. The complete curve variants continue in the background. The use of the shorter scalar changes the hit event, so the model charges the loss of the prime powers it omits. [Curve formulas, §117][s117] · [Truncation, §180][s180] · [Short scalar and schedule, §181][s181]

Count each 1024-bit modular multiplication or squaring as one main arithmetic operation. For $W=2^j$ the cost model uses $c_j=14\operatorname{bits}(K_W)+12{,}326$ per curve. The added term models the complete doubling and readout chain. At $W=2^{52}$, the estimate is $6.50\times10^{15}$ scalar bits and $9.10\times10^{16}$ main operations per curve. There are approximately $1.29\times10^{14}$ primes below this bound. A monolithic scalar would occupy about $8.12\times10^{14}$ bytes. The group operations can consume blocks of prime powers, and a working benchmark at this scale would still need to price prime generation, staging, memory traffic, gcd, inversion and communication. [Scalar and cost accounting, §181][s181]

The model takes $q=N/p$ and approximates the smoothness of a local group order by that of an ordinary integer of size $r/4$, for $r=p,q$. For $u_r=\log(r/4)/\log W$, let $\rho$ be the Dickman function, extended by zero on negative arguments and equal to one on $[0,1]$. The model's per-side hit probability is

```math
 b_r=\frac14\max\left\{0,\rho(u_r)-
  \left(W^{-1/2}+\frac1{\lfloor\sqrt W\rfloor}\right)\rho(u_r-2)\right\}.
```

The factor $1/4$ models the marked-point readout. The subtraction accounts for odd prime powers that exceed $W$ despite being supported on primes at most $W$. For a prime $\ell$ with smallest omitted power $b_\ell$, $W\lt b_\ell\le W^2$. The sum of $1/b_\ell$ over $\ell\le\sqrt W$ is at most $W^{-1/2}$, and the sum over larger primes is at most $1/\lfloor\sqrt W\rfloor$. The denominator bound is arithmetic. The Dickman substitution and distribution of group orders remain modeling assumptions. For independent local outcomes the cost model counts exactly one marked hit, giving $s_j=b_p+b_q-2b_p b_q$. [Probability model and deduction for missed powers, §181][s181]

### 4.2 First success under the public allocation

The 1024-bit schedule allocates $31/32$ of the common working budget to $W=2^{52}$, $1/64$ equally to the eight smaller bounds with $j\in\lbrace13,23,24,29,35,39,44,48\rbrace$, and $1/64$ to all original processes. The shares sum to one. With independent completed curve trials, the model survival function at work $t$ is

```math
S(t)=\prod_j (1-s_j)^{\lfloor w_jt/c_j\rfloor}.
```

Integrating $S(t)$ gives the expected budget through these priced curve routes. The calculation pays the reserved original-process share without crediting unmeasured successes from that share. Every verified factor, from any branch, terminates the actual schedule. [Schedule, survival integral and quadrature, §181][s181]

| Assumed $\log_2 p$ for the smaller prime | Main arithmetic budget for the scheduled portfolio |
| ---: | ---: |
| 128 | $1.77\times10^{15}$ |
| 256 | $5.23\times10^{20}$ |
| 384 | $1.30\times10^{24}$ |
| 448 | $8.35\times10^{25}$ |
| Nearly equal sizes, $\log_2\sqrt{N}=511.794\ldots$ | **$3.30\times10^{27}$** |

The nearly equal factor row uses approximately $3.20\times10^{27}$ operations if the $W=2^{52}$ route runs alone. Its scheduled integral falls between $3.297\times10^{27}$ and $3.304\times10^{27}$ under the published numerical integration. These endpoints bound the reported quadrature error in the model. They do not quantify uncertainty in actual point orders or factor sizes. The preceding full-height Hasse-capped curve model gave $6.6\times10^{28}$ operations in the nearly equal case. The change to the shorter scalar and normalized ladder reduces the modeled main cost by about a factor of 20 even after reserving time for the other routes. The 10.185 measured CPU seconds and the curve operation counts cannot be converted into a large-job wall-clock forecast without pricing the unmeasured stages and resources. [Full-height reference, §180][s180] · [Final modeled comparison, §181][s181]

### 4.3 Dixon remains a separate fallback

The default Dixon factor-base bound on this $N$ is $Y=435420528868984918995708577082$. Explicit prime-count bounds give $6.38\times10^{27}\lt \pi(Y)\lt 8.01\times10^{27}$. If the baseline builds the full factor base and reaches its first fixed-size matrix, it collects at least $\pi(Y)+1$ smooth rows. For a bound $B$, write $a_B$ for the true fraction of unit-square representatives modulo $N$ that are $B$-smooth. A baseline that restarts its full batch after a failed dependency uses $2(\pi(B)+1)/a_B$ expected unit-square samples, apart from any earlier direct gcd. Retaining the parity basis and using the independent hidden root signs of each new dependent row gives an upper bound of $(\pi(B)+2)/a_B$ on the corresponding sample count. [Default parameters, §179][s179] · [Retained basis and batch smoothness tests, §180][s180]

Substituting ordinary-integer Dickman rates gives about $2.02\times10^{39}$ unit samples for default $Y$ and full-batch restarts. Under the same model, choosing $B=2^{78}$ instead gives about $6.83\times10^{37}$ samples with restarts, or a modeled upper bound of $3.42\times10^{37}$ with the retained basis. These counts price sampling rather than sieve, memory or matrix operations. The actual rate $a_B$ concerns the fixed challenge and its two hidden primes. The finite prefix cannot determine it. [Dixon numerical budget, §180][s180]

## 5. Historical estimates for other methods

The archived two-stage elliptic-curve design is a separate factorization route. Its Suyama-based parameter family puts a known factor of 12 into the local group orders. Its second stage tests a larger prime remainder with a separate baby-step–giant-step collision procedure. At $B_1=2^{50}$, polynomial parameter $d=12$ and giant-step budget $G=2^{39}$, the archive reports about $1.96\times10^9$ curves and $2.6216\times10^{25}M$. Here $M$ is a 1024-bit modular multiplication, a squaring costs $0.8M$, an inverse costs $80M$, and a full second-stage position is assigned $2300M$. The last unit price and the success probability are model inputs. This budget uses a larger acceptance event and different arithmetic pricing from Section 4. The archive's separate relation and two-prime lattice proposal gives $2.28\times10^{24}M$ in one specified cost scenario with $B=2^{38}$ and $40M$ per rational-side candidate. That figure depends on obtaining enough usable, independent relations and meeting the assumed filtering and linear-algebra budgets. [Historical two-stage curve model][ecm] · [Historical relation-sieving model][lattice]

The general number field sieve (GNFS) estimates use a distinct computation and machine-based units. The archived comparison extrapolates the leading GNFS exponent

```math
s(x)=(64/9)^{1/3}(\log x)^{1/3}(\log\log x)^{2/3}
```

by multiplying earlier project costs by $e^{s(N)-s(N_0)}$. From RSA-250 it obtains roughly **546,000 reference CPU core-years**. From RSA-896 it obtains roughly **899 H100 GPU-years**. The RSA-260 project separately published a forecast of **1,050 GPU-years** for RSA-1024. The projections depend on the calibration hardware, finite-size effects, polynomial selection, relation yield and the matrix computation. They have no direct conversion to the modular-operation counts in Section 4. [Archived GNFS comparison][gnfs] · [RSA-250 source](https://cse.ucsd.edu/about/news/new-record-set-cryptographic-challenge) · [RSA-896 source](https://saweis.net/posts/rsa-896) · [RSA-260 project](https://cognition.com/blog/factoring-rsa-260)

[s117]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/research/117_本轮合并算法与四次根预算的剩余输入.md
[s178]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/research/178_半素数分解算法_完整伪代码与逐输入复杂度.md
[s179]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/research/179_RSA1024_最终算法的实际代入与计数.md
[s180]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/research/180_RSA1024_算术内核实测与重算预算.md
[s181]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/research/181_RSA1024_优化后整机首次成功预算.md
[input]: ../data/RSA-1024.txt
[ecm]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_operation_counts.md
[lattice]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_two_prime_lattice.md
[gnfs]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_portfolio.md
