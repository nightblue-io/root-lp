+++
title = "Open-Sourcing Jennah"
date = "2026-12-24T05:15:00+09:00"
tags = ["jennah", "open-source"]
+++

**Jennah** is now open source under the Apache 2.0 license on [GitHub](https://github.com/alphauslabs/jennah). Since we first [introduced Jennah](/posts/jennah-intro/) as a unified memory store for AI agents, it has grown into a full governance control plane and system of record for agent workloads.

The public repository includes the complete core stack with no SSO or RBAC paywalls: our Envoy v3 `ext_authz` governance gateway paired with [agentgateway](https://github.com/agentgateway/agentgateway), gateway-enforced cryptographic human approvals, hard USD and token budgets, unified agent memory (execution logs, vectors, and bi-temporal knowledge graphs), an application datastore sharing the same transactional snapshot, scoped RBAC, the `jnh` CLI, and the web console. Everything runs out of the box on a single PostgreSQL 16+ database (`pgvector` and `tsvector`), with Google Cloud Spanner and YugabyteDB supported as first-class distributed SQL options. Running `make dev-up` brings up the entire local stack so you can test locally without signing up.

Infrastructure sitting in the path of your agents' memory, tool calls, and approvals should not be a black box. Our enterprise offering and hosted service, [Jennah Cloud](https://jennah-app.alphaus.cloud/), build directly on top of the open-source repository as thin overlays and plugins, keeping one shared core engine whether you self-host inside your own VPC or run on hosted infrastructure.

Explore the source code on [GitHub](https://github.com/alphauslabs/jennah), read the self-hosting and production [documentation](https://getjennah.alphaus.cloud/docs/), or try [Jennah Cloud](https://jennah-app.alphaus.cloud/). You can also read Chew's personal note on the release at [flowerinthenight.com](https://flowerinthenight.com/blog/2026-12-18-opensourcing-jennah/).
