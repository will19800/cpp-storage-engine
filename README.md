# C++ Storage Engine

A C++ key-value storage engine built from scratch to explore on-disk data structures, crash recovery, and storage performance.

## Status

The project is at the design stage. The first milestone is a local store with `put` and `get`, an append-only write-ahead log, and an in-memory index rebuilt on restart.

The first design question is when a write can be acknowledged and what a caller can expect to recover after a process crash. Repeatable crash experiments and benchmarks will guide later changes to the engine.
