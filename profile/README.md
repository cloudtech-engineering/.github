# CloudTech Engineering

A small senior consultancy for platform engineering, SRE, cloud and data. One team from the servers to the dashboards, so nothing gets lost between two vendors.

We work with companies in Italy, the German-speaking countries and beyond, in English, Italian and German.

## Open source

### [spofcheck](https://github.com/cloudtech-engineering/spofcheck)

A command line tool that reads Terraform or OpenTofu code and reports what breaks when a zone, an instance or a careless command takes something away: databases without failover, data without backups, clusters in a single zone.

- Covers AWS, Google Cloud and Kubernetes workloads managed with Terraform.
- Runs offline. It needs no cloud credentials and sends nothing anywhere.
- One binary for Linux, macOS and Windows, under the Apache 2.0 licence.

```bash
go install github.com/cloudtech-engineering/spofcheck/cmd/spofcheck@latest
cd path/to/terraform/repo
spofcheck scan
```

[What it does](https://cloudtech.engineering/spofcheck/) · [Releases](https://github.com/cloudtech-engineering/spofcheck/releases) · [Changelog](https://github.com/cloudtech-engineering/spofcheck/blob/main/CHANGELOG.md)

## What we do

- **Platform and reliability:** production readiness and SRE, internal developer platforms, Kubernetes and infrastructure as code, cloud architecture and cost.
- **Data:** data platforms and pipelines, analytics and dashboards, applied data science.
- **Web:** websites, SEO and AI search, content and its measurement.

More on [cloudtech.engineering](https://cloudtech.engineering/), and what we have learned along the way in [Insights](https://cloudtech.engineering/insights/).

## Contact

- A free 30-minute call: [book a time](https://calendar.app.google/71JuiRXu37TY2MNg9)
- Mail: info@cloudtech.engineer
- Security reports for our open-source projects: security@cloudtech.engineering
