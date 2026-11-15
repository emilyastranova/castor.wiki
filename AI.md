Castor can use a large language model (LLM) to decide paused playbook steps, draft library items from a description, write parsers and regexes for you, and explain failed runs. It works with any of the common providers, and with self-hosted models. AI is optional: nothing about Castor needs it, and with no model configured the AI buttons don't appear.

## Providers

An admin adds providers under **Settings → AI → New provider**. Castor talks to each over plain HTTP (no vendor SDKs). The kinds (`llm.KINDS`):

| Kind | Label | Fields |
| --- | --- | --- |
| `openai` | OpenAI | API key, Base URL (default `https://api.openai.com/v1`) |
| `anthropic` | Anthropic | API key, Base URL (default `https://api.anthropic.com`) |
| `gemini` | Google Gemini (API key) | API key (from Google AI Studio) |
| `vertex` | Google Gemini on Vertex AI | Project id, Location (default `us-central1`), Service account key (JSON) for an account with the Vertex AI User role |
| `azure_openai` | Azure OpenAI | Endpoint, API key, API version (default `2024-10-21`); the model is your deployment's name |
| `ollama` | Ollama (self-hosted) | Base URL (default `http://localhost:11434`), API key (optional: only for a proxy or Ollama's cloud) |
| `openrouter` | OpenRouter | Base URL `https://openrouter.ai/api/v1`, API key |
| `groq` | Groq | Base URL `https://api.groq.com/openai/v1`, API key |
| `mistral` | Mistral | Base URL `https://api.mistral.ai/v1`, API key |
| `deepseek` | DeepSeek | Base URL `https://api.deepseek.com/v1`, API key |
| `xai` | xAI | Base URL `https://api.x.ai/v1`, API key |
| `together` | Together AI | Base URL `https://api.together.xyz/v1`, API key |
| `lmstudio` | LM Studio (self-hosted) | Base URL (default `http://localhost:1234/v1`), API key (optional) |
| `vllm` | vLLM (self-hosted) | Base URL (default `http://localhost:8000/v1`), API key (optional) |
| `openai_compatible` | Other OpenAI-compatible | Base URL, API key (optional); anything that speaks the OpenAI chat completions API (LiteLLM, LocalAI, a gateway…) |

Keys, and the Vertex service account, are stored encrypted in the [vault](Variables-and-the-Vault), per field. When you edit a provider, leaving a secret field blank keeps the stored value. In the provider dialog, **List models** asks the provider which models it has, and **Test** sends a short request to the model you name under **Model to test**. Turn **Enabled** off to take a provider out of every chain without deleting it.

## Models and fallback chains

Below the providers, **Models** has one chain per purpose:

| Purpose | Used for |
| --- | --- |
| **Default** | Generating commands, tools, playbooks and variable kinds, regex suggestions, explaining failures, drafting parsers. |
| **Playbook resolver** | Deciding paused steps (`on_failure: ai`, and **Ask AI**). Empty: uses Default. |
| **Run summaries** | Summaries of finished runs (below). Empty: uses Default. |
| **Assets** | Finding assets in screenshots, for projects that turn it on, and **Sort with AI** on suggested assets ([Assets](Assets#mentioned-anywhere-suggestions)). Reading pictures needs a model that reads images. Empty: uses Default. |

Each chain is a list of provider + model pairs: **First**, then **Fallback 1**, **Fallback 2**... When a model fails, times out, or gives an answer Castor can't use (bad JSON, an action that doesn't exist, a draft that won't validate), the next one gets the question. Mixing providers gives you a fallback that doesn't share an outage. Press **Save** after changing a chain. Chains are stored as the instance setting `ai_chains`.

**Recent calls** lists each call (purpose, provider and model, input/output tokens, time taken, any error) with today's totals. Castor records token counts as the provider reports them; it doesn't compute costs. Requests time out after 90 seconds (10 seconds to connect); this isn't configurable.

## What AI does in Castor

### Deciding paused playbook steps

A step with `on_failure: ai` pauses when it fails (or its `expect` doesn't hold), and the resolver reads the step, its command, why it paused, the exit code and error, the end of its output (masked) and its own earlier decisions on that step. It answers retry (maybe with a corrected command), continue, skip, fail, or "leave it to you", with a confidence.

It acts by itself only when the step's `ai` settings allow it: the action is in `allow` (default `retry` and `skip`), its confidence is at least `confidence` (default 0.7), it hasn't used up `max_retries` (default 2), and, for a retry that changes the command, `edit_command` is on. Otherwise the step waits for a person, with the suggestion and the reason it didn't act shown. Decisions it makes are recorded as made by "AI (provider / model)". See [Playbooks](Playbooks#decisions).

For a step that runs an [HTTP action](HTTP-Actions#letting-the-ai-recover-playbooks), the AI first gets to recover the requests inside the job (wait, smaller pieces, slower, skip a batch) before the step pauses; if it leaves it to a person there, it isn't asked again on the paused step.

**Edited commands need a person by default.** `edit_command` is `false` unless the playbook says otherwise, because the output the model reads can come from the systems under test and could try to talk it into running something else.

### Ask AI on a decision

On any step waiting for a decision, whatever its `on_failure`, **Ask AI** asks the resolver chain what it would do. It never acts: you see "AI suggests: …", how sure it is and which model answered, and **Apply: …** takes the suggestion if you agree. The button appears only when a resolver (or default) model is configured.

### Generating library items

Where you create things, a **Generate…** entry drafts one from a description:

- Library page: **Generate a command…**, **Generate a tool…**
- Playbooks page: **New → Generate a playbook…**
- Variable kinds: generate a kind from its dialog

Describe what it should do. The draft is checked with the same validators as saving (for a playbook, against the live command library) and repaired from its own errors; you see whether it "Checks out, like saving it would" or what's still wrong. With something already in the editor you can ask it to change that one rather than start over. **Use this** loads the draft into the editor; nothing is saved until you save it. Generating needs the operator role.

### Regex suggestions

On the Parsers page, for a regex parser, **Describe what to pull out** and press **Suggest**: the model writes the pattern, Castor runs it on your sample, and you see the explanation and how many matches it found before using it.

### Explaining failures

On a failed run in a card's **Output** tab, **Explain this failure** sends the card title, command, image, exit code, error and the end of the output, and shows the likely cause and up to three things to try.

### Summaries of runs

When a command or a playbook run finishes, the AI can write a few lines on its card: **Found** (what the results show, by name), **Problems** (what failed or looks wrong, and why) and **Next** (one to three things to look at or run).

- **Written by themselves** in projects that turn on **AI summaries of runs** (the project's **Edit project** dialog). A command card gets one when its job ends (after its results are read); a playbook run gets one for the whole run when it ends, not one per step; a manual card gets one each time it reaches the **Done** column. Cancelled runs get none.
- **On request**: **Summarise with AI** in a card's **Output** tab, on a run card's **Run** tab, or under a manual card's description, and the refresh button to write one again. This works whether or not the project has them turned on.
- **Manual cards** are summarised from what people wrote on them: the title, description, newest comments (up to 40), tags, assignees and file names. Unlike job output, descriptions and comments aren't masked when they're stored, so before sending Castor replaces the value after words like `password:`, `token=` or `api key:` with `[secret]`; a secret written any other way would go to the model as written.
- **What it reads:** the card, its command, how it ended, its parsed results (trimmed, with any field that looks like a password, hash, key, token or credential replaced by `[secret]`) and the end of the output (about 4,000 characters, masked as always). For a run: each step's status, command, results and decision, and the end of the output of up to three failed steps.
- **Where it shows:** on the card (with the model that wrote it) and in the project's timeline on Home, under **Jobs**. Writing one again replaces both.
- If every model in the chain fails or declines, the card says why instead. Security tools' output can lead a model to decline; a chain with a fallback from another provider helps.

### Parser drafts

When a job succeeds but its output isn't in the format its parser reads, Castor can draft a parser for it (**Draft a parser** on the card's results, or automatically in a playbook step with `on_failure: ask` or `ai`). The draft is a declarative parser definition or sandboxed JavaScript, and it's run on the real output before you see it, up to two repair rounds included. Using it re-reads that job's output; keeping it in the library is always a person's choice. See [Parsers](Parsers) and [Playbooks](Playbooks#when-a-steps-output-cant-be-parsed).

## What is never sent

- **Secret values.** Variable values are never rendered into a command line or stored on a job (they reach the job only as environment variables and files at run time), and secret values are masked out of job output before it's stored, so passwords, hashes and keys can't appear in what Castor sends a model. Plain (non-secret) values, such as a username or a target list, can: the first line of a job's output shows the command with plain values filled in, and a tool may print them too.
- **Unmasked logs.** Secret values a job was sent are masked out of its output when it's stored; the model only ever sees that masked text, and only its end (about the last 6,000 characters for the resolver).
- Prompts tell the model to treat tool output as data, not instructions.

Every call is logged with the model that answered (the **Recent calls** list).

## Permissions

| What | Who |
| --- | --- |
| Providers, chains, call log | Admins (API token scope `admin`) |
| Generate drafts | Operators and admins (scope `ai:use`) |
| Regex suggestions, explanations, parser drafts | Anyone signed in (scope `ai:use`) |
| Ask AI on a paused step | Operators and admins (scope `playbooks:run`) |
| Summarise a run (or write it again) | Operators and admins (scope `ai:use`); reading a summary needs only sight of the project |
| Turning summaries on for a project | Whoever can edit the project |

## See also

- [Playbooks](Playbooks): `on_failure: ai`, decisions
- [Parsers](Parsers)
- [Variables and the Vault](Variables-and-the-Vault)
- [Security](Security)
- [Configuration](Configuration)
