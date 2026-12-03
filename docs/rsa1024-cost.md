# Applying the semiprime factorization algorithm to RSA-1024

## Abstract

For the public RSA-1024 challenge integer, the three new high-bit branches perform **zero lattice reductions**. The shared startup work actually executed on the challenge used **10.185 single-core CPU seconds** and returned no factor. The strongest fixed-input lower bound obtained here applies to one randomized exponent branch, which needs more than **5.914 × 10<sup>11</sup>** modular multiplications or squarings in expectation when run by itself. For nearly equal factor sizes, an explicitly scheduled portfolio has a **conditional budget of approximately 3.30 × 10<sup>27</sup>** such operations through its one-stage elliptic-curve branches. The last figure is a smoothness-model estimate for the first verified factor. The factor sizes, actual group orders and end-to-end completion cost are unknown. [Fixed-input audit, §179][s179] · [Kernel benchmarks, §180][s180] · [Scheduled cost model, §181][s181]

## 1. Input and finite applicability

The input is the complete 309-digit challenge integer beginning `13506641086599522334` and ending `77236890927563`. The source text has SHA-256 digest `0c4c03f2defeb0755144b1ab7c6c9a02113c13b3ca1766ee61e4be063a07581a`. It is an odd nonsquare with bit length <i>n</i> = 1024. Set <i>X</i><sup>2</sup> = 2<sup>1023</sup> and <i>R</i> = 2<sup>⌈<i>n</i><sup>1/4</sup>⌉</sup> = 64. Exact integer comparisons give

![N divided by X squared is 1.50266369990159491514 and continuing; floor of n to the power 2/3 is 101; the ceiling of the square root of n times the ceiling of log base 2 of n plus 2 is 107.](math/input-parameters.svg)

The decimal ratio is for display. The tests used the full input and integer interval endpoints. [Challenge integer][input] · [All finite parameters, §179][s179]

| Branch or theorem | Consequence for this input |
| --- | --- |
| Three high-bit routes in §177 | Their guard requires 1.220<i>X</i><sup>2</sup> ≤ <i>N</i> &lt; 1.223<i>X</i><sup>2</sup>. Each exits before its first lattice reduction. |
| The two first-band routes in §161, including the direct jump to round 64 | Every permitted first band has <i>N</i>/<i>X</i><sup>2</sup> &lt; 1.221. In the separate forward continuation, the first compatible offset index is at least 2.82 × 10<sup>82</sup>. |
| Calibrated moduli in §§159, 160 and 166 | Their allowable prime-power products miss the required interval [2<sup>268</sup>,2<sup>269</sup>). These finite menus are empty. |
| The low-bit route in §174 | <i>N</i> mod <i>R</i><sup>3</sup> = 180683. Its 19 offsets give two eligible prime labels, 442831 and 442843. The two sizes for the small factor are <i>s</i> = 110, which gives <i>D</i> = 1/2, and <i>s</i> = 2225 &gt; <i>n</i>. Neither gives a valid integer window. |
| Real windows in §§164, 169 and 170 | The empty local modulus in §164 leaves a valid real window. The right-shift variant of §169 has a valid 727-bit shift. The §170 scale <i>T</i> = 1/8 still defines an integer center by dividing the integer square root by eight and rounding down. These windows were tested. |
| Earlier asymptotic slow-input theorem | Its balanced box requires <i>N</i>/<i>X</i><sup>2</sup> ≤ 85/64. Its probability bound for genuinely slow inputs therefore supplies no bound for this challenge. |

The finite exclusions above cover their stated guards, menus or certified windows. For example, being outside the proof interval for the modular graphs in §§168, 171 and 173 does not exclude all their candidates. The audit ran the first four labels each in §§168 and 171. The general algorithm still has a tight worst-case expected bit-time bound of exp(Θ(√(<i>n</i> log <i>n</i>))), and the fourth-root bound established for particular input families yields no runtime estimate merely by substituting <i>R</i> = 64. [Full algorithm, §178][s178] · [Window and label certificates, §179][s179]

