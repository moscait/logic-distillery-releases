# LogicDistillery releases

Prebuilt binaries and WebAssembly modules for **LogicDistillery**. It distills the business logic in source code into readable pseudocode, deterministically and without AI: rules, conditions, calls across files, SQL Server procedures, constraints and keys, and SQL sent from application code. It then answers questions about that logic:
- **Where is something handled?** (`find`)
- **What calls what?** (`calls`)
- **Where does an error message come from?** (`message`)

The same questions are available to AI agents through MCP.

It reads C#, Java, Python, TypeScript/TSX and SQL Server T-SQL.

This repository holds releases only. Download them from **[Releases](../../releases)**.

## What's in a release

| File | What it is |
| --- | --- |
| `logic-distillery-vX.Y.Z-<target>.tar.gz` / `.zip` | The standalone executables for one platform: `distill` (the command-line tool and MCP server) and `logic-distillery` (the HTTP API server). Also README, LICENSE and THIRD_PARTY_LICENSES.txt |
| `logic-distillery-<language>.wasm` | WebAssembly modules, one per language, for running the distiller inside another program such as a VS Code extension, with nothing to install. `tsql` is the largest (about 10 MB) |
| `manifest.json` | The modules' file names, sizes, SHA-256 and ABI version |
| `distiller.mjs` | JavaScript loader for the modules (Node or browser) |
| `LICENSE` | The terms of use |
| `THIRD_PARTY_LICENSES.txt` | The open-source components included, with their licenses |
| `SHA256SUMS` | Checksums of every file |

| Platform | Target |
| --- | --- |
| macOS, Apple Silicon | `aarch64-apple-darwin` |
| macOS, Intel | `x86_64-apple-darwin` |
| Linux x86_64 (glibc 2.28 or newer) | `x86_64-unknown-linux-gnu` |
| Linux arm64 (glibc 2.28 or newer) | `aarch64-unknown-linux-gnu` |
| Windows x86_64 | `x86_64-pc-windows-msvc` |

## Install

1. Download the archive for your platform and `SHA256SUMS` from the release.
2. Verify the download:

   ```bash
   shasum -a 256 -c SHA256SUMS --ignore-missing     # macOS
   sha256sum -c SHA256SUMS --ignore-missing         # Linux
   ```

   On Windows, compare the output of `Get-FileHash .\logic-distillery-*.zip` with the line in `SHA256SUMS`.
3. Extract it and put `distill` somewhere on your `PATH`.

The binaries aren't code-signed yet, so the operating system may refuse them the first time:
- **macOS** may say they "cannot be opened because the developer cannot be verified". After checking the checksum, remove the download quarantine:

  ```bash
  xattr -d com.apple.quarantine distill logic-distillery
  ```

- **Windows SmartScreen** may warn about an unrecognized app. Choose **More info**, then **Run anyway**.

## Quick start

```bash
distill scan ./my-repo                                   # writes my-repo/LOGIC.distilled.md
distill find tax ./my-repo                               # where a business term is handled
distill calls OrderService.PlaceOrder ./my-repo          # what a rule calls, resolved across files
distill message "Customer not found" ./my-repo           # where an error message comes from
distill mcp ./my-repo                                    # serve it all to an AI agent over MCP
```

`distill --help` and `distill <command> --help` list every option.

## License

LogicDistillery is proprietary software, free to use under the terms in the `LICENSE` file included in each release. The open-source components it contains keep their own licenses, listed in `THIRD_PARTY_LICENSES.txt`.

## Issues

Report problems in this repository's [Issues](../../issues). Include the release version, your platform, and the command you ran.
