---
layout: ../../layouts/MainLayout.astro
title: "Charybdis: Real-Time Traffic Homography Engine & Decentralized P2P VLM LoRA"
subtitle: "C++17 spatial-perception pipeline with a FastAPI control plane and Kubo IPFS / Kademlia DHT federated LoRA runtime"
date: "2026-12"
tags: ["C++17", "OpenCV / ONNX", "FastAPI", "Kubo IPFS", "Kademlia DHT", "Federated LoRA"]
repoUrl: "https://github.com/ajdanoff/charybdis"
---

# Charybdis: Real-Time Traffic Homography Engine & Decentralized P2P VLM LoRA

## Architectural Problem

Edge video-analytics systems must process camera streams with low, predictable latency on constrained hardware. At the same time, continuously adapting Vision-Language Models (VLMs) from field telemetry often requires centralized data ingestion, high cloud egress costs, and substantial GPU or host-memory capacity.

Charybdis addresses both concerns by separating the system into three isolated layers:

1. A deterministic C++17 perception engine for real-time traffic analysis.
2. An asynchronous FastAPI control plane for job orchestration, worker enrollment, and quorum coordination.
3. A decentralized federated LoRA runtime built on Kubo IPFS and the Kademlia DHT.

## System Architecture

```text
[ Camera / Video Stream ]
          │
          ▼
┌───────────────────────────────────────────────┐
│ charybdis-core — C++17 Perception Engine      │
│                                               │
│ Capture → ONNX Inference → Tracking →         │
│ BEV Homography → Traffic Metrics → Telemetry  │
└───────────────────────────────────────────────┘
          │
          ▼  Frame-level JSON / CSV telemetry
┌───────────────────────────────────────────────┐
│ FastAPI Control Plane                         │
│ PostgreSQL · Redis RQ · JWT · Ed25519         │
└───────────────────────────────────────────────┘
          │
          ▼  Training rounds, peer registry, quorum state
┌───────────────────────────────────────────────┐
│ charybdis-node — Federated LoRA Runtime       │
│ Kubo IPFS Sidecar · Kademlia DHT · bfloat16   │
└───────────────────────────────────────────────┘
```

## Core Engineering Components

### 1. Deterministic C++17 Perception Engine — `charybdis-core`

The perception engine is a multi-stage C++17 pipeline that separates frame capture, neural inference, multi-object tracking, and telemetry rendering. Stages communicate through lock-safe bounded queues with explicit memory limits and backpressure policies, helping prevent unbounded frame accumulation when downstream processing falls behind.

- **Detection and tracking:** Runs YOLOv8 ONNX inference through OpenCV DNN and associates detections across frames with ByteTrack.
- **Projective geometry:** Applies a Bird’s-Eye-View (BEV) homography to convert image-plane bounding boxes into metric road coordinates.
- **Traffic analytics:** Computes instantaneous vehicle speed in km/h, traffic-flow density, and virtual line or zone crossings.
- **Deterministic replay:** Supports headless replay and exports frame-by-frame JSON or CSV telemetry for offline validation and analysis.

### 2. Asynchronous Control Plane and Quorum Orchestrator — FastAPI, PostgreSQL, Redis RQ

The control plane coordinates video ingestion, background work, and participation in decentralized training rounds without coupling the real-time perception pipeline to cloud infrastructure.

- **Job execution and registry:** Manages ingestion jobs, background Redis RQ workers, and P2P worker registration.
- **Node identity:** Issues JWT access tokens and single-use enrollment tokens bound to each participant’s cryptographic `peer_id`.
- **Cryptographic verification:** Verifies Ed25519 signatures on contributor gradient updates before they are accepted.
- **Quorum gating:** `QuorumOrchestrator` evaluates peer liveness and shard availability before allowing a training round to advance.

### 3. Decentralized Federated LoRA Runtime — `charybdis-node`, Kubo IPFS, Kademlia DHT

The federated runtime distributes model adaptation across participating nodes while retaining coordination metadata in a decentralized content-addressed layer.

- **Kubo IPFS sidecar:** Shares a network namespace with `ipfs/kubo` and communicates over the local RPC endpoint at `127.0.0.1:5001/api/v0`.
- **Content-addressed artifacts:** Stores dataset shards and `.safetensors` LoRA adapters by CIDv1 (for example, `bafy...`).
- **Kademlia DHT:** Advertises round metadata and discovery information through the DHT.
- **Memory-conscious training:** Loads the base VLM/LLM in bfloat16 only during active training steps, then releases memory back to an idle state afterward.
- **Weighted FedAvg:** Aggregates participant LoRA weights in float32 before casting the result back to the source dtype.

## Verification and Quality Gates

| Layer | Test framework | Coverage |
|---|---|---|
| C++17 perception core | CTest / GoogleTest | Compiled and tested during a multi-stage Debian Trixie Docker build |
| Control plane and P2P runtime | pytest | 54 automated unit, API, and integration tests |

The automated suite covers JWT and Ed25519 verification, DHT schemas, quorum evaluation, and weighted FedAvg tensor aggregation.

## Why It Matters

Charybdis demonstrates an end-to-end approach to edge perception and decentralized model adaptation: bounded queues and explicit backpressure protect the real-time pipeline; cryptographic identity and quorum checks constrain participation in federated rounds; and IPFS content addressing makes dataset shards and adapter artifacts independently verifiable.