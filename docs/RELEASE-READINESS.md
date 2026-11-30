# ABA Framework — public distribution and release readiness

**Reviewed 2026-11-30.** The source is public. This document tracks release/distribution readiness separately from the generated [capability catalog](IMPLEMENTATION-STATUS.md). It is not a license grant, a production approval, or a claim of external adoption.

## Evidence baseline

- Reviewed main commit [f63b063](https://github.com/smael-aftersearch/ABAFramework/commit/f63b063f1b0a576d0e073ce805432f5890aec0cb), dated 2026-11-13.
- [Workflow 43515117109](https://github.com/smael-aftersearch/ABAFramework/actions/runs/43515117109): all 11 jobs passed. The template pack/install job generated a fresh API from the package and passed 225 xUnit tests. The source-template job also passed 225 API xUnit tests, plus its separate audit and boundary probes.
- The preview template is `ABAFramework.GenericApi.Template` version `0.3.0-preview.2`. The non-expired CI artifact `aba-dotnet-template-nupkg` exists in the run. Public NuGet publication has not been verified. Do not report downloads or adopters without evidence.
- Current capability catalog: 36 implemented, 11 partial and 8 not started (55 total). Business-specific migrations, ownership, contracts and deployment authorization remain outside generic technical evidence.

## Distribution checklist

| ID | State | Acceptance criteria |
| --- | --- | --- |
| OSS-01 | Awaiting rights-holder decision | Select an explicit OSS license for project-owned code and confirm rights to grant it. Proposed option: MIT, consistent with permissive use. Identify applicable third-party terms and decide separately whether the book/reference PDF and other non-code material may be distributed under the same terms. Do not assume the reference is relicensable. |
| OSS-02 | Prepared | Add public README quick start, security reporting, contribution guidance and accurate release status. |
| OSS-03 | Awaiting repository settings | Set About description/topics; verify the repository metadata and private vulnerability reporting settings. |
| OSS-04 | Awaiting license and release approval | Add approved LICENSE and package license metadata (and any necessary notices); test the exact changed package and verify provenance. |
| OSS-05 | Awaiting release approval | Verify the registry package ID and ownership, approved release version, release tag, and package provenance. Create a GitHub prerelease with the tested artifact and accurate notes; never present a preview as stable. |
| OSS-06 | Awaiting registry approval | Publish the exact approved, tested package to NuGet only using authorized credentials; verify package/version, download, clean installation and generated API build/tests from the public registry. |
| OSS-07 | Ongoing | Maintain real adoption evidence, respond to issues, update docs and review open catalog gates. Do not generate artificial usage metrics. |

## Local verification and release operator steps

```bash
bash scripts/pack-template.sh
```

This command builds and verifies a local template package; it is not a registry publish command. Only after license rights, version selection, exact-head verification and artifact provenance are approved should an operator publish the correct package and verify a fresh registry install.

Use the [draft preview release notes](releases/0.3.0-preview.2.md) and the [implementation matrix](IMPLEMENTATION-STATUS.md). Never reuse older CI results as verification of a new license, version or artifact.

## Proposed repository metadata

Description: Adaptive Business Architecture for .NET 10: domain-neutral API templates, modular-monolith boundaries, executable governance, real-service tests, and AI-guided engineering.

Topics: `dotnet`, `dotnet-10`, `csharp`, `aspnetcore`, `modular-monolith`, `domain-driven-design`, `architecture`, `developer-tools`, `dotnet-template`, `software-architecture`, `ai-assisted-development`, `security`.

Use an open-source topic or license badge only after explicit license approval. Enable private vulnerability reporting if available.
