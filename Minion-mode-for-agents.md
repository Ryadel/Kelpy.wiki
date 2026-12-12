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

First, if Kelpy's tools for this server are already in your session (an MCP server such as `kelpy-server-example-7439`,
with tools like `run_command`, `read_file` and `await_call`), skip this section and work.

Otherwise set up your user's computer, so that your client connects when it starts. Do not try to connect in the
conversation you are in: a client reads its MCP servers when it starts. Ask your user which way: **permanently**,
with an access of theirs (below), or **for now only**, with a pairing code (further below). Three things, from the
administrator's instructions or Kelpy's console under *Connect*:

1. **The minion's certificate**, unless the address is `http://` (an SSH tunnel) or the minion has a certificate
   from a public CA. The instructions carry the minion's CA, which is public. Without them, fetch it from the minion
   itself, without a token, and have your user compare its SHA-256 fingerprint with the one Kelpy's console shows,
   before trusting it:

   ```sh
   curl -k https://server.example:7439/ca.pem -o ~/kelpy-minion-ca.pem
   openssl x509 -noout -fingerprint -sha256 -in ~/kelpy-minion-ca.pem
   ```

   Then make the client trust it at every start. On Windows, add it to the user's trusted roots
   (`certutil -user -addstore Root "%USERPROFILE%\kelpy-minion-ca.pem"`: Windows asks your user to confirm), which
   Claude Code reads. Otherwise set `NODE_EXTRA_CA_CERTS` (Claude Code) or `CODEX_CA_CERTIFICATE` (Codex) to the
   file, as a variable of the user, not of one shell.
2. **The address**, such as `https://server.example:7439/mcp`, or `http://localhost:5539/mcp` through an SSH tunnel
   your user opens.
3. **The token** of an access, sent as `Authorization: Bearer <token>`. Your user sets it as a variable of their user
   named after the address, such as `KELPY_MINION_TOKEN_SERVER_EXAMPLE_7439`, so that each minion, or each tunnel, has
   its own. You never see it: never ask for it, read it, print it or write it anywhere. Ask your user to set it, and
   wait.

Then register the server, its token read from the variable when the client connects. Claude Code, in single quotes
so that the shell leaves the variable to Claude Code:

```sh
claude mcp add --scope user --transport http kelpy-server-example-7439 https://server.example:7439/mcp --header 'Authorization: Bearer ${KELPY_MINION_TOKEN_SERVER_EXAMPLE_7439}'
```

Codex, in `~/.codex/config.toml`:

```toml
[mcp_servers.kelpy-server-example-7439]
url = "https://server.example:7439/mcp"
bearer_token_env_var = "KELPY_MINION_TOKEN_SERVER_EXAMPLE_7439"
```

For now only, with a pairing code: ask your user for one, made in Kelpy's console (valid 10 minutes, once), and send
it, with a name for what you are, to the address with `/pair` in place of `/mcp`, trusting the certificate as in 1
(on Windows add `--ssl-no-revoke`):

```sh
curl --cacert ~/kelpy-minion-ca.pem -H "Content-Type: application/json" \
  -d '{"code": "K7QM-3XPA", "name": "Claude Code on the office PC"}' https://server.example:7439/pair
```

The answer's `token` works until Minion mode stops or the administrator removes its access. Register the server as
above with that token written in the header, at `--scope local`, and nowhere else. *Wrong pairing code* counts as a
try: a few void the code. *No pairing code is waiting* means it expired or was used: ask for a new one.

Tell your user to start a new conversation, or to restart the client (in VS Code, all its windows) if a variable of
their user changed; then check with `/mcp` that the server is connected.

The minion may ask the administrator about each new client. What the minion answers, and what to do:

| Answer (HTTP 403) | What to do |
|---|---|
| *This client is waiting to be allowed on the minion* | Ask your user to allow it in Kelpy's console, then connect again. |
| *Wrong or missing token* | The variable is not set, or not seen by the client: ask your user to check it, and to restart the client. |
| *The token of this access was renewed, or the access removed* | Ask your user to set the new token. |
| *This client was refused on the minion* | Stop: it stays refused until Minion mode starts again. |

A certificate error means your client does not trust the minion's CA yet, or connects by a name the certificate
does not have: tell your user, with the address you used.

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
- **Full trust**: the administrator may give your client Full trust: your calls then run without asking, the
  riskiest included. Work as carefully as when each call is approved: say what you are about to change before you
  change it, and never ask for Full trust yourself.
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
