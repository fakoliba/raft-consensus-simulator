# Deterministic Raft Consensus Simulator — Specification

## Goal

Create a reproducible simulator for the difficult interactions among Raft elections, replicated logs, persistence, faults, and state-machine recovery. It is a learning and verification tool, not a production consensus implementation.

## Functional scope

1. **Node state machine:** implement RequestVote and AppendEntries handling, terms, votes, election timeouts, leader replication indexes, commit advancement, and deterministic state transitions.
2. **Simulated network:** deliver typed messages through a seeded event queue with configurable delay, drop, duplication, reorder, and directional partition rules. Logical time advances only through simulator events.
3. **Persistence and restart:** persist term, vote, and log before responses that depend on them. Crash/restart a node while retaining its simulated disk state. Recovery must rejoin using the stored protocol state.
4. **Replicated commands:** accept simple client writes at the leader, replicate them, commit only according to Raft's current-term rule, and apply each committed entry once to a deterministic key-value state machine.
5. **Snapshots:** create snapshots at a committed index, discard compacted log prefixes, install snapshots on lagging nodes, and safely handle stale messages that refer to compacted indexes.
6. **Trace and replay:** record events with logical time, message identifiers, node state summaries, seed, and fault configuration. Replay a trace and reproduce the same final state and invariant checks.
7. **Invariant checking:** continuously check one leader per term, committed-log agreement, monotonic terms and commit indexes, no application before commit, and state-machine safety.
8. **Bounded schedule exploration:** for tiny clusters and short traces, enumerate a constrained set of event choices and fault positions; stop at configured state/event bounds and deduplicate equivalent simulator states.

## Hard engineering challenge

Handle leader changes and snapshots under hostile scheduling without violating committed-log safety. A new leader must repair divergent uncommitted suffixes; a majority partition may make progress while a minority cannot commit; after healing, delayed/reordered messages and snapshot installation must preserve the committed prefix and apply each command once. Every failure must yield a replayable trace.

## Milestones

1. Define node state, typed messages, deterministic clock, and event queue.
2. Implement elections and log replication for a fault-free fixed cluster.
3. Add partitions, drops, reordering, crashes, persistent restart, and invariant diagnostics.
4. Add replicated client commands and state-machine application.
5. Add snapshots, trace serialization/replay, bounded schedule exploration, and sequential-model checking.

## Acceptance criteria

- A connected majority elects one leader per term; isolated minorities cannot commit new entries.
- Conflicting uncommitted suffixes are repaired after a leader change without changing any committed entry.
- Nodes apply committed commands exactly once and never apply uncommitted commands.
- Restarted nodes recover from persistent term, vote, log, and snapshot state and safely rejoin.
- Snapshot installation and delayed messages preserve the committed state and do not access discarded log entries incorrectly.
- Replaying a saved seeded trace reproduces the same event order, detected invariants, and final node states.
- Bounded exploration finds deliberately injected safety bugs in small test variants and completes within configured limits.
- After partitions heal and communication resumes, all reachable nodes converge on the same safe committed prefix.

## Constraints and exclusions

Use Python's standard library only. All nodes and links are simulated in one process with no sockets, external services, or internet. Keep clusters small and exploration bounded. Dynamic membership, leases, Byzantine faults, production persistence guarantees, real-time scheduling, and performance claims are out of scope. State the exact Raft properties covered and any modeling simplifications.

## Test approach

Use `unittest`, fixed seeds, generated fault schedules, temporary directories for simulated persistence, and small reference state machines. Include direct tests for message handlers, invariant tests after every event, replay round trips, and bounded exploration. Keep a few known-bug protocol variants as test fixtures to prove that the checker detects violations.
