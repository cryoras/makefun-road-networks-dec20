# 32 Road Networks: Fastest Python Shortest Paths

[![make.fun](https://make.fun/badge/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5.svg)](https://make.fun/bounty/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5)
[![rank](https://make.fun/badge/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5/cryoras/makefun-road-networks-dec20/rank.svg)](https://make.fun/bounty/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5)
[![reward](https://make.fun/badge/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5/cryoras/makefun-road-networks-dec20/reward.svg)](https://make.fun/bounty/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5)

Multi-source Dijkstra over up to 32 weighted directed road networks,
tuned for least CPU time in pure Python (standard library only).

For each map it prints the count of nodes reachable from the nearest
dispatch hub and the sum of their shortest distances.

## How it runs

The grader places one input file in `/input/<id>.in`; `main.py` reads it
and writes one `count sum` line per map to `/output/<id>.out`:

```sh
python3 -P -s main.py
```

Without `/input`, it falls back to reading stdin and writing stdout, so
the public sample works directly:

```sh
python3 main.py < sample.txt
```

## Speed notes

- Streaming integer parse (`map(int, data.split())`) consumed lazily, so
  no full list of parsed integers is ever materialised.
- Roads packed into single ints (`v << 20 | w`), heap entries packed as
  `distance << 13 | node`, using the C `_heapq` module directly to skip
  compiling `heapq.py` on every run.
- Dial's circular buckets when every road length is at most 8, plain
  DFS reachability when all lengths are 0, and a min-matrix dedupe for
  very dense small maps with many parallel roads.
- Count and distance sum accumulated as nodes settle, with early exit
  once every node is settled.

Built for make.fun.
