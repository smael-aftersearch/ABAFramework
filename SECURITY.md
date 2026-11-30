# Security policy

## Scope and support status

The domain-neutral ABA .NET 10 template and the optional Academy sample are separate scopes. The template is a preview; there is no promised stable support line or production certification. The Academy example uses local substitutes and fake payments; do not expose it publicly or connect live payment providers.

See [security architecture and limitations](docs/security.md), [the template guide](templates/aba-api/README.md), and [the capability matrix](docs/IMPLEMENTATION-STATUS.md).

## Report a suspected vulnerability privately

Use GitHub's private vulnerability reporting if enabled on the [Security tab](https://github.com/smael-aftersearch/ABAFramework/security). If that option is unavailable, contact the maintainer through a mutually agreed private channel before sharing details. A public issue may request a private reporting channel but must not include a vulnerability description, proof of concept, credentials, tenant/customer data or production identifiers.

Include the affected component and version/commit, a safe reproduction using synthetic data and disposable infrastructure, expected versus observed behavior, and potential impact. Do not probe other people's deployments or use real customer data. Response timelines are not guaranteed.

## Security review priorities

- JWT/OIDC validation, tenant authorization boundaries and unsafe default configuration.
- SQL/EF isolation, cache key scoping, message replay/idempotency and recovery behavior.
- Container, NuGet, transitive dependency, source-history secret scanning and package provenance.
- Generated API templates and agent tooling, including unsafe trust assumptions or unintended disclosure.

Keep provider tests isolated, record affected ownership boundaries, and add positive/negative/invariant regression evidence. Never waive security gates or claim technical checks prove product or production authorization. See [release readiness](docs/RELEASE-READINESS.md) and the mandatory [engineering rules](AGENTS.md).
