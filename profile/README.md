<p align="center">
  <img src="https://raw.githubusercontent.com/Edge-Computing-LLM/.github/main/assets/edge-llm-hero.png" alt="Linux edge host connected to k3s, a GPU accelerator, a local language model, and observability dashboards" width="100%">
</p>

<h1 align="center">Edge Computing LLM</h1>

<p align="center">
  <strong>Private local inference. Kubernetes-native operations. Evidence-driven observability.</strong>
</p>

<p align="center">
  <a href="https://github.com/Edge-Computing-LLM/edge-cli"><img alt="Go" src="https://img.shields.io/badge/Go-first-00ADD8?style=flat-square&logo=go&logoColor=white"></a>
  <a href="https://github.com/Edge-Computing-LLM/k3s-nvidia-edge"><img alt="k3s" src="https://img.shields.io/badge/k3s-edge%20Kubernetes-FFC61C?style=flat-square&logo=k3s&logoColor=111827"></a>
  <a href="https://github.com/Edge-Computing-LLM/llm-observability-stack"><img alt="Helm" src="https://img.shields.io/badge/Helm-packaged-0F1689?style=flat-square&logo=helm&logoColor=white"></a>
  <a href="https://github.com/Edge-Computing-LLM/llm-observability-stack"><img alt="OpenTelemetry" src="https://img.shields.io/badge/OpenTelemetry-instrumented-425CC7?style=flat-square&logo=opentelemetry&logoColor=white"></a>
  <a href="https://github.com/Edge-Computing-LLM/edge-llm-tests"><img alt="Validation" src="https://img.shields.io/badge/validation-sanitized%20evidence-20C997?style=flat-square"></a>
</p>

<p align="center">
  <a href="#one-platform-clear-ownership">Architecture</a> ·
  <a href="#explore-by-goal">Projects</a> ·
  <a href="#reference-edge-path">Reference platform</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="https://github.com/Edge-Computing-LLM/.github/blob/main/CONTRIBUTING.md">Contribute</a> ·
  <a href="https://github.com/Edge-Computing-LLM/.github/blob/main/SECURITY.md">Security</a> ·
  <a href="https://github.com/Edge-Computing-LLM/.github/blob/main/SUPPORT.md">Support</a>
</p>

<p align="center">
  <a href="https://github.com/Edge-Computing-LLM/edge-cli/actions/workflows/validate.yaml"><img alt="edge-cli CI" src="https://github.com/Edge-Computing-LLM/edge-cli/actions/workflows/validate.yaml/badge.svg?branch=main"></a>
  <a href="https://github.com/Edge-Computing-LLM/k3s-nvidia-edge/actions/workflows/validate.yaml"><img alt="k3s-nvidia-edge CI" src="https://github.com/Edge-Computing-LLM/k3s-nvidia-edge/actions/workflows/validate.yaml/badge.svg?branch=main"></a>
  <a href="https://github.com/Edge-Computing-LLM/llm-observability-stack/actions/workflows/helm-validate.yaml"><img alt="llm-observability-stack CI" src="https://github.com/Edge-Computing-LLM/llm-observability-stack/actions/workflows/helm-validate.yaml/badge.svg?branch=main"></a>
  <a href="https://github.com/Edge-Computing-LLM/gguf-observability/actions/workflows/validate.yaml"><img alt="gguf-observability CI" src="https://github.com/Edge-Computing-LLM/gguf-observability/actions/workflows/validate.yaml/badge.svg?branch=main"></a>
  <a href="https://github.com/Edge-Computing-LLM/edge-llm-tests/actions/workflows/validate.yaml"><img alt="edge-llm-tests CI" src="https://github.com/Edge-Computing-LLM/edge-llm-tests/actions/workflows/validate.yaml/badge.svg?branch=main"></a>
</p>

We build an open, Go-first platform for running and observing private language
models on resource-constrained Linux edge systems. The current reference path
combines Ubuntu, single-node k3s, NVIDIA GPU acceleration, Ollama/GGUF models,
Open WebUI, OpenTelemetry, Prometheus, and Grafana—without treating a laptop or
small server like an unlimited cloud cluster.

## One platform, clear ownership

```mermaid
flowchart LR
  O[Operator] --> CLI[edge-cli<br/>control plane]
  CLI --> L1[k3s-nvidia-edge<br/>Layer 1]
  CLI --> L2[llm-observability-stack<br/>Layer 2]
  L1 --> K[(Ubuntu + k3s<br/>NVIDIA runtime)]
  L2 --> A[(Ollama + WebUI<br/>telemetry + dashboards)]
  K --> Q[gguf-observability<br/>multi-model runtime evidence]
  A --> Q
  CLI --> T[edge-llm-tests<br/>validation evidence]
  L1 --> T
  L2 --> T
  Q --> T
```

