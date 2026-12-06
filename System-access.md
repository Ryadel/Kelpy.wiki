# System access

Kelpy can look at the system it runs on to answer (whether a service runs, which packages are installed, what
listens on a port) and, when you allow it, change it: files, services, packages and databases through operations it
understands, anything else with commands you approve. Two selectors under the message box decide what it may do and
when it asks. Both apply to the open conversation and can be changed at any time; a new conversation starts with
Read-only and Ask.

## System access

| Level | Kelpy |
|---|---|
| None | only answers, and gives you the commands to run |
| Read-only | may look at the system; it changes nothing |
| Full | may also change the system: files, services, packages and databases through its own operations, anything else with commands you approve one by one, or that run by themselves in Auto (below) |

What Kelpy reads is sent to the AI service with the conversation. Some free services may use it for training: see
[Connecting to AI](Connecting-to-AI).

## Approval mode

| Mode | What asks |
|---|---|
| Ask | every action, looking included |
| Plan | the plan of the changes, once; a change outside the plan asks on its own; looks do not ask |
| Auto | the changes on the floor (below), and the commands Kelpy writes that look risky, or all of them with System access Read-only; looks and the other changes do not ask |

The mode cannot be chosen with System access None. A command Kelpy writes asks outside a plan, since Kelpy cannot
tell what it does, except in Auto with System access Full. There it runs without asking, unless it looks like it
deletes files or databases, formats or overwrites a disk, restarts or shuts down the computer, removes packages or
Windows features, runs code it downloads or decodes, or changes the firewall, the network, SSH, the sudo or login
rules, the accounts or the boot, or names a file that may hold secrets: then its card says why, and it waits for
you. Kelpy recognizes these by the text of
the command, which is no guarantee: a command can do the same in ways Kelpy does not recognize. Choose Auto with Full
when you trust the model with the server.

On such a card, *Always approve (for this conversation)* approves the command and that reason for the rest of the
conversation: every later command that asks only for the same reason (any deletion, any file that may hold secrets,
and so on) runs without asking, and its card says so. Other reasons still ask: a command with several reasons, such
as one that deletes files and restarts the computer, runs without asking only when each of them is always approved,
otherwise it asks for the first one that is not. What a conversation always approves shows under the message box,
with how many commands ran because of it, and *Revoke* makes them ask again; a new conversation starts with none. The
changes on the floor below never offer it.

Some changes always ask outside a plan, in every mode, because a mistake could lock you out, keep
the system from starting or lose data: files of the SSH, sudo, login, firewall, network or boot configuration (on
Windows, the system folder); stopping, restarting or disabling SSH, remote management or the network; removing
packages.

## Actions

<p><img src="images/web-action-dark.png" alt="A file change waiting for approval: the diff of an nginx site, its reason and how Kelpy checks it" width="880"></p>

<details><summary>Light theme</summary>
<p><img src="images/web-action-light.png" alt="A file change waiting for approval: the diff of an nginx site, its reason and how Kelpy checks it, light theme" width="880"></p>
</details>

Each time Kelpy looks or changes something, the action shows in the answer, where the model asked for it: the exact
command, or what is read or changed, and the reason the model gave. With Ask it waits for *Approve* or *Deny*;
*Switch to Plan* (from Ask) and *Switch to Auto* (from Ask or Plan) change the mode of the conversation and approve
the action; a change that always asks offers neither, and a command Kelpy writes offers only *Switch to Auto*, with
System access Full, when it would not ask in Auto. Any open page of the conversation can
decide. An action not decided within 30 minutes counts as denied, and the answer goes on.
Setting System access to None denies the actions waiting at once; an approval that arrives after it runs nothing.
While an action runs, its card shows the time it has taken, what a change is doing, and *Stop*, which ends that
action only: the model is told, and the answer goes on. *Stop* beside the message box ends the whole answer.

What Kelpy can look at:

| | Linux | Windows |
|---|---|---|
| System | `/etc/os-release`, `uname`, `uptime`, `free` | version, build, processors, memory |
| Services | `systemctl` (or OpenRC) | `Get-Service`, the service's registry key, `sc.exe` |
| Installed software | `dpkg`, `rpm`, `apk` or `pacman` | installed programs, Windows features turned on |
| Listening ports | `ss` (or `netstat`) | `netstat` with process names |
| Disks | `df` | local drives; network drives are only named |
| Processes | `ps`, names only | `Get-Process`, names only |
| Logs | `journalctl`, of one unit if asked | System or Application event log |
| Files and folders | read directly | read directly |

