# Governance

Edge-Computing-LLM uses maintainer-led, repository-scoped governance.

## Decision model

Each repository owns the interfaces and safety boundary described in its README
and `AGENTS.md`. Maintainers evaluate changes for scope, correctness,
reproducibility, operational risk, privacy, and compatibility with adjacent
layers. Small reversible decisions may be accepted directly; cross-layer or
breaking decisions should be documented in an issue or pull request before
implementation.

The organization profile describes the portfolio but does not override the
source-of-truth configuration in an owning repository.

## Roles

- **Contributors** propose issues, documentation, code, tests, and reviews.
- **Maintainers** triage work, review changes, protect project boundaries, and
  manage releases and repository settings.
- **Organization owners** manage membership, security, and shared GitHub policy.

Roles are based on sustained, constructive contribution and the principle of
least privilege. No public membership or maintainer status is implied by a
single contribution.

## Changes and disputes

Technical decisions should be resolved with reproducible evidence and the
smallest safe change. If consensus is not immediate, maintainers record the
tradeoff and choose the option that best preserves safety and repository
ownership. Conduct and security concerns follow their dedicated private paths.