| Project | Responsibility | Start here |
|---|---|---|
| 🧭 [`edge-cli`](https://github.com/Edge-Computing-LLM/edge-cli) | Unified install, validation, status, logs, and safe uninstall workflows | Platform operators |
| ⚙️ [`k3s-nvidia-edge`](https://github.com/Edge-Computing-LLM/k3s-nvidia-edge) | Ubuntu, k3s, containerd NVIDIA runtime, GPU Operator, device plugin, and DCGM substrate | Infrastructure contributors |
| 📈 [`llm-observability-stack`](https://github.com/Edge-Computing-LLM/llm-observability-stack) | Ollama/GGUF, Open WebUI, OpenTelemetry, Prometheus, Grafana, alerts, benchmarks, and Helm profiles | LLMOps and observability contributors |
| 🔎 [`gguf-observability`](https://github.com/Edge-Computing-LLM/gguf-observability) | Dependency-free, read-only contracts and privacy-safe evidence for Qwen, Gemma, Llama, and future GGUF models | Runtime verification |
| 🧪 [`edge-llm-tests`](https://github.com/Edge-Computing-LLM/edge-llm-tests) | Cross-repository Go/Git/Helm tests plus sanitized Ubuntu, k3s, NVIDIA, and inference results | Quality and reproducibility |

## Explore by goal

| I want to… | Use | Why |
|---|---|---|
| Install or operate the complete platform | [`edge-cli`](https://github.com/Edge-Computing-LLM/edge-cli#readme) | One control plane orders infrastructure and observability workflows. |
| Prepare Ubuntu, k3s, and an NVIDIA GPU | [`k3s-nvidia-edge`](https://github.com/Edge-Computing-LLM/k3s-nvidia-edge#readme) | Layer 1 owns host and Kubernetes accelerator readiness. |
| Deploy local inference and telemetry | [`llm-observability-stack`](https://github.com/Edge-Computing-LLM/llm-observability-stack#readme) | Layer 2 owns Ollama, WebUI, OpenTelemetry, metrics, dashboards, and profiles. |
| Verify a deployed GGUF model contract | [`gguf-observability`](https://github.com/Edge-Computing-LLM/gguf-observability#readme) | Model-selectable, read-only checks capture privacy-safe runtime evidence. |
| Reproduce cross-project quality checks | [`edge-llm-tests`](https://github.com/Edge-Computing-LLM/edge-llm-tests#readme) | One Go harness records source, chart, cluster, GPU, and smoke-test results. |

## What makes this stack different

- **Edge-sized by design.** CPU fallback and low-memory NVIDIA profiles make
  constrained hardware a first-class target.
- **One owner per layer.** Infrastructure, workloads, runtime evidence, and
  presentation have explicit repository boundaries.
- **Observable end to end.** GPU, Kubernetes, request, model, and service-path
  signals meet in the same operational story.
- **Privacy is structural.** Local inference stays local; published test
  evidence excludes credentials, Secrets, kubeconfig content, prompts,
  responses, logs, and model weights.
- **Failures remain evidence.** Validation records unhealthy live state instead
  of silently changing a host or cluster to make a test green.

## Reference edge path

The project family is exercised on Ubuntu 24.04 with k3s and an NVIDIA GeForce
940M using low-memory Qwen 1.8B, Gemma 3 1B, and Llama 3.2 1B profiles. Models
run sequentially with partial CUDA layer offload, system-RAM fallback, and a
900 MiB observed VRAM ceiling. This is a constrained-edge reference, not a
claim of fleet-scale production capacity.

```text
Ubuntu host
└── k3s + containerd
    ├── NVIDIA runtime + GPU resource
    ├── Ollama + selectable Qwen, Gemma, or Llama GGUF model
    ├── Open WebUI
    └── OpenTelemetry → Prometheus → Grafana
```

Point-in-time claims belong in versioned evidence, not marketing copy. Browse
[`edge-llm-tests`](https://github.com/Edge-Computing-LLM/edge-llm-tests) for the
cross-project matrix and
[`gguf-observability`](https://github.com/Edge-Computing-LLM/gguf-observability)
for the model-runtime contract.

## Get started

Use the unified control plane for new deployments:

```bash
git clone https://github.com/Edge-Computing-LLM/edge-cli.git
cd edge-cli
go build -o edge ./cmd/edge
./edge doctor
./edge install all --accelerator auto --yes
./edge validate infra
./edge validate observability
```

Review the command output and repository documentation before allowing host or
cluster changes. For a source-only introduction, begin with the
[`edge-cli` README](https://github.com/Edge-Computing-LLM/edge-cli#readme) and
then follow the Layer 1 and Layer 2 links above.

## Engineering principles

1. Prefer dependency-light Go control and diagnostic tooling.
2. Keep deployment ownership in Helm and Kubernetes-native APIs.
3. Make accelerator selection explicit and CPU fallback honest.
4. Publish reproducible, sanitized evidence with clear timestamps and limits.
5. Never commit credentials, model weights, private prompts, or responses.

## Contribute and get help

Every repository has an explicit ownership boundary and repository-specific
validation commands. Start with the shared
[`CONTRIBUTING.md`](https://github.com/Edge-Computing-LLM/.github/blob/main/CONTRIBUTING.md),
use the structured issue and pull-request templates, and follow the
[`Code of Conduct`](https://github.com/Edge-Computing-LLM/.github/blob/main/CODE_OF_CONDUCT.md).
Operational questions belong in the repository that owns the affected layer;
security-sensitive reports must follow the private guidance in
[`SECURITY.md`](https://github.com/Edge-Computing-LLM/.github/blob/main/SECURITY.md).

<p align="center">
  <strong>Build small. Observe deeply. Keep the model close to the data.</strong>
</p>
