# Grid Quantum Network Simulation — BSM-Based Heralded Entanglement

A NetSquid-based simulation of a quantum network laid out as a configurable **r x c grid**, where every edge generates heralded entanglement through a dedicated midpoint Bell-State Measurement (BSM) node. The project models the full classical control-plane handshake alongside the physical quantum channel, supports multi-hop entanglement swapping across longer distances, and includes a configurable eavesdropping/attack model for studying network resilience.

## Overview

Each edge in the grid runs an independent **EPR Link Protocol**: the two endpoint nodes and their shared BSM node exchange a request/acknowledge/dispatch/measure/result round trip every round, producing an entangled pair whose fidelity depends on configured channel loss, dephasing, depolarization, and memory decoherence.

On top of this, a **multi-hop repeater chain** protocol can additionally entangle two non-adjacent nodes by chaining several elementary edges together and performing local entanglement swaps at each intermediate repeater — running alongside the grid's normal neighbor-to-neighbor entanglement, not replacing it.

An **attack model** lets any edge's quantum arm be compromised (bitflip, phaseflip, Hadamard, or full depolarization), either statically from the start of the simulation or on a time-based schedule, to study how eavesdropping affects fidelity and success rate across the network.

Every classical packet exchanged during a run — elementary handshake packets, local swap outcomes, and end-to-end chain results — is logged to a single shared dataset and exported to CSV for downstream analysis.

## Features

- Configurable **r x c grid** topology with per-edge dedicated BSM nodes
- Tunable hardware parameters: channel delay/loss/dephasing/depolarization, memory decoherence, delay jitter, round cooldown
- **Multi-hop entanglement swapping** across an arbitrary path of grid edges
- **Attack simulation**: bitflip, phaseflip, Hadamard, and depolarization models, static or time-scheduled
- Unified classical-traffic dataset covering every packet type in the protocol
- Built-in plotting: grid fidelity/success-rate map, per-edge success/loss bar chart
- Per-edge and end-to-end chain metrics summarized automatically
- CSV export of the full simulation dataset for downstream ML/analysis

## Requirements

- Python 3.9+
- [NetSquid](https://netsquid.org/) (requires a free academic license)
- pandas, numpy, matplotlib

## Usage

Open the notebook and run all cells top to bottom:

1. **Configure** hardware parameters (`HardwareConfig`), attack schedule, and grid size
2. Optionally set `CHAIN_PATH` to a list of node names to additionally run a multi-hop chain between two longer-distance nodes
3. **Run** the simulation
4. **Inspect** per-edge and chain summary metrics, plots, and classical traffic
5. **Export** the full dataset to CSV

## Dataset

The exported CSV contains one row per classical packet, spanning all packet types (`ENTANGLE_REQUEST`, `REQUEST_ACK`, `QUBIT_DISPATCH`, `RETRY_REQUEST`, `BSM_RESULT`, `RESULT_ACK`, `SWAP_RESULT`, `CHAIN_RESULT`). Key columns:

| Column | Description |
|---|---|
| `seq` | Packet sequence number in the overall log |
| `timestamp_ns` | Simulated time the packet was sent |
| `src` / `dst` | Sending / receiving node name |
| `link_id` | Edge (or chain path) the packet belongs to |
| `type` | Packet type |
| `channel_state` | `"natural"` or `"altered"` (attack active) |
| `attack_type` / `attack_intensity` | Active attack details, if altered |
| `size_bytes` | Estimated packet size |
| `round`, `success`, `fidelity`, `bell_outcome`, `hop_index`, `hops`, `failed_hop`, ... | Packet-specific payload fields, populated only where applicable |
