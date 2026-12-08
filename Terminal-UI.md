# Terminal UI

In an interactive terminal, `kelpy` shows the terminal UI in place of the start-up lines, beside the Web UI it opens
in the browser. `kelpy tui` opens the terminal UI of the Kelpy already running for this home, from another terminal
or SSH session; closing it leaves Kelpy running. With none running, it starts Kelpy as `kelpy` does. Without a
terminal, such as from cron, Kelpy prints the start-up lines instead.

The terminal UI and the Web UI show the same conversations: a message sent in one shows in the other as the answer
is written. Plans, the Command log, files and secrets are in the Web UI; how Kelpy connects to AI is set up in both.

## Start screen

<p><img src="images/tui-start-dark.png" alt="The start screen: Kelpy's mark beside its name, the version, the server, the AI provider, the Web UI's link, three recent conversations and the message box" width="880"></p>

<details><summary>On a light terminal</summary>
<p><img src="images/tui-start-light.png" alt="The start screen on a light terminal" width="880"></p>
</details>

The start screen shows Kelpy's mark beside its name, the version, the server, the AI provider, the Web UI's link,
what else to know (the code, the home, the account, the vault, over SSH the tunnel command) and the three most recent
conversations. Press 1, 2 or 3 to continue one, Ctrl+R to list them all, or write a message to start a new one.

The Web UI's link is a real link in Windows Terminal and most terminals: Ctrl+click opens it (Cmd+click on macOS).
Ctrl+O opens the Web UI in the browser, signed in, from any screen, and in the classic Command Prompt too, which has
no links. Over SSH neither is offered: the browser would be the server's; use the tunnel command shown instead.

## A conversation

<p><img src="images/tui-conversation-dark.png" alt="A conversation with a plan waiting for approval, and the side panel with the context used, the model and the modes" width="880"></p>

<details><summary>On a light terminal</summary>
<p><img src="images/tui-conversation-light.png" alt="A conversation on a light terminal" width="880"></p>
</details>

Each action Kelpy took shows as one line. What waits for a decision shows whole: the reason, the command or the change,
each step of a plan and why it asks. Ctrl+Y approves it, Ctrl+N denies it, and Alt+Y always approves a command's
reason for the rest of the conversation (see [System access](System-access)); F6 lists what the conversation always
approves, and Enter revokes one. Each of your messages shows the time
it was written; once your last one scrolls out of the top, its first line stays there, marked ↑. The message box at the
bottom shows the conversation's System access and Approval mode; Shift+Tab, F2 and F4 change them (see [System
access](System-access)).

On a terminal 120 columns wide or more, a side panel beside the conversation shows its state: how much of the model's
context the latest answer took, the model, System access, Approval mode, Explanations and what waits for you. Ctrl+B
hides it.

<p><img src="images/tui-narrow-dark.png" alt="A conversation on a narrower terminal, with a header showing the server, the context and the model" width="700"></p>

<details><summary>On a light terminal</summary>
<p><img src="images/tui-narrow-light.png" alt="A conversation on a narrower terminal, light" width="700"></p>
</details>

On a narrower terminal, a header shows the conversation, the server, the context and the model, and Ctrl+B opens
the panel over the conversation; Esc closes it.

<p><img src="images/tui-panel-dark.png" alt="The side panel open over the conversation" width="700"></p>

<details><summary>On a light terminal</summary>
<p><img src="images/tui-panel-light.png" alt="The side panel open over the conversation, light" width="700"></p>
</details>

## Setting up AI

Ctrl+P opens the setup over the conversation: how Kelpy connects to AI, then the service, the key or the sign-in,
and the model, as in [Connecting to AI](Connecting-to-AI). It opens by itself when Kelpy has no AI yet, and when a
ChatGPT or Copilot sign-in has ended or the key is missing, at that question. The side panel's *Model* line names the key.

- **API key**: the steps to get one and the key page, then the key, shown as dots and never kept in the message
  history; paste it with the terminal's paste keys. Then the models the service lists: type to search, or Enter
  uses the name typed.