## 2. Work actually executed

The timings below are single-core CPU seconds for one execution on an AMD EPYC 9V74. The lattice tests used python-flint 0.9.0 and rechecked integer reconstruction and the reduced-polynomial norm before looking for integer roots. The modular arithmetic tests used GMP. The total covers the four startup runs shown. Separately measured validation and calibration experiments are outside this total. [Execution and accounting details, §§179–181][s181]

| Executed startup work | CPU seconds |
| --- | ---: |
| Nonhomogeneous inversion, right-shift and intersection windows, first labels in the two fixed-61-power branches, and associated square tests | 2.916 |
| All 98 distinct variable-degree windows of §150 | 3.866 |
| Three public-exponent tests with base 2, including 4,194,304 cross-table shifts | 2.657 |
| First 64 reproducible unit bases in the randomized squaring chain of §172 | 0.746 |
| **Total** | **10.185** |

In the variable-degree tests, 84 windows used certified lattice reductions. The final 14 had radius one and were checked by 28 exact divisibility tests. None returned a factor. The base-2 phase exercised all 1,024 indices of the original and smooth exponents, as well as all 1024 · 64<sup>2</sup> cross-table shifts. Its batch gcds were all 1. The entire synchronized discrete-log phase of §172 is excluded on this input because entry at any index requires every tested base to become 1 modulo <i>N</i>. Base 2 also rules out the complete group-annihilation promises in §§167 and 172. Other bases can still produce a factor by an incidental gcd. [Window, shift and entry certificates, §§179–180][s180]

The normalized short-scalar curve kernel was also executed on this exact modulus. Its separate measurement used the same seeded curve sequence at every scale. None of the curves returned a factor. [Curve measurements, §181][s181]

| Smoothness bound <i>W</i> | Curves | Scalar bits | Modular multiplications | Modular squarings | CPU seconds |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 64 | 16 | 84 | 127,136 | 88,896 | 0.220 |
| 4,096 | 16 | 5,913 | 966,512 | 555,216 | 1.046 |
| 65,536 | 8 | 94,433 | 6,856,696 | 3,818,408 | 6.223 |
| 1,048,576 | 1 | 1,512,546 | 13,620,104 | 7,567,866 | 13.176 |

The Dixon sampler independently drew 1,048,576 in-range bases, with one gcd and one modular square per base. It found no factor. Trial division by all 82,025 primes up to 2<sup>20</sup> also found none. A later batch-smoothness test used 8,192 genuine squared representatives. At factor-base bound 2<sup>20</sup>, the batch filter matched exact trial division for each of the 4,096 representatives used for the cross-check. At that measured scale, amortized filtering took about 76 microseconds per representative with a remainder tree and 3.12 milliseconds with trial division, including setup of the two product trees in the batch figure. None of the measured small-base batches yielded a fully smooth row. This experiment does not determine the smoothness rate at a production factor-base bound. [Sampling, §179][s179] · [Batch filtering, §180][s180]

## 3. An input-specific lower bound for the randomized exponent branch

Let <i>L</i> = ∏<sub><i>ℓ</i> ≤ 64, <i>ℓ</i> prime</sub><i>ℓ</i><sup>1024</sup>, and let <i>E</i> = 2<i>L</i>∏<sub><i>j</i> = 0</sub><sup>1023</sup>(<i>N</i>−2<sup><i>j</i></sup>). The audit raised 2<sup><i>E</i></sup> mod <i>N</i> successively to the maximal prime powers not exceeding <i>B</i><sub>0</sub> = 64,000,000. The resulting difference from 1 had gcd 1 with <i>N</i>. For either hidden prime <i>r</i>, the order of 2<sup><i>E</i></sup> mod <i>r</i> therefore exceeds <i>B</i><sub>0</sub>. The order is odd because 2<sup>1024</sup> ∣ <i>L</i>. Consequently <i>r</i> ≥ 2<i>B</i><sub>0</sub> + 3 = 128,000,003. The witness used 3,785,086 primes. It is a separate certificate from the startup runs. [Order certificate, §179][s179]

