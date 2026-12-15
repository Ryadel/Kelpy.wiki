# Minion mode

In Minion mode, another Kelpy or an MCP client such as Claude Code or Codex uses this Kelpy's tools on this
computer, as Kelpy's own model would. The client does the thinking; this Kelpy carries out each call with the same
approvals and rules as any conversation. Minion mode uses no AI model and consumes no tokens: each client's own
model decides what to do.

## Turning it on

```sh
kelpy --minion
```

Or, in the Web UI, *Minion* at the top of the page turns it on at once, as it was set the last time; *Minion mode…*
in the menu opens the dialog that sets it up first, with what new clients start with. In the terminal UI, press F7.
Kelpy then serves MCP over HTTPS on port 7439, or the one given with `--minion-port`. The start-up lines and the
console (below) show the Minion URL, the access tokens and the certificate's fingerprint.

*Advanced* in the Web UI's dialog sets what the command line sets otherwise. *Connection*: the minion's own CA, your
certificate, or this computer only for an SSH tunnel; the port and the Minion URL; other names or addresses of this
computer. *Who gets in*: whether each client is confirmed manually, and the addresses let in without confirming.
*Closing*: when Minion mode closes without calls. Kelpy keeps them for the next start; options given on the command line
count instead. The dialog never grows past the window: its title, the firewall note and its buttons stay in sight.

Started with `--minion` and without another limit, Kelpy stops after 1 hour without activity. Turned on from the Web
UI or the terminal UI, Minion mode closes after an hour without calls and Kelpy keeps running.

Open only that port in the firewall, and only to the computers that connect, for example:

```sh
ufw allow from 192.0.2.7 to any port 7439 proto tcp
```

## The console

While Minion mode is on, the Web UI and the terminal UI show its console in place of the conversations, in violet,
a colour nothing else in Kelpy uses: a glance tells which Kelpy serves as a minion. The Web UI is violet across the
page; the terminal UI keeps its background and shows violet on the band at the top.

