# Security and data

## Who can reach Kelpy

Kelpy listens on `127.0.0.1` only: from another computer it is reached through an SSH tunnel, or through its own SSH
server when started with `--ssh`, where each connection waits for your approval (see [Remote access](Remote-access)).
With [Minion mode](Minion-mode) on, it also serves its tools over HTTPS on a port of its own, to clients that send its
token and that you allow. It
rejects requests whose `Host` is not its own loopback address, which protects against DNS rebinding, and
state-changing requests from other web pages. The Web UI cannot be embedded in other pages.

The API answers only authenticated requests:

- **Browsers** sign in with the access code printed in the terminal. The one-click link carries the code after `#`,
  which browsers never send to the server, and the Web UI removes it from the address bar. The code is exchanged
  for a session valid until Kelpy stops or you sign out. The Web UI keeps the session in the browser's storage for
  its own address and port, never in a cookie, which browsers would also send to other programs on the same
  computer.
- **The command line** (`kelpy status`, `kelpy stop`, `kelpy provider`) uses a token in `data/runtime.json`, a file
  only the user who started Kelpy can open.

The code and the token are random and new at every start. The code has 8 characters; after 5 wrong codes, one
more attempt is allowed every 10 seconds, even with the right code.

A page that was signed in never asks for the code by itself: when its session ends, it says so and asks you to
open the link shown in the terminal. Another program could take Kelpy's port while Kelpy is stopped, and a code
typed into its page would let it into Kelpy.

For the same reason, a page that holds a session checks who answers before sending it: Kelpy proves that it knows
the session by signing a random challenge with it, and the session itself never travels for the check. The page
does this when it opens, every few seconds while it is open, and before any request when the last check is more
than a second old. If the answer does not come from the Kelpy that issued the session, for example because an SSH
tunnel dropped and another program took its local port, the page shows *Disconnected* and sends nothing, and it
resumes by itself when Kelpy answers again.

What the check cannot cover: a page *loaded* from the port while another program holds it runs that program's
code, which can read what the browser keeps for that address, the session included. Open Kelpy only from the link
it prints, and if a tunnel dropped, make sure it is up again before you reload the page.

## What Kelpy stores

Everything is in the Kelpy home:

| Where | What |
|---|---|
| `config.toml` | the AI provider, model and address; never an API key |
| `data/kelpy.db` | conversations, the summaries of their older messages, and the Command log (SQLite) |
| `data/runtime.json` | the running Kelpy's PID, address, access code and command-line token; removed when it stops |
| `data/chatgpt.toml` | the ChatGPT agent registration: this installation's id, the app's id and its account; no secrets |
| `data/chatgpt-session.toml` | only with *Save the sign-in on this computer*: what renews the ChatGPT session, never an access token |
| `data/copilot-session.toml` | only with *Save the sign-in on this computer*: what renews the GitHub Copilot session, or the sign-in itself when it does not expire |
| `data/last-port` | the port of the last start |
| `data/ssh_host_ed25519_key` | only after a start with `--ssh`: the SSH server's host key |
| `data/minion-ca.pem`, `data/minion-ca.key` | only once Minion mode has been on: its CA, for clients to trust, and the CA's key |
| `data/minion-token` | only once Minion mode has been on: the token its clients send |
| `logs/remote.log` | every remote connection, its decision and its end |
| `logs/provider.log` | each answer that failed, or that the AI service ended early: when, the conversation, the model and why |
| `logs/storage.log` | database calls that took a second or more, with how many calls waited behind them |
| `data/vault.json` | only once you create a vault: the secrets kept in it, encrypted (see [Files and secrets](Files-and-secrets#the-vault)) |
| `memory/` | what Kelpy knows about this server, as Markdown; with the memory shared, it is in the shared folder instead, with the records (`server.db`), and only administrators can open it (see [Shared memory](Installation-and-first-run#shared-memory)) |
| `workspace/` | the default folder for the agent's work; `workspace/files/` holds the files you upload, readable by the user who started Kelpy only |

`data/` is readable only by the user who started Kelpy. API keys entered in the Web UI or the terminal are kept in
memory only, until Kelpy stops. So are secrets, unless kept in the vault, which is encrypted and opens only with its
passphrase or SSH key.

## What leaves the computer

Kelpy connects only to the AI service you chose, for a ChatGPT plan to OpenAI's sign-in service, and for a GitHub
Copilot plan to GitHub and to the Copilot address the plan names. Your
messages, the conversation so far and `memory/MEMORY.md` are sent to that service with every message, and once more
after each answer while the next message is suggested; in a long conversation, a summary of the older messages, written by the same service, takes their place. With System access
Read-only, what Kelpy reads on the system goes too: command output as it is, Kelpy masking only the secrets it
knows, and the files it reads, never those that may hold secrets: of an edit to one of them, the service learns
only how many times its text occurred (see [System access](System-access)). With a
local model all of it stays on your network, except with Ollama's cloud models.

## When Kelpy stops

New work is refused at once, answers being written are stopped and saved as interrupted, and open connections get
at most 10 seconds to close. Browser sessions and API keys end, secrets not kept in the vault are forgotten, and the vault is locked. A ChatGPT session is revoked at OpenAI, unless you
saved the sign-in on this computer; a Copilot session not saved is forgotten, and GitHub's settings revoke it. Nothing of Kelpy keeps running.
