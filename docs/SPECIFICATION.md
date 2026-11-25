# Deterministic Raft Consensus Simulator — Specification

## Purpose

A single-process simulator for a fixed Raft cluster, with deterministic message scheduling, failures, partitions, leader election, log replication, and safety checks.

## Functional scope

- Model RequestVote and AppendEntries exchanges between five nodes.
- Use a seeded event queue to model delays, drops, reordering, and network partitions.
- Track terms, votes, logs, commit indexes, and a simple replicated state machine.
- Assert election and committed-log safety invariants throughout simulation.
- Simulate node restarts from persisted term, vote, and log state.

## Design constraints

- Keep logical time and message delivery deterministic for reproducible tests.
- Separate node transition logic from the simulated network and test harness.
- Do not use sockets or external services; all nodes run in one process.
- Use a fixed cluster configuration and avoid production claims or dynamic membership.

## Test plan

- A cluster elects a leader when a majority can communicate.
- A minority partition cannot commit a new command.
- A majority partition can commit while the minority is isolated.
- After healing, nodes converge on one safe committed prefix.
- Seeded restarts and message faults never produce conflicting committed commands.

## Offline requirements

All core behavior and tests must run locally with Python's standard library. Test data is generated or embedded in the test suite. No network access is required.
