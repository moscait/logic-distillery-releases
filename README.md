<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logic-distillery-dark.svg">
    <img src="assets/logic-distillery.svg" alt="LogicDistillery logo: a copper pot still whose tubing coils down into a single drop" width="128" height="128">
  </picture>
</p>

# LogicDistillery releases

Prebuilt binaries and WebAssembly modules for **LogicDistillery**. It distills the business logic in source code into readable pseudocode, deterministically and without AI: rules, conditions, calls across files, SQL Server procedures, constraints and keys, and SQL sent from application code. It then answers questions about that logic:
- **Where is something handled?** (`find`)
- **What calls what?** (`calls`)
- **Where does an error message come from?** (`message`)

The same questions are available to AI agents through MCP.

It reads C#, Java, Python, TypeScript/TSX, JavaScript/JSX (including `.mjs` and `.cjs`) and SQL Server T-SQL.

This repository holds releases only. Download them from **[Releases](../../releases)**, then follow [Install](#install) for your operating system.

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
| macOS, Apple Silicon (M1 and later) | `aarch64-apple-darwin` |
| macOS, Intel | `x86_64-apple-darwin` |
| Linux x86_64 (glibc 2.28 or newer) | `x86_64-unknown-linux-gnu` |
| Linux arm64 (glibc 2.28 or newer) | `aarch64-unknown-linux-gnu` |
| Windows x86_64 | `x86_64-pc-windows-msvc` |

Not sure which Mac you have? Run `uname -m` in Terminal: `arm64` is Apple Silicon, `x86_64` is Intel. On Linux, `uname -m` prints `x86_64` or `aarch64`.

## Install

Each archive holds one folder, `logic-distillery-vX.Y.Z-<target>`, containing the two programs and the license files. The steps below put the programs in a folder on your `PATH`, so you can run `distill` from any terminal. Replace `vX.Y.Z` and the target with the ones you downloaded.

The binaries aren't code-signed yet. Each section says how to get past the operating system's warning about that. Verify the checksum first, so you know you're running the file that was published.

### macOS

1. Download the archive for your Mac and `SHA256SUMS`, then verify and extract them in Terminal:

   ```bash
   cd ~/Downloads
   shasum -a 256 -c SHA256SUMS --ignore-missing     # must print "OK" for the archive
   tar -xzf logic-distillery-vX.Y.Z-aarch64-apple-darwin.tar.gz
   ```

2. Install the programs into `~/.local/bin` and remove the download quarantine:

   ```bash
   mkdir -p ~/.local/bin
   cp logic-distillery-vX.Y.Z-aarch64-apple-darwin/{distill,logic-distillery} ~/.local/bin/
   xattr -d com.apple.quarantine ~/.local/bin/distill ~/.local/bin/logic-distillery
   ```

   Your browser marks downloaded files as quarantined, and macOS refuses to run unsigned quarantined programs: "cannot be opened because the developer cannot be verified" or "Apple could not verify…". `xattr -d` removes the mark. If you downloaded with `curl`, nothing is quarantined and `xattr` prints `No such xattr`, which is harmless.

   If you skipped `xattr` and macOS already blocked the program, open **System Settings → Privacy & Security**, scroll to the message about `distill`, choose **Open Anyway**, and run it again. On macOS 15 and later, Control-click → **Open** no longer gets past this.

3. If `~/.local/bin` isn't on your `PATH` yet (`distill --version` says `command not found`), add it:

   ```bash
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
   ```

### Linux

1. Download the archive for your machine and `SHA256SUMS`, then verify and extract them:

   ```bash
   sha256sum -c SHA256SUMS --ignore-missing         # must print "OK" for the archive
   tar -xzf logic-distillery-vX.Y.Z-x86_64-unknown-linux-gnu.tar.gz
   ```

2. Install the programs into `~/.local/bin`, which most distributions already put on your `PATH`:

   ```bash
   mkdir -p ~/.local/bin
   cp logic-distillery-vX.Y.Z-x86_64-unknown-linux-gnu/{distill,logic-distillery} ~/.local/bin/
   distill --version
   ```

   If the last command says `command not found`, add `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc` (or your shell's startup file) and open a new terminal.

Linux doesn't check signatures, so there is no warning to get past. The binaries need glibc 2.28 or newer: Debian 10, Ubuntu 18.10, RHEL 8 and later. They don't run on musl-based distributions such as Alpine Linux. Use a glibc-based container image instead, such as `debian:bookworm-slim`.

### Windows

1. Download the `.zip` and `SHA256SUMS`, then verify, unblock and extract them in PowerShell:

   ```powershell
   cd $HOME\Downloads
   Get-FileHash .\logic-distillery-vX.Y.Z-x86_64-pc-windows-msvc.zip   # compare with the line in SHA256SUMS
   Unblock-File .\logic-distillery-vX.Y.Z-x86_64-pc-windows-msvc.zip
   Expand-Archive .\logic-distillery-vX.Y.Z-x86_64-pc-windows-msvc.zip -DestinationPath .
   ```

   Windows marks downloaded files as coming from the internet, and SmartScreen warns before running unsigned programs that carry the mark. `Unblock-File` removes it from the zip *before* extracting, so the programs inside aren't marked either. If you skip it and SmartScreen says "Windows protected your PC", choose **More info**, then **Run anyway**.

2. Install the programs into a folder of your own and add it to your `PATH` (for your user only, no administrator rights needed):

   ```powershell
   $bin = "$env:LOCALAPPDATA\Programs\LogicDistillery"
   New-Item -ItemType Directory -Force $bin | Out-Null
   Copy-Item .\logic-distillery-vX.Y.Z-x86_64-pc-windows-msvc\*.exe $bin
   $path = [Environment]::GetEnvironmentVariable('Path', 'User')
   if ($path -notlike "*$bin*") { [Environment]::SetEnvironmentVariable('Path', "$path;$bin", 'User') }
   ```

   Open a **new** terminal, then run `distill --version`.

**Smart App Control (Windows 11).** If Smart App Control is **On**, Windows blocks unsigned programs outright: no warning, no **Run anyway**, and `Unblock-File` doesn't help. Check it in **Windows Security → App & browser control → Smart App Control**. If it's On, either use the Linux build under WSL, or turn Smart App Control off. Turning it off is a security trade-off for your whole machine, and it can't be turned back on without reinstalling Windows. Signed binaries are planned, and they'll remove the need for this.

Corporate machines may also block unsigned programs through AppLocker or Windows Defender Application Control. Ask your IT department to allow them.

## Quick start

```bash
distill scan ./my-repo                                   # writes my-repo/LOGIC.distilled.md
distill find tax ./my-repo                               # where a business term is handled
distill calls OrderService.PlaceOrder ./my-repo          # what a rule calls, resolved across files
distill message "Customer not found" ./my-repo           # where an error message comes from
distill mcp ./my-repo                                    # serve it all to an AI agent over MCP
```

`distill --help` and `distill <command> --help` list every option.

## Running the API server

`logic-distillery` serves the same distiller over HTTP, for other programs to call. Swagger UI documents every endpoint.

```bash
HOST=127.0.0.1 PORT=8000 logic-distillery
# Swagger UI:   http://localhost:8000/swagger-ui
# OpenAPI JSON: http://localhost:8000/api-docs/openapi.json
```

On Windows PowerShell: `$env:HOST="127.0.0.1"; logic-distillery`.

| Variable | Default | Meaning |
| --- | --- | --- |
| `HOST` | `0.0.0.0` | Address to listen on. The default accepts connections from other machines; use `127.0.0.1` to keep it local |
| `PORT` | `8000` | Port to listen on |
| `DATABASE_URL` | the user cache (below) | SQLite or PostgreSQL connection string, e.g. `postgres://user:pass@host/db` for a shared server |
| `LOGIC_DISTILLERY_CACHE_DIR` | the OS cache directory | Where the SQLite cache goes when `DATABASE_URL` isn't set |
| `RUST_LOG` | `info` | Log detail, e.g. `debug` |

The server has no authentication. Run it on your own machine, or behind something that controls who can reach it.

`distill serve` starts the same server with command-line options in place of the environment variables.

## The cache

`distill` and the server keep what they've distilled in one SQLite database per user, shared by every repository. Nothing is written into a repository except `LOGIC.distilled.md`. Everything in the cache can be rebuilt from the source.

| OS | Cache database |
| --- | --- |
| macOS | `~/Library/Caches/LogicDistillery/cache.db` |
| Linux | `$XDG_CACHE_HOME/logic-distillery/cache.db`, else `~/.cache/logic-distillery/cache.db` |
| Windows | `%LOCALAPPDATA%\LogicDistillery\cache\cache.db` |

- **Keep an effort separate:** `--cache-dir <dir>` or `LOGIC_DISTILLERY_CACHE_DIR=<dir>`.
- **Use another database:** `--database-url` or `DATABASE_URL`, PostgreSQL included.
- **Clean up:**
  - `distill clean ./my-repo` removes the `LOGIC.distilled.md` files under a folder.
  - `distill clean --cache` removes the cache.
  - Add `--dry-run` to either to see what would go.

## Uninstall

1. Remove the cache: `distill clean --cache`.
2. Delete the two programs: `distill` and `logic-distillery` (`.exe` on Windows) from the folder you installed them into.
3. On Windows, remove that folder from your user `PATH` too: **Settings → System → About → Advanced system settings → Environment Variables**.

## License

LogicDistillery is proprietary software, free to use under the terms in the `LICENSE` file included in each release. The open-source components it contains keep their own licenses, listed in `THIRD_PARTY_LICENSES.txt`.

## Issues

Report problems in this repository's [Issues](../../issues). Include the release version, your platform, and the command you ran.
