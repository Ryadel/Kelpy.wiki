<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/kelpy-lockup-horizontal-dark.svg">
    <img src="images/kelpy-lockup-horizontal-light.svg" alt="Kelpy" width="360">
  </picture>
</p>

<p align="center"><strong>AI-powered system administration. One binary. No installation required.</strong></p>

Kelpy is an AI assistant for system administrators, shipped as a single executable. Copy it onto a server, run it,
do the work with it, then stop it: nothing of Kelpy keeps running. The runtime, the local server and the Web UI are
in one file, with no Node.js, Python, Docker or external database.

Kelpy is in early development. It runs the Web UI with authenticated access and chats with the model you choose,
with streamed answers and conversations that survive a restart. It can look at the system it runs on, with your
approval, but does not change it yet: operations with previews, approvals and verification, the server memory and
the terminal UI are planned.

## Pages

- [Installation and first run](Installation-and-first-run): the Kelpy home, the first run, reaching the Web UI
  locally or through SSH.
- [Connecting to AI](Connecting-to-AI): a ChatGPT plan, a free online service, an API key or a local model.
- [System access](System-access): what Kelpy may look at, when it asks, and the Command log.
- [Command line](Command-line): commands and options.
- [Security and data](Security-and-data): what Kelpy stores, where, and who can reach it.
- [Troubleshooting](Troubleshooting): messages you may see, and what to do.

## Memory

Kelpy keeps what it knows about a server in the `memory/` folder of its home, as Markdown files you can read. In
this version the model receives `memory/MEMORY.md`, if present, with every conversation; reading pages on demand,
saving notes and comparing the server with what memory records are planned.

Kelpy's memory management is strongly inspired by the [MEM](https://github.com/Ryadel/MEM) project.

## License

Kelpy is licensed under either the Apache License 2.0 or the MIT license, at your option.
