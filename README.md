# Awesome SillyTavern

A curated list of SillyTavern frontends, extensions, presets, character card sites, guides and model/API options for roleplay, plus a few ready-to-import sampler presets in [`presets/`](presets/).

The list is neutral: we include what people in the community actually use, whoever runs it. Every link was opened and checked on 2026-12-18. If something is dead or out of date, please open an issue or a pull request (see [CONTRIBUTING.md](CONTRIBUTING.md)).

## Contents

- [Frontends](#frontends)
- [Extensions](#extensions)
- [Presets and sampler settings](#presets-and-sampler-settings)
- [Character card sites and formats](#character-card-sites-and-formats)
- [Guides and wikis](#guides-and-wikis)
- [Models and APIs](#models-and-apis)
  - [Hosted APIs](#hosted-apis)
  - [Run models locally](#run-models-locally)
  - [Finding models](#finding-models)
- [Presets in this repo](#presets-in-this-repo)

---

## Frontends

- [SillyTavern](https://github.com/SillyTavern/SillyTavern) - Self-hosted chat frontend for power users; connects to almost any local or hosted model.
- [SillyTavern Docs](https://docs.sillytavern.app/) - Official documentation covering installation, settings and every built-in feature.
- [SillyTavern Launcher](https://github.com/SillyTavern/SillyTavern-Launcher) - Official scripts that install, update and start SillyTavern and related tools.
- [RisuAI](https://github.com/kwaroran/RisuAI) - Cross-platform chat frontend with its own card format, modules and a built-in card sharing hub.
- [Agnaistic](https://github.com/agnaistic/agnai) - Open-source multi-user roleplay frontend that also runs as a hosted site at [agnai.chat](https://agnai.chat).
- [Text Generation WebUI](https://github.com/oobabooga/text-generation-webui) - Gradio web UI for running local models, often used as a backend for SillyTavern.

## Extensions

- [Extensions overview](https://docs.sillytavern.app/extensions/) - Official list of built-in and installable extensions, and how to install from a Git URL.
- [Summarize](https://docs.sillytavern.app/extensions/summarize/) - Built-in extension that keeps a running summary so long chats fit in a smaller context.
- [Timelines](https://github.com/SillyTavern/SillyTavern-Timelines) - Visual tree of a chat's branches and swipes.
- [Prompt Inspector](https://github.com/SillyTavern/Extension-PromptInspector) - Shows and lets you edit the exact prompt before it is sent; useful for debugging presets.
- [Web Search](https://github.com/SillyTavern/Extension-WebSearch) - Adds web search results to the prompt.
- [Quick Persona](https://github.com/SillyTavern/Extension-QuickPersona) - Switch personas from the chat input bar.
- [Objective](https://github.com/SillyTavern/Extension-Objective) - Gives the character a goal and tracks tasks toward it during the chat.
- [SillyTavern-Content](https://github.com/SillyTavern/SillyTavern-Content) - Official repository of downloadable assets (backgrounds, sample characters and more).

## Presets and sampler settings

- [Common Settings](https://docs.sillytavern.app/usage/common-settings/) - Official explanation of every sampler slider and what it does.
- [Prompt Manager](https://docs.sillytavern.app/usage/prompts/prompt-manager/) - How Chat Completion presets store and order prompts.
- [Default presets](https://github.com/SillyTavern/SillyTavern/tree/release/default/content/presets) - The presets that ship with SillyTavern; a good reference for the file format.
- [Marinara's LLM Hub](https://rentry.org/marinara-spaghetti) - Community-maintained presets and setup notes for several model families.
- [SpicyMarinara/SillyTavern-Settings](https://github.com/SpicyMarinara/SillyTavern-Settings) - The same author's preset files on GitHub.
- [sphiratrioth666 on Hugging Face](https://huggingface.co/sphiratrioth666) - Roleplay presets, templates and character tooling shared on Hugging Face.

## Character card sites and formats

- [Chub](https://chub.ai) - Large community library of character cards and lorebooks, also browsable at [characterhub.org](https://characterhub.org).
- [AI Character Cards](https://aicharactercards.com) - Moderated card library with lorebooks and creator tools.
- [RisuRealm](https://realm.risuai.net) - Card sharing site from the RisuAI project.
- [Character Tavern](https://character-tavern.com) - Card library where you can browse, create and download character cards.
- [PygmalionAI](https://pygmalion.chat) - Open-source roleplay project with a character hub and chat site.
- [Character Card V2 spec](https://github.com/malfoyslastname/character-card-spec-v2) - The card format most frontends read and write.
- [Character Card V3 spec](https://github.com/kwaroran/character-card-spec-v3) - Newer revision of the card format with assets and extra fields.

## Guides and wikis

- [Installation](https://docs.sillytavern.app/installation/) - Official install guide for Windows, macOS, Linux, Android and Docker.
- [API Connections](https://docs.sillytavern.app/usage/api-connections/) - Official overview of every backend SillyTavern can connect to.
- [OpenAI-compatible connections](https://docs.sillytavern.app/usage/api-connections/openai/) - How to point Chat Completion at any OpenAI-compatible endpoint.
- [World Info / Lorebooks](https://docs.sillytavern.app/usage/core-concepts/worldinfo/) - How keyword-triggered lore entries work.
- [Character Design](https://docs.sillytavern.app/usage/core-concepts/characterdesign/) - Official guide to writing card fields.
- [Data Bank](https://docs.sillytavern.app/usage/core-concepts/data-bank/) - Attach documents to a chat for retrieval.
- [Sukino's Findings](https://rentry.org/Sukino-Findings) - Long, well-maintained index of roleplay frontends, models, presets and tips.
- [PygmalionAI Wiki](https://wikia.schneedc.com/) - Community wiki on local models, frontends and roleplay setup.

## Models and APIs

SillyTavern does not include a model. Pick a hosted API or run one on your own machine. Pricing changes often, so check each provider's own pricing page.

### Hosted APIs

- [OpenRouter](https://openrouter.ai) - One API key for hundreds of models from many providers; [model list](https://openrouter.ai/models) shows context size and price per model. Built-in SillyTavern source.
- [DeepSeek API](https://api-docs.deepseek.com/) - Official API for DeepSeek's own models, OpenAI-compatible; keys at [platform.deepseek.com](https://platform.deepseek.com). Built-in SillyTavern source.
- [Mistral AI](https://docs.mistral.ai) - Official API for Mistral's models; keys from the [console](https://console.mistral.ai). Built-in SillyTavern source.
- [Google AI Studio](https://aistudio.google.com) - API keys for Google's Gemini models, with a free tier. Built-in SillyTavern source.
- [Featherless](https://featherless.ai) - Subscription access to a large catalog of open-weight Hugging Face models, including roleplay fine-tunes.
- [Infermatic](https://infermatic.ai) - Subscription API and web chat for open-weight models, with a free plan.
- [Arli AI](https://www.arliai.com) - Subscription inference for open-weight models aimed at unrestricted use.
- [Mancer](https://mancer.tech) - Hosted roleplay-oriented models with an OpenAI-compatible API.
- [AI Horde](https://aihorde.net) - Free, volunteer-run crowd-sourced cluster; queue times vary.
- [SpicyGate](https://spicygate.cc/guides/sillytavern) - OpenAI-compatible API with uncensored chat, image and video models, pay as you go; see the [pricing page](https://spicygate.cc/pricing). (Disclosure: maintained by the same team as this list.)
- [UnleashedAPI](https://unleashedapi.com/sillytavern-setup.html) - OpenAI-compatible API for standard and abliterated open-weight models with 1M context, on monthly plans or pay-as-you-go credits; card or crypto.

### Run models locally

- [KoboldCpp](https://github.com/LostRuins/koboldcpp) - Single-file local runner for GGUF models with a built-in API SillyTavern supports directly.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - The inference engine behind most GGUF tools; ships an OpenAI-compatible server.
- [Ollama](https://github.com/ollama/ollama) - Simple command-line model runner with a local API.
- [LM Studio](https://lmstudio.ai) - Desktop app to download and run local models with an OpenAI-compatible server ([docs](https://lmstudio.ai/docs)).
- [TabbyAPI](https://github.com/theroyallab/tabbyAPI) - Fast OpenAI-compatible server for ExLlama-format models on NVIDIA GPUs.
- [Text Generation WebUI](https://github.com/oobabooga/text-generation-webui) - Loads most model formats and exposes an API.

### Finding models

- [UGI Leaderboard](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard) - Ranks models on how willing they are to answer and on writing ability; handy for picking uncensored models.
- [TheDrummer on Hugging Face](https://huggingface.co/TheDrummer) - Popular roleplay fine-tunes in several sizes.
- [MarinaraSpaghetti on Hugging Face](https://huggingface.co/MarinaraSpaghetti) - Roleplay model merges with recommended settings.

---

## Presets in this repo

Ready-to-import sampler presets, with no URLs or API keys inside. Details and import steps are in [`presets/README.md`](presets/README.md).

| File | Use it for |
|---|---|
| `chat-completion/Roleplay - Balanced.json` | Good default for most hosted chat models |
| `chat-completion/Roleplay - Creative.json` | More varied prose, more surprises |
| `chat-completion/Roleplay - Slow Burn Long Form.json` | Longer, descriptive replies and bigger context |
| `chat-completion/Roleplay - Steady (low temp).json` | Models that wander off or break character |
| `text-completion/Local - MinP DRY.json` | Local models via KoboldCpp, llama.cpp, TabbyAPI |
| `text-completion/Local - MinP DRY XTC Creative.json` | Same, with XTC for less predictable wording |

## License

[CC0 1.0](LICENSE). Use, copy and change anything here, no credit needed.
