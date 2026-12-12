# Minion mode for AI agents

This page is for an AI agent, such as Claude Code or Codex, asked to work on a computer through Kelpy in
[Minion mode](Minion-mode). The administrator of that computer gives you this page's address with the text that the
*Copy instructions for your agent* button in Kelpy's console copies. Read it as plain text at
`https://raw.githubusercontent.com/wiki/Ryadel/Kelpy/Minion-mode-for-agents.md`.

## What you are connected to

Kelpy is an assistant for system administrators. In Minion mode it serves its tools over MCP (streamable HTTP) to
clients such as you: you decide what to do, and Kelpy carries out each call on its computer, under the rules its
administrator sets. No AI model runs there: everything you do goes through your calls.

As you connect, the server's instructions tell you the computer's name, its operating system, the account commands
run as, how your calls are approved, and Kelpy's memory index of that computer. Read them before your first call.

## Connecting

You need three things from the administrator, all shown in Kelpy's console under *Connect*:

- **The address**, such as `https://server.example:7439/mcp`, or `http://localhost:7439/mcp` through an SSH tunnel.
- **The token**, sent as `Authorization: Bearer <token>` with every request. Keep it out of files, commits and
  messages: whoever has it can ask to work on that computer. Prefer an environment variable, such as
  `KELPY_MINION_TOKEN`.
- **The minion's CA** (`kelpy-minion-ca.pem`), unless the minion is reached through an SSH tunnel or has a public
  certificate. Your client trusts it once: `NODE_EXTRA_CA_CERTS` for Claude Code, `CODEX_CA_CERTIFICATE` for Codex.

Claude Code:

```sh
claude mcp add --transport http kelpy-server https://server.example:7439/mcp --header "Authorization: Bearer $KELPY_MINION_TOKEN"
NODE_EXTRA_CA_CERTS=~/kelpy-minion-ca.pem claude
```

In PowerShell the variable is `$env:KELPY_MINION_TOKEN`, and the CA is set with
`$env:NODE_EXTRA_CA_CERTS = "$HOME\kelpy-minion-ca.pem"` before starting `claude`.

Codex, in `~/.codex/config.toml`:

```toml
[mcp_servers.kelpy-server]
url = "https://server.example:7439/mcp"
bearer_token_env_var = "KELPY_MINION_TOKEN"
```

An MCP server added while you run usually shows only in a new session of your client: say so to your user rather
than guess.

The first time, your client waits until the administrator allows it on the minion. What the minion answers, and
what to do:

| Answer (HTTP 403) | What to do |
|---|---|
| *This client is waiting to be allowed on the minion* | Ask your user to allow it in Kelpy's console, then connect again. |
| *Wrong or missing token* | The token is missing or mistyped: ask for it again. |
| *The minion's token was renewed* | Ask for the new token. |
| *This client was refused on the minion* | Stop: it stays refused until Minion mode starts again. |

A certificate error means your client does not trust the minion's CA yet, or connects by a name the certificate
does not have: ask for the CA, or for the address to use.

## Making calls

- **Give every call a `reason`**: one short sentence in your user's language. The administrator reads it before
  approving, and it shows in Kelpy's console next to the call.
- **One call at a time**: your calls run in a conversation of your own on the minion, one after the other. Send the
  next once the previous one answered.
- **System access**: your conversation starts Read-only unless the administrator chose otherwise. Read-only runs
  only what changes nothing; for a change, give your user the exact commands or file changes, or ask them to have
  your conversation switched to Full. You never change it yourself.
- **Approvals**: a call that changes the system usually waits for approval: in Kelpy's console and, when your client
  can ask its user (Claude Code can), from your user too. The first answer counts. A denied call: do not ask for it
  again unless told to.
- **Prefer Kelpy's own tools** to commands where one fits (`read_file`, `write_file`, `list_directory`,
  `service_status`, `manage_service`, `recent_logs`, `listening_ports`, `installed_packages`, `system_info`):
  Kelpy shows them better to the administrator, and can put back what they change.

## Not finished yet: `await_call`

A call not finished within about 20 seconds, because it waits for approval or still runs, answers:

```text
Not finished yet. It waits for approval on WEB-01, in Kelpy there. Do not make the call again: call await_call
with this ticket to wait for its result (up to 20 s each time; call it again for as long as it answers "Not
finished yet").

ticket: …
```

The call goes on on the minion. Call `await_call` with the ticket; each answer gives the call's result, or "Not
finished yet" with a new ticket to use next. **Never make the call itself again**: it would run twice. Tell your
user what the call waits for (an approval in Kelpy's console, usually) while you wait.

A ticket gives a result once. *This call's result was given already* means you have it: look back. *This ticket is not
for a call of this client, or it is too old* means the result is only in Kelpy's console now: ask your user.

If you cancel a call within its first 20 seconds, it stops on the minion too. After them, only the administrator
denies or stops it.

## Kelpy's memory of the computer

`read_memory` with page `MEMORY` lists what Kelpy knows about the computer; the page `server` lists what Kelpy
changed there. Read them before changing anything. `remember` adds a fact, signed with your client's name: keep
what the next person, or the next agent, needs to know.

## Changes made outside Kelpy

The server's instructions list what was changed on the computer outside Kelpy since Kelpy recorded it. Take them
into account: they may be someone's work in progress. The administrator settles them in Kelpy.
