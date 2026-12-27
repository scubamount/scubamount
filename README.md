<a href="https://scubalabs.pages.dev/"><img src="https://raw.githubusercontent.com/scubamount/scuba-labs/main/design-system/templates/scuba-labs/github-header.png" width="1280" alt="Scuba Labs"></a>

I maintain the tools here at [Scuba Labs](https://github.com/scubalabs), an independent AI and software security lab. We train models and analyze software vulnerabilities.

When a coding agent tells me it fixed a bug, I want to see **the same test fail before the fix and pass after it**. That’s the idea behind [Scuba Replay](https://github.com/scubamount/scuba-replay). A second agent runs the test and leaves a record of both results.

## What I check before trusting an agent

**What did the model see?** We pointed Claude Code at a local test server. [Scuba Filter](https://github.com/scubamount/scuba-filter) masked test keys when file reads succeeded, but attachments and failed commands still exposed them. [Here’s what reached the server](https://github.com/scubamount/scuba-filter/blob/dffe4507ece5aa6cf20982aab14525e5879b3344/README.md#what-claude-reads).

**What did it leave for me to review?** We asked LFM3-1.7B whether 200 claims followed from their sources. It got 62 wrong. We set [Scuba Decide](https://github.com/scubamount/scuba-decide#models) cutoffs on 300 separate examples. On the same 200 claims, it returned 136 answers, 8 wrong, and left 64 for review.

[Try a claim](https://scubalabs.pages.dev/#scuba-decide) · [Inspect the saved answers](https://github.com/scubamount/scuba-labs/blob/092f58d91e44561425340b6820ae9be05fc12c4d/site/decide.json) · [Repeat the comparison](https://github.com/scubamount/scuba-decide/blob/46e2843dcfacd8e4c41a98c5adc56aca388ecde0/examples/README.md)

## Projects you can try

**On the desktop.** [Scubadive](https://github.com/scubamount/scubadive) lets your model see the screen and use the mouse and keyboard. [Watch it work](https://scubamount.github.io/scubadive/). For a Linux guest you can reset, [Scuba OS](https://scubaos.pages.dev/) restores memory and disk from a snapshot. Changes outside the guest remain.

**Between sessions.** [Agent Inflight](https://scubamount.github.io/agent-inflight/) saves unfinished work in a local file. [Scuba Research](https://github.com/scubamount/scuba-research) saves sources and points out repeated results or search limits. [Scuba Cite](https://github.com/scubamount/scuba-cite) flags names and numbers worth checking in the original passage.

**On a gaming PC.** [Scuba Tank](https://github.com/scubamount/scuba-tank) serves a local GGUF model and can unload it when it detects a game in auto mode. [DLSS Version Toolkit](https://github.com/scubamount/dlss-version-toolkit) updates DLSS on Windows and requests per-game presets. The driver can reject a change.

<a href="https://scubamount.github.io/graphics-card/"><img src="https://raw.githubusercontent.com/scubamount/scuba-labs/main/design-system/templates/graphics-card/github-header.png" width="520" alt="Graphics Card: take a GPU apart in your browser and simulate how it heats up."></a>

[Take the card apart in your browser](https://scubamount.github.io/graphics-card/) · [Read the simulation code](https://github.com/scubamount/graphics-card)

## Local models and voice

[Model Mesh](https://github.com/scubamount/model-mesh) routes requests through one local address. It can try another model if the first fails, though neither may answer. [Scuba Talk](https://github.com/scubamount/scuba-talk) gives an agent a consistent speaking voice on your Mac.

On [Hugging Face](https://huggingface.co/SCUBALABS), we publish MLX conversions and quantizations of models from [Apodex](https://huggingface.co/apodex/Apodex-1.0-4B-SFT), [WeiboAI](https://huggingface.co/WeiboAI/VibeThinker-3B), [Ornith AI](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B) and [Nanbeige](https://huggingface.co/Nanbeige/Nanbeige4.2-3B).

[Lab website](https://scubalabs.pages.dev/) · [Scuba Labs on GitHub](https://github.com/scubalabs) · [Contact Scuba Labs](https://scubalabs.pages.dev/#contact)
