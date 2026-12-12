# Minion mode

In Minion mode, another Kelpy or an MCP client such as Claude Code or Codex uses this Kelpy's tools on this
computer, as Kelpy's own model would. The client does the thinking; this Kelpy carries out each call with the same
approvals and rules as any conversation. Minion mode uses no AI model and consumes no tokens: each client's own
model decides what to do.

## Turning it on

```sh
kelpy --minion
```

Or choose *Minion mode* in the Web UI menu, or press F7 in the terminal UI, and choose what new clients start with.
Kelpy then serves MCP over HTTPS on port 7439, or the one given with `--minion-port`. The start-up lines and the
console (below) show the addresses to connect to, the token and the certificate's fingerprint.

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

- **Connect**: the addresses, the token, the certificate, and in the Web UI the lines for Claude Code and Codex
  and the instructions to paste into an AI agent's conversation.
- **New clients start with**: their System access and Approval mode, for the clients that connect from now on.
- **Clients**: those asking to connect, to allow or refuse, and those connected, each with its own System access
  and Approval mode, changed on its row, and *Disconnect*.
- **Activity**: every call of every client as it happens, newest first, with its outcome and, under it, the
  reason the client's model gave for it. The client's prompts stay on the client: only its calls reach this
  computer.
- An action waiting for approval shows above the activity as in a conversation: the client that asks, what the
  action would do and why. Approve or deny it there (Ctrl+Y or Ctrl+N in the terminal UI), or on the client.

*Kelpy's own conversations*, at the bottom of the Web UI's console, shows the usual page; *Minion* at its top
comes back. In the terminal UI, F7 goes from one to the other. Its keys in the console: Tab between the clients
and the new clients, the arrows to choose a client, `a` and `p` to change the System access and the Approval
mode, `d` to disconnect the client, `n` for a new token, `t` to turn Minion mode off; in a narrow terminal, `c`
shows the connection details.

## The certificate

Kelpy makes a CA of its own at the first start and keeps it in `data/minion-ca.pem`, with its key in
`data/minion-ca.key`, readable only by you. Each client trusts that CA once: download it with *Download the minion's
CA* in the Web UI's console, or copy the file. Compare its fingerprint with the one Kelpy shows:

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

and connect to `http://localhost:7439/mcp` with the token. The clients show as connecting from `127.0.0.1`;
`--minion-allow 127.0.0.1` lets them in without asking, as it does any program on the server that has the token.

## The token

Each client sends the token as `Authorization: Bearer <token>`. It is kept in `data/minion-token` and stays the
same from one start to the next, so the clients' configurations keep working. *New token* in the Web UI's console,
or `n` in the terminal UI's, replaces it: the old one stops working at once and the clients connected are dropped. A client
with a wrong token is told so.

## Approving each client

Each client waits until you allow it, like an SSH connection: in the terminal UI (Ctrl+Y allow, Ctrl+N deny) or in
the Web UI. Kelpy shows the address and the name the client gives, such as `inspector-cli/2.17.0` for the MCP Inspector. A refused client
stays refused until Minion mode stops. A client allowed or refused is written to `logs/remote.log`.

*Disconnect* on a client's row drops it: its call under way stops, and it cannot connect again until Minion mode
starts again or the token is renewed, even from an address of `--minion-allow`.

`--minion-allow 192.0.2.7` lets clients from that address connect without asking, and `--minion-allow
192.0.2.0/24` those from a network. They still need the token.

## What a client can do

A client uses every tool Kelpy's model has, except plans. Its calls show in a conversation of its own, named
*Minion:* followed by the client and its address, which starts in Read-only and Ask like a new conversation.
Change its System access and Approval mode on its row in the console, or in its conversation as for any other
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

To set up an AI agent, *Copy instructions for your agent* in the Web UI's console copies a short text to paste into
its conversation: this computer's address, how to connect and how to work with the minion, and the link to
[Minion mode for AI agents](Minion-mode-for-agents), the full guide written for agents. The token is not in it:
give it to the agent's configuration apart.

The Web UI's console shows these lines with the address and token filled in.

Claude Code:

```sh
claude mcp add --transport http kelpy-server https://server.example:7439/mcp --header "Authorization: Bearer <token>"
```

Start Claude Code with `NODE_EXTRA_CA_CERTS` pointing to the CA, or add the CA to the system's trusted
certificates:

```sh
NODE_EXTRA_CA_CERTS=~/minion-ca.pem claude
```

Codex, in `~/.codex/config.toml`, with the token in `KELPY_MINION_TOKEN` and the CA in `CODEX_CA_CERTIFICATE`:

```toml
[mcp_servers.kelpy-server]
url = "https://server.example:7439/mcp"
bearer_token_env_var = "KELPY_MINION_TOKEN"
```

To check the connection first, a wrong token must be refused with its reason:

```sh
curl --cacert minion-ca.pem -H "Authorization: Bearer test" https://server.example:7439/mcp
```

On Windows, add `--ssl-no-revoke`: the minion's CA publishes no revocation list, which Windows' `curl` checks by
default.
