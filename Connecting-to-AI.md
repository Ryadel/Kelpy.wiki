# Connecting to AI

Kelpy needs a model to talk to. Choose it in the Web UI, which asks on first use (later: the provider menu in the
top bar, *Change provider*), in the terminal UI with Ctrl+P, or with `kelpy provider` in a terminal. The three ask
the same questions in the same order. There are five ways:

| Way | Paid by | Where prompts go |
|---|---|---|
| ChatGPT plan | the ChatGPT plan you already have | OpenAI |
| GitHub Copilot plan | the monthly credits of the Copilot plan you already have | GitHub, and the model's provider through it |
| Free online service | nobody, within the service's limits | the service; some may use them for training |
| API key | per use, to the provider | the provider |
| Local model | your hardware | your network, except Ollama's cloud models |

The choice is saved in `config.toml`. API keys are never written to disk: a key entered in the Web UI or in the
terminal stays in memory until Kelpy stops, and the Web UI and the terminal UI ask for it again at the next start.

In the terminal UI, the setup opens by itself when Kelpy has no AI yet, and again when a ChatGPT or Copilot sign-in has ended
or a key is missing; Esc goes back one question and closes it from the first. The key is shown as dots and never
enters the message history. It is the only way to set up AI over Kelpy's own SSH server, which has no shell for
`kelpy provider` (see [Terminal UI](Terminal-UI#setting-up-ai)).

After the service, choose the model. Kelpy asks the service for its list: the recommended models come first, then
the others; you can also type a model's name.

<p><img src="images/web-provider-dark.png" alt="The provider dialog: a ChatGPT plan, a free online service, an API key or a local model" width="880"></p>

<details><summary>Light theme</summary>
<p><img src="images/web-provider-light.png" alt="The provider dialog: a ChatGPT plan, a free online service, an API key or a local model, light theme" width="880"></p>
</details>

## ChatGPT plan

Answers are paid by your ChatGPT plan, as Codex usage within its limits. There are two ways to sign in:

| | Sign in as Codex CLI | Sign in as an agent |
|---|---|---|
| How | Kelpy shows a short code, with its address and a QR code; you approve it on any device | Your browser opens OpenAI's page, then comes back to Kelpy |
| Registration | none | the first sign-in of each installation registers an app in your ChatGPT account and asks its name |
| Usage | counts as Codex usage, with no limit of its own | shown apart, with a weekly limit if you set one, revocable on its own |
| Limits | uses the Codex CLI's sign-in, not OpenAI's program for apps, and may stop working | after approval the browser must reach Kelpy: through an SSH tunnel, or by pasting the address it shows |
| Suits | starters, servers without a browser, many servers | usage that must be limited or tracked apart |

Signing in as Codex CLI requires sign-in with a code to be enabled in ChatGPT's security settings.

The session ends when Kelpy stops, and Kelpy revokes it. With *Save the sign-in on this computer*, it survives
restarts instead: Kelpy saves what renews it in `data/chatgpt-session.toml`, never an access token, until you sign
out. *Sign out* revokes the session at OpenAI and deletes that file.

As an agent, Kelpy is registered in one ChatGPT account. *Forget registration* lets the next sign-in register
again, with any account; it is refused while a session uses the registration. The app stays in your ChatGPT
account until you remove it there. To reuse a registration on another server without registering again, use
*Download registration file* on one Kelpy and *Upload registration file…* on the other, or run
`kelpy provider --export-agent <FILE>` and `kelpy provider --import-agent <FILE>`. The file holds no secrets.

## GitHub Copilot plan

Answers use the monthly credits of your Copilot plan: Free, Pro, Pro+, Business or Enterprise. Each model has a
price in credits per million tokens read and written, and some models cost none. Once signed in, Kelpy lists the
models your plan offers, with their prices, and the credits used this month. On a plan still billed in premium
requests, each model shows instead how many premium requests one request uses, such as 1× or 10×.

First choose GitHub.com, or GitHub Enterprise with your enterprise's address (`acme.ghe.com`). Then one of two ways
to sign in, both with a short code that you approve on any device, by address or QR code:

| | Sign in as VS Code's Copilot | Sign in with Kelpy's GitHub app |
|---|---|---|
| How GitHub sees it | as VS Code's Copilot extension | as *Kelpy AI*, an app of its own in your GitHub settings |
| Organizations | see VS Code | see Kelpy, and their owners allow it or suspend it |
| Limits | not GitHub's program for apps, and may stop working | an organization may have to allow Kelpy first |
| Suits | starters | organizations, and usage that must be allowed and tracked apart |

Kelpy's GitHub app asks for no permission: it cannot read or change your repositories. Your GitHub sign-in is sent
only to GitHub and to the Copilot address your plan names.

An answer that runs tools calls the model several times, each reading the conversation again: it uses more credits
than a plain answer. When the month's credits are used up, choose an included model, or allow more in GitHub's
Copilot settings if your plan permits it.

The session ends when Kelpy stops. With *Save the sign-in on this computer*, it survives restarts instead: Kelpy
saves what renews it in `data/copilot-session.toml` until you sign out; a sign-in that does not expire, as VS
Code's, is saved itself. GitHub ends a sign-in only from its own settings: *Sign out* forgets it in Kelpy and deletes
that file, and GitHub's *Settings*, *Applications* revokes it everywhere.

## Free online services

Each needs an account and an API key; the Web UI shows the steps and links to the page where the key is created.
Free tiers change often; these terms were checked in October 2026.

| Service | Free tier | Data |
|---|---|---|
| Google Gemini | daily limits shown in AI Studio | outside the EEA, Switzerland and the UK, Google may use prompts and answers to improve its products, and people may read them |
| Groq | about 30 requests per minute and 1,000 per day for each model | not kept by default |
| OpenRouter | models ending in `:free`, within 20 requests per minute and 50 per day (1,000 per day once 10 credits have been bought) | providers that may train on prompts are used only if allowed under Settings, Privacy |
| Mistral | the Experiment plan, with low rate limits; needs a verified phone number | requests may be used to train Mistral's models |

If OpenRouter refuses a free model, check Settings, Privacy: some free models need providers that may train on
prompts.

## API key

| Service | Key |
|---|---|
| Anthropic (Claude) | from the Claude Console; Claude Max, Ultra and Team plans include monthly API credits that pay for it. `ANTHROPIC_API_KEY` is used if set |
| OpenAI | from the OpenAI Platform, billed per use and separate from ChatGPT plans. `OPENAI_API_KEY` is used if set |
| Other service | any service with an OpenAI-compatible API: enter its address, model and key |

In the terminal, `kelpy provider --service <ID> --model <NAME> --key-from <VARIABLE>` reads the key from an
environment variable: see [Command line](Command-line).

## Local model

**Ollama**, on this computer or another one on your network. Leave the address empty for Ollama on this computer
(`http://localhost:11434/v1`), or enter `http://<address>:11434/v1`. Kelpy lists the installed models, suggests
others for the computer's memory and downloads them; in the Web UI a download goes on if you close the dialog. Cloud
models, whose names end in `cloud`, run on ollama.com: their prompts leave your network.

When Ollama is not installed on this computer, *Install Ollama* (or `kelpy provider`) shows the command Kelpy would
run, Ollama's own installer on Linux and winget on Windows, and runs it once you confirm, with its output shown as it
comes; Kelpy then waits for Ollama to answer. On macOS, download it from ollama.com.

Set `OLLAMA_CONTEXT_LENGTH=64000` in Ollama's environment and restart Ollama. Its default context, 4,096 tokens on
computers with less than 24 GiB of graphics memory, is too short for Kelpy: conversations have to be summarised
every few messages.

**Other local server**: LM Studio, llama.cpp, vLLM or another server with an OpenAI-compatible API. Enter its
address and model.

## Conversations

Answers are streamed as they are written and keep going if you close the page; *Stop* interrupts them. Every open
page shows what is done in the others as it happens; a page whose connection drops during an answer follows it again
by itself.

You can write while Kelpy works. A message sent during an answer waits under it, marked *Waiting*, and Kelpy reads it
at its next step: after the results of the actions it is running, or once it answers. The answer ends there and goes
on after your message, so a correction or an addition changes what Kelpy does next. *Edit* puts a waiting message
back in the message box to change it; *Stop* puts back every message still waiting. While the model only writes,
with no actions, there is no step in between: the message is answered as soon as the answer ends.

Once your last message scrolls out of sight, a bar at the top shows it, *Your last message*; select it to go back to
it. On the right edge, a mark for each of your messages shows where it is in the conversation: point at one to read
it, select it to go to it. The mark of the message being answered where you are reading is coloured.

Conversations are stored in `data/kelpy.db`. When a conversation no longer fits what the model can read, the model
summarises its older messages and Kelpy sends the summary with the recent ones. The conversation is kept whole, with
the line *Earlier messages summarised for the model* above the first message the model still reads in full.

Answers are concise; turn on *Explanations* under the message box for a conversation where you want each step
explained in plain words: what it does and why, what to expect, and how to check it worked. The answer stays concise,
and each explanation shows in a panel under its step; *Close explanations* under the answer folds them all. Every
code block and panel has its own *Copy*, and *Copy* under an answer takes it whole, in Markdown.

When an answer ends, Kelpy asks the model for the message you would likely send next and shows it in grey in the
empty message box, in the Web UI and in the terminal UI. Tab puts it in the box for you to send. In the Web UI,
the suggestion returns when you clear the message box. It never suggests deleting, stopping or overwriting
something unless the conversation was already heading there. Each suggestion is one more request to the model,
so it counts toward a plan's usage or an API key's cost.
*Suggest the next message* in the menu at the top right turns it off or on for every conversation and interface, as
do F5 in the terminal UI and `enabled` under `[suggestions]` in `config.toml`.

While an answer is written, the Web UI shows a short passage of lore above the message box: a creature from the
world's folklore or from the Internet's own, with its source, a new one every 12 seconds (it waits while the pointer
is on it). Its × hides it until that answer ends; the crossed eye turns it off in that browser, and *Show lore while
Kelpy thinks* in the menu at the top right turns it back on. The band adjusts its height to each passage, with a
gentle transition that respects reduced-motion preferences, and steps aside while an action waits for your approval.

<p><img src="images/web-thinking-dark.png" alt="An answer being prepared: Thinking… under the question, and a passage of lore with its source above the message box" width="880"></p>

<details><summary>Light theme</summary>
<p><img src="images/web-thinking-light.png" alt="An answer being prepared: Thinking… under the question, and a passage of lore with its source above the message box, light theme" width="880"></p>
</details>
