# Deterministic Raft Consensus Simulator

Build a single-process Python simulator for a replicated state machine. Its deterministic logical clock and message scheduler make elections, partitions, delayed or reordered traffic, crashes, restarts, snapshots, and safety violations reproducible without sockets or internet access.

## Project goals

- Simulate configurable small clusters with RequestVote, AppendEntries, leader election, and log replication.
- Inject seeded message delay, loss, duplication, reordering, partitions, and node crashes.
- Persist each simulated node's term, vote, and log across process-level node restarts.
- Apply committed commands to a deterministic key-value state machine and create/install snapshots to compact logs.
- Check election, log-matching, leader-completeness, commit, and state-machine safety invariants during runs.
- Save and replay event traces, including the seed and fault schedule, for debugging.
- Check client operation histories against a small sequential reference model after recovery.

## Hard engineering challenge

Find protocol bugs under adversarial schedules while keeping every run replayable. In particular, exercise log conflict repair after a new leader takes over, partitions that separate majorities from minorities, and snapshots crossing delayed AppendEntries. A violated invariant should produce the shortest useful trace and identify the nodes and log indexes involved.

## Verification

Use offline standard-library tests with deterministic schedules and bounded exhaustive exploration of short event sequences for tiny clusters. Assert that at most one leader exists per term, committed entries never conflict, minorities cannot commit, and recovered nodes converge on the safe committed prefix.

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

See [the specification](docs/SPECIFICATION.md) for milestones, acceptance criteria, and exclusions. Licensed under the [MIT License](LICENSE).
