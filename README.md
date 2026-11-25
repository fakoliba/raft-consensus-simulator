# Deterministic Raft Consensus Simulator

A single-process simulator for a fixed Raft cluster, with deterministic message scheduling, failures, partitions, leader election, log replication, and safety checks.

This repository is a standalone Python project. It uses the Python standard library and is designed to work offline.

## Project goals

- Model RequestVote and AppendEntries exchanges between five nodes.
- Use a seeded event queue to model delays, drops, reordering, and network partitions.
- Track terms, votes, logs, commit indexes, and a simple replicated state machine.
- Assert election and committed-log safety invariants throughout simulation.
- Simulate node restarts from persisted term, vote, and log state.

## Design boundaries

- Keep logical time and message delivery deterministic for reproducible tests.
- Separate node transition logic from the simulated network and test harness.
- Do not use sockets or external services; all nodes run in one process.
- Use a fixed cluster configuration and avoid production claims or dynamic membership.

## Verification plan

The test suite will use deterministic inputs and local temporary files only. It will not require internet access, external services, or third-party packages. Key checks include:

- A cluster elects a leader when a majority can communicate.
- A minority partition cannot commit a new command.
- A majority partition can commit while the minority is isolated.
- After healing, nodes converge on one safe committed prefix.
- Seeded restarts and message faults never produce conflicting committed commands.

## Run tests

From the repository root:

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

## Project structure

```text
src/raft_simulator/    Python package
tests/               Automated tests
docs/                Detailed specification and design notes
```

The project is licensed under the [MIT License](LICENSE).