A successful §172 squaring chain requires its base to lie in the kernel of the <i>E</i>-power map on at least one side, or to yield a factor at the initial nonunit check. The order witness bounds the kernel fraction on each side by 1/(<i>B</i><sub>0</sub> + 1). Including the initial check, the per-round success probability is bounded by 2/(<i>B</i><sub>0</sub> + 1) + 1/(2<i>B</i><sub>0</sub> + 3) + 1/√<i>N</i> &lt; 3.90625 × 10<sup>−8</sup>. The measured implementation uses 19,949 squarings and 3,154 other modular multiplications per unit round. Its standalone expected cost exceeds 5.914 × 10<sup>11</sup> such operations. A faster return from a different branch can stop the full algorithm earlier. [Batch end checks and exact per-round counts, §180][s180]

## 4. Conditional first-factor cost of the scheduled portfolio

### 4.1 Curve cost and success assumptions

The principal priced route uses curves with a marked two-torsion point. Scaling the horizontal coordinate by the unit coordinate of the original difference point leaves the gcd readout invariant and reduces a Kummer ladder bit to nine modular multiplications and five modular squarings. The high-power version can truncate each odd prime exponent at the largest exponent permitted by a public Hasse bound and retain the same readouts. The priority route uses the shorter scalar <i>K</i><sub><i>W</i></sub>.

![K sub W is the product over odd primes ell from 3 through W of ell raised to the floor of log base ell of W.](math/curve-scalar.svg)

This is the odd part of lcm(1,…,<i>W</i>). The complete curve variants continue in the background. The use of the shorter scalar changes the hit event, so the model charges the loss of the prime powers it omits. [Curve formulas, §117][s117] · [Truncation, §180][s180] · [Short scalar and schedule, §181][s181]

Count each 1024-bit modular multiplication or squaring as one main arithmetic operation. For <i>W</i> = 2<sup><i>j</i></sup> the cost model uses <i>c</i><sub><i>j</i></sub> = 14 × bits(<i>K</i><sub><i>W</i></sub>) + 12,326 per curve. The added term models the complete doubling and readout chain. At <i>W</i> = 2<sup>52</sup>, the estimate is 6.50 × 10<sup>15</sup> scalar bits and 9.10 × 10<sup>16</sup> main operations per curve. There are approximately 1.29 × 10<sup>14</sup> primes below this bound. A monolithic scalar would occupy about 8.12 × 10<sup>14</sup> bytes. The group operations can consume blocks of prime powers, and a working benchmark at this scale would still need to price prime generation, staging, memory traffic, gcd, inversion and communication. [Scalar and cost accounting, §181][s181]

The model takes <i>q</i> = <i>N</i>/<i>p</i> and approximates the smoothness of a local group order by that of an ordinary integer of size <i>r</i>/4, for <i>r</i> = <i>p</i>,<i>q</i>. For <i>u</i><sub><i>r</i></sub> = log(<i>r</i>/4)/log <i>W</i>, let <i>ρ</i> be the Dickman function, extended by zero on negative arguments and equal to one on [0,1]. The model's per-side hit probability is

![b sub r is one quarter times the maximum of zero and rho of u sub r minus the product of rho of u sub r minus 2 and the sum of W to the power negative one half and the reciprocal of the floor of the square root of W.](math/marked-hit-rate.svg)

