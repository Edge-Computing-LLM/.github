# Contributing to Edge-Computing-LLM

Thank you for helping make private edge inference reproducible, observable, and
safe. Start by choosing the repository that owns the change.

| Change | Owning repository |
|---|---|
| Unified install, status, validation, logs, or orchestration | [`edge-cli`](https://github.com/Edge-Computing-LLM/edge-cli) |
| Ubuntu, k3s, NVIDIA runtime, GPU Operator, device plugin, or DCGM substrate | [`k3s-nvidia-edge`](https://github.com/Edge-Computing-LLM/k3s-nvidia-edge) |
| Ollama, GGUF, WebUI, OpenTelemetry, Prometheus, Grafana, Helm profiles, or benchmarks | [`llm-observability-stack`](https://github.com/Edge-Computing-LLM/llm-observability-stack) |
| Read-only Qwen runtime contract or evidence schema | [`qwen-gguf-observability`](https://github.com/Edge-Computing-LLM/qwen-gguf-observability) |
| Cross-repository validation and sanitized test reports | [`edge-llm-tests`](https://github.com/Edge-Computing-LLM/edge-llm-tests) |
| Organization profile or shared community metadata | [`.github`](https://github.com/Edge-Computing-LLM/.github) |

## Before opening a change

1. Read the target repository's README, `AGENTS.md`, contributing guide, and
   architecture or language-boundary documentation.
2. Search existing issues and pull requests for overlapping work.
3. Keep the change focused and preserve repository ownership boundaries.
4. Use an imperative commit subject and explain why the change is necessary.
5. Run every repository-specific test listed in its contributing instructions.

For Go changes, the normal minimum is formatting, unit tests, race tests, vet,
and a build. Helm changes require linting and rendering each affected values
profile. Runtime validation must distinguish read-only diagnostics from commands
that modify a host or cluster.

## Pull-request evidence

Describe what changed, why, how it was validated, and any security or operational
impact. Include concise sanitized output for failures or live checks. Never
attach credentials, Kubernetes Secret data, kubeconfig, private IP addresses,
pod logs containing user data, private prompts, model responses, or model
weights.

By participating, you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). Report
security concerns using [SECURITY.md](SECURITY.md), not a public issue.
