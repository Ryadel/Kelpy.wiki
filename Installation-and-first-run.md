# Installation and first run

Kelpy is one executable: `kelpy` on Linux and macOS, `kelpy.exe` on Windows. There is no installer and no service.

## First run

Run the executable. The first run asks where Kelpy should live:

```text
Where should Kelpy live? It keeps its data, memory and workspace there.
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
file you started it from. Without a terminal to ask in, or with `--yes`, every default is taken.

A folder that already holds files of another program with Kelpy's folder names is refused. A folder with other
files is accepted after a confirmation; Kelpy adds its own folders next to them.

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

To use a home without installing anything, for example a test home, run `kelpy --home <PATH>` or set
`KELPY_HOME`. To remove Kelpy, run `kelpy cleanup`: see [Command line](Command-line).

## Opening the Web UI

Every start prints the Web UI's address with a one-click sign-in link, and the access code:

```text
Kelpy v0.1.0

Agent runtime started.
Web UI: http://127.0.0.1:54321/#code=K7QM-4ZP2
Code:   K7QM-4ZP2  (to sign in from another browser)
Home:   /root/Kelpy

Press Ctrl+C to stop.
```

At the end of the first run on a desktop, Kelpy opens the link in your browser; later, run `kelpy open`. The code
is new at every start, so a link from an earlier start no longer signs in. Kelpy listens on `127.0.0.1` only, and reuses the port of its last start when it is free.

On first use the Web UI asks how Kelpy connects to AI: see [Connecting to AI](Connecting-to-AI).

## Through SSH

When Kelpy runs in an SSH session, it also prints the command to run on your own computer, for example:

```text
ssh -N -L 54321:127.0.0.1:54321 root@203.0.113.10
```

Run it in a terminal on your computer and keep it open; the Web UI link then works in your browser unchanged.
Nothing new is exposed on the server.

## Stopping

Kelpy lives in the terminal that started it and stops on Ctrl+C, when that terminal session ends, with `kelpy stop`
from another terminal, or with *Stop Kelpy* in the Web UI. Answers being written are stopped and saved as
interrupted; open connections get at most 10 seconds to close.

To keep Kelpy available for a while without watching it, give it a limit:

```sh
kelpy --shutdown-idle 30m
```