The factor 1/4 models the marked-point readout. The subtraction accounts for odd prime powers that exceed <i>W</i> despite being supported on primes at most <i>W</i>. For a prime <i>ℓ</i> with smallest omitted power <i>b</i><sub><i>ℓ</i></sub>, <i>W</i> &lt; <i>b</i><sub><i>ℓ</i></sub> ≤ <i>W</i><sup>2</sup>. The sum of 1/<i>b</i><sub><i>ℓ</i></sub> over <i>ℓ</i> ≤ √<i>W</i> is at most <i>W</i><sup>−1/2</sup>, and the sum over larger primes is at most 1/⌊√<i>W</i>⌋. The denominator bound is arithmetic. The Dickman substitution and distribution of group orders remain modeling assumptions. For independent local outcomes the cost model counts exactly one marked hit, giving <i>s</i><sub><i>j</i></sub> = <i>b</i><sub><i>p</i></sub> + <i>b</i><sub><i>q</i></sub>−2<i>b</i><sub><i>p</i></sub><i>b</i><sub><i>q</i></sub>. [Probability model and deduction for missed powers, §181][s181]

### 4.2 First success under the public allocation

The 1024-bit schedule allocates 31/32 of the common working budget to <i>W</i> = 2<sup>52</sup>, 1/64 equally to the eight smaller bounds with <i>j</i> ∈ {13,23,24,29,35,39,44,48}, and 1/64 to all original processes. The shares sum to one. With independent completed curve trials, the model survival function at work <i>t</i> is

![S of t is the product over j of 1 minus s sub j, each term raised to the floor of w sub j times t divided by c sub j.](math/survival-function.svg)

Integrating <i>S</i>(<i>t</i>) gives the expected budget through these priced curve routes. The calculation pays the reserved original-process share without crediting unmeasured successes from that share. Every verified factor, from any branch, terminates the actual schedule. [Schedule, survival integral and quadrature, §181][s181]

| Assumed log<sub>2</sub> <i>p</i> for the smaller prime | Main arithmetic budget for the scheduled portfolio |
| ---: | ---: |
| 128 | 1.77 × 10<sup>15</sup> |
| 256 | 5.23 × 10<sup>20</sup> |
| 384 | 1.30 × 10<sup>24</sup> |
| 448 | 8.35 × 10<sup>25</sup> |
| Nearly equal sizes, log<sub>2</sub> √<i>N</i> = 511.794… | **3.30 × 10<sup>27</sup>** |

The nearly equal factor row uses approximately 3.20 × 10<sup>27</sup> operations if the <i>W</i> = 2<sup>52</sup> route runs alone. Its scheduled integral falls between 3.297 × 10<sup>27</sup> and 3.304 × 10<sup>27</sup> under the published numerical integration. These endpoints bound the reported quadrature error in the model. They do not quantify uncertainty in actual point orders or factor sizes. The preceding full-height Hasse-capped curve model gave 6.6 × 10<sup>28</sup> operations in the nearly equal case. The change to the shorter scalar and normalized ladder reduces the modeled main cost by about a factor of 20 even after reserving time for the other routes. The 10.185 measured CPU seconds and the curve operation counts cannot be converted into a large-job wall-clock forecast without pricing the unmeasured stages and resources. [Full-height reference, §180][s180] · [Final modeled comparison, §181][s181]

### 4.3 Dixon remains a separate fallback

The default Dixon factor-base bound on this <i>N</i> is <i>Y</i> = 435420528868984918995708577082. Explicit prime-count bounds give 6.38 × 10<sup>27</sup> &lt; <i>π</i>(<i>Y</i>) &lt; 8.01 × 10<sup>27</sup>. If the baseline builds the full factor base and reaches its first fixed-size matrix, it collects at least <i>π</i>(<i>Y</i>) + 1 smooth rows. For a bound <i>B</i>, write <i>a</i><sub><i>B</i></sub> for the true fraction of unit-square representatives modulo <i>N</i> that are <i>B</i>-smooth. A baseline that restarts its full batch after a failed dependency uses 2(<i>π</i>(<i>B</i>) + 1)/<i>a</i><sub><i>B</i></sub> expected unit-square samples, apart from any earlier direct gcd. Retaining the parity basis and using the independent hidden root signs of each new dependent row gives an upper bound of (<i>π</i>(<i>B</i>) + 2)/<i>a</i><sub><i>B</i></sub> on the corresponding sample count. [Default parameters, §179][s179] · [Retained basis and batch smoothness tests, §180][s180]

