# System access

Kelpy can look at the system it runs on to answer (whether a service runs, which packages are installed, what
listens on a port) and, when you allow it, change it with commands you approve. Two selectors under the message box decide what it may do and when it asks. Both apply to the
open conversation and can be changed at any time; a new conversation starts with Read-only and Ask.

## System access

| Level | Kelpy |
|---|---|
| None | only answers, and gives you the commands to run |
| Read-only | may look at the system; it changes nothing |
| Full | may also change the system, with commands you approve one by one |

What Kelpy reads is sent to the AI service with the conversation. Some free services may use it for training: see
[Connecting to AI](Connecting-to-AI).

## Approval mode

| Mode | What asks |
|---|---|
| Ask | every action, looking included |
| Plan | the commands Kelpy writes; its built-in looks do not ask |
| Auto | the commands Kelpy writes; its built-in looks do not ask |

The mode cannot be chosen with System access None. A command Kelpy writes always asks, in every mode: Kelpy cannot
tell what it does. For now Plan and Auto behave the same.

## Actions

Each time Kelpy looks, the action shows in the answer, where the model asked for it: the exact command, or what is
read for a file or a folder, and the reason the model gave. With Ask it waits for *Approve* or *Deny*; *Switch to
Plan* and *Switch to Auto* change the mode of the conversation and approve the action. Any open page of the
conversation can decide. An action not decided within 30 minutes counts as denied, and the answer goes on.
Setting System access to None denies the actions waiting at once; an approval that arrives after it runs nothing.
While an action runs, its card shows the time it has taken and *Stop*, which ends that action only: the model is
told, and the answer goes on. *Stop* beside the message box ends the whole answer, with the command running or
waiting.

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

## Commands Kelpy writes

When no built-in look gives what it needs, or to change the system with System access Full, Kelpy writes a
command: PowerShell 5.1 on Windows, bash on Linux (sh where bash is missing). The card shows it exactly as it runs,
with the reason, and the note that Kelpy cannot check what it does; it always waits for *Approve*, in every
Approval mode. With Read-only, Kelpy is told to write only commands that change nothing, but cannot verify it:
read the command before approving it.

A command runs as the account that started Kelpy, so what needs administrator rights fails unless Kelpy was started
elevated. Nothing can be typed into it, so Kelpy uses options that do not ask. It has no time limit: a backup or an
installation takes as long as it takes, and *Stop* on its card ends it. The programs a command starts end with it,
when it ends or is stopped; a program meant to keep running is started as a service. The command's output is kept
up to 256 KiB, like the built-in looks.

Kelpy's own file reading refuses files that may hold secrets: private keys and certificates with their keys,
`.env` files, `wp-config.php`, password stores, `/etc/shadow`, the Windows registry hives, SSH and GnuPG folders,
and its own `data/` folder. A link to such a file is refused too. A command Kelpy writes is told not to read them,
but only your approval stops it. Only regular files are read, never folders, named pipes or
devices. A folder shows up to 500 entries, and counts the others up to 10,000.

## Command log

The terminal button in the top bar opens the Command log beside the conversation: every action in order, with its
time, state, exit code and duration. Commands show as they ran; reading a file or a folder shows as a line in
another colour. Each entry's output opens on a click. The log is kept with the conversation in `data/kelpy.db`.

The model reads at most about 16 KiB of each output, its beginning and its end; the Command log keeps up to
256 KiB.
