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
| Acknowledged write loss |