Substituting ordinary-integer Dickman rates gives about 2.02 × 10<sup>39</sup> unit samples for default <i>Y</i> and full-batch restarts. Under the same model, choosing <i>B</i> = 2<sup>78</sup> instead gives about 6.83 × 10<sup>37</sup> samples with restarts, or a modeled upper bound of 3.42 × 10<sup>37</sup> with the retained basis. These counts price sampling rather than sieve, memory or matrix operations. The actual rate <i>a</i><sub><i>B</i></sub> concerns the fixed challenge and its two hidden primes. The finite prefix cannot determine it. [Dixon numerical budget, §180][s180]

## 5. Historical estimates for other methods

The archived two-stage elliptic-curve design is a separate factorization route. Its Suyama-based parameter family puts a known factor of 12 into the local group orders. Its second stage tests a larger prime remainder with a separate baby-step–giant-step collision procedure. At <i>B</i><sub>1</sub> = 2<sup>50</sup>, polynomial parameter <i>d</i> = 12 and giant-step budget <i>G</i> = 2<sup>39</sup>, the archive reports about 1.96 × 10<sup>9</sup> curves and 2.6216 × 10<sup>25</sup><i>M</i>. Here <i>M</i> is a 1024-bit modular multiplication, a squaring costs 0.8<i>M</i>, an inverse costs 80<i>M</i>, and a full second-stage position is assigned 2300<i>M</i>. The last unit price and the success probability are model inputs. This budget uses a larger acceptance event and different arithmetic pricing from Section 4. The archive's separate relation and two-prime lattice proposal gives 2.28 × 10<sup>24</sup><i>M</i> in one specified cost scenario with <i>B</i> = 2<sup>38</sup> and 40<i>M</i> per rational-side candidate. That figure depends on obtaining enough usable, independent relations and meeting the assumed filtering and linear-algebra budgets. [Historical two-stage curve model][ecm] · [Historical relation-sieving model][lattice]

The general number field sieve (GNFS) estimates use a distinct computation and machine-based units. The archived comparison extrapolates the leading GNFS exponent

![s of x is (64 divided by 9) to the one-third power, times natural log of x to the one-third power, times natural log of natural log of x to the two-thirds power.](math/gnfs-exponent.svg)

by multiplying earlier project costs by <i>e</i><sup><i>s</i>(<i>N</i>)−<i>s</i>(<i>N</i><sub>0</sub>)</sup>. From RSA-250 it obtains roughly **546,000 reference CPU core-years**. From RSA-896 it obtains roughly **899 H100 GPU-years**. The RSA-260 project separately published a forecast of **1,050 GPU-years** for RSA-1024. The projections depend on the calibration hardware, finite-size effects, polynomial selection, relation yield and the matrix computation. They have no direct conversion to the modular-operation counts in Section 4. [Archived GNFS comparison][gnfs] · [RSA-250 source](https://cse.ucsd.edu/about/news/new-record-set-cryptographic-challenge) · [RSA-896 source](https://saweis.net/posts/rsa-896) · [RSA-260 project](https://cognition.com/blog/factoring-rsa-260)

[s117]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/research/117_本轮合并算法与四次根预算的剩余输入.md
[s178]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/research/178_半素数分解算法_完整伪代码与逐输入复杂度.md
[s179]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/research/179_RSA1024_最终算法的实际代入与计数.md
[s180]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/research/180_RSA1024_算术内核实测与重算预算.md
[s181]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/research/181_RSA1024_优化后整机首次成功预算.md
[input]: ../data/RSA-1024.txt
[ecm]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_operation_counts.md
[lattice]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_two_prime_lattice.md
[gnfs]: https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_portfolio.md
