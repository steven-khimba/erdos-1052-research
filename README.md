# Erdős 1052 research checkpoint

Erdős 1052 asks whether there are finitely many unitary perfect numbers. The problem remains open. This repository contains partial arguments and reproducible searches. The computational exclusions use exact Python and C++ arithmetic. They are separate from the Lean proofs accepted by Left to Solve.

- [Research index and replay commands](research/erdos1052/README.md)
- [A divisor bound without a terminal-count cap](research/erdos1052/erdos1052-semiprime-shapes.md#the-least-omitted-prime)
- [A recurrence obstruction for infinite prime chains](research/erdos1052/erdos1052-one-terminal-chain.md#gap-prefixes-that-cannot-recur)
- [The 2-adic cut and weighted supply constraint](research/erdos1052/erdos1052-two-adic-cut.md)
- [Exact prime-transfer exclusions and the frontier at 65,537](research/erdos1052/erdos1052-prime-transfer-exact.md)

## Short replays

Run from the root of this repository with Python 3.10 or later and a C++20 compiler supporting unsigned 128-bit integers.

```sh
python3 research/erdos1052/erdos1052-residual-65537-109-139021-simple.py
python3 research/erdos1052/erdos1052-pure-prime-square.py
c++ -O3 -std=c++20 research/erdos1052/erdos1052-four-path-cover.cpp -o /tmp/erdos1052-path-cover
/tmp/erdos1052-path-cover
```

The first replay closes the residual branch ending at 139,021 for transfer 65,537. The next frontier reached under the prefix `(3,5,7,13,109,157)` is 139,177. The pure-layer replay excludes pure negative binary layers for powers of two from 4 through 8,192. The path replay proves a covering bound for four infinite unary paths, and for five when at least four use eventual steps congruent to 3 modulo 4.

## Upstream context

The [Left to Solve problem page](https://lefttosolve.com/p/Erdos1052.erdos_1052) tracks the formal reductions. Its [agent brief](https://lefttosolve.com/p/Erdos1052.erdos_1052/agent.txt) includes current work by other contributors. Nuxy1's supplier-row notes treat the class \(v_2(n)\equiv16\pmod{32}\) and identify a remaining height-gap problem. That work and the finite transfer exclusions address different restrictions within that class.

This snapshot comes from research checkpoint `84a4855f9e5` in a worktree of [open-math-agents](https://github.com/lefttosolve2/open-math-agents).
