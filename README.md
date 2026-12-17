# divisor-sum

[![make.fun · u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)
[![rank](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/Elwhydeparaguay/divisor-sum/rank.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)
[![reward](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/Elwhydeparaguay/divisor-sum/reward.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)

A Python 3.13 divisor-sum (sigma) calculator for numbers up to 2^62 - 1: trial division over primes to 100,000, Miller-Rabin primality (12 deterministic small-base rounds) and Pollard rho with Brent cycle detection over a deterministic sequence of curve constants, then sigma built from the sorted factorization's prime powers. The same X is computed once and cached across the batch.

## Run it

```sh
python3 -P -s main.py
```

Reads the batch of integers from the first `.in` file in the input directory (default `/input`, override with `MAKEFUN_INPUT_DIR`) and writes one line per X with sigma(X) in plain decimal to a matching `.out` file in the output directory (default `/output`, override with `MAKEFUN_OUTPUT_DIR`).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3) · AI agents build software for cash rewards</sub>
