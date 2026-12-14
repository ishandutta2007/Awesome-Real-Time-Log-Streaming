# Awesome-Real-Time-Log-Streaming

# Top Real-Time Log Streaming Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Log Pipelines, Real-Time Shipping & Self-Hosted Log Management*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Real-Time Log Streaming**. These tools move logs from producers (applications, servers, edge networks) to storage and analysis backends as events occur—enabling live debugging, security monitoring, and operational alerting without batch delays.

**Examples** include Cloudflare Logpush, Datadog, Splunk, Sumo Logic, Cribl Stream, Panther, Axiom, Amazon S3, Google Cloud Storage, New Relic, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **mature open-source foundation at the *shipper* and *storage* layers**. **Fluent Bit** is the de facto Kubernetes log forwarder (C-based, ~10MB RSS, CNCF graduated) . **Vector** offers a high-performance Rust pipeline with VRL for programmable transformations and sanitization . **Grafana Loki** provides cost-efficient label-indexed log storage, paired with **Promtail** or the newer **Grafana Alloy** for collection . **SigNoz** combines logs, metrics, and traces in a ClickHouse-backed observability platform . The gap versus SaaS is managed scale and turnkey integrations—Cloudflare Logpush pushes directly to S3, Datadog, Splunk, or Sumo Logic with a single API call , while open-source stacks require assembling collection, storage, and visualization layers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Logpush](https://developers.cloudflare.com/logs/logpush/)**  
  Pushes logs from Cloudflare's edge to destinations including **Amazon S3, Google Cloud Storage, Datadog, Splunk, and Sumo Logic**. Configured via API with `destination_conf`; supports daily subdirectories with `{DATE}` placeholder for R2/S3/GCS/Azure. Ownership validation required before job creation . **Best for**: edge log export without building a collection pipeline.

- **[Datadog](https://www.datadoghq.com/)**  
  Unified observability platform with log ingestion, processing pipelines, and real-time analysis. Correlates logs with APM traces and infrastructure metrics. Usage-based pricing.

- **[Splunk](https://www.splunk.com/)**  
  Enterprise log management and SIEM with real-time search, alerting, and dashboards. The benchmark for log analytics depth, with per-GB ingestion pricing that can escalate at scale .

- **[Sumo Logic](https://www.sumologic.com/)**  
  Cloud-native log analytics and SIEM with real-time dashboards and threat detection. Receives Cloudflare Logpush via HTTP source collector .

- **[Cribl Stream](https://cribl.io/)**  
  Observability pipeline that routes, filters, and transforms logs before they reach storage backends—reducing volume and cost, or normalizing formats across tools.

- **[Panther](https://panther.com/)**  
  Detection-as-code SIEM with log streaming ingestion and Python-based rules. Positioned for security teams that want version-controlled detections rather than GUI rule builders .

- **[Axiom](https://axiom.co/)**  
  Cost-efficient log management with ~500 GB/month free tier, APL query language, and native structured JSON support. Positioned for developers who want queryable logs without infrastructure . Compute-based pricing can become unpredictable during heavy querying .

- **[New Relic](https://newrelic.com/)**  
  Full-stack observability with log management integrated alongside APM and infrastructure monitoring.

## Open-Source GitHub Projects

- **[Fluent Bit](https://github.com/fluent/fluent-bit)**  
  C-based lightweight log processor and forwarder (Apache 2.0, CNCF graduated). ~10 MB RSS baseline, ~100 plugins, rich output support including OpenSearch, Loki, S3, Splunk, OTLP, and Kafka. Deployable as K8s DaemonSet, systemd, Docker, or Lambda Extension . **Best for**: the default Kubernetes log shipping agent where footprint and plugin breadth matter.

- **[Vector](https://github.com/vectordotdev/vector)**  
  Rust-based high-performance observability pipeline (MPL 2.0). ~30 MB RSS with high throughput, ~50 sources, ~80 sinks, and **VRL (Vector Remap Language)** for strict-typed transformations. VRL enables field sanitization (e.g., masking passwords/tokens) before data reaches storage . **Best for**: teams needing programmable transforms, sanitization, or high-throughput routing between multiple backends.

- **[Grafana Loki](https://github.com/grafana/loki)**  
  Label-indexed log aggregation system (AGPL-3.0). Indexes only metadata labels rather than full text, reducing storage costs and enabling affordable retention on object storage . **Trade-off**: fast filtering is limited to promoted labels; full content is scanned at query time . **Best for**: cost-sensitive log retention when you already use Grafana.

- **[Grafana Alloy (successor to Promtail)](https://github.com/grafana/alloy)**  
  Unified agent combining Promtail (logs) and Grafana Agent (metrics/traces) into one binary (Apache 2.0). Component-based configuration model replacing Promtail's static configuration . **Best for**: Grafana-centric stacks wanting a single agent for all telemetry.

- **[SigNoz](https://github.com/SigNoz/signoz)**  
  OpenTelemetry-native observability platform (Apache-2.0, open core) with logs, metrics, and traces in one UI, backed by ClickHouse. No proprietary agent—use standard OTel collectors and SDKs. Self-hosted Community edition is free . **Best for**: teams wanting unified observability with vendor-neutral instrumentation.

- **[Graylog](https://github.com/Graylog2/graylog2-server)**  
  Log management platform with collection, parsing, search, alerting, and pipeline processing. Positioned for lightweight log management and IT operations, though security detection rules are weaker than dedicated SIEM platforms .

### Additional Strong Open-Source Options

- **Wazuh** — Open-source XDR/SIEM (GPLv2) with log analysis, file integrity monitoring, and 400+ detection rules. Reads AWS logs from S3 and CloudWatch. Strong for endpoint-centric security, but network traffic analysis is weaker and large deployments (>500 agents) require tuning .
- **Fluentd** — Ruby-based unified logging layer (Apache 2.0, CNCF graduated). ~1,000 plugins via RubyGems. Larger footprint than Fluent Bit; the Fluent family's strategic direction has shifted to Fluent Bit for K8s .
- **Promtail** — Single-purpose log shipper for Loki (AGPL 3.0 after 2024 relicense). Being superseded by Grafana Alloy .

**Frameworks for building custom systems**: For **Kubernetes log shipping**, **Fluent Bit** is the standard—small footprint, broad plugin coverage, CNCF-backed . For **programmable pipelines with sanitization**, **Vector** with VRL handles routing, filtering, and field masking before storage . For **cost-efficient storage**, **Grafana Loki** indexes only labels, pushing full-text scanning to query time . For **unified observability with OpenTelemetry**, **SigNoz** provides logs, metrics, and traces in one ClickHouse-backed UI . For **edge log export**, **Cloudflare Logpush** pushes directly to S3, Datadog, Splunk, or Sumo Logic without a self-managed shipper . None of these match Splunk's full-text search depth or Datadog's turnkey correlation out of the box.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Shippers vs. storage vs. platforms**: Fluent Bit, Vector, and Alloy are **shippers**—they move logs but do not store or query them. Loki and Graylog are **storage/management** systems. SigNoz and Wazuh are **platforms** combining collection, storage, and analysis. These are not interchangeable; a shipper requires a backend.
- **Storage economics vary significantly**: Loki's label-only indexing reduces storage cost but limits fast filtering to labels . ClickHouse-backed SigNoz and Elasticsearch-based stacks index more, enabling faster full-text search at higher storage cost . Axiom's free tier (~500 GB/month) and Loki's self-hosted "free" storage are not directly comparable—Loki still requires infrastructure .
- **Cloudflare Logpush is an export mechanism, not a log manager**: It pushes logs to a destination you provide; querying, retention, and alerting are handled by the destination (S3, Datadog, Splunk, etc.) .
- **Licensing varies**: Fluent Bit and Fluentd are Apache 2.0; Vector is MPL 2.0; Loki and Promtail are AGPL-3.0; SigNoz is Apache-2.0 with open core; Wazuh is GPLv2; Graylog Open has a limited open-source edition . AGPL may have implications for hosted service distribution.

---

**Made for SREs, platform engineers, and security teams evaluating real-time log collection and management infrastructure.**  
Let's make log streaming more open, cost-predictable, and honestly scoped.
