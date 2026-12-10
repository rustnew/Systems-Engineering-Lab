# Industrial Engineering Projects

## Overview

Six production-oriented engineering projects designed to develop senior-level expertise in Rust, distributed systems, high-performance computing, and artificial intelligence infrastructure.

Each project combines fundamental systems engineering with an applied AI service designed to solve a measurable operational problem.

The projects are informed by the employment requirements documented in [MARKET.md](MARKET.md).

All business scenarios are fictional. Implementations, benchmarks, failure experiments, and technical evidence must be real and reproducible.

All performance targets are initial engineering objectives, not achieved results.

## Project Roadmap

| ID | Project | Primary Domain | Estimated Duration |
|---|---|---|---|
| P01 | Distributed Storage Engine | Distributed Systems | 5 weeks |
| P02 | High-Performance Network Proxy | Network Engineering | 4 weeks |
| P03 | High-Performance Compute Runtime | HPC | 4 weeks |
| P04 | Transactional Database Engine | Database Engineering | 5 weeks |
| P05 | Kubernetes AI Infrastructure Operator | Cloud Engineering | 3 weeks |
| P06 | Distributed AI Inference Engine | AI Systems Engineering | 5 weeks |

Estimated duration: 26 weeks.

The schedule must be recalibrated according to implementation complexity and validation results.

---

## P01 — Distributed Storage Engine

**Status:** Planned

**Domain:** Distributed Systems Engineering.

**Hiring References:** J02, J04, J05, J08, J09, J14, J15, J19.

### Business Context

An AI infrastructure company requires a distributed storage system to manage service configurations, model metadata, worker coordination, and operational state.

The existing centralized architecture creates availability, consistency, and durability risks.

### Engineering Objectives

Build a distributed key-value storage engine that maintains consistent state across multiple independent nodes.

### Functional Requirements

| ID | Requirement |
|---|---|
| P01-REQ-001 | Key-value operations: GET, PUT, DELETE, CAS |
| P01-REQ-002 | Raft consensus |
| P01-REQ-003 | Automatic leader election |
| P01-REQ-004 | Durable log replication |
| P01-REQ-005 | Write-Ahead Log |
| P01-REQ-006 | Snapshot creation and restoration |
| P01-REQ-007 | Linearizable reads |
| P01-REQ-008 | Idempotent client requests |
| P01-REQ-009 | Worker leases and fencing tokens |
| P01-REQ-010 | Automatic recovery and observability |

### Applied AI Service — Predictive Reliability

Develop a machine learning service capable of predicting observable node degradation before selected infrastructure failures.

Input features:

- CPU and memory utilization.
- Disk synchronization latency.
- Network round-trip time.
- Replication lag.
- Queue depth.
- Historical failure patterns.

Model candidates: logistic regression, MLP, and anomaly detection models.

Prediction horizon: 30–60 seconds.

The model must remain outside the consensus correctness path.

### Production Acceptance Criteria

| Metric | Initial Target |
|---|---|
| Cluster size | 5 nodes |
| Quorum | 3 nodes |
| Node failure tolerance | 2 crash-stop failures |
| Throughput | 5,000 operations/second |
| p99 latency | ≤ 20 ms |
| Leader recovery | ≤ 2 seconds under nominal network conditions |
| Acknowledged write loss | Zero under tested durability assumptions |
| Predictive detection recall | ≥ 80% of observable degradation events |
| False alarms | Measured against conventional monitoring thresholds |

Benchmark workload: 80% reads, 20% writes, 1 KiB values, 10-minute measurement window.

### Failure Scenarios

- Leader termination.
- Network partition.
- Disk saturation.
- Corrupted journal.
- Duplicate client requests.
- Complete cluster restart.
- Missing or unavailable AI model.

### Industrial References

