# Contributing to kube-triage

Thanks for helping! kube-triage is a Go CLI that diagnoses Kubernetes
workloads with deterministic heuristic rules first and an optional LLM
fallback.

## Develop

```bash
git clone https://github.com/Jani-shiv/kube-triage.git
cd kube-triage
go mod download
go build -o kube-triage ./cmd
./kube-triage --help
```

## Before opening a PR

```bash
gofmt -l .
go vet ./...
go test ./...
```

## Adding a heuristic rule

Rules live in `configs/heuristic-rules.yaml` (schema v1, ids `KT-001`…).
Each rule needs: id, name, category, severity, a trigger
(container state / event / resource / node condition), a diagnosis
template, remediation steps and prevention notes. Prefer a deterministic
rule over relying on the LLM fallback.

## Good first contributions

- Unit tests for `internal/analyzer/rules` (matcher + loader) — the repo
  has no Go tests yet
- A CI workflow running build/vet/test
- Filling real SHA256s in `Formula/kube-triage.rb` after a release
