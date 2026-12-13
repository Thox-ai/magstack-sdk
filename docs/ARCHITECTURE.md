# MagStack cluster architecture

This page summarizes the design in the [public specification prerelease](https://github.com/Thox-ai/magstack-sdk/releases/tag/v0.1.0-preview). It describes intended interfaces. Availability depends on the host, software and hardware versions in use.

## Work distribution

A stack links nodes and modules over the MS-Link data bus and a shared power plane. The design separates cluster coordination, such as leader selection and membership, from the work assigned to individual nodes.

| Pattern | Example | Scope of this specification |
| --- | --- | --- |
| Data parallelism | Two nodes run the same model on different items from a batch | In scope |
| Task parallelism | One node handles embeddings while another handles independent chat requests | In scope |
| Model parallelism | Several nodes execute different layers of a single model | Deferred |

A topology describes membership. A node count alone cannot tell an application whether each member is responsive, a model is loaded or an operation is authorized.

## Planned components

| Component | Intended responsibility |
| --- | --- |
| TypeScript and Python clients | Give applications access to cluster and inference services |
| Rust host daemon, `magstackd` | Coordinate topology and expose host services |
| C module firmware reference | Describe accessory behavior on the stack |
| Protobuf protocol definition | Describe messages exchanged by components |

These components are part of the design. The public repository contains the overview and documentation. Consult the [SDK guide](https://www.thox.ai/docs/magstack-sdk) for the developer experience available to you.

## Proposed API surface

The prerelease outlines separate inference and cluster interfaces. The ports and routes below are planning references. Confirm the actual endpoint, transport and access requirements in the documentation for your host before connecting.

| Interface | Method | Route | Purpose |
| --- | --- | --- | --- |
| Inference, port 8080 | POST | `/v1/chat/completions` | Chat completion |
| Inference, port 8080 | POST | `/v1/completions` | Text completion |
| Inference, port 8080 | POST | `/v1/embeddings` | Embedding generation |
| Inference, port 8080 | GET | `/v1/models` | Loaded models |
| Cluster, port 5381 | GET | `/v1/topology` | Membership and topology |
| Cluster, port 5381 | GET | `/v1/cluster` | Cluster status |
| Cluster, port 5381 | GET | `/v1/nodes` | Node list |
| Cluster, port 5381 | GET | `/v1/health` | Health status |
| Cluster, port 5381 | POST | `/v1/power/contract` | Power negotiation |

## Certification tiers

The public design groups accessory capabilities into three tiers. The table describes the tier definitions. Qualification of a particular product requires separate evidence.

| Tier | Capabilities described |
| --- | --- |
| C | Magnetic attachment and charging |
| B | Power, MS-Link and telemetry |
| A | Power, data, firmware and cluster participation |

[Documentation index](README.md) · [Repository overview](../README.md)

---

Copyright (c) 2024-2026 THOX.ai LLC. All rights reserved.
