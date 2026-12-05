# regrepl agent instructions

Read [README.md](README.md), [BUILD.md](BUILD.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [CONTRIBUTING.md). This is a legacy native registry-replacement GUI with significant limitations on modern Windows. Keep maintenance scoped; do not redesign it as a new registry migration tool without maintainer approval.

- Treat every recursive replacement as destructive. The program can edit string, multi-string and binary value data; matching is literal and case-sensitive. It has no preview, automatic backup, transaction or undo. Cancellation and errors may leave partial changes.
- Preserve registry type, byte lengths, matching rules, enumeration and existing counts/error semantics unless deliberately changed. Review embedded NULs, encoding, fixed-size buffers, replacement growth and malformed data. Do not infer Unicode or registry-view support from modern compiler behavior.
- Keep local/remote targets and access checks explicit. Remote access uses existing caller rights; do not broaden privilege or automatically target entire real registry trees.
- Verify against synthetic values in a disposable registry subtree or isolated Windows VM, including binary data, access-denied paths and cancellation. Never run regression tests on production registry data.
- Preserve historical context, resource IDs, MIT notices, shared dependencies and warning policy. Coordinate WinStructured changes in include/libsrc instead of duplicating helpers. Report actual build/runtime results and unverified targets.
- Do not change release/signing/publishing settings or merge PRs without authorization.
