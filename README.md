# Awesome-Real-Time-Log-Streaming 🚀

![Banner](assets/banner.svg)

## Top Real-Time Log Streaming Ecosystem 🌟

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Real-Time-Log-Streaming?style=social)](https://github.com/ishandutta2007/Awesome-Real-Time-Log-Streaming/stargazers)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

**Curated List of SaaS Products & Open-Source GitHub Projects** 📋

*Focused on Log Pipelines, Real-Time Shipping & Self-Hosted Log Management* 🔧

**Last updated: March 2026** 📅

---

## Sector Overview & Market Dynamics 📊

The **real-time log streaming & observability market** is estimated at **$3.2B (2024)** growing to **$6.8B by 2029** (CAGR ~16%). The sector is **moderately concentrated** — the top 3 players (Datadog, Splunk, New Relic) capture ~55% of enterprise spend, but a long tail of specialized vendors (Axiom, Cribl, Panther, Cloudflare) and mature open-source alternatives (Vector, Loki, SigNoz) prevent winner-take-all dynamics. Open-source shippers (Fluent Bit, Vector) have become de facto standards in Kubernetes, commoditizing the collection layer.

---

## SaaS/Hosted Platforms ☁️

| Product | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|-------------------|----------------------------------|-------------|
| **[Datadog](https://www.datadoghq.com/)** 🏆 | **$31/host/month** (Infrastructure) + **$0.10/GB** logs ingested (after 10GB free/host) | 14-day full trial; **Free tier: 10GB logs/month per host** (up to 5 hosts) | **$6.2B ARR (2024)** • Market cap ~$48B | Unified observability platform with log ingestion, processing pipelines, and real-time analysis. Correlates logs with APM traces and infrastructure metrics. |
| **[Splunk](https://www.splunk.com/)** 🏆 | **$150/GB/day** (Cloud) • **$65/GB/day** (Enterprise on-prem, 100GB/day min) | 60-day free trial (Cloud, 5GB/day); **No permanent free tier** | **$3.9B ARR (2024)** • Market cap ~$28B (Cisco-acquired) | Enterprise log management and SIEM with real-time search, alerting, and dashboards. The benchmark for log analytics depth. |
| **[New Relic](https://newrelic.com/)** 🏆 | **$0.25/GB** ingest (after 100GB free/month) • $49/user/month (Pro) | **Free forever: 100GB ingest/month** + 1 free full-platform user | **$1.1B ARR (2024)** • Market cap ~$8.5B | Full-stack observability with log management integrated alongside APM and infrastructure monitoring. Usage-based pricing. |
| **[Sumo Logic](https://www.sumologic.com/)** | **$2.30/GB/day** (Cloud Flex, ~$69/GB/month) • $3.50/GB/day (Enterprise) | 30-day free trial (10GB/day); **Free tier: 500MB/day** (15GB/month) | **$320M ARR (2024)** • Acquired by Francisco Partners (~$1.7B) | Cloud-native log analytics and SIEM with real-time dashboards and threat detection. Receives Cloudflare Logpush via HTTP source collector. |
| **[Cribl Stream](https://cribl.io/)** | **$0.60/GB** processed (Cloud) • $0.40/GB (Self-hosted, 1TB/mo min) | 30-day free trial; **Free tier: 1TB/month** processed (Cloud) | **~$150M ARR (2024)** • Valuation ~$1.5B (Series D) | Observability pipeline that routes, filters, and transforms logs before they reach storage backends—reducing volume and cost. |
| **[Axiom](https://axiom.co/)** | **$25/month** (Personal, 50GB/month) • $0.50/GB overage | **Free forever: 50GB/month** ingest, 30-day retention, unlimited queries | **~$20M ARR (2024)** • Valuation ~$200M (Series B) | Cost-efficient log management with APL query language, native structured JSON support. Compute-based pricing. |
| **[Panther](https://panther.com/)** | **$1.50/GB/day** (~$45/GB/month) • Enterprise custom | 30-day free trial; **No permanent free tier** | **~$50M ARR (2024)** • Valuation ~$500M (Series C) | Detection-as-code SIEM with log streaming ingestion and Python-based rules. For security teams wanting version-controlled detections. |
| **[Cloudflare Logpush](https://developers.cloudflare.com/logs/logpush/)** | **Free** (included in all Cloudflare plans) | **Free forever** — no separate charge, pushes to your S3/GCS/Datadog/Splunk/Sumo | **$1.3B ARR (2024)** • Market cap ~$38B (Cloudflare) | Pushes logs from Cloudflare's edge to destinations including S3, GCS, Datadog, Splunk, Sumo Logic. Configured via API. Best for edge log export without building a collection pipeline. |

> **Sorting:** Descending by company revenue/valuation (Datadog → Cloudflare).

---

## Open-Source GitHub Projects 💻

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[Vector](https://github.com/vectordotdev/vector)** [![GitHub Repo stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers) | ~16.8k | Rust-based high-performance observability pipeline (MPL 2.0). ~30 MB RSS with high throughput, ~50 sources, ~80 sinks, and **VRL (Vector Remap Language)** for strict-typed transformations. VRL enables field sanitization (e.g., masking passwords/tokens) before data reaches storage. **Best for**: teams needing programmable transforms, sanitization, or high-throughput routing between multiple backends. |
| **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers) | ~16.5k | Label-indexed log aggregation system (AGPL-3.0). Indexes only metadata labels rather than full text, reducing storage costs and enabling affordable retention on object storage. **Trade-off**: fast filtering limited to promoted labels; full content scanned at query time. **Best for**: cost-sensitive log retention when you already use Grafana. |
| **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub Repo stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) | ~18.2k | OpenTelemetry-native observability platform (Apache-2.0, open core) with logs, metrics, and traces in one UI, backed by ClickHouse. No proprietary agent—use standard OTel collectors and SDKs. Self-hosted Community edition is free. **Best for**: teams wanting unified observability with vendor-neutral instrumentation. |
| **[Fluentd](https://github.com/fluent/fluentd)** [![GitHub Repo stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers) | ~12.5k | Ruby-based unified logging layer (Apache 2.0, CNCF graduated). ~1,000 plugins via RubyGems. Larger footprint than Fluent Bit; strategic direction shifted to Fluent Bit for K8s. **Best for**: legacy Ruby-based log routing where plugin ecosystem matters. |
| **[Logstash](https://github.com/elastic/logstash)** [![GitHub Repo stars](https://img.shields.io/github/stars/elastic/logstash?style=social&color=white)](https://github.com/elastic/logstash/stargazers) | ~14.2k | Ruby-based data processing pipeline (Apache 2.0). 200+ plugins, part of Elastic Stack. Heavy resource usage. **Best for**: Elastic-centric pipelines needing complex transformations. |
| **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub Repo stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers) | ~11.2k | Rust-based observability platform (Apache 2.0) with logs, metrics, traces, and RUM. SQL-compatible query, S3-compatible storage, 140x storage compression. **Best for**: cost-efficient self-hosted observability with long retention. |
| **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub Repo stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers) | ~9.5k | Open-source XDR/SIEM (GPLv2) with log analysis, file integrity monitoring, and 400+ detection rules. Reads AWS logs from S3 and CloudWatch. Strong for endpoint-centric security. **Best for**: security-focused log analysis with built-in detection rules. |
| **[Graylog](https://github.com/Graylog2/graylog2-server)** [![GitHub Repo stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers) | ~6.8k | Log management platform with collection, parsing, search, alerting, and pipeline processing. Positioned for lightweight log management and IT operations. **Best for**: teams needing a self-hosted log management UI with moderate scale. |
| **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub Repo stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers) | ~6.2k | C-based lightweight log processor and forwarder (Apache 2.0, CNCF graduated). ~10 MB RSS baseline, ~100 plugins, rich output support including OpenSearch, Loki, S3, Splunk, OTLP, and Kafka. Deployable as K8s DaemonSet, systemd, Docker, or Lambda Extension. **Best for**: the default Kubernetes log shipping agent where footprint and plugin breadth matter. |
| **[Quickwit](https://github.com/quickwit-oss/quickwit)** [![GitHub Repo stars](https://img.shields.io/github/stars/quickwit-oss/quickwit?style=social&color=white)](https://github.com/quickwit-oss/quickwit/stargazers) | ~6.5k | Cloud-native search engine for logs (Apache 2.0). Runs on object storage (S3/GCS), sub-second search on petabytes, Elasticsearch-compatible API. **Best for**: massive-scale log search on cheap object storage. |
| **[Parseable](https://github.com/parseablehq/parseable)** [![GitHub Repo stars](https://img.shields.io/github/stars/parseablehq/parseable?style=social&color=white)](https://github.com/parseablehq/parseable/stargazers) | ~3.8k | Rust-based log analytics engine (Apache 2.0). Columnar storage (Parquet), SQL queries, S3-compatible, single binary. **Best for**: lightweight, fast log analytics with SQL interface. |
| **[Grafana Alloy](https://github.com/grafana/alloy)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers) | ~3.1k | Unified agent combining Promtail (logs) and Grafana Agent (metrics/traces) into one binary (Apache 2.0). Component-based configuration model replacing Promtail's static configuration. **Best for**: Grafana-centric stacks wanting a single agent for all telemetry. |
| **[Promtail](https://github.com/grafana/promtail)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/promtail?style=social&color=white)](https://github.com/grafana/promtail/stargazers) | ~2.2k | Single-purpose log shipper for Loki (AGPL 3.0 after 2024 relicense). Being superseded by Grafana Alloy. **Best for**: existing Loki deployments not yet migrated to Alloy. |
| **[Hydrolix](https://github.com/hydrolix/hydrolix-cluster)** [![GitHub Repo stars](https://img.shields.io/github/stars/hydrolix/hydrolix-cluster?style=social&color=white)](https://github.com/hydrolix/hydrolix-cluster/stargazers) | ~1.1k | Streaming data platform for logs/events (Apache 2.0). Columnar storage on S3, SQL, auto-scaling, decoupled compute/storage. **Best for**: petabyte-scale log retention with fast SQL queries. |

> **Sorting:** Descending by GitHub_Stars (SigNoz → Vector → Loki → Logstash → Fluentd → OpenObserve → Wazuh → Quickwit → Graylog → Fluent Bit → Parseable → Grafana Alloy → Promtail → Hydrolix).

### Additional Strong Open-Source Options 📦

- **Streamdal** — Real-time data governance pipeline (Apache 2.0). Schema registry, PII detection, data quality checks inline. [![GitHub Repo stars](https://img.shields.io/github/stars/streamdal/streamdal?style=social&color=white)](https://github.com/streamdal/streamdal/stargazers)
- **Benthos** (now **Redpanda Connect**) — Declarative stream processor (MIT). 300+ connectors, bloblang transforms, at-least-once delivery. [![GitHub Repo stars](https://img.shields.io/github/stars/redpanda-data/benthos?style=social&color=white)](https://github.com/redpanda-data/benthos/stargazers)
- **Tenzir** (formerly **VAST**) — High-performance query engine for security logs (BSD-3). Pipeline + query in one, Sigma rule support. [![GitHub Repo stars](https://img.shields.io/github/stars/tenzir/tenzir?style=social&color=white)](https://github.com/tenzir/tenzir/stargazers)

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Support ❤️

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained. Thank you! 🙏

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Real-Time-Log-Streaming&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Real-Time-Log-Streaming&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Real-Time-Log-Streaming&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Real-Time-Log-Streaming&type=date&legend=top-left)

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Shippers vs. storage vs. platforms**: Fluent Bit, Vector, and Alloy are **shippers**—they move logs but do not store or query them. Loki and Graylog are **storage/management** systems. SigNoz and Wazuh are **platforms** combining collection, storage, and analysis. These are not interchangeable; a shipper requires a backend.
- **Storage economics vary significantly**: Loki's label-only indexing reduces storage cost but limits fast filtering to labels. ClickHouse-backed SigNoz and Elasticsearch-based stacks index more, enabling faster full-text search at higher storage cost. Axiom's free tier (~50 GB/month) and Loki's self-hosted "free" storage are not directly comparable—Loki still requires infrastructure.
- **Cloudflare Logpush is an export mechanism, not a log manager**: It pushes logs to a destination you provide; querying, retention, and alerting are handled by the destination (S3, Datadog, Splunk, etc.).
- **Licensing varies**: Fluent Bit and Fluentd are Apache 2.0; Vector is MPL 2.0; Loki and Promtail are AGPL-3.0; SigNoz is Apache-2.0 with open core; Wazuh is GPLv2; Graylog Open has a limited open-source edition. AGPL may have implications for hosted service distribution.

---

**Made for SREs, platform engineers, and security teams evaluating real-time log collection and management infrastructure.** 🛠️

Let's make log streaming more open, cost-predictable, and honestly scoped. 🌍
