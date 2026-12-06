# Minion mode

In Minion mode, another Kelpy or an MCP client such as Claude Code or Codex uses this Kelpy's tools on this
computer, as Kelpy's own model would. The client does the thinking; this Kelpy carries out each call with the same
approvals and rules as any conversation. A minion needs no AI service of its own.

## Turning it on

```sh
kelpy --minion
```

Or choose *Minion mode* in the Web UI menu, or press F7 in the terminal UI. Kelpy then serves MCP over HTTPS on port
7439, or the one given with `--minion-port`. The start-up lines, the Web UI dialog and the F7 window show the
addresses to connect to, the token and the certificate's fingerprint.

Started with `--minion` and without another limit, Kelpy stops after 1 hour without activity. Turned on from the Web
UI or the terminal UI, Minion mode closes after an hour without calls and Kelpy keeps running.

Open only that port in the firewall, and only to the computers that connect, for example:

```sh
ufw allow from 192.0.2.7 to any port 7439 proto tcp
```

## The certificate

Kelpy makes a CA of its own at the first start and keeps it in `data/minion-ca.pem`, with its key in
`data/minion-ca.key`, readable only by you. Each client trusts that CA once: download it with *Download the minion's
CA* in the Web UI dialog, or copy the file. Compare its fingerprint with the one Kelpy shows:

```sh
openssl x509 -noout -fingerprint -sha256 -in minion-ca.pem
```

The certificate fits the name or address the client connects by. An address this computer cannot see, such as a
public address behind NAT, needs `--minion-name 203.0.113.7`; a name pointing to the computer needs nothing.

For clients that trust only public CAs, give your own certificate with `--minion-cert <chain.pem>` and
`--minion-key <key.pem>`.

## Through an SSH tunnel

When clients reach the computer through an SSH tunnel, the tunnel encrypts the connection already. Start Kelpy with
`--minion-local`: Minion mode then listens on `127.0.0.1` only, over plain HTTP, with no certificate to trust and no
port to open in the firewall. On the client's computer, forward a local port to it:

```sh
ssh -L 7439:127.0.0.1:7439 admin@server.example
```

and connect to `http://localhost:7439/mcp` with the token. The clients show as connecting from `127.0.0.1`;
`--minion-allow 127.0.0.1` lets them in without asking, as it does any program on the server that has the token.

## The token

Each client sends the token as `Authorization: Bearer <token>`. It is kept in `data/minion-token` and stays the
same from one start to the next, so the clients' configurations keep working. *New token* in the Web UI dialog, or
`n` in the F7 window, replaces it: the old one stops working at once and the clients connected are dropped. A client
with a wrong token is told so.

## Approving each client

Each client waits until you allow it, like an SSH connection: in the terminal UI (Ctrl+Y allow, Ctrl+N deny) or in
the Web UI. Kelpy shows the address and the name the client gives, such as `inspector-cli/2.17.0` for the MCP Inspector. A refused client
stays refused until Minion mode stops. A client allowed or refused is written to `logs/remote.log`.

`--minion-allow 192.0.2.7` lets clients from that address connect without asking, and `--minion-allow
192.0.2.0/24` those from a network. They still need the token.

## What a client can do

A client uses every tool Kelpy's model has, except plans. Its calls show in a conversation of its own, named
*Minion:* followed by the client and its address, which starts in Read-only and Ask like a new conversation.
Change its System access and Approval mode there, as for any conversation (see [System access](System-access)).

An action that asks for approval asks on this computer and, when the client can ask you (Claude Code can), on the
client too: the first answer counts. An approval waiting in a conversation not open shows in the Web UI list and
in the terminal UI's last row. A call cancelled on the client, with Esc in Claude Code, stops here too: an action
waiting is not carried out, one running is stopped.

As it connects, the client is told which computer this is and the account commands run as, how its calls are
approved, how to work as Kelpy's own model does, Kelpy's memory index, and what was changed outside Kelpy. It can
read Kelpy's memory of this computer further. The notes it adds are signed with its
name, so you and Kelpy see who wrote them.

## Connecting a client

The Web UI dialog shows these lines with the address and token filled in.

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
