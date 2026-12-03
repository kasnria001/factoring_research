# A GNFS work estimate for the public RSA-1024 challenge

The closest available **engineering comparison** puts conventional optimized GNFS at roughly **900–1,050 reference GPU-years**, with an independent historical extrapolation of roughly **546,000 reference CPU-core-years**. The repository's proposed two-prime lattice variant has a separate cost model. At a smoothness bound of $2^{38}$ and the archived reference prices, it gives **$2.29\times10^{24}$ 1,024-bit modular-multiplication equivalents**. That is an estimated **11.47-fold improvement over the repository's earlier curve model**. A matched modern GNFS comparison would require filtered relation rates and measured phase costs for both implementations. The figures below use the existing analyses of the public challenge number and decimal arithmetic on their tables. [Archived GNFS portfolio](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_portfolio.md) · [Archived two-prime lattice model](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_two_prime_lattice.md)

## The challenge-specific improvement

For the RSA-1024 challenge integer $N$, the archived portfolio uses the published homogeneous quintic $F(x,y)$ and the linear rational polynomial $g(x,y)=vx-wy$, and verifies $F(w,v)=N$ exactly. The project reports that the algebraic form gains **8.250699 bits** of expected first-hit small-prime divisibility versus the random-integer reference over primes up to 997. In a separate published comparison on this same challenge, two quintic polynomial and region choices at smoothness bounds $2^{28}$ and region area $6\times10^{23}$ gave **22 and 990 projected completely smooth relations**, a factor of 45 at those settings. These two observations concern overlapping effects of polynomial selection. Neither determines the gain in total runtime for the optimized parameters below. [Lenstra et al., *Factoring estimates for a 1024-bit RSA modulus*, Tables 1 and 9 and Appendix B](https://cs-people.bu.edu/tromer/papers/factorest.pdf) · [Archived portfolio, Section 6](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_portfolio.md)

The proposed refinement makes one prime factor on each side an enumeration coordinate. Let $b=\log_2 B$. Take a rational-side prime $r$ in $(2^{b-0.75},2^b]$ and an algebraic-side prime $s$ in the same interval, together with one projective root of $F\bmod s$. The rational and algebraic congruences define a sublattice with index $rs$ for distinct good primes. For a primitive point, a prime dividing both forms would divide $F(w,v)=N$, so the same good prime cannot serve both sides. Reduce the two-dimensional lattice and enumerate its primitive points in the rectangle. Check $\lvert g\rvert/r$ first, then check $\lvert F\rvert/s$ on passing points. Assign a successful point to the smallest eligible prime on each side to remove duplicate deliveries. Thus the enumerator visits only points with the two required factors. It also gives up relations missing a prime in either interval. Both effects enter the model. [Archived construction, Sections 2–3](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_two_prime_lattice.md)

Ordinary GNFS filtering, sparse dependency finding and algebraic square-root verification still follow the sieve. The proposed variant also allows separately generated relations with known modular roots to enter as rows with zero algebraic parity. Conditioned on $k$ independent projections of valid dependencies onto such rows and independent unbiased relative signs, the chance that all $k$ fail to split the modulus is at most $2^{-k}$. The work estimate does not establish $k$ from the targeted relation count. The conditional probability therefore supplies no credit for a guaranteed split after filtering. [Archived recovery method, Section 4](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_two_prime_lattice.md)

## Same-input model in arithmetic units

The archive uses a rectangular region of skew $X/Y=2^{21}$, upper bounds for both norm sizes, a Dickman smoothness approximation and approximately independent rational and algebraic smoothness. For a norm with $u=\log_B Z$ and $J=(1-0.75/b,1]$, let

```math
m_1=\int_J\rho(u-t)\,\frac{dt}{t},
\qquad
m_2=\iint_{J^2}\rho(u-t-t')\,\frac{dt,dt'}{tt'} .
```

These model the first and second factorial moments of the number of distinct primes in the designated band on a $B$-smooth norm. The nominal retained fraction is estimated by $D(u)=\max(m_1^2/(m_1+m_2),m_1-m_2/2)$. The inequalities behind this expression apply to exact moments. The smoothness model substitutes approximate moments for the fixed forms and their fixed sieve region, so the numerical result remains an estimate. The rectangle area is chosen to reach $1.2m$ deduplicated relations for about $m\simeq2\operatorname{li}(B)$ columns. The estimated shares of fully smooth points retaining an interval factor at the larger bound are 28.7% on the rational side and 48.4% on the algebraic side, for 13.9% jointly under the independence approximation. The target precedes filtering and rank testing. [Archived relation model, Section 3](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_two_prime_lattice.md)

| Quantity | $B=2^{37}$ | $B=2^{38}$ |
|---|---:|---:|
| $\log_2(XY)$ | 88.47 | 86.81 |
| Rational and algebraic norm log bounds | 218.37, 377.80 | 217.54, 373.65 |
| Lattice initializations | $4.809\times10^{18}$ | $1.823\times10^{19}$ |
| Point visits, including repeats | $1.801\times10^{23}$ | $5.394\times10^{22}$ |
| Algebraic-side checks after the rational check | $8.144\times10^{19}$ | $3.955\times10^{19}$ |
| Columns and target deduplicated rows | 11.173 B, 13.408 B | 21.733 B, 26.079 B |
| Raw ordinary-relation payload | 1.78 TB | 3.44 TB |
| Sparse word updates in the stated matrix model | $1.56\times10^{21}$ | $5.90\times10^{21}$ |

Here B in the columns row means billion. The estimated mean visits per lattice at the larger bound is $5.394\times10^{22}/(1.823\times10^{19})=2{,}958.9$. The 3.44 TB count is exactly $26.079\times10^9\times132$ bytes using the printed rounded row count. Likewise 13.408 billion rows at 133 bytes give 1.783 TB. These counts cover ordinary relation records with coordinates. Filtering copies and indices, sparse solver state, communication and square-root workspace have separate costs. A 4 TB drive holding the raw higher-bound records has about 0.56 TB left before those costs, so the lower-bound setting is the defensible single-drive case until a full storage schedule is available. With the proposed 16-bit block and 100 entries per row, $200m^2/16$ gives the update counts in the table. [Archived encoding and matrix budget, Section 5](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_two_prime_lattice.md)

Let $M$ be the cost of one 1,024-bit modular multiply. Express the prices $c_R,c_A,c_L,c_U$ in units of $M$ for a point visit and rational check, a completed algebraic check, one lattice initialization, and one sparse update respectively. The higher-bound estimate is

```math
\frac{W}{M}=
 (5.394\times10^{22})c_R+
 (3.955\times10^{19})c_A+
 (1.823\times10^{19})c_L+
 (5.904\times10^{21})c_U+W_0.
```

The archive's scenario uses $c_A=500$, $c_L=100$, $c_U=1$, and $W_0=10^{23}$ for other work. These are replaceable prices and a budget allowance. The price $c_R$ includes enumeration and rational-side smoothness checking. For example, it cannot be set equal to the price of a single modular multiply merely because a modular multiplication is the common unit.

| Assumed $c_R$ | $B=2^{37}$ total | $B=2^{38}$ total | Ratio of curve-model work to $B=2^{38}$ work |
|---:|---:|---:|---:|
| 20 | $3.745\times10^{24}M$ | $1.206\times10^{24}M$ | 21.73 |
| 40 | $7.347\times10^{24}M$ | $2.285\times10^{24}M$ | 11.47 |
| 100 | $1.815\times10^{25}M$ | $5.522\times10^{24}M$ | 4.75 |

For the higher bound and the stated prices, the contribution other than $c_R$ is $1.2750\times10^{23}M$. A tenfold reduction against the $2.6216\times10^{25}M$ curve scenario therefore requires $c_R\le46.24$. The equal-work threshold is about 484. At $c_R=40$, point visits contribute about 94.4% of the modeled work and the archived relation target corresponds to about $4.83\times10^{-13}$ deduplicated rows per visit. The result is especially sensitive to actual visit cost and filtered yield. For a same-region yield correction by a factor $\eta$, the fixed-yield approximation would scale collection costs by $1/\eta$ while keeping linear algebra separate. Expanding the region also changes norm sizes, so the smoothness equation should then be solved again. [Archived curve pricing](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_operation_counts.md) · [Archived two-prime pricing](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_two_prime_lattice.md)

## Hardware calibration for optimized conventional GNFS

For the two historical calibrations, the portfolio uses the leading GNFS exponent

```math
s(x)=(64/9)^{1/3}(\ln x)^{1/3}(\ln\ln x)^{2/3},
\qquad
\mathrm{scale}=\exp(s(N)-s(N_0)).
```

This is a finite-size extrapolation using an asymptotic heuristic. It mixes neither GPU-years with CPU-core-years nor relation candidates with modular multiplications. A GPU-year represents aggregate reference GPU time with the named implementation and hardware.

| Reference | Source quantity | RSA-1024 extrapolation |
|---|---:|---:|
| RSA-250, 829 bits | About 2,700 historical CPU-core-years | $2{,}700\times202.2144=545{,}979$ reference CPU-core-years |
| RSA-896, 896 bits | About 30 H100 GPU-years | $30\times29.9734\simeq899$ H100 GPU-years |
| RSA-260 project | About 13.5 GPU-years for RSA-260 | The project's published estimate is 1,050 GPU-years for RSA-1024 |

The two GPU scenarios correspond to 7.88 and 9.20 million GPU-hours using 8,766 hours per year. On 2,048 reference GPUs in the idealized case of sustained throughput and perfect parallelism, the arithmetic is 160 and 187 days respectively. Those times omit changes in efficiency across sieving, filtering, Krylov iterations, lingen and square-root recovery. The roughly 900–1,050 GPU-year figures are two engineering scenarios, with hardware, implementations, and scale models identified by source. [RSA-250 report](https://cse.ucsd.edu/about/news/new-record-set-cryptographic-challenge) · [RSA-896 report](https://saweis.net/posts/rsa-896) · [RSA-260 project estimate](https://cognition.com/blog/factoring-rsa-260) · [Archived calibration](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_portfolio.md)

For the two-prime variant, a hardware model needs rates for **each** kind of work. In a serial phase accounting model, divide each modeled count by the corresponding sustained system rate and sum, with separate prices for storage, communication and square-root work. As a unit check, completing $5.394\times10^{22}$ point visits alone within 899–1,050 aggregate GPU-years would require about $1.90\times10^{12}$ to $1.63\times10^{12}$ completed visits per reference GPU-second. This is a rate requirement for that project variant and budget. The archive estimates between $5\times10^{21}$ and $8\times10^{21}$ bytes read in the larger matrix scenario if every iteration rereads a 2–3 TB matrix. At a sustained aggregate 1 TB/s, that stream alone would take 158–254 years. A faster resident or distributed matrix implementation changes that traffic model. An end-to-end comparison would measure the relation pipeline and matrix traffic separately from modular arithmetic. [Archived traffic assumptions](https://github.com/kasnria001/factoring_algorithm/blob/f02ee4bdf38a5441392595c07efb929d8a2fc786/semiprime_handoff_2026-11-30/05_rsa1024/rsa1024_two_prime_lattice.md)

The budget comparison supported by these sources is roughly **900–1,050 reference GPU-years** for optimized conventional GNFS and, separately, **$1.21\times10^{24}$ to $5.52\times10^{24}M$** for the printed two-prime lattice price scenarios at $B=2^{38}$. The latter range quantifies price sensitivity under one relation model. A lower end-to-end GPU-time estimate for the new variant depends on a matched throughput and filtered-yield comparison.
