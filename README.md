# MagStack SDK

[![License](https://img.shields.io/badge/license-MIT-171719)](LICENSE)
[![Public prerelease](https://img.shields.io/badge/prerelease-v0.1.0--preview-B7791F)](https://github.com/Thox-ai/magstack-sdk/releases/tag/v0.1.0-preview)

**THOX.ai LLC. Your AI. Your Data. Your Rules.**

MagStack describes how magnetically coupled devices can share work across a cluster. This repository is the **public specification overview**. Start with the [architecture](docs/ARCHITECTURE.md) to see how workloads are divided, or visit the [MagStack SDK guide](https://www.thox.ai/docs/magstack-sdk) for developer guidance.

## Choose a starting point

| Goal | Where to go |
| --- | --- |
| Understand the cluster design and planned interfaces | [Public documentation](docs/README.md) |
| Review the published specification snapshot | [GitHub prerelease v0.1.0-preview](https://github.com/Thox-ai/magstack-sdk/releases/tag/v0.1.0-preview) |
| Check access to the separate member preview | [ThoxDevs SDKs](https://www.thox.ai/developers#sdks) |
| Report a documentation issue | [GitHub Issues](https://github.com/Thox-ai/magstack-sdk/issues) |

## What the public prerelease contains

The [July 6, 2026 prerelease](https://github.com/Thox-ai/magstack-sdk/releases/tag/v0.1.0-preview) documents the architecture, planned API surface and certification tiers. Its GitHub source archives contain the files at that tag. This repository currently contains documentation, contribution guidance and the license. There is no client library, host daemon, firmware or protocol implementation to build from this checkout.

## Member preview

Access to the member preview is managed separately through [ThoxDevs](https://www.thox.ai/developers#sdks). If a preview is available to your account, follow the instructions provided with that version. The GitHub tag identifies the public specification only. It gives no indication of package registry availability or support on a particular device.

## Workload scope

The public design covers two ways to distribute work.

- **Data parallelism** distributes separate items from a batch across nodes running the same model.
- **Task parallelism** assigns independent services or models to different nodes.

Splitting one model across multiple nodes is deferred in this specification. See [architecture and proposed APIs](docs/ARCHITECTURE.md) for the interface boundaries.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the review process. Include the public tag or commit when reporting a problem. Keep account details, credentials and member-only files out of public issues.

## Trademark

MagStack is a trademark of Thox.ai LLC. The MagStack magnetic stacking and
automatic cluster formation technology is proprietary and patent pending.

## Legal

Copyright (c) 2026 Thox.ai LLC. All rights reserved.

Thox.ai LLC is an independent Texas limited liability company.

- **Tommy Xaypanya** - Chief Technology Officer (CTO)
- **Craig Ross** - Chief Executive Officer (CEO)

Licensed under the [MIT License](LICENSE).
