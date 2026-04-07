# OrbitalEP

**Contact-aware MoE expert-parallel inference over intermittent satellite networks**

OrbitalEP is a research-oriented systems project that studies how to extend mainstream Mixture-of-Experts expert-parallel inference beyond datacenter networks and into satellite-like environments with high latency, limited bandwidth, intermittent connectivity, and time-varying topology.

The project has two tightly coupled components:

- `OrbitalContactSim`: a reproducible, reusable satellite contact-aware communication simulation layer
- `OrbitalEP`: a runtime for MoE expert dispatch/combine under disruption-prone network conditions

This repository is designed to support both:

- a paper-quality, artifact-friendly evaluation workflow
- a strong open-source systems project suitable for public demonstration and hiring review

---

## Why This Project

Modern MoE serving systems rely on sparse activation and remote expert communication. In datacenter environments, expert-parallel inference can assume:

- low-latency links
- high bandwidth
- stable connectivity
- predictable all-to-all communication

Satellite networks break these assumptions:

- links appear only during contact windows
- topology changes over time
- latency is high
- bandwidth is constrained
- nodes can become temporarily unreachable

As a result, naive datacenter-style expert dispatch/combine may suffer from long tail latency, failed remote expert calls, wasted bandwidth, and poor deadline performance.

OrbitalEP studies this gap and asks:

> How can we preserve the core execution model of mainstream MoE expert-parallel inference while making it usable under intermittent satellite-like networks?

---

## Project Goals

This project aims to deliver:

1. A reproducible simulation platform for contact-aware LLM communication experiments
2. A contact-aware runtime for MoE expert-parallel inference
3. A benchmark suite with clear baselines, ablations, and artifact-ready results
4. A research narrative suitable for systems publication and public reuse

---

## System Overview

```text
Workload Layer
  └─ MoE inference workloads

OrbitalEP Runtime
  ├─ contact-aware dispatch
  ├─ window-batched communication
  ├─ redundant hot experts
  ├─ degraded inference fallback
  └─ retry / resume

OrbitalContactSim
  ├─ contact timeline
  ├─ link-state model
  ├─ topology replay
  ├─ flow scheduling
  └─ experiment logging

External Trace / Contact Sources
  ├─ precomputed contact plans
  ├─ Orekit-generated visibility windows
  ├─ Hypatia/OpenSN-style traces
  └─ future DTN adapters
```

---

## Core Ideas

OrbitalEP keeps the high-level MoE expert-parallel execution style, but replaces datacenter-only assumptions with contact-aware runtime policies.

The current planned mechanisms are:

- `Contact-Aware Dispatch`
  Dispatch decisions consider current link availability, remaining contact time, expected transfer delay, and request deadline.

- `Window-Batched Communication`
  Expert dispatch/combine traffic is grouped according to window and link conditions instead of being sent immediately in a fully naive manner.

- `Redundant Hot Experts`
  Frequently selected experts can be replicated to reduce dependence on unstable remote links.

- `Degraded Inference Fallback`
  If a remote expert is not reachable, the system can fall back to a local substitute or a lower-cost execution path.

- `Retry / Resume`
  Requests should survive link interruption when possible rather than failing immediately.

---

## Repository Components

### `OrbitalContactSim`

The simulation layer is responsible for:

- representing contact windows
- modeling dynamic link availability
- replaying deterministic timelines
- scheduling and logging communication flows
- exporting artifact-friendly experiment outputs

This layer exists so that OrbitalEP can be evaluated in a way that is:

- reproducible
- configurable
- reusable by other researchers

### `OrbitalEP`

The runtime layer is responsible for:

- expert dispatch
- result combine
- scheduling under intermittent connectivity
- fallback and retry policy
- runtime metrics collection

The design goal is to stay as close as possible to mainstream expert-parallel serving semantics while introducing the minimum network-aware extensions needed for satellite-like environments.

---

## Research Questions

The project is organized around three research questions:

1. How badly does naive expert-parallel inference degrade under intermittent satellite-like networks?
2. Which contact-aware mechanisms provide the largest performance and robustness gains?
3. Can we provide a reusable, artifact-friendly benchmarking platform for this class of problems?

---

## Planned Baselines

- `Naive EP`
  Datacenter-style expert dispatch/combine without contact awareness.

- `Local-Only`
  All requests are served locally or degraded immediately, avoiding remote expert use.

- `Static Replication`
  Fixed expert replicas without dynamic contact-aware scheduling.

- `OrbitalEP`
  Full system with contact-aware dispatch, batching, redundancy, fallback, and retry/resume.

---

## Evaluation Metrics

The current evaluation plan focuses on:

- request completion rate
- deadline hit rate
- TTFT
- end-to-end latency
- tail latency
- tokens/sec
- transmitted bytes
- remote expert success ratio
- queue backlog
- fallback rate

---

## Project Status

This repository is currently in the planning and architecture stage.

The current deliverables include:

- project plan
- problem statement
- evaluation plan
- simulator interface draft

Planned implementation milestones:

1. Build `OrbitalContactSim` MVP
2. Implement `Naive EP` and `Local-Only` baselines
3. Implement `OrbitalEP` runtime policies
4. Add reproducible experiment harness and artifact scripts
5. Integrate with a more realistic MoE inference path

---

## Documents

- [Project Plan](./OrbitalEP-project-plan.md)
- [Problem Statement](./problem-statement.md)
- [Evaluation Plan](./evaluation-plan.md)
- [Simulator Interface](./simulator-interface.md)

---

## Intended Audience

This project is meant for:

- systems researchers studying LLM inference under non-datacenter networks
- practitioners interested in MoE serving and expert communication runtimes
- researchers working on satellite networking, DTN, and contact-aware systems
- hiring teams evaluating distributed systems, inference infrastructure, and research engineering ability

---

## Long-Term Vision

OrbitalEP is intended to become more than a one-off project. The long-term goal is to provide:

- a reusable benchmark for satellite-aware LLM inference research
- a systems testbed for studying expert communication under disruption
- a bridge between MoE serving systems and space networking research

---

## Development Priorities

The immediate priorities are:

1. finalize the simulator interface
2. implement a deterministic contact-aware event engine
3. build baseline runtimes
4. produce the first degradation and improvement curves

---

## Citation

If this repository eventually supports a paper release, citation information will be added here.

---

## License

License selection is still pending. A permissive open-source license is preferred unless downstream dependency constraints require otherwise.