- [etcd](https://github.com/etcd-io/etcd)
- [TiKV](https://github.com/tikv/tikv)
- [Raft-rs](https://github.com/tikv/raft-rs)
- [Raft Consensus Algorithm](https://raft.github.io/)
- [etcd Documentation](https://etcd.io/docs/)

### Technology Stack

Rust, Tokio, Tonic, Protobuf, Prometheus, Docker, Burn or Candle.

**Implementation Repository:** `distributed-storage-engine` — not created.

---

## P02 — High-Performance Network Proxy

**Status:** Planned

**Domain:** Linux and Network Engineering.

**Hiring References:** J03, J04, J06, J07, J10, J18, E01, E05.

### Business Context

An AI platform operates multiple model-serving endpoints and experiences inconsistent response times, traffic congestion, and cascading failures during peak demand.

### Engineering Objectives

Develop a high-performance reverse proxy capable of routing inference traffic while maintaining bounded resource consumption and predictable latency.

### Functional Requirements

| ID | Requirement |
|---|---|
| P02-REQ-001 | Asynchronous HTTP proxy |
| P02-REQ-002 | Connection pooling |
| P02-REQ-003 | TLS communication |
| P02-REQ-004 | Load balancing |
| P02-REQ-005 | Streaming responses |
| P02-REQ-006 | Circuit breakers |
| P02-REQ-007 | Rate limiting |
| P02-REQ-008 | Backpressure |
| P02-REQ-009 | Health checks |
| P02-REQ-010 | Graceful shutdown |

### Applied AI Service — Intelligent Request Routing

Develop a predictive routing model that estimates response latency for available backend servers.

Input features:

- Active requests.
- Backend response time.
- Request size.
- Historical throughput.
- CPU and GPU utilization.
- Available queue capacity.

The routing model must be evaluated against Round Robin, Least Outstanding Requests, and EWMA-based routing.

Unhealthy or overloaded servers must be excluded by deterministic policies.

### Production Acceptance Criteria

| Metric | Initial Target |
|---|---|
| Idle concurrent connections | 10,000 |
| Active concurrent connections | 1,000 |
| Nominal throughput | 1,000 requests/second |
| Proxy p99 latency overhead | ≤ 5 ms under local benchmark conditions |
| Memory budget | ≤ 1 GiB under the reference workload |
| AI routing improvement | ≥ 10% reduction in p99 latency |
| Fallback | Automatic conventional routing |

### Failure Scenarios

- Backend termination.
- Slow clients.
- Connection exhaustion.
- Network congestion.
- Retry storms.
- Invalid TLS certificates.
- AI routing timeout or invalid prediction.

### Industrial References

- [Cloudflare Pingora](https://github.com/cloudflare/pingora)
- [Envoy](https://github.com/envoyproxy/envoy)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Hyper](https://github.com/hyperium/hyper)
- [Tower](https://github.com/tower-rs/tower)

### Technology Stack

Rust, Tokio, Hyper, Tower, Rustls, Linux networking tools, Burn or Candle.

**Implementation Repository:** `network-proxy` — not created.

---

## P03 — High-Performance Compute Runtime

**Status:** Planned

**Domain:** High-Performance Computing and Systems Programming.

**Hiring References:** J02, J04, J09, J10, J12, J13, J17, E01, E06.

### Business Context

An industrial AI platform must execute computational workloads on heterogeneous CPU and GPU resources while minimizing memory overhead and inefficient scheduling.

### Engineering Objectives

Build a high-performance compute runtime capable of executing and scheduling parallel workloads with predictable resource consumption.

### Functional Requirements

| ID | Requirement |
|---|---|
| P03-REQ-001 | Multithreaded task execution |
| P03-REQ-002 | Work-stealing scheduler |
| P03-REQ-003 | Bounded task queues |
| P03-REQ-004 | Memory pooling |
| P03-REQ-005 | SIMD-optimized operations |
| P03-REQ-006 | Dependency-aware task execution |
| P03-REQ-007 | Task cancellation |
| P03-REQ-008 | CPU affinity experiments |
| P03-REQ-009 | Resource instrumentation |
| P03-REQ-010 | Performance regression detection |

### Applied AI Service — Learned Compute Scheduler

Train a model to estimate task execution cost and recommend execution configurations.

Input features:

- Tensor dimensions.
- Operation type.
- Available CPU cores.
- Memory footprint.
- Historical execution time.
- Memory bandwidth.
- Current workload.

Possible decisions:

- Thread count.
- Task placement.
- Chunk size.
- Parallelization strategy.

The learned scheduler must be evaluated against fixed scheduling, heuristic scheduling, and conventional work stealing.

### Production Acceptance Criteria

| Metric | Initial Target |
|---|---|
| Parallel acceleration | ≥ 2x against a sequential baseline on suitable workloads |
| Numerical accuracy | Equivalent within documented tolerance |
| Memory management | Bounded allocations |
| Thread utilization | Measured and documented |
| Learned scheduling improvement | ≥ 10% on held-out workloads |
| Regression detection | Automated benchmark comparison |

### Failure Scenarios

- CPU saturation.
- Memory pressure.
- Worker panic.
- Queue overflow.
- Task cancellation.
- Incorrect cost prediction.
- Scheduler starvation.

### Industrial References

- [Rayon](https://github.com/rayon-rs/rayon)
- [Crossbeam](https://github.com/crossbeam-rs/crossbeam)
- [oneTBB](https://github.com/uxlfoundation/oneTBB)
- [LLVM](https://github.com/llvm/llvm-project)
- [Burn](https://github.com/tracel-ai/burn)
- [Rust Performance Book](https://nnethercote.github.io/perf-book/)

### Technology Stack

Rust, Rayon, Crossbeam, SIMD, Criterion, Linux perf, Flamegraph, Burn.

**Implementation Repository:** `compute-runtime` — not created.

---

## P04 — Transactional Database Engine

**Status:** Planned

**Domain:** Database and Storage Engineering.

**Hiring References:** J01, J03, J05, J11, J14, J16, E07.

### Business Context

An AI company requires efficient storage for model evaluations, operational datasets, experiment metadata, and semantic search.

### Engineering Objectives

Build a transactional storage engine with durable persistence, indexing, concurrent access, and intelligent data retrieval.

### Functional Requirements

| ID | Requirement |
|---|---|
| P04-REQ-001 | Persistent key-value storage |
| P04-REQ-002 | Write-Ahead Log |
| P04-REQ-003 | LSM Tree or B-Tree indexing |
| P04-REQ-004 | Atomic transaction commits |
| P04-REQ-005 | Explicit transaction isolation guarantees |
| P04-REQ-006 | Data integrity checksums |
| P04-REQ-007 | Crash recovery |
| P04-REQ-008 | Storage compaction |
| P04-REQ-009 | Vector indexing |
| P04-REQ-010 | Semantic search interface |

### Applied AI Services

**Intelligent Cache Admission**

Train a model to predict frequently accessed records and improve cache utilization.

Compare against LRU, LFU, and other appropriate conventional cache policies.

**Semantic Retrieval**

Integrate a local embedding model to support similarity-based retrieval over documents and experiment metadata.

Evaluate vector indexing against exhaustive similarity search.

### Production Acceptance Criteria

| Metric | Initial Target |
|---|---|
| Dataset size | 10 million records |
| Transaction correctness | Pass defined isolation tests |
| Crash recovery | No acknowledged transaction loss under tested assumptions |
| Cache improvement | Measurable improvement at equal memory budget |
| Semantic retrieval | Recall@10 and nDCG@10 |
| Vector index | Documented latency, memory, and recall trade-offs |
| Integrity | Detect corrupted records and journals |

### Failure Scenarios

- Power-loss simulation during a transaction.
- Interrupted compaction.
- Corrupted storage blocks.
- Concurrent conflicting updates.
- Disk exhaustion.
- Missing embedding model.
- Vector index inconsistency.

### Industrial References

- [RocksDB](https://github.com/meta/rocksdb)
- [PostgreSQL](https://github.com/postgres/postgres)
- [SQLite](https://sqlite.org/)
- [Qdrant](https://github.com/qdrant/qdrant)
- [pgvector](https://github.com/pgvector/pgvector)

### Technology Stack

Rust, Linux I/O, memory mapping, checksums, local embedding models, Criterion.

**Implementation Repository:** `transactional-database` — not created.

---

## P05 — Kubernetes AI Infrastructure Operator

**Status:** Planned

**Domain:** Cloud Infrastructure and Reliability Engineering.

**Hiring References:** J02, J07, J08, J09, J15, J18, E02, E04, E05, E08.

### Business Context

An enterprise operates multiple AI models across a private Kubernetes cluster and needs automated deployment, resource allocation, scaling, and recovery.

### Engineering Objectives

Build a Kubernetes Operator capable of managing model-serving workloads throughout their operational lifecycle.

### Functional Requirements

| ID | Requirement |
|---|---|
| P05-REQ-001 | Custom Resource Definitions |
| P05-REQ-002 | Idempotent reconciliation loop |
| P05-REQ-003 | Automated model deployment |
| P05-REQ-004 | CPU and GPU resource management |
| P05-REQ-005 | Horizontal scaling |
| P05-REQ-006 | Rolling updates |
| P05-REQ-007 | Rollback |
| P05-REQ-008 | Health monitoring |
| P05-REQ-009 | RBAC and resource quotas |
| P05-REQ-010 | Status reporting and operational metrics |

### Applied AI Service — Predictive Autoscaling

Develop a workload forecasting model that anticipates future infrastructure demand.

Input features:

- Incoming request rate.
- GPU utilization.
- VRAM usage.
- Queue depth.
- Historical traffic.
- Model startup time.

Compare predictive scaling against conventional reactive autoscaling under identical workloads.

Scaling actions must respect deterministic minimum and maximum replica limits, quotas, cooldown periods, and safety policies.

### Production Acceptance Criteria

| Metric | Initial Target |
|---|---|
| Managed resources | 100 simulated resources |
| Reconciliation p95 | ≤ 30 seconds under reference conditions |
| Controller restart | Automatic state reconciliation |
| Resource efficiency | ≥ 10% improvement at equivalent service quality |
| Deployment reliability | Successful rollback during controlled failures |
| Security | Least-privilege RBAC |

### Failure Scenarios

- Operator termination.
- Kubernetes API interruption.
- GPU resource exhaustion.
- Model download failure.
- Invalid resource configuration.
- Forecasting errors.
- Unavailable forecasting model.

### Industrial References

- [Kubernetes](https://github.com/kubernetes/kubernetes)
- [kube-rs](https://github.com/kube-rs/kube)
- [Kubernetes Sample Controller](https://github.com/kubernetes/sample-controller)
- [KServe](https://github.com/kserve/kserve)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

### Technology Stack

Rust, kube-rs, Kubernetes, Helm, Prometheus, Docker, Burn or Candle.

**Implementation Repository:** `kubernetes-ai-operator` — not created.

---

## P06 — Distributed AI Inference Engine

**Status:** Planned

**Domain:** AI Systems Engineering.

**Hiring References:** J03, J07, J09, J10, J11, J17, J18, E04.

### Business Context

An AI infrastructure company must serve language models while minimizing inference latency, GPU memory consumption, infrastructure costs, and service interruptions.

### Engineering Objectives

Develop an inference-serving architecture capable of managing model execution, intelligent scheduling, request batching, distributed workers, and resource constraints.

### Functional Requirements

| ID | Requirement |
|---|---|
| P06-REQ-001 | Model weight loading |
| P06-REQ-002 | Tensor execution backend |
| P06-REQ-003 | Tokenization |
| P06-REQ-004 | Streaming generation |
| P06-REQ-005 | Continuous batching |
| P06-REQ-006 | KV Cache management |
| P06-REQ-007 | Request admission control |
| P06-REQ-008 | Distributed worker coordination |
| P06-REQ-009 | Request cancellation and recovery |
| P06-REQ-010 | GPU memory instrumentation |
| P06-REQ-011 | Model-serving observability |
| P06-REQ-012 | Performance evaluation |

### Applied AI Service — Learned Inference Scheduler

Train small specialized models to optimize the execution of larger AI models.

Model capabilities:

- Output length prediction.
- Inference latency prediction.
- KV Cache consumption estimation.
- Workload-aware request batching.
- Worker selection.
- Resource-aware scheduling.

The system must compare learned scheduling against deterministic scheduling under identical hardware, model weights, decoding parameters, and workloads.

Memory safety and admission limits must remain deterministic.

### Production Acceptance Criteria

| Metric | Initial Target |
|---|---|
| Local GPU execution | Demonstrated |
| Distributed coordination | Demonstrated through simulated workers |
| Throughput improvement | ≥ 15% against a comparable baseline |
| Time to First Token | Measured at p50, p95, and p99 |
| Time per Output Token | Measured and documented |
| GPU utilization | Measured and documented |
| Model output quality | No unacceptable degradation |
| Memory safety | No uncontrolled GPU OOM under tested admission policies |

Physical multi-GPU and multi-host execution requires suitable additional hardware and separate validation.

### Failure Scenarios

- GPU Out of Memory.
- Worker termination.
- Excessively long requests.
- Request cancellation.
- Queue saturation.
- Cache exhaustion.
- Incorrect output-length prediction.
- Network interruption.

### Industrial References

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [Candle](https://github.com/huggingface/candle)
- [llm-d](https://github.com/llm-d/llm-d)
- [LMCache](https://github.com/LMCache/LMCache)
- [NVIDIA NCCL](https://github.com/NVIDIA/nccl)
- [NVIDIA TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)

### Technology Stack

Rust, Candle or Burn, CUDA where supported, Tokio, gRPC, SafeTensors, Kubernetes, Prometheus.

**Implementation Repository:** `distributed-inference-engine` — not created.

---

## Competency Coverage

| Competency | P01 | P02 | P03 | P04 | P05 | P06 |
|---|---|---|---|---|---|---|
| Systems Programming | Primary | Primary | Primary | Primary | Secondary | Primary |
| Distributed Systems | Primary | Secondary | — | — | Primary | Primary |
| Performance and HPC | Secondary | Primary | Primary | Secondary | Secondary | Primary |
| Linux and Networking | Secondary | Primary | Primary | Secondary | Secondary | Primary |
| Data and Cloud Infrastructure | Primary | — | — | Primary | Primary | Primary |
| Production Reliability | Primary | Primary | Primary | Primary | Primary | Primary |
| Applied AI Engineering | Primary | Primary | Primary | Primary | Primary | Primary |

## Project Completion Policy

A project is not complete simply because its implementation works.

Completion requires:

- Documented architecture.
- Verified functional requirements.
- Correctness and safety validation.
- Reproducible performance benchmarks.
- Controlled failure experiments.
- Operational monitoring.
- AI baseline comparisons.
- Technical review.
- Versioned release.
- Explicit documentation of limitations.

All projects must comply with [STANDARDS.md](STANDARDS.md).

[Back to Handbook](README.md)
