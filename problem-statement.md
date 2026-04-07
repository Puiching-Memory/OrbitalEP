# Problem Statement

## Title

**OrbitalEP: MoE Expert-Parallel Inference over Intermittent Satellite Networks**

---

## 1. Background

Mixture-of-Experts large language models rely on sparse activation and expert-parallel execution to scale inference efficiently. In mainstream serving stacks, such as vLLM-style expert parallel deployments, token activations are dispatched to remote experts and later combined back into the token stream. This design works well in datacenter environments where links are low-latency, high-bandwidth, and highly reliable.

Satellite networks violate these assumptions:

- link availability is intermittent
- topology changes over time
- latency is high
- bandwidth is constrained
- contact windows are limited
- nodes may be temporarily unreachable

As a result, expert-parallel MoE inference that depends on frequent cross-device communication may degrade sharply when deployed over satellite-like networks.

---

## 2. Problem

We study the following problem:

> How can MoE expert-parallel inference be extended from datacenter networks to intermittent satellite networks while preserving as much of the mainstream expert dispatch/combine execution model as possible?

This problem has two missing pieces in current practice:

1. There is no widely adopted, reproducible benchmarking platform tailored to contact-aware LLM inference over satellite networks.
2. There is no established expert-parallel runtime designed for high-latency, time-varying, disruption-prone network conditions.

---

## 3. Scope

This project focuses on:

- inference only
- MoE expert-parallel execution
- intermittent satellite-like links
- reproducible contact-aware simulation
- runtime and systems mechanisms rather than model training

This project does not focus on:

- distributed training
- real flight deployment
- full PHY/MAC fidelity simulation
- designing new MoE model architectures

---

## 4. Why Existing Approaches Are Insufficient

Datacenter-oriented expert parallel assumes:

- frequent all-to-all communication is acceptable
- remote experts are quickly reachable
- dispatch and combine complete within predictable bounds
- failures are rare and generally hidden below the application layer

These assumptions break under satellite conditions:

- a remote expert may be unreachable during the current contact window
- dispatch and combine can span multiple windows
- link failures directly impact request completion
- naive token-by-token communication may waste scarce bandwidth
- tail latency and deadline misses can dominate average throughput

Therefore, simply increasing network latency in an existing MoE serving system is not enough. The system must become contact-aware.

---

## 5. Research Questions

### RQ1

How severely does standard datacenter-style expert-parallel inference degrade under intermittent satellite network conditions?

### RQ2

Which contact-aware runtime mechanisms provide the largest benefit while preserving the core dispatch-combine semantics of existing MoE serving stacks?

### RQ3

Can we build a reusable, artifact-friendly contact-aware simulation platform that enables reproducible evaluation of LLM inference over satellite-like networks?

---

## 6. Proposed Approach

We propose a two-part system:

### 1. OrbitalContactSim

A reproducible contact-aware satellite communication simulation platform that models:

- contact windows
- dynamic link availability
- bandwidth and latency constraints
- network disruptions
- deterministic timeline replay

### 2. OrbitalEP

A MoE expert-parallel runtime that introduces:

- contact-aware dispatch
- window-batched communication
- redundant hot experts
- degraded inference fallback
- retry and resume across disruptions

---

## 7. Expected Contributions

This project aims to contribute:

1. A new problem formulation for MoE expert-parallel inference over intermittent satellite networks.
2. An open and reusable simulation platform for contact-aware LLM communication experiments.
3. A runtime design that adapts expert dispatch/combine to disruption-prone links.
4. A systematic evaluation showing when and why contact-aware mechanisms outperform naive expert parallel baselines.

---

## 8. Hypotheses

### H1

Naive expert-parallel inference degrades sharply under intermittent contact schedules due to repeated remote dispatch/combine failures and long tail latency.

### H2

A small set of contact-aware mechanisms can significantly improve completion rate, deadline hit rate, and bandwidth efficiency without redefining the core MoE execution model.

### H3

A reusable simulation layer is necessary for the problem to be evaluated rigorously and adopted by future researchers.

---

## 9. Evaluation Goals

The system should demonstrate:

- measurable degradation of naive expert parallel under satellite-like conditions
- measurable gains from contact-aware runtime policies
- reproducible experiments from configuration files and fixed seeds
- clear ablations that isolate the impact of each mechanism

---

## 10. Success Criteria

The project is successful if it delivers:

- a reusable simulation platform
- a working expert-parallel runtime prototype
- strong baselines and ablations
- reproducible experimental results
- a clear narrative suitable for a systems paper and a strong public project portfolio