The commands are fixed by Kelpy; the model only fills in names such as a service's, which are checked and passed
as arguments, never through a shell. Each runs as the account that started Kelpy, for at most 30 seconds. Process
command lines are not shown, as they may hold passwords.

## Changes Kelpy understands

With System access Full, Kelpy makes these changes itself. Before you approve, it reads what it needs (the file, the
service's state, what apt would install) and the card shows the change; once approved, it checks the result and puts
back what it can when the check fails. A change whose result is already there runs nothing: the action says so and
ends, without asking. Repeating a request therefore changes only what is not as asked.

### Files

Kelpy changes a text file by replacing one exact piece of it, or by writing its whole content (creating it if its
folder exists). The card shows the change as a diff, with what Kelpy checks and how the change is undone. Once
approved, Kelpy:

1. writes only if the file is still as shown, and otherwise writes nothing;
2. saves the previous version in its `data/backups/` folder, readable by its own account only;
3. writes the file, keeping its owner and permissions (on Linux it writes a copy beside it and renames it over the
   file, so the file is never seen half written), then reads it back. On Linux and macOS a new file that may hold
   secrets is readable by Kelpy's account only (mode 600): the service that reads it is given access with a
   command, such as `chown`;
4. runs the check known for the kind of file, before and after the change: `nginx -t`, `apache2ctl configtest`,
   `sshd -t`, `visudo -c`, `pfctl -nf` (macOS), `php -l`, and JSON is parsed. If the change breaks the check, the previous version is put
   back at once and the model is told why. If the check already failed in the same way before, the change is kept
   and the card says so.

A file with Windows line ends keeps them. Kelpy's own `data/` folder and files over 20 MiB are never changed this
way. The model can ask to replace every occurrence of a piece of text instead of exactly one; a change that would
make the file larger than 20 MiB is refused before anything is written.

A file that may hold secrets is never shown to the model. Kelpy recognises such a file in three ways:
- by its name (see below);
- by its text, when a password, a secret, a connection string or an API or access key is given a value, as in
  `Password=`, `"ApiKey": ` or `<password>`. This is how an `appsettings.json` or a `web.config` is recognised;
  `PasswordAuthentication no` is not enough;
- because the model marks the file as sensitive.

Kelpy can still change such a file:

- **Written whole**: the diff does not show its current content. A new file that may hold secrets asks like any
  new file, and on Linux and macOS is readable by Kelpy's account only.
- **Edited**: the model gives the exact text to replace, for example as you gave it in the conversation. The card
  shows only that text and its replacement, at each line where it occurs, and nothing around them. The model learns
  only how many times the text occurred.
- **Always asks**: a change of an existing file could tell the model something about it, such as whether a text is
  in it or whether it already holds a content. So each one, edited or written whole, waits for your approval, in
  Auto too. When the change cannot be made (the text is not there, it occurs more than once, or nothing would
  change), the card says why. The model is told only if you approve; if you deny, it learns only that you denied it.
- **Checks say only whether they passed**: a check's messages, such as `php -l`'s, may quote the file, so neither
  the card nor the model sees them. The card gives the command to run to see them.

<p><img src="images/web-secret-edit-dark.png" alt="A change of a .env file waiting for approval: only the host replaced, at lines 3 and 7, and why it always asks" width="880"></p>

<details><summary>Light theme</summary>
<p><img src="images/web-secret-edit-light.png" alt="A change of a .env file waiting for approval: only the host replaced, at lines 3 and 7, and why it always asks, light theme" width="880"></p>
</details>

### Services

Kelpy starts, stops, restarts, reloads, enables or disables a service: systemd on Linux, the service manager on
Windows. It reads the service's state first, and does nothing if it is already as asked. After the change it waits
up to 30 seconds for the new state; if the service does not reach it, the card shows its latest log lines and Kelpy
puts the state before back where it can (stopped again after a failed start, started again after a failed restart).

### Packages

Kelpy installs and removes packages with apt (Debian, Ubuntu). The card lists what apt would install or remove with
them, from a simulation; package lists older than a day are refreshed first. Just before installing, Kelpy asks apt
again: if the installation would now remove a package the card did not show, nothing is installed. When the card
shows no removal, apt is told to remove none (`--no-remove`). Each package is checked afterwards. An installation
that fails removes the packages it added. A removal always asks and cannot be undone by Kelpy. On other
systems Kelpy writes the commands instead.

### Windows features and IIS sites

On Windows Server, Kelpy installs Windows features with `Install-WindowsFeature`, with their management tools, such as
`Web-Server` for IIS. The card lists the features, marking those already installed; each is checked afterwards. A
restart Windows asks for is reported, never made.

Kelpy creates an IIS site with an HTTP binding: its folder if missing, an application pool of the site's name (no .NET
CLR, integrated pipeline), the site, started. It first checks that IIS is installed and that no site, application
pool or binding already takes the name, the port and the host name; a site already there as asked runs nothing.
Afterwards it checks that IIS answers on the binding. If a step fails, it removes what it created, in reverse order.
HTTPS bindings, certificates and other settings are made with commands. Both need Kelpy started as administrator;
on Windows 10 and 11, features are turned on with commands.