- **Connect**: in the Web UI, *Copy instructions for your agent* first (see [Connecting a
  client](#connecting-a-client)); then the Minion URL, and the certificate with *Copy* and *Download*.
- **Access tokens** (reusable): each with its token, hidden until shown, *Manually confirm each client*, a button that
  renews it and one that removes it; *Add new* makes one.
- **Pairing codes** (single use): the code waiting, if any, and when it expires; *Add new* makes one. In the terminal
  UI, the code waiting shows above the access tokens.
- **New clients start with**: their System access and Approval mode, for the clients that connect from now on,
  *Manually confirm each client* and *Full trust for every new client*.
- **Clients**: those asking to connect, to allow or refuse, and those connected, each with its own System access
  and Approval mode, changed on its row, *⚑ Full trust* beside them, and *Disconnect*.
- **Activity**: every call of every client as it happens, newest first, with its outcome and, under it, the
  reason the client's model gave for it. The client's prompts stay on the client: only its calls reach this
  computer.
- An action waiting for approval shows above the activity as in a conversation: the client that asks, what the
  action would do and why. Approve or deny it there (Ctrl+Y or Ctrl+N in the terminal UI), or on the client.

*Kelpy's own conversations*, at the bottom of the Web UI's console, shows the usual page; *Minion* at its top comes
back. In the terminal UI, F7 goes from one to the other. Its keys in the console: Tab between the clients, the new
clients and the access tokens, the arrows to choose one, `a` and `p` to change the System access and the Approval mode,
`d` to disconnect the client, `u` twice to give it Full trust and once to take it back; on an access token, `n` twice
renews it, `x` twice removes it and `f` confirms its clients manually or not, `o` for a new pairing code and `O` to void
it; on the new clients, `f` confirms each client manually or not and `u` twice gives each new client Full trust (once
takes it back); `t` turns Minion mode off; in a narrow terminal, `c` shows the connection details.

## The certificate

Kelpy makes a CA of its own at the first start and keeps it in `data/minion-ca.pem`, with its key in
`data/minion-ca.key`, readable only by you. Each client trusts that CA once: *Copy* or *Download* beside *Certificate*
in the Web UI's console, copy the file, or fetch it from the minion itself at `/ca.pem`, without a token: it is public,
sent with every connection. Compare its fingerprint with the one Kelpy shows (in the Web UI, on *Certificate* under
the pointer):

```sh
openssl x509 -noout -fingerprint -sha256 -in minion-ca.pem
```

The certificate fits the name or address the client connects by. An address this computer cannot see, such as a
public address behind NAT, needs `--minion-name 203.0.113.7`; a name pointing to the computer needs nothing.

For clients that trust only public CAs, give your own certificate with `--minion-cert <chain.pem>` and
`--minion-key <key.pem>`.

## Through an SSH tunnel

When clients reach the computer through an SSH tunnel, the tunnel encrypts the connection already. Start Kelpy with
`--minion --minion-local`: Minion mode then listens on `127.0.0.1` only, over plain HTTP, with no certificate to trust
and no port to open in the firewall. With `--minion-local` alone, Minion mode stays off until you turn it on from the
terminal UI or the Web UI, and then serves the same way. On the client's computer, forward a local port to it:

```sh
ssh -L 7439:127.0.0.1:7439 admin@server.example
```

and connect to `http://localhost:7439/mcp` with an access token. When the local port differs, such as
`ssh -L 5539:127.0.0.1:7439 …`, give `http://localhost:5539/mcp` as the *Minion URL*, in *Advanced*: the console and
the agent's instructions then use it. The clients show as connecting from `127.0.0.1`. A Minion URL is `https://`, or
`http://` to `localhost` only: Kelpy refuses plain HTTP to another computer, which would send the token in the clear.

## Access tokens

Each client sends an access token as `Authorization: Bearer <token>`; without one it is refused, and told why. An
access token is named after who or what uses it, such as *Office PC* or *Claude Code on my laptop*. Access tokens are
kept in `data/minion-accesses.json`, readable only by you, and stay from one start to the next, so the clients'
configurations keep working.

In the console's *Access tokens*, *Add new* makes one, with a window that asks its name and says how to use it; on a
token, the renew button gives it a new token and the bin removes it. Either way the old token stops working at once
and only the clients that came in with it are dropped: the others go on. Give each computer, or each person, its own
access token: the one that is lost or no longer needed is renewed or removed alone.

The token of the versions before 0.7.3 (`data/minion-token`) becomes the access *Default token*, so the clients already
set up keep connecting. Made by 0.7.3 or 0.7.4, that access is called *Default*, and keeps its name.

A client is an address and an access token: the same token from the same address is one client, with one conversation,
whatever program it says it is. The name it gives, such as `claude-code/2.1.290`, shows on its row, the latest one.
A call made by hand, with curl or a script rather than through the agent's MCP client, marks the row *BY HAND*.
Several programs using one access token from one address, such as Claude Code and Codex on one computer, or agents
behind one SSH tunnel, are one client, and its row says so: give each an access token of its own, or a pairing code, to keep them
apart. Each change of name and the first call by hand are written to `logs/remote.log`.

## Pairing codes

For a client to connect now, without an access token made for it: *Add new* in the console's *Pairing codes* (`o` in
the terminal UI) shows a code such as `K7QM-3XPA`, valid 10 minutes and once, with when it expires. Tell it to the client's user, or to
the agent; the client sends it to the minion at `/pair`, with the name of what it is:

```sh
curl --cacert kelpy-minion-ca.pem -H "Content-Type: application/json" \
  -d '{"code": "K7QM-3XPA", "name": "Codex on the laptop"}' https://server.example:7439/pair
```

and gets back a *temporary* access token named after it, listed with the others: its client is let in with it, as
with any access token, until Minion mode stops or you remove it. The code itself is never a token. Five
wrong codes void it; the code, used, voided or expired, lets nobody else in. Each exchange, and each wrong code, is
written to `logs/remote.log`, never the code itself.

## Confirming each new client

A client with an access token is let in. To be asked about each new client as well, like a new SSH host, turn on
*Manually confirm each client* on an access token, or under *New clients start with* for every client (*Advanced* ›
*Who gets in* in the dialog that turns Minion mode on), or start Kelpy with `--minion-confirm-clients`. The access
token *Default token*, carried over from the versions before, confirms each new client, as they did.

A client to confirm waits until you allow it: in the terminal UI (Ctrl+Y allow, Ctrl+N deny) or in the Web UI.
Kelpy shows the address, the access token it came in by and the name the client gives, such as `inspector-cli/2.17.0` for
the MCP Inspector: the name only tells you what it says it is, the token proves who it is. A refused client
stays refused until Minion mode stops. A client allowed or refused is written to `logs/remote.log`.

`--minion-allow 192.0.2.7` lets clients from that address in without being confirmed, and `--minion-allow
192.0.2.0/24` those from a network. They still need an access token.

*Disconnect* on a client's row drops it: its call under way stops, and it cannot connect again until Minion mode
starts again or its access token is renewed, even from an address of `--minion-allow`.

## Full trust

*⚑ Full trust* on a client's row lets every call of that client run without asking, **the actions that always ask
included**: SSH, the firewall, the network, boot files, reboots, removing packages, deleting files, files that may
hold secrets. Changes run even when its conversation is Read-only; never when it is None. Risky commands are
recognised by their text, which is no guarantee: give it only to a client you watch, for work you would approve
call after call anyway. Turning it on asks you to confirm (in the terminal UI, `u` twice); in the Web UI, *Don't ask
me again* skips that warning from then on, in that browser.

*Full trust for every new client*, in the dialog that turns Minion mode on and under *New clients start with* in the
console (`u` twice there in the terminal UI), gives it to each client as it comes in. Off by default; once turned
on, it stays on for the next starts until you turn it off, never from the command line. The clients already
connected keep what they have; each one let in so is written to `logs/remote.log`.

It belongs to that client only, for as long as it is connected: a client with another access token, even from the same
address, or the same client after Minion mode starts again, does not have it. Its conversation's System access and
Approval mode do not change: turned off, they decide again at once, for the calls already queued too. The row shows
*FULL TRUST*; each call it let through is marked in the activity and in its conversation (*Ran under Full trust*), and
turning it on or off is written to `logs/remote.log`.

## What a client can do

A client uses every tool Kelpy's model has, except plans, and one of its own: `upload_file`, which places a file it
uploaded, of any kind, binary included. It sends the file with a `PUT` to `/upload` on the minion's address, with its
token, then calls `upload_file` with the upload's id and where the file goes: the call is approved like `write_file`,
backs up the file it replaces and keeps its permissions (and, on Linux, its owner), or replaces nothing; replacing a
file over 20 MiB, which is not backed up, always asks. Stopped while it copies, it replaces nothing; once the file
starts taking its place, that ends first, and the action says how it went. Until it takes the file's place, the copy is
readable by Kelpy's account only. *Restore* puts a backup back byte for byte, binary included. An upload is at most 2
GiB, kept an hour, used once, and placed only by the client that sent it; room for it is reserved before it is received
(at most 16 uploads and 4 GiB for one client, 8 GiB for every client together); each is written to `logs/remote.log`
with its size and SHA-256. Kelpy's own model never gets this tool. A client's calls show in a conversation of its own,
named *Minion:* followed by the
client and its address, which starts in Read-only and Ask like a new conversation. Change its System access and Approval mode on its row in the console, or in its conversation as for any other
(see [System access](System-access)).

To have new clients start otherwise, start Kelpy with `--minion-access full` and `--minion-approval auto`, one or
both. With both, changes run without asking but those that always ask and the commands that look risky, such as
deleting files; a client that can ask you, such as Claude Code, asks you those, so nothing needs an answer on this
computer. The console shows what new clients start with, and changes it for the clients that connect next.

An action that asks for approval asks on this computer and, when the client can ask you (Claude Code can), on the
client too: the first answer counts. The client approves or denies that one action: only you, on this computer, switch
its conversation to Auto. An approval waiting in a conversation not open shows in the Web UI list and
in the terminal UI's last row.

A call not finished within 20 seconds, because it waits for approval or still runs, answers the client "Not
finished yet" with a ticket and goes on here: the client gets its result with the `await_call` tool, and is told so
as it connects. Clients give calls up after a timeout of their own (Claude Code in VS Code after about 40 seconds),
so an approval you give later still counts, and the call runs once. A call cancelled on the client within those 20
seconds, with Esc in Claude Code, stops here too: an action waiting is not carried out, one running is stopped.
After them, deny or stop it here.

As it connects, the client is told which computer this is and the account commands run as, how its calls are
approved, how to work as Kelpy's own model does, Kelpy's memory index, and what was changed outside Kelpy. It can
read Kelpy's memory of this computer further. The notes it adds are signed with its
name, so you and Kelpy see who wrote them.

## Connecting a client

To set up an AI agent, *Copy instructions for your agent* in the Web UI's console copies a short text to paste into its
conversation: the Minion URL, the minion's CA when it has its own, how to set up its computer once so that its
client connects at every start, how to work with the minion, and the link to [Minion mode for AI
agents](Minion-mode-for-agents), the full guide written for agents. The token is never in it: you set it yourself, from
*Access tokens*, as a variable of your user named after the address, such as `KELPY_MINION_TOKEN_SERVER_EXAMPLE_7439`, and the
agent's client reads it when it connects. Each address, such as two SSH tunnels on two local ports, gets a server name
and a variable of its own, so that their configurations live side by side. If Kelpy's tools are in its session already,
the agent skips the setup.

To set up a client by hand instead, as below, take the Minion URL from *Connect* and a token from *Access
tokens*.

Claude Code, its token read from `KELPY_MINION_TOKEN_SERVER_EXAMPLE_7439` (single quotes, so that the shell leaves the
variable to Claude Code):

```sh
claude mcp add --scope user --transport http kelpy-server-example-7439 https://server.example:7439/mcp --header 'Authorization: Bearer ${KELPY_MINION_TOKEN_SERVER_EXAMPLE_7439}'
```

Claude Code trusts the CAs of the system: on Windows, add the minion's CA to your user's trusted roots once:

```sh
certutil -user -addstore Root kelpy-minion-ca.pem
```

or set `NODE_EXTRA_CA_CERTS` to the file, as a variable of your user. Claude Code reads its MCP servers when a
conversation starts: start a new one, or restart it (in VS Code, all its windows) if a variable of your user changed,
then check with `/mcp`.

Codex, in `~/.codex/config.toml`, with the token in `KELPY_MINION_TOKEN_SERVER_EXAMPLE_7439` and the CA in
`CODEX_CA_CERTIFICATE`:

```toml
[mcp_servers.kelpy-server-example-7439]
url = "https://server.example:7439/mcp"
bearer_token_env_var = "KELPY_MINION_TOKEN_SERVER_EXAMPLE_7439"
```

To check the connection first, a wrong token must be refused with its reason:

```sh
curl --cacert minion-ca.pem -H "Authorization: Bearer test" https://server.example:7439/mcp
```

On Windows, add `--ssl-no-revoke`: the minion's CA publishes no revocation list, which Windows' `curl` checks by
default.
