# Building and verifying regrepl

## Legacy build

The root Makefile uses Microsoft NMAKE, Visual C++ (cl/link) and the resource compiler (rc). There is no Visual Studio solution or automated test suite. Use a Windows compiler/runtime compatible with the legacy options.

Arrange [include](https://github.com/LTRData/include) at ../include and on the compiler include path, including winstrct.h, winstrct.hpp and wstring.h. Supply matching winstrct.lib/winstrcp.lib and the listed ../lib/minwcrt.lib prerequisite; the source conditionally requests minwcrt for the x86 DLL-runtime configuration. Related source is in [libsrc](https://github.com/LTRData/libsrc). [props](https://github.com/LTRData/props) documents historical MSVC settings, but this recipe does not import those sheets automatically. These repositories do not supply all historical binaries and tools.

CPU is taken from _BUILDARCH when unspecified, then defaults to i386. Choose the matching compiler separately and create the output directory first. Example from an appropriate x86 compiler command prompt:

```bat
mkdir i386
nmake CPU=i386
```

Output: i386/regrepl.exe. The resource compiler can rebuild regrepl.res from regrepl.rc, the resource header and icon. Rebuild relevant artifacts from source rather than relying on a checked-in RES file. Do not use the install target, which refers to a maintainer-specific utilities path.

## Safe verification

regrepl is legacy software; building or launching it does not demonstrate suitability for modern Windows registry data. Test only with disposable data, preferably in an isolated Windows VM with a snapshot. For a basic GUI smoke test, create a unique disposable HKCU subtree, populate a string containing a known old value, choose that exact subtree and verify the resulting data. Never choose an entire real root or production system.

For replacement logic changes, prepare controlled REG_SZ, REG_EXPAND_SZ, REG_MULTI_SZ and REG_BINARY fixtures with expected byte results; include multiple matches, no matches, empty replacement, boundary lengths, growth, embedded NULs and encoding cases. Check type preservation, oversized/unsupported input handling, recursive selection, error counts, cancellation and partial completion. Avoid actual remote systems. A suitable API-level harness can supplement GUI verification.

Record commands, revisions, toolchain, Windows version, architecture, registry view, fixture outcomes and untested cases. Do not claim Unicode support, full registry coverage, rollback or current Windows support from compile success.
