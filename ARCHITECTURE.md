# regrepl architecture

regrepl is a historical native Windows GUI for recursive literal text replacement inside registry value data. It is not a general modern registry migration system.

| Component | Responsibility |
| --- | --- |
| regrepl.cpp | Dialog handling, target selection, registry enumeration, matching/replacement, progress and errors |
| regrepl.rc, regrepl.rc.h and icon | GUI resources and identifiers |
| Makefile | Historical NMAKE build |
| regrepl.txt | Original documentation and history |

The UI accepts a root/subkey and optional remote computer name, search and replacement text. Registry APIs traverse the selected subtree and enumerate values. The code searches string and binary value data, using narrow-character matching and a wide-character fallback for binary data as documented in README. It writes replacements using RegSetValueEx, retaining value types. It does not rename keys/value names or process numeric types as text.

The application's text and registry handling is based on legacy ANSI APIs and fixed-size buffers (260-byte text fields and approximately 64 KiB data buffers). There is no explicit 32-bit/64-bit view selection. These limits matter on contemporary Windows; do not represent successful conversion of a small test value as general Unicode or large-value correctness.

Writes occur during traversal, without preview or transaction. The count represents successfully rewritten values, not total occurrences. Cancel stops further work and cannot undo completed modifications; permission failures may leave a partially changed subtree. Binary data may contain matching sequences that are not text, so preserving type alone does not guarantee semantic validity.

Local and remote access use existing caller permissions; remote connection uses RegConnectRegistry. Keep the target and scope visible and avoid implied elevation or automatic credential handling. Shared WinStructured helpers support native operations; application-specific replacement and GUI behavior reside here.
