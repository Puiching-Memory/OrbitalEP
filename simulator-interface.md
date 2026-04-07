# Simulator Interface

## 1. Purpose

This document defines the minimum interface for `OrbitalContactSim`, the contact-aware satellite communication simulation layer used by OrbitalEP.

The interface is designed to be:

- simple enough for rapid implementation
- stable enough for reproducible experiments
- generic enough to support future workloads beyond MoE inference

---

## 2. Design Principles

- configuration-driven
- deterministic replay
- explicit event timeline
- clear separation between network simulation and runtime policy
- machine-readable logs and outputs

---

## 3. Core Abstractions

### 3.1 Node

Represents a simulation endpoint.

Fields:

- `node_id`
- `node_type`
- `compute_profile`
- `expert_set`
- `buffer_capacity`
- `metadata`

Supported node types:

- `satellite`
- `ground_station`
- `gateway`

### 3.2 Link Window

Represents a time-bounded communication opportunity.

Fields:

- `src`
- `dst`
- `start_time`
- `end_time`
- `bandwidth_bps`
- `one_way_latency_ms`
- `loss_rate`
- `availability`

### 3.3 Topology Timeline

A sequence of link windows indexed by simulation time.

Responsibilities:

- answer whether two nodes are connected at time `t`
- provide current effective link budget
- support deterministic replay

### 3.4 Flow

Represents a unit of communication requested by OrbitalEP.

Fields:

- `flow_id`
- `request_id`
- `src`
- `dst`
- `payload_type`
- `payload_bytes`
- `priority`
- `deadline`
- `creation_time`
- `resume_policy`

Payload types may include:

- `expert_dispatch`
- `expert_result`
- `control`
- `retry`

### 3.5 Event

Represents a timestamped simulation event.

Event types:

- `flow_created`
- `flow_enqueued`
- `flow_started`
- `flow_paused`
- `flow_resumed`
- `flow_completed`
- `flow_dropped`
- `link_up`
- `link_down`
- `request_completed`
- `request_failed`

---

## 4. Required Simulator APIs

## 4.1 Initialization

```python
sim = OrbitalContactSim(config)
```

Responsibilities:

- load topology
- load link windows
- load node metadata
- set random seed
- initialize event engine

## 4.2 Register Workload Client

```python
sim.register_client(client)
```

The client is typically OrbitalEP or a baseline runtime.

The simulator should expose callbacks or hooks for:

- flow completion
- flow failure
- link state changes
- time advancement notifications

## 4.3 Submit Flow

```python
flow_id = sim.submit_flow(flow_spec)
```

Input fields:

- source and destination
- payload size
- priority
- deadline
- flow type

Output:

- unique flow id

## 4.4 Advance Simulation

```python
sim.run_until(end_time)
```

or

```python
sim.run()
```

Responsibilities:

- process events in time order
- update link states
- advance queued flows
- emit runtime callbacks

## 4.5 Query State

```python
state = sim.get_state(time=None)
```

Should return:

- current time
- active links
- queued flows
- inflight flows
- node buffers

## 4.6 Export Logs

```python
sim.export_logs(output_dir)
```

Must export:

- event log
- flow log
- request summary
- config snapshot
- seed and metadata

---

## 5. Configuration Schema

The simulator should read a YAML or JSON config with the following sections:

### `nodes`

- node ids
- node types
- expert placement
- compute capacity

### `links`

- static parameters or trace references
- latency
- bandwidth
- loss model

### `contacts`

- explicit time windows
- or pointers to precomputed contact traces

### `workload`

- request arrival process
- payload sizes
- deadline classes

### `runtime`

- batching options
- retry policy
- queue policy

### `seed`

- random seed for repeatability

---

## 6. Integration Boundary with OrbitalEP

OrbitalEP should not need to understand orbital mechanics directly.

OrbitalContactSim should provide OrbitalEP with:

- whether a path is currently available
- estimated transfer time for a flow
- notifications when a flow completes or fails
- enough state for contact-aware dispatch decisions

OrbitalEP should provide OrbitalContactSim with:

- flow submissions
- priorities
- deadlines
- payload metadata

This separation allows:

- swapping in different trace generators
- testing policies independently of topology generation
- comparing multiple runtimes on the same network trace

---

## 7. Deterministic Replay Requirements

The simulator must support deterministic replay for a given:

- config
- random seed
- contact timeline
- request arrival trace

Replay output should preserve:

- event order
- per-flow outcomes
- aggregated metrics

This is critical for:

- paper reproducibility
- debugging
- ablation fairness

---

## 8. Logging Requirements

At minimum, the simulator should log:

- event timestamp
- event type
- flow id
- request id
- source and destination
- payload bytes
- link attributes at send time
- completion or failure reason

Recommended formats:

- JSONL for event logs
- CSV for summary tables
- YAML snapshot for configs

---

## 9. Minimal MVP

The first usable version of OrbitalContactSim only needs:

- static node definitions
- precomputed contact windows
- per-link bandwidth and latency
- queued flow transmission
- interruption when contact ends
- deterministic event replay
- machine-readable logs

The MVP does not need:

- high-fidelity PHY
- dynamic orbital propagation in the runtime loop
- packet-level fragmentation
- multi-path routing

---

## 10. Future Extensions

Once the MVP is stable, the interface should be able to grow toward:

- adapters for Orekit-generated contacts
- adapters for Hypatia or OpenSN traces
- DTN-style store-and-forward routing
- packet-level or chunk-level transfer modeling
- energy-aware scheduling
- multi-hop path estimation

---

## 11. Success Criteria

The interface is good enough when:

- OrbitalEP and baselines can run on the same trace without code changes
- experiments are entirely driven by configs
- main paper figures can be reproduced from exported logs
- the simulator is useful even without the OrbitalEP runtime
