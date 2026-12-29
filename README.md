<a href="https://scubalabs.pages.dev/"><img src="docs/header.png" width="1280" alt="Scuba Labs. The lab mark opens into three layers."></a>

We are an AI lab. We build, train and test AI that does one job well.

[Scuba Labs](https://scubalabs.pages.dev/) · [Work with us](https://scubalabs.pages.dev/#contact)

When a coding agent tells me it fixed a bug, I want to see **the same test fail before the fix and pass after it**. That’s the idea behind [Scuba Replay](https://github.com/scubamount/scuba-replay). A reviewer runs Replay to record both results. It checks the reviewer’s name, not their identity.

## What I check before trusting an agent

**What did the model see?** We pointed Claude Code at a local test server. With the module active, [Scuba Filter](https://github.com/scubamount/scuba-filter) 0.1.3 kept our fake GitHub token out of the requests and saved conversations in all 13 tests. Split or encoded keys can still get through. [See what we tested](https://github.com/scubamount/scuba-filter/blob/43cede617e1ef8415b07eda239cc23a1b0c5f5e6/README.md#what-claude-reads).

**What did it leave for me to review?** We asked LFM3-1.7B whether 200 claims followed from their sources. It got 62 wrong. We set [Scuba Decide](https://github.com/scubamount/scuba-decide#models) cutoffs on 300 separate examples. On the same 200 claims, it returned 136 answers, 8 wrong, and left 64 for review.

[Check a claim](https://scubalabs.pages.dev/research/answer-or-review/#examples) · [Inspect the saved answers](https://scubalabs.pages.dev/research/answer-or-review/v1/decide.json) · [Repeat the comparison](https://github.com/scubamount/scuba-decide/blob/46e2843dcfacd8e4c41a98c5adc56aca388ecde0/examples/README.md)

## Projects you can try

**On the desktop.** [Scubadive](https://github.com/scubamount/scubadive) lets your model see the screen and use the mouse and keyboard. [Watch it work](https://scubamount.github.io/scubadive/). For a Linux guest you can reset, [Scuba OS](https://scubaos.pages.dev/) restores memory and disk from a snapshot. Changes outside the guest remain.

**Between sessions.** [Agent Inflight](https://scubamount.github.io/agent-inflight/) saves unfinished work in a local file. [Scuba Research](https://github.com/scubamount/scuba-research) saves sources and points out repeated results or search limits. [Scuba Cite](https://github.com/scubamount/scuba-cite) flags names and numbers worth checking in the original passage.

**On a gaming PC.** [Scuba Tank](https://github.com/scubamount/scuba-tank) serves a local GGUF model and can unload it when it detects a game in auto mode. [DLSS Version Toolkit](https://github.com/scubamount/dlss-version-toolkit) updates DLSS on Windows and requests per-game presets. The driver can reject a change.

<a href="https://scubamount.github.io/graphics-card/"><img src="docs/graphics-card.png" width="520" alt="Graphics Card: Take a GPU apart. The fans, heat sink and circuit board are separated."></a>
[Take the card apart in your browser](https://scubamount.github.io/graphics-card/) · [Read the simulation code](https://github.com/scubamount/graphics-card)

## Local models and voice

[Model Mesh](https://github.com/scubamount/model-mesh) routes requests through one local address. It can try another model if the first fails, though neither may answer. [Scuba Talk](https://github.com/scubamount/scuba-talk) gives an agent a consistent speaking voice on your Mac.

On [Hugging Face](https://huggingface.co/SCUBALABS), we publish MLX conversions and quantizations of models from [Apodex](https://huggingface.co/apodex/Apodex-1.0-4B-SFT), [WeiboAI](https://huggingface.co/WeiboAI/VibeThinker-3B), [Ornith AI](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B) and [Nanbeige](https://huggingface.co/Nanbeige/Nanbeige4.2-3B).

[Scuba Labs on GitHub](https://github.com/scubalabs) · [Work with us](https://scubalabs.pages.dev/#contact)

The code for each tool is open under its own license. The Scuba Labs name, signs, pictures, films and design are not part of that license.
