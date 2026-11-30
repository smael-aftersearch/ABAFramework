# Contributing to ABA Framework

ABA Framework's primary deliverable is the domain-neutral .NET 10 API template at `templates/aba-api`. The Academy sample is optional and must not be used as a new product's business model.

## Before contributing

Read [AGENTS.md](AGENTS.md), [the AI knowledge index](docs/ai/INDEX.md), [the testing strategy](docs/testing/TEST-STRATEGY.md), and [the architecture guide](docs/architecture.md). Confirm the owning context for business data, rules, and contracts; the generic Host and Platform provide technical capabilities only. Never infer a business owner from a technical dependency.

Use the issue tracker for reproducible bugs, documentation gaps and scoped feature proposals. Use [SECURITY.md](SECURITY.md) for suspected vulnerabilities; do not post exploit details publicly. Do not include customer data, credentials, production dumps or private business material.

## Local development

Install the .NET 10 SDK, Python 3, and Docker only where the chosen tests require it. Start with a fresh checkout and a domain-neutral API; see [template instructions](templates/aba-api/README.md).

```bash
python3 scripts/task_protocol.py plan --task "Describe your change" --file "path/to/changed/file"
python3 scripts/test_task_protocol.py
python3 scripts/task_protocol.py verify --profile static
bash scripts/verify-all.sh
```

For template changes, also run the relevant template, HTTP, container or packaging verification described in AGENTS.md. External-service tests must use isolated disposable infrastructure. Record missing SDKs/services and NOT_RUN results; do not label unexecuted tests as passing.

## Pull requests

Use a focused branch and the repository's [PR template](.github/pull_request_template.md). Include positive, negative and invariant acceptance cases, relevant source/tests, ownership and contract impact, and exact verification results. Preserve the versioned Contracts boundary and keep affected documentation synchronized. Capability changes must update the canonical JSON catalog and regenerate its rendered matrices with `python3 scripts/status_matrix.py --write`; verify with `python3 scripts/status_matrix.py --check`.

Review must not waive a failing check simply to claim readiness. Do not publish packages, use real production services or change deployment controls without authorization.

## Contribution rights

Do not submit third-party or employer-owned material unless authorized. An explicit repository license and contribution terms are pending a rights-holder decision; public visibility alone does not grant a license. See [release readiness](docs/RELEASE-READINESS.md). Until that decision is recorded, do not assume that contributions or redistribution are authorized under MIT or any other license.