### Databases and secrets

Kelpy creates a MariaDB or MySQL database with a user of its own on `localhost`. The password is a secret Kelpy
generates: 32 letters and digits, known only to Kelpy. The model names it, writes `{{secret:name}}` where it goes (a
configuration file, the database user) and never sees its value; Kelpy puts the value in where it writes, and shows
the placeholder in every card, output, log and report. A secret of one conversation found in another, for example
in a log, shows as `[a secret of another conversation]`. Kelpy checks the new user by signing in with it. If a
statement or that check fails, Kelpy looks at what exists and drops what it created: the statements commit one by
one, so a database can exist without its user. An existing user keeps its password. Secrets last until Kelpy stops, unless you keep
them in the vault, encrypted; the secrets you add yourself are used the same way. See
[Files and secrets](Files-and-secrets).

## Plans

With Approval mode Plan, Kelpy first looks at what it needs, then proposes the changes of a task as one plan: each
step is the exact call it will make, with its command or the lines of the file it changes. Steps that would always
ask on their own are marked, and approving the plan approves them too. Once you approve the plan, each call that
matches a step, with the same arguments, runs without asking again, once. A call that is not in the plan asks on its
own, and its card says so. The plan's card shows each step as it is carried out. A plan stays approved in its
conversation: after an interruption, the remaining steps still run without asking.

## Interruptions

A change saves what it is doing as it goes (backing up, writing the file, installing packages). If Kelpy stops in
the middle, the action shows as *Outcome uncertain*, with the step it was in. Kelpy never runs it again by itself;
the model is told to look first before doing it again. Changes Kelpy understands find what is already done and do
not repeat it.

## Commands Kelpy writes

When no built-in look or change does what is needed, Kelpy writes a command: PowerShell 5.1 on Windows, bash on
Linux (sh where bash is missing). The card shows it exactly as it runs, with the folder it starts in and the reason,
and the note that Kelpy cannot check what it does; outside a plan it always waits for *Approve*, in every Approval
mode. With Read-only, Kelpy is told to write only commands that change nothing, but cannot verify it: read the
command before approving it. Secrets are never put into a command.

Each command starts in a new shell in its folder, so a `cd` does not carry over to the next one. A command runs as
the account that started Kelpy, so what needs administrator rights fails unless Kelpy runs elevated (see *Restart as
administrator*). Nothing
can be typed into it, so Kelpy uses options that do not ask. It has no time limit: a backup or an installation takes
as long as it takes, and *Stop* on its card ends it. The programs a command starts end with it, when it ends or is
stopped; a program meant to keep running is started as a service. The command's output is kept up to 256 KiB, like
the built-in looks.

Kelpy's own file reading refuses files that may hold secrets: private keys and certificates with their keys,
`.env` files, `wp-config.php`, password stores, `/etc/shadow`, the Windows registry hives, SSH and GnuPG folders,
and its own `data/` folder. A link to such a file is refused too.

The model is told that the values in these files, and in any file with passwords, keys, tokens or connection
strings, must never reach the AI service:
- **Never**: a command that shows their content.
- **Fine**: a command that shows none of it: whether the file exists, its size, date, permissions, encoding or line
  ends, a hash, or how many lines start with a key's name. A count of lines matching a value is not fine: counts
  asked one after another can spell the value out.
- **Asks in Auto**: a command that names a file Kelpy recognises by its name waits for your approval, for that
  reason, unless you chose *Always approve* for it in the conversation.
- **Changes**: made with the file edit above, never with a command.
- **Your consent does not change this**: when the content itself is needed, Kelpy gives you the command to run
  outside it.

This rule is in what the model is told, not checked by Kelpy: only your approval stops a command that breaks it. Only regular files are read, never folders, named pipes or devices. A folder shows
up to 500 entries, and counts the others up to 10,000.

