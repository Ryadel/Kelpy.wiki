# Command line

## Commands

| Command | Purpose |
|---|---|
| `kelpy` | Start Kelpy in the foreground, with the Web UI and, in a terminal, the terminal UI. The first run installs it: see [Installation and first run](Installation-and-first-run) |
| `kelpy tui` | Open the terminal UI of the Kelpy running for this home, or start Kelpy with it: see [Terminal UI](Terminal-UI) |
| `kelpy status` | Show whether Kelpy is running, with its PID, port, address and access code |
| `kelpy open` | Open the Web UI in the browser, already signed in |
| `kelpy stop` | Stop the Kelpy running for this home, for example from another terminal |
| `kelpy provider` | Choose how Kelpy connects to AI: see below |
| `kelpy cleanup` | Remove Kelpy from this computer: see below |
| `kelpy update` | Install the latest version of Kelpy: see below |
| `kelpy --version` | Show the version |

## Options

| Option | Effect |
|---|---|
| `--home <PATH>` | Use this folder as the Kelpy home, creating it if needed; nothing is installed. Also `KELPY_HOME` |
| `--yes`, `-y` | Accept every first-run default without asking |
| `--no-browser` | Do not open the Web UI in the browser; in a terminal, the terminal UI only |
| `--inline` | Draw the terminal UI inline: the conversation in the terminal's own history, only a footer redrawn. The default over SSH |
| `--fullscreen` | Draw the terminal UI on the whole screen, also over SSH |
| `--theme <dark\|light>` | The terminal's background, for the terminal UI's colours, where the terminal does not tell it |
| `--ssh [PORT]` | Also start Kelpy's own SSH server, each connection approved by you: see [Remote access](Remote-access). Without another limit, Kelpy stops after 1h without activity |
| `--allow-key <FINGERPRINT>` | With `--ssh`, let the key with this fingerprint connect without asking |
| `--minion` | Also serve this Kelpy's tools to another Kelpy or an MCP client, each client approved by you: see [Minion mode](Minion-mode). Without another limit, Kelpy stops after 1h without activity |
| `--minion-port <PORT>` | The port of Minion mode, `7439` unless given |
| `--minion-access <ACCESS>` | The System access a new Minion mode client starts with: `read-only` (the default) or `full`. Change a client's afterwards in its conversation |
| `--minion-approval <MODE>` | The Approval mode a new Minion mode client starts with: `ask` (the default) or `auto` |
| `--minion-allow <ADDRESS>` | Let Minion mode's clients from this address, or network such as `192.0.2.0/24`, connect without asking; they still need the token |
| `--minion-name <ADDRESS>` | An address clients reach this computer by that it cannot see itself, such as a public one behind NAT, for Minion mode's certificate |
| `--minion-local` | Serve Minion mode on this computer only (`127.0.0.1`), over plain HTTP and without a certificate, for clients that come through an SSH tunnel. It does not turn Minion mode on: add `--minion`, or turn it on from the interfaces |
| `--minion-cert <FILE>`, `--minion-key <FILE>` | Your certificate chain and key (PEM) for Minion mode, in place of the minion's own CA |
| `--port <PORT>` | The Web UI's port for this start, in place of the one in `config.toml` |
| `--shutdown-after <DURATION>` | Stop after this time, such as `30m`, `2h` or `1h30m` |
| `--shutdown-idle <DURATION>` | Stop after this long without activity; work in progress always counts as activity |

To keep Kelpy available on a schedule, start it from cron or Task Scheduler with a limit:

```sh
kelpy --home /root/Kelpy --shutdown-idle 30m
```

## Terminal UI

In an interactive terminal, `kelpy` shows the terminal UI; `kelpy tui` opens the terminal UI of the Kelpy already
running for this home, or starts Kelpy with it. Over SSH it draws inline, the conversation in the terminal's own
history (`--inline`, `--fullscreen`); `--theme` sets its colours where the terminal does not tell its background. See
[Terminal UI](Terminal-UI) for its screens and keys.

## kelpy provider

Without options, `kelpy provider` asks the same questions as the Web UI and the terminal UI's Ctrl+P: how Kelpy
connects to AI, then the service, the key or the sign-in, and the model, chosen from the list the service gives. See
[Connecting to AI](Connecting-to-AI).

With `--service`, it sets the provider without questions:

| Option | Meaning |
|---|---|
| `--service <ID>` | The service: `chatgpt`, `copilot`, `gemini`, `groq`, `openrouter`, `mistral`, `anthropic`, `openai`, `openai-compatible`, `ollama` or `local-server` |
| `--model <NAME>` | The model, such as `claude-opus-5-5` |
| `--base-url <URL>` | The API address, for services without one of their own |
| `--key-from <VARIABLE>` | The environment variable holding the API key. Keys are never given on the command line |

```sh
kelpy provider --service groq --model openai/gpt-oss-120b --key-from GROQ_API_KEY
```

For signing in with ChatGPT as an agent:

| Option | Meaning |
|---|---|
| `--export-agent <FILE>` | Write this Kelpy's agent registration to a file, for another Kelpy. It holds no secrets |
| `--import-agent <FILE>` | Use another Kelpy's registration: signing in as an agent then asks only for approval |

## kelpy update

Installs the latest release in place of the executable in the home, after checking it: the release's checksums must
carry the signature of Kelpy's release key, and the download must match its checksum. It asks first; `--yes`
installs without asking. Stop Kelpy before updating.

At every start Kelpy also checks for a new release, for at most 3 seconds, and offers to install it; after the
update, the new version starts in its place. A declined version is not offered again, only mentioned in one line.
Without a terminal (cloud-init, scripts) Kelpy only prints that line. To turn the check off, in `config.toml`:

```toml
[updates]
check = false
```

## kelpy cleanup

Removes Kelpy's files from the home (the executable, `config.toml`, `data/`, `memory/`, `workspace/`, `logs/`), the
PATH entry and the record of the home in your user profile. Conversations, memory and workspace files are deleted
for good. Other files in the folder are kept. It lists what it removes and asks first; `--yes` confirms in scripts.
It refuses while Kelpy is running: run `kelpy stop` first.
