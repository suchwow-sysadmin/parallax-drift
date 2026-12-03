# Contributions and an optional future source release

[Project overview](../README.md)

Parallax Drift development is dormant. This public repository documents the MVP and possible future work; it does not yet contain the application source. Discussions, documentation corrections and expressions of serious interest may help determine whether work resumes. Maintainer response times and implementation capacity are not guaranteed.

The [live MVP](https://parallaxdrift.net) is password-gated. Serious inquiries can contact the repository maintainer for access. Do not post access passwords, personal data or private operational details in public issues.

The maintainer publishes pseudonymously. Keep contributions and inquiries project-focused; do not add personal biographies, identity cross-references, private correspondence, or identifying account and infrastructure details. Any future publication must also check commit-author metadata and embedded asset metadata, not just visible page text.

## Why source is not published here

The private development repository combines application code with internal planning, operations and historical material. Repository separation has been planned but not completed. Publishing that repository wholesale would not be the intended release process.

An optional future release would be a fresh, manually curated export with a maintainer-approved file manifest. It would not be a fork, mirror, filtered copy of private history, or automatically synchronized public replica. Starting fresh does not itself sanitize copied contents or author metadata.

## Conditions for a usable release

- Approve the exact exported files and exclude private operations, credentials, personal data and internal planning.
- Review the resulting contents and metadata for disclosure risks.
- Include the real verification implementation and its required dependencies if claiming to release a runnable verification product; a shell with missing imports is not sufficient.
- Preserve required attribution and check dependency licensing. The planned application-source license is AGPL-3.0-or-later, subject to the actual approved release and license text; this document does not relicense existing repository contents.
- Document configuration, external service requirements and costs. Users would bring their own services and credentials.
- Demonstrate a fresh clone/install/configuration flow and actual upload → persisted votes → playback before calling the export runnable.
- Provide a working contribution route and explain unsupported or optional integrations.

This is not a commitment to a new local orchestration platform, substitute inference stack, commercial API, self-hosted Git service or deployment redesign. Those would require separate scope decisions.

## Useful contributions now

Flag documentation claims that confuse intended policy with implemented behavior; suggest specific experiments for the economics proposal; or describe concrete interest in maintaining a future source release. Do not assume a contribution will be accepted or that a maintainer is available to support a production deployment.

Moderation Engine is the existing wallet-help AI agent. Further support-bot integration is deferred; appeals handling remains unwritten.

## Existing public work and possible small code examples

The [public Claude Code factchecker](https://github.com/suchwow-sysadmin/claude-code-factchecker) is an earlier published workflow related to this project's approach to claims and source checking. It consists of Markdown/XML instructions, not the MVP's executable TypeScript verification backend. It is a useful starting point for understanding the method without releasing the private application.

A future, separately approved code sample could expose an extracted-claim validation schema or a small search-result domain-normalization helper, with its dependencies, limitations and tests. Those would demonstrate concrete implementation details, not reproduce the verification product. The complete fact-checking package includes model prompts, search-provider integration and evidence orchestration, so it is not a neutral standalone utility export.

For now, the recorded demonstration, pipeline YAML and existing public factchecker are the smallest useful showcase. No private modules are included. Any future extract needs its own licensing and attribution check; the public precursor's MIT license does not relicense the private application's code.