## Restart as administrator

When an action fails because Kelpy's account lacks administrator rights, the Web UI offers *Restart as
administrator* under it; the System access menu offers it at any time. On Windows, Windows asks for consent in its
own prompt, which may open behind the browser; refused or cancelled, Kelpy goes on as it was. Allowed, Kelpy stops
as it always does (an answer being written is kept as interrupted) and starts again with administrator rights,
without a window, at the same address. The page reloads by itself after a few seconds, still signed in: the access
code, the API keys entered, the ChatGPT sign-in, the secrets and an unlocked vault are as before. They pass from the
old Kelpy to the new one directly, never through a file. A terminal UI that was open closes; `kelpy tui` opens it
again, and `kelpy stop` stops Kelpy.

On Linux and macOS, `sudo` asks for the password in the terminal Kelpy runs in, and the password goes to `sudo`
only. Without a terminal, stop Kelpy and start it with `sudo kelpy`.

The restarted Kelpy answers the same page and the same terminal clients as before: any program running as your
account can reach it, as it could reach Kelpy before, now with administrator rights. Stop it, or start Kelpy again
without them, once the work that needed them is done.

## Command log

<p><img src="images/web-command-log-dark.png" alt="The Command log of a conversation: commands with their exit codes, reads, and a file change with its backup and Restore" width="880"></p>

<details><summary>Light theme</summary>
<p><img src="images/web-command-log-light.png" alt="The Command log of a conversation: commands with their exit codes, reads, and a file change with its backup and Restore, light theme" width="880"></p>
</details>

The terminal button in the top bar opens the Command log beside the conversation: every action in order, with its
time, state, exit code and duration. Commands show as they ran; other actions show as a line in another colour.
Each entry's output opens on a click. The log is kept with the conversation in `data/kelpy.db`. Drag its left edge
to make it wider or narrower; a double click on the edge gives back the usual width. The list of conversations on
the left resizes the same way, and the browser keeps both widths.

- **Restore**, on a file change with a backup, puts the file back as it was before that change. A dialog shows the
  diff first, and the file is written only if it is still as shown; the version replaced is backed up too. This is your own action: it does not depend on the
  conversation's modes, shows in the log as *You*, and the model is told with your next message.
- **Report** downloads the handover report of the conversation, in Markdown: what Kelpy installed, started, created
  and changed, the commands it wrote, what did not complete, the secrets it generated and where they were written
  (never their values), the plans and their steps done, the unexpected changes, and the ports listening now.
- **Export** downloads the operations that succeeded, in order, with their arguments and checks, as JSON. Secrets
  appear as their placeholders. An export describes what was done; it is not a script known to work elsewhere.

The model reads at most about 16 KiB of each output, its beginning and its end; the Command log keeps up to
256 KiB.

## Changed outside Kelpy

After each change it checked, Kelpy records what it left: a file's content, a service's state, whether a package is
installed. It compares the server with these records when it starts, before answers (at most once a minute) and when
you ask. A difference, such as a file edited by hand, shows in the bar *Changed outside Kelpy* above the
conversation, with the diff for a file: the lines with `-` are Kelpy's version, those with `+` what is there now.
The model is told so it can explain it. Kelpy never reverts it by itself:

- *Keep modified file* (*Keep current state* for a service or a package) takes what is there now as expected from
  then on. *Keep all* does it for every difference.
- *Revert to Kelpy's version* writes Kelpy's version of a file again, after a backup, as your own action, only if
  the file is still as its dialog showed it.

A new change by Kelpy replaces its record, and so does a command Kelpy runs: what it changes among the recorded
files, services and packages is recorded as left by that command, not shown as a change made outside Kelpy. Package updates are not differences: Kelpy records that a package is installed, not its
version.

## Memory

Kelpy keeps a memory of the server in its home's `memory/` folder: Markdown pages listed in `MEMORY.md`, which the
model reads with every answer. It reads a page when it needs it, and notes lasting facts (what is installed where and
why, decisions, things to know next time), one dated line at a time; each note shows in the Command log. `server.md`
is Kelpy's own page, written from its records: what it changed and what was changed outside it. Write your own notes
on other pages: an edit of `server.md` shows as a change made outside Kelpy. A page that other accounts could change
is neither read nor written, as Kelpy runs with administrator rights. Secrets never go into the memory.

The memory can be shared by the administrators of the server, each with a Kelpy of their own: see
[Shared memory](Installation-and-first-run#shared-memory). Then `server.md` says whose Kelpy made each change.
