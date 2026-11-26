[![CI](https://github.com/balakrishnagatla/llm-cost-guard-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/balakrishnagatla/llm-cost-guard-platform/actions/workflows/ci.yml)
[![Helm chart](https://github.com/balakrishnagatla/llm-cost-guard-platform/actions/workflows/chart.yml/badge.svg)](https://github.com/balakrishnagatla/llm-cost-guard-platform/actions/workflows/chart.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/balakrishnagatla/llm-cost-guard-platform/blob/main/LICENSE)

**Production packaging of [LLM Cost Guard](https://github.com/balakrishnagatla/llm-cost-guard): a Helm chart for Kubernetes, a hardened container image, and reference setups for AWS EKS.**

LLM Cost Guard is a gateway that sits between your apps and LLM providers. It tracks what every call costs by team and feature, and cuts spend with caching, model routing, reasoning control and budgets, with failover and full tracing. The [original repository](https://github.com/balakrishnagatla/llm-cost-guard) is the reference implementation and local Docker Compose prototype. This repository takes it to Kubernetes.

## Pages

- [Kubernetes guide](Kubernetes-Guide): what the chart creates, settings, probes, observability, the laptop test, scaling, upgrades
- [Real-traffic test](Real-Traffic-Test): results on Apple Silicon with real Groq traffic, screenshots, and what the real runs found
- [AWS EKS](AWS-EKS): production setup
- [Roadmap](Roadmap)

## Test it on your laptop with real traffic

One command creates a kind cluster, installs the published chart from GHCR with Prometheus, Grafana and Jaeger, sends real requests to Groq through the gateway and checks the results:

```bash
git clone https://github.com/balakrishnagatla/llm-cost-guard-platform.git
cd llm-cost-guard-platform
ENV_FILE=~/path/to/.env ./scripts/k8s-local-test.sh   # .env with OPENAI_API_KEY=<your Groq key>
./scripts/k8s-local-test.sh ui     # open the gateway dashboard, Grafana, Prometheus and Jaeger
./scripts/k8s-local-test.sh down   # delete the cluster
```

**Latest run (v0.6.6, MacBook Air with Apple Silicon): all 23 checks passed.** 26 real calls cost $0.0011 and the cache and routing saved $0.0021. The runs also found six issues CI couldn't, all now fixed. Details: [Real-traffic test](Real-Traffic-Test).

| Gateway dashboard | Grafana (shipped with the chart) |
|---|---|
| ![Gateway dashboard](https://raw.githubusercontent.com/balakrishnagatla/llm-cost-guard-platform/main/docs/screenshots/gateway-dashboard.jpg) | ![Grafana dashboard](https://raw.githubusercontent.com/balakrishnagatla/llm-cost-guard-platform/main/docs/screenshots/grafana-dashboard.jpg) |

![Jaeger trace of one real call](https://raw.githubusercontent.com/balakrishnagatla/llm-cost-guard-platform/main/docs/screenshots/jaeger-trace-detail.jpg)

## Install from the registry

Each release publishes a multi-arch image (amd64 and arm64) and the chart to GitHub Container Registry:

```bash
helm install lcg oci://ghcr.io/balakrishnagatla/charts/llm-cost-guard --version 0.6.6 \
  --set secrets.existingSecret=llm-cost-guard-secrets
```

## Security defaults

- Runs as non-root (UID 10001) with a read-only root filesystem, all capabilities dropped and the `RuntimeDefault` seccomp profile
- No service account token mounted; secrets come from an existing Secret (synced from a secret manager), never from values files in Git
- Optional NetworkPolicy limits who can reach the gateway and what it can reach
- The chart refuses unsafe combinations, and a JSON schema validates every setting
- API keys never appear in the response cache: entries are tagged with a salted PBKDF2 fingerprint of the caller's credential
- CodeQL, Dependabot and secret scanning with push protection; `main` and release tags are protected by rulesets
- Images include the latest OS security patches; every pull request and release is scanned by Trivy, and releases ship an SBOM and build provenance

## How it's tested

- **Every pull request:** lint, type checks, 65 tests (96% coverage), dependency audit, static security scan, `helm lint`, kubeconform, and an end-to-end install on a kind cluster with an in-cluster mock provider (routing, caching, streaming, tracing, metrics with a token, budgets, persistence)
- **On demand:** `scripts/k8s-local-test.sh` runs the same kind of checks against Groq, plus Prometheus, Grafana and Jaeger

## License

[MIT](https://github.com/balakrishnagatla/llm-cost-guard-platform/blob/main/LICENSE)
