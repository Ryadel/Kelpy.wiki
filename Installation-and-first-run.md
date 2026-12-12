# Installation and first run

Kelpy is one executable: `kelpy` on Linux and macOS, `kelpy.exe` on Windows. There is no installer and no service:
the install command only downloads the executable, which installs itself on its first run.

## Install command

On Linux and macOS:

```sh
curl -fsSL https://kelpy.io/install.sh | sh
```

On Windows, in the Command Prompt or PowerShell:

```bat
powershell -c "irm https://kelpy.io/install.ps1 | iex"
```

The script downloads the executable for your platform from the latest
[GitHub release](https://github.com/Ryadel/Kelpy/releases) into a temporary folder, checks it against the release's
`SHA256SUMS`, starts it, and deletes the folder when Kelpy stops. The [first run](#first-run) does the rest. Without
a terminal, for example in cloud-init or CI, Kelpy is started with `--yes`.

- **A given release**: set `KELPY_VERSION`, as in `curl -fsSL https://kelpy.io/install.sh | KELPY_VERSION=v0.1.0 sh`,
  or set it before the Windows command: `set KELPY_VERSION=v0.1.0` in the Command Prompt,
  `$env:KELPY_VERSION = 'v0.1.0'` in PowerShell.
- **Options for Kelpy** (Linux, macOS): after `sh -s --`, as in
  `curl -fsSL https://kelpy.io/install.sh | sh -s -- --home /srv/kelpy`.
- **Windows Server 2016**: Windows PowerShell 5.1 may not offer TLS 1.2, which GitHub requires, and the command
  fails with "Could not create SSL/TLS secure channel". Run instead:

  ```bat
  powershell -c "[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; irm https://kelpy.io/install.ps1 | iex"
  ```

## Download by hand

Each release holds one executable per platform, the two install scripts `install.sh` and `install.ps1`, which the
install command fetches, `VERSION` with the release's version, and `SHA256SUMS` with its signature
`SHA256SUMS.sig`:

| Platform | File |
|---|---|
| Linux x86-64 | `kelpy-linux-x86_64` |
| Linux ARM64 | `kelpy-linux-aarch64` |
| macOS, Apple silicon | `kelpy-macos-aarch64` |
| macOS, Intel | `kelpy-macos-x86_64` |
| Windows x86-64 (also on ARM64) | `kelpy-windows-x86_64.exe` |

The Linux executables are static and run on any distribution. On Linux:

```sh
curl -fsSLo kelpy https://github.com/Ryadel/Kelpy/releases/latest/download/kelpy-linux-x86_64
chmod +x kelpy
./kelpy
```

On macOS, download with `curl` as above: a file downloaded with a browser is blocked by Gatekeeper, because the
macOS executables are not signed by Apple. On Windows, download `kelpy-windows-x86_64.exe` from the release and
run it. To check a download, compare the output of `sha256sum kelpy` (Linux), `shasum -a 256 kelpy` (macOS) or
`Get-FileHash kelpy-windows-x86_64.exe` (PowerShell) with its line in `SHA256SUMS`.

To check that `SHA256SUMS` comes from Kelpy's releases, verify its signature with OpenSSL 3 and
[`release-key.pem`](https://github.com/Ryadel/Kelpy/blob/main/scripts/release-key.pem):

```sh
openssl pkeyutl -verify -pubin -inkey release-key.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
```

## First run

Run the executable. The first run asks where Kelpy should live:

```text
Where should Kelpy live? It keeps your settings, sign-ins, conversations and workspace there; only you can open them.
  1) /root/Kelpy   (recommended)
  2) This folder: /root/downloads
  3) Another folder...
```

Kelpy then creates that folder, the **Kelpy home**, copies itself into it and asks whether to add the folder to your
PATH. No administrator rights are needed:

- On Windows the folder is added to your user PATH; new terminals find `kelpy`.
- On Linux and macOS Kelpy links `~/.local/bin/kelpy`; if `~/.local/bin` is not on your PATH, Kelpy says so.
- On removable media the PATH is left unchanged, because drive letters change between sessions.

Kelpy records the home in your user profile, so later runs find it from any folder. It also offers to delete the
file you started it from, except when the install command started it. Without a terminal to ask in, or with `--yes`, every default is taken.

A folder that already holds files of another program with Kelpy's folder names is refused. A folder with other
files is accepted after a confirmation; Kelpy adds its own folders next to them.

Then it asks which memory of the server to use:

```text
Kelpy's memory of this server, its notes and what it changed:
  1) Private: only for you, in C:\Users\jsmith\Kelpy\memory
  2) Shared: with the other administrators of this computer, in C:\ProgramData\Kelpy
Shared is available to administrators only, for security reasons.
You can change it any time in the Memory menu, under the message box of the Web UI.
Choice [2]:
```

Run as administrator, Kelpy proposes *Shared*. Run without those rights, *Shared* is greyed, marked *not available*,
and Kelpy uses the private memory; it can be switched later from the Memory menu, which restarts Kelpy as
administrator. Without a terminal, or with `--yes`, the memory is private. See [Shared memory](#shared-memory).

## The Kelpy home

```text
Kelpy/
  kelpy[.exe]     the executable
  config.toml     configuration, including the AI provider and model (never API keys)
  data/           database and runtime state, readable only by you
  memory/         what Kelpy knows about this server, as Markdown files
  workspace/      default folder for the agent's work
  logs/
```

## Shared memory

Several administrators of the same server can share Kelpy's memory of it, each with a Kelpy of their own: their own
home, AI provider, sign-ins and conversations, and their own Kelpy running at the same time as the others'. What
they share is what Kelpy knows about the server: the memory's pages, and the records `server.md` is written from
(what Kelpy changed and expects to find, and what was changed outside it). Each change, and each note on the
memory's pages (`- 2026-11-12, by alice: …`), says whose Kelpy made it, so that Kelpy can tell each administrator
who did what.

```text
Kelpy/                %ProgramData%\Kelpy on Windows, /var/lib/kelpy on Linux and macOS
  kelpy-server.txt
  memory/             the pages, MEMORY.md and server.md
  server.db           the records
```

Only administrators can open this folder: on Windows it belongs to Administrators, and only SYSTEM and
Administrators can open it; elsewhere it belongs to root, mode 0700. Kelpy checks this every time it opens the
folder, and refuses one that another account could have made or changed. So the shared memory is used only while
Kelpy runs as administrator.

The **Memory** menu, under the message box next to System access and Approval mode, shows which memory Kelpy uses
and changes it: *Private*, only for you, or *Shared*. It applies to every conversation. Changing it restarts Kelpy
in a few seconds, at the same address, with your conversations and sign-ins, and the page reloads by itself; answers
being written are stopped. The notes stay in the memory they were written in: they are not copied to the other one.
Choosing *Shared* while Kelpy is not administrator restarts it as administrator, once Windows asks you to confirm;
on Linux and macOS, start Kelpy with `sudo kelpy`.

With the shared memory chosen, Kelpy started without administrator rights says so. On Windows, in a terminal, it
offers to start again as administrator in a new window; otherwise, or if you decline, it uses your private memory
meanwhile, and the Memory menu says why. *Use Private from now on*, in the menu, keeps the private memory for the
next starts too, without a restart.

The choice is recorded in the home's `config.toml`:

```toml
[memory]
use = "shared"                 # or "private"
shared = 'C:\ProgramData\Kelpy'
```

The shared folder must be outside every administrator's home, and no home may be inside it: Kelpy refuses one that
overlaps its home. `kelpy cleanup` removes your home only; the shared memory stays for the other administrators.

To share a team API key too, set the provider's environment variable for every user (a system environment variable
on Windows): each administrator's Kelpy reads it. A ChatGPT sign-in always stays personal.

To use a home without installing anything, for example a test home, run `kelpy --home <PATH>` or set
`KELPY_HOME`. To remove Kelpy, run `kelpy cleanup`: see [Command line](Command-line).

## Opening the Web UI

Every start shows the Web UI's address with a one-click sign-in link, the access code, the AI provider with
whether answers can start, and the account Kelpy runs as. In an interactive terminal they are at the top of the
[terminal UI](Terminal-UI); without one, such as from cron, Kelpy prints them:

```text
Kelpy v0.7.2

Agent runtime started.
Web UI:   http://127.0.0.1:54321/#code=K7QM-4ZP2
Code:     K7QM-4ZP2  (to sign in from another browser)
Home:     /root/Kelpy
Provider: Ollama (qwen3.5:9b) - ready (no API key needed)
Account:  root

Press Ctrl+C to stop.
```

With a vault (see [Files and secrets](Files-and-secrets#the-vault)), a `Vault:` line says whether it is locked or
was unlocked with the SSH key of the session. Without administrator rights the account line says so, as in `jsmith (not root)` or `you (not elevated)`, followed
by what fails and how to start Kelpy with them. A provider that cannot answer yet shows what is missing, as in
`not signed in: Ctrl+P in the terminal UI, the Web UI or kelpy provider`.

At the end of the first run on a desktop, Kelpy opens the link in your browser; later, run `kelpy open`. The code
is new at every start, so a link from an earlier start no longer signs in. Kelpy listens on `127.0.0.1` only, and reuses the port of its last start when it is free.

On first use the Web UI and the terminal UI ask how Kelpy connects to AI: see [Connecting to AI](Connecting-to-AI).

## Through SSH

When Kelpy runs in an SSH session, it also prints the command to run on your own computer, for example:

```text
ssh -N -L 54321:127.0.0.1:54321 root@203.0.113.10
```

Run it in a terminal on your computer and keep it open; the Web UI link then works in your browser unchanged.
Nothing new is exposed on the server.

## Updates

At start Kelpy checks for a new release and asks whether to install it; `kelpy update` does it on request. Updates
are installed only with a valid signature. See [Command line](Command-line#kelpy-update).

## Stopping

Kelpy lives in the terminal that started it. Use Ctrl+Q in the terminal UI, Ctrl+C in the plain console, `kelpy stop`
from another terminal, or *Stop Kelpy* in the Web UI. It also stops when its terminal session ends. Answers being
written are stopped and saved as interrupted. Open connections get at most 10 seconds to close.

To keep Kelpy available for a while without watching it, give it a limit:

```sh
kelpy --shutdown-idle 30m
```