- **ChatGPT plan**: signing in as the Codex CLI shows the address, a QR code of it and the code to approve on any
  device, a phone included. Signing in as an agent shows the address to open; if the browser cannot reach Kelpy
  afterwards, paste the address it was sent to. Ctrl+O opens an address in this computer's browser, where there is
  one.
- **GitHub Copilot plan**: GitHub.com or GitHub Enterprise, then the way to sign in; the address, a QR code of it and
  the code to approve on any device. Then the plan's models, each with its price in credits.
- **Local model**: Ollama's address, empty for this computer. Where Ollama is missing, Kelpy shows the command it
  would run and installs it once you choose *Install Ollama*; then a model that fits the computer's memory,
  downloaded if needed. Esc hides an installation or a download, which goes on.

<p><img src="images/tui-setup-dark.png" alt="The setup over the start screen: signing in with a ChatGPT plan, the QR code of the address, the address and the code to approve" width="800"></p>

<details><summary>On a light terminal</summary>
<p><img src="images/tui-setup-light.png" alt="The setup on a light terminal: the QR code, the address and the code to approve" width="800"></p>
</details>

Esc goes back one question, and closes the setup from the first; Ctrl+P closes it at any step. Inline, as over SSH,
the setup takes the footer, and what each step explains, such as the QR code, is written into the terminal's
history above it.

## Over SSH

<p><img src="images/tui-inline-dark.png" alt="The terminal UI inline: the start banner and the conversation in the terminal's history, the decision waiting and the status line at the bottom" width="800"></p>

<details><summary>On a light terminal</summary>
<p><img src="images/tui-inline-light.png" alt="The terminal UI inline on a light terminal" width="800"></p>
</details>

Over SSH, or with `--inline`, the terminal UI does not take the whole screen. The start banner and the conversation
are written once into the terminal's own history, where they scroll and copy as any text and stay after Kelpy ends.
Only a footer is redrawn: what is being written, the message box or the decision waiting, and a status line with
the server, the model, the context and the modes. `--fullscreen` takes the whole screen over SSH too.

This applies to an SSH session on the server and to the terminal UI of Kelpy's own SSH server (see
[Remote access](Remote-access)).

## Colours

Kelpy asks the terminal its background and draws in dark or light colours to match; `--theme dark` or
`--theme light` sets it where the terminal does not answer. Where the terminal shows only the 256 colours of the
common palette, as often over SSH, Kelpy's mark is drawn in them; with 16 colours, Kelpy's name shows without the
mark.

## Keys

| Key | Action |
|---|---|
| Enter | Send the message; the first message of a new conversation creates it. While an answer is written, the message waits under it and Kelpy reads it at its next step |
| Shift+Enter, Alt+Enter | Start a new line in the message (Shift+Enter where the terminal tells it from Enter) |
| Up, Down | Bring back the messages sent in the open conversation; Down goes forward again to what you were writing |
| 1, 2, 3 | On the start screen, open that recent conversation |
| Ctrl+R | List the conversations: Enter opens one, `n` starts a new one, Esc goes back |
| Ctrl+O | Open the Web UI in the browser, signed in (not over SSH); in the setup, the address it shows |
| Ctrl+P | Set up how Kelpy connects to AI; close the setup |
| Esc | Stop the answer being written, the messages waiting back in the box; close the panel or the list |
| Tab | Put the suggested next message, shown in grey in the empty box, in the message |
| Ctrl+Y, Ctrl+N | Approve or deny the action waiting for a decision |
| Alt+Y | Approve the command waiting and always approve its reason in the conversation |
| F6 | What the open conversation always approves: Enter revokes one |
| Shift+Tab, F3 | Change the Approval mode of the open conversation |
| F2, F4 | Change System access, Explanations of the open conversation |
| F5 | Turn the suggested next message on or off, for every conversation and interface |
| F7 | Minion mode: off, opens the window that turns it on (`a`, `p` choose what new clients start with); on, goes between its console and the conversations (see [Minion mode](Minion-mode#the-console)) |
| Ctrl+B | Hide or show the side panel; on a narrower terminal, open it over the conversation |
| PgUp, PgDn | Scroll the conversation |
| Ctrl+Q | Quit. The terminal UI that started Kelpy stops it, after asking if an answer is being written |

The line at the bottom shows the keys that apply at the moment, as many as fit.
