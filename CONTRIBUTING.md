# Contributing to regrepl

Read [AGENTS.md](AGENTS.md), [BUILD.md](BUILD.md) and [ARCHITECTURE.md](ARCHITECTURE.md). This is a legacy application with serious modern-Windows limitations. Prefer narrowly scoped maintenance; broad Unicode, registry-view, transactional or UI redesign requires maintainer agreement.

Describe the affected data type, encoding, matching rule, buffer boundaries, target OS and registry view. Explain intentional behavior changes and preserve existing historical context. Cite relevant registry API requirements and distinguish observed behavior from assumptions.

Supply disposable fixture data with independent expected byte results. Exercise nested enumeration, binary/multi-string data, replacement growth, permission errors, cancellation and partial writes as relevant. Never run recursive replacement on a real registry root or production remote computer. Report exact commands, revisions, toolchain, build/runtime results and unverified configurations.

Preserve existing MIT attribution and resources, local code style and warning settings. Coordinate shared helper fixes in the corresponding repository. Do not add broad dependencies or unrelated modernization; maintainers authorize merges and releases.
