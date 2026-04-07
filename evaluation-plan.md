# Evaluation Plan

## 1. Evaluation Objectives

The evaluation should answer four core questions:

1. How badly does naive expert-parallel MoE inference degrade under satellite-like networks?
2. Does OrbitalEP improve completion rate, latency, and bandwidth efficiency?
3. Which mechanisms contribute the most?
4. Are the observed gains robust across different topologies, workloads, and link conditions?

---

## 2. Systems Under Comparison

### Baseline A: Naive EP

- standard remote expert dispatch/combine
- no contact awareness
- no fallback
- no replication
- no retry-aware scheduling

### Baseline B: Local-Only

- remote experts disabled
- all requests processed locally or downgraded immediately

### Baseline C: Static Replication

- expert replicas placed statically
- no dynamic contact-aware routing

### Target System: OrbitalEP

- contact-aware dispatch
- window-batched communication
- redundant hot experts
- degraded inference fallback
- retry/resume

---

## 3. Experiment Dimensions

### 3.1 Network Conditions

- one-way latency
- link bandwidth
- contact window duration
- contact frequency
- disruption probability
- topology churn

### 3.2 Topology Conditions

- number of satellites
- number of ground stations
- satellite-only vs satellite-ground mixed communication
- expert placement strategy

### 3.3 Workload Conditions

- request arrival rate
- sequence length
- decoding length
- expert popularity skew
- deadline sensitivity

### 3.4 Model Conditions

- toy MoE workload
- mock expert compute delays
- optional small real MoE inference workload

---

## 4. Primary Metrics

### Request-Level Metrics

- request completion rate
- deadline hit rate
- end-to-end latency
- tail latency
- TTFT

### Throughput Metrics

- requests/sec
- tokens/sec
- remote expert success ratio

### Network Metrics

- transmitted bytes
- useful bytes ratio
- link utilization
- queue backlog
- retransmission count

### Runtime Metrics

- fallback rate
- average dispatch wait time
- combine completion ratio
- resumed request count

---

## 5. Main Experiments

## Experiment 1: Characterizing Naive EP Failure

Purpose:

- establish the problem clearly

Compare:

- Naive EP
- Local-Only

Sweep:

- latency
- bandwidth
- contact window duration
- disruption probability

Expected outcome:

- show the regime where datacenter-style expert parallel stops being viable

## Experiment 2: End-to-End OrbitalEP Gains

Purpose:

- show the value of the full system

Compare:

- Naive EP
- Static Replication
- OrbitalEP

Metrics:

- completion rate
- deadline hit rate
- latency
- transmitted bytes

Expected outcome:

- OrbitalEP should improve robustness and efficiency under constrained links

## Experiment 3: Ablation Study

Purpose:

- isolate mechanism contributions

Variants:

- full OrbitalEP
- without contact-aware dispatch
- without batching
- without redundancy
- without fallback
- without retry/resume

Expected outcome:

- identify which components drive the largest improvements

## Experiment 4: Sensitivity to Expert Hotspots

Purpose:

- understand the impact of non-uniform expert demand

Sweep:

- uniform expert traffic
- mildly skewed expert popularity
- highly skewed expert popularity

Expected outcome:

- quantify the value of redundant hot experts

## Experiment 5: Sensitivity to Deadlines

Purpose:

- measure benefits under deadline-aware request classes

Compare:

- strict deadlines
- moderate deadlines
- best-effort requests

Expected outcome:

- degraded inference should help maintain service quality under strict timing constraints

---

## 6. Artifact and Reproducibility Plan

Each experiment must be reproducible from:

- a config file
- a fixed random seed
- a single command or short script

Each run must record:

- git commit id
- experiment config id
- seed
- timestamp
- output metrics
- raw logs

Each figure in the paper should map to:

- one config directory
- one script
- one output directory

---

## 7. Result Presentation

Recommended figure types:

- latency CDF
- completion rate vs bandwidth
- deadline hit rate vs disruption probability
- transmitted bytes vs achieved utility
- ablation bar charts
- queue backlog over time

Recommended tables:

- topology summary
- workload summary
- mechanism summary
- artifact reproducibility matrix

---

## 8. Minimum Viable Evaluation

If time is limited, the paper should still include:

1. naive EP vs OrbitalEP under varying latency and contact windows
2. one ablation on dispatch/fallback
3. one expert hotspot experiment
4. one reproducible artifact script that regenerates the main figure

---

## 9. Risks and Mitigations

### Risk

Results are noisy or inconsistent

Mitigation:

- fixed seeds
- repeated runs
- deterministic replay in simulator

### Risk

Workload is too toy-like

Mitigation:

- include realistic request patterns
- add mock compute costs and hotspot experts

### Risk

Baselines are challenged as unfair

Mitigation:

- define them early
- keep them transparent
- report both strong and weak cases

---

## 10. Exit Criteria

The evaluation phase is complete when:

- all main baselines run end to end
- at least one main figure clearly shows naive EP breakdown
- at least one main figure clearly shows OrbitalEP improvement
- ablations isolate the core mechanisms
- all published figures are reproducible from scripts
