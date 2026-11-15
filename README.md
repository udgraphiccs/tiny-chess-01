# Tiny chess v3b

A fresh rewrite of the tiny-chess engine: 0x88 board, negamax
alpha-beta with quiescence, iterative deepening to a fixed
100,000-node budget per move. Incremental Zobrist hashing with a
transposition table, incremental material plus piece-square
evaluation (king switches to an endgame table when little
non-pawn material is left), killer moves, history heuristic,
late move reductions and null-move pruning. Deterministic: no
clock, no randomness. Talks to the env over HTTP like the starter.

The node budget is 100,000 on purpose: the earlier v2 build was
packed at 150,000 nodes and the server graded it 1,099, under
the 1,154 floor, while the same ideas at 100,000 nodes graded
1,364 on the same trials. Deeper search plays worse with this
engine, so the budget stays at 100,000.
