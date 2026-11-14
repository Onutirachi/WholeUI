# Windhawk SDK files

Copies of the files Windhawk gives every mod at compile time, so CI can compile WholeUI
without installing Windhawk. Local builds use the files of the installed Windhawk instead
(`$WINDHAWK_ROOT`, see `tools/build.py`).

| File | Source in a Windhawk install | SHA-256 |
|---|---|---|
| `include/windhawk_api.h` | `Compiler\include\` | `220c51a303408826114f512d9c889b2e655676aaff67315809f54fc32c35cbd0` |
| `include/windhawk_api_internal.h` | `Compiler\include\` | `3bf72ba5e844a1edf297cf14b7e949fbcb8ee5f00c5737f93dd22dda8c905b27` |
| `include/windhawk_utils.h` | `Compiler\include\` | `c673b27ab3703859e47e91e039200ffcc5a11c0281bdce5b8bbe2bf35bcf8fec` |
| `64/windhawk.lib` | `Engine\1.7.3\64\` | `18ee735994961a1c8c33b51459f614d87a256a2cf630a34577502c5c8699c4d3` |

- **Windhawk version**: 1.7.3, the stable release WholeUI targets (developer tools installed
  from the Windhawk UI). It has no `windhawk_tool_mod.h`; that header is new in 2.0.
- **Copyright**: Ramen Software. **License**: GPL-3.0, the license of Windhawk
  (<https://github.com/ramensoftware/windhawk>). The headers are part of the Windhawk
  distribution (added by its installer with the developer tools) and are not in the
  repository's source tree; `windhawk.lib` is the import library of the engine, whose export
  list is `src/windhawk/engine/_exports.def` in that repository.
- The files are unchanged; `.gitattributes` keeps the headers' CRLF line endings so the
  hashes above stay valid.

## Updating

When WholeUI moves to a new stable Windhawk release, copy these files again from that
install, update the version and hashes here and `windhawk.version` in `tools/toolchain.json`,
and compare the compile flags with that release (research R1).
