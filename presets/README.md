# Presets

Sampler presets for SillyTavern. None of the files contain a URL, API key or proxy setting, so they are safe to share and SillyTavern will not show the "contains proxy settings" warning when you import them.

There are two kinds, and they go into different places in SillyTavern:

- **`chat-completion/`** for the **Chat Completion** API type: hosted APIs and any OpenAI-compatible endpoint (OpenRouter, DeepSeek, Custom OpenAI-compatible, and so on).
- **`text-completion/`** for the **Text Completion** API type: local backends such as KoboldCpp, llama.cpp server, TabbyAPI and Text Generation WebUI.

Not sure which one you use? Open **API Connections** (the plug icon). The first dropdown says either *Chat Completion* or *Text Completion*.

## Import a Chat Completion preset

1. Download the `.json` file. The file name becomes the preset name.
2. Open **AI Response Configuration** (the sliders icon on the left).
3. Next to the preset dropdown at the top, click **Import preset** and pick the file.
4. Select the new preset in the dropdown.

What changes on import:

- Only the keys in the file change: temperature, top_p, frequency and presence penalty, context size, response length, streaming and the **Main Prompt**. Your other prompts, prompt order and connection stay as they were.
- `{{char}}` and `{{user}}` in the Main Prompt are SillyTavern macros. Leave them as they are.

| Preset | temperature | top_p | freq / presence | context | max reply |
|---|---|---|---|---|---|
| Roleplay - Balanced | 0.9 | 0.95 | 0.2 / 0.1 | 24k | 500 |
| Roleplay - Creative | 1.05 | 0.95 | 0.3 / 0.2 | 24k | 600 |
| Roleplay - Slow Burn Long Form | 0.85 | 0.92 | 0.25 / 0.15 | 32k | 800 |
| Roleplay - Steady (low temp) | 0.7 | 0.9 | 0.15 / 0.05 | 16k | 400 |

Some providers or models ignore `frequency_penalty` / `presence_penalty`, or reject temperatures above 1.0. If you get a 400 error right after importing, lower the temperature to 1.0 or set the penalties to 0.

### Why these numbers

- **Temperature around 0.9** gives varied prose that still follows the card. Go up if replies feel samey, down if the model wanders off.
- **A small frequency penalty** stops the one pet phrase that otherwise shows up in every reply.
- **Context 16k-32k** is enough for most chats. Most hosted APIs re-send (and bill) the whole context on every reply, so a giant window gets slow and expensive. Use the Summarize extension instead.
- **Reply length 400-800 tokens** is about one solid turn. Longer replies drift more.

### If the model writes your lines

Add your persona name as a stop string: **AI Response Configuration -> Custom Stopping Strings** -> `["\nYourName:"]`.

## Import a Text Completion preset

1. Connect to your local backend with API type **Text Completion**.
2. Open **AI Response Configuration** (the sliders icon).
3. Click **Import preset** next to the preset dropdown and pick the file.
4. Select it in the dropdown.

These are full preset files based on SillyTavern's built-in *Universal-Light*, so every slider is set:

- **Local - MinP DRY**: temperature 1.0, Min P 0.05, DRY repetition penalty 0.8, plain repetition penalty off. A safe default for most modern local models.
- **Local - MinP DRY XTC Creative**: temperature 1.15, Min P 0.03, DRY 0.8, XTC (threshold 0.1, probability 0.5) to cut the most predictable word choices.

DRY and XTC need a backend that supports them (recent KoboldCpp, llama.cpp, TabbyAPI and Text Generation WebUI do). If yours does not, they are simply ignored.

Remember to also pick the right **Context Template** and **Instruct Template** for your model in **Advanced Formatting** (the "A" icon). Samplers do not fix a wrong template.

## Sharing your own presets

Before sharing a preset you exported yourself, open it in a text editor and check that `reverse_proxy`, `proxy_password`, `custom_url` and any key fields are empty.
