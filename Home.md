<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/kelpy-lockup-horizontal-dark.svg">
    <img src="images/kelpy-lockup-horizontal-light.svg" alt="Kelpy" width="360">
  </picture>
</p>

<p align="center"><strong>AI-powered system administration. One binary. No installation required.</strong></p>

Kelpy is an AI assistant for system administrators, shipped as a single executable. Copy it onto a server, run it,
do the work with it, then stop it: nothing of Kelpy keeps running. To download and start it, run
`curl -fsSL https://kelpy.io/install.sh | sh` on Linux and macOS or `powershell -c "irm https://kelpy.io/install.ps1 | iex"` on
Windows. The runtime, the local server and the Web UI are in one file, with no Node.js, Python, Docker or external
database.

Kelpy runs the Web UI with authenticated access and chats with the model you choose,
with streamed answers and conversations that survive a restart. With your approval it looks at the system and
changes it: files, services, packages and databases through operations it shows first and checks afterwards,
anything else with commands you approve. It keeps a memory of the server and tells you what was changed outside
it. Files you upload are kept on the server for it to use, and passwords it writes are known to the model by name
only, kept across restarts in an encrypted vault if you choose. In a terminal, a terminal UI shows the same
conversations alongside the Web UI.

<p><img src="images/web-conversation-dark.png" alt="The Web UI: a conversation about hardening SSH, with a plan waiting for approval and the conversations in the sidebar" width="880"></p>

<details><summary>Light theme</summary>
<p><img src="images/web-conversation-light.png" alt="The Web UI: a conversation about hardening SSH, with a plan waiting for approval and the conversations in the sidebar, light theme" width="880"></p>
</details>

## Pages

- [Installation and first run](Installation-and-first-run): the install command, the Kelpy home, the first run,
  reaching the Web UI locally or through SSH.
- [Connecting to AI](Connecting-to-AI): a ChatGPT or GitHub Copilot plan, a free online service, an API key or a
  local model.
- [System access](System-access): what Kelpy may look at and change, when it asks, the Command log and the memory.
- [Files and secrets](Files-and-secrets): uploading files, secrets Kelpy uses by name, and the vault that keeps them.
- [Terminal UI](Terminal-UI): the conversations in a terminal, inline over SSH, and its keys.
- [Command line](Command-line): commands and options.
- [Remote access](Remote-access): Kelpy's own SSH server, with each connection approved by you.
- [Minion mode](Minion-mode): this Kelpy's tools used by another Kelpy or an MCP client, with each client approved by you.
- [Security and data](Security-and-data): what Kelpy stores, where, and who can reach it.
- [Troubleshooting](Troubleshooting): messages you may see, and what to do.

## Memory

Kelpy keeps what it knows about a server in the `memory/` folder of its home, as Markdown pages you can read and
edit. The model receives `memory/MEMORY.md` with every answer, reads the other pages when it needs them and notes
lasting facts as it works. `server.md` is written by Kelpy from its records: what it changed, and what was changed
outside it. See [System access](System-access#memory).

Kelpy's memory management is strongly inspired by the [MEM](https://github.com/Ryadel/MEM) project.

## License

Kelpy is licensed under either the Apache License 2.0 or the MIT license, at your option.
