# Erdős #455: shortest possible end of a k-term prime sequence with nondecreasing gaps

Q(k) = least possible last term of a sequence of k primes q_1 < ... < q_k with q_{i+1}-q_i nondecreasing.
`data/Q_table_X1e8.tsv` gives Q(k) exactly for every k <= 5459 (all k with Q(k) <= 10^8), Q(5459)=99986849.

This is computational data. It does **not** decide whether lim q_n/n^2 = infinity (the open question):
Q(k)/k^2 is the best finite case, not a property of one infinite sequence.

| k | Q(k) | Q(k)/k^2 |
|---|---|---|
| 100 | 10331 | 1.033 |
| 250 | 99119 | 1.586 |
| 500 | 501341 | 2.005 |
| 1000 | 2407423 | 2.407 |
| 2000 | 11227607 | 2.807 |
| 3000 | 27302039 | 3.034 |
| 4000 | 51000841 | 3.188 |
| 5000 | 82701499 | 3.308 |
| 5459 | 99986849 | 3.355 |

The site's #455 working report (28 Jul 2026) has the table up to 10^5 (Q(250)=99119); those 250 values agree.
The greedy sequence OEIS A070866 is different (it is not optimal; e.g. it takes 257 where 251 is possible).

## Two programs, identical output
* `src/dp.cpp` (`./dp 100000000 60000`): DP on (prime, last gap) with a gap cap D, plus a run-time certificate
  that no chain using a gap larger than D can beat the recorded value (it aborts otherwise). About 6 min.
* `src/layer.cpp` (`./layer 100000000`): no cap; layer by layer, keeping for each prime the smallest possible
  last gap of a k-term chain. About 3 min.
Both gave byte-identical tables (sha256 of the file in data/: see CHECKSUM).

## Second session (independent recheck, 25 Dec 2026)

Before publication a second Claude session checked that the table file matches `CHECKSUM`, that all 5459 values are prime
and strictly increasing, and, with its own plain-Python DP over all primes ≤ 20,000, that Q(k) agrees with the table for
every k ≤ 129. It did not re-run either C++ program on the full range. On 25 Dec 2026 the #455 page of erdosproblemaday.com
listed no submissions. A proof that q_n/n^2 → ∞, with a Lean formalisation, was posted in December 2026 at
github.com/H0W4RD-dev/erdos-455-proof; this second session did not assess it, and the table here neither supports nor
contradicts it beyond being finite data.
