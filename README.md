<h1 align="center">
    <img src="public/brand/logo-horizontal.png" width="100%" alt="Nanobrowser" /><br>
</h1>

## 🌐 Nanobrowser

Nanobrowser is an open-source AI agent that works in your own browser. Tell it a task in the side panel; it reads the pages, clicks, types and moves between tabs to get it done, and it asks you before it submits, sends, deletes or uploads anything.

## 🔥 Why Nanobrowser?

- **Free.** No subscription and no hidden costs. Use your own API key or a local model, and pay only for what you use.
- **Private.** Everything runs in your browser. Your keys stay in the browser and go only to their own provider. Pages go only to the model you choose. A daily count of users and usage counts are sent without an ID and never include your pages or sites.
- **Flexible LLM.** Choose from many cloud providers, or run a model on your own computer, and switch whenever you like. No lock-in.
- **Open source.** All the code is public, so you can see exactly how it works and change it to fit your needs.

## 📊 Key Features

- **Chat in the side panel**: say what you need in plain words. The agent reads pages, clicks, types and moves between tabs to get it done.
- **Several tasks at once**: each task works in its own tab group, so you can run a few side by side and keep browsing.
- **You choose when it asks**: pick Ask or Auto mode, and set rules for each site (see below).
- **Your choice of model**: cloud or local. Pick the model, and how hard it thinks, for each chat.
- **Images and files**: attach images, text files or a screenshot of the current tab. The agent can also upload your files to a page.
- **Save results**: the agent can save its work, like a CSV table or a Markdown report, to your Downloads folder. Chrome asks you the first time.
- **Shortcuts**: save a prompt you use often and start it by typing `/`. You can give it a start page and a model.
- **Voice input**: speak instead of typing, with OpenAI's or Gemini's voice model.
- **Memory**: tell the agent what to keep in mind in every chat, like who you are or how you like your answers.
- **Long tasks**: when a chat gets long, older steps are summed up automatically so the task can go on. Your own messages are always kept in full.
- **Chat history**: go back to any chat, edit a message and run it again from there, or export the chat as Markdown.
- **Your language and theme**: English, Simplified Chinese or Traditional Chinese, in light or dark.

## 🌐 Browser Support

- **Supported:** Chrome and Edge.
- **Not supported:** Firefox, Safari, and other Chromium-based browsers (Opera, Arc, Brave and others). Nanobrowser may work in them, but they are not tested.

## 🛡️ You decide what the agent may do

| What the agent does | Ask mode (default) | Auto mode |
| --- | --- | --- |
| Read pages, click links, scroll, move between tabs | Goes ahead | Goes ahead |
| Submit, send, delete or upload | Asks you first | Goes ahead |
| Pay, enter a password or code, grant access | Hands the step to you | Hands the step to you |

You can also set a site to **Allow** (go ahead in both modes), **Ask** (ask in both modes) or **Block** (the agent may not use it), in Settings → Permissions.

> [!NOTE]
> **You are always in charge.**
>
> - The agent may not notice every step that needs you. When it does notice one, your settings always apply, and no AI model can change them.
> - The agent reads text on a web page as information, never as orders. This helps against pages that try to trick it (prompt injection), but no protection is perfect.
> - So use sites you trust, keep an eye on the agent, and press **Stop** at any time to take over.

## 🤖 Models

| Kind | Providers |
| --- | --- |
| Cloud | Anthropic, OpenAI, Google Gemini, AWS Bedrock, OpenRouter, xAI Grok, DeepSeek, Mistral, and any OpenAI-compatible endpoint |
| Local | Ollama and LM Studio, and other servers (llama.cpp, vLLM and others) through the OpenAI-compatible provider |

- **A model must support tool calling.** Test models in Settings checks each model and marks the ones that cannot be used.
- **Choose the model and the reasoning effort** in the panel, per conversation. Settings holds the defaults.
- **Vision models** can also take screenshots of the page and read the images you attach.
- **Local models** work best for simple, clear tasks. We currently recommend **Qwen3.8 27B**. Give them a context window of 16k tokens or more. Ollama needs `OLLAMA_ORIGINS` to allow the extension, and LM Studio needs CORS on; the provider card shows how when a request is refused.
- **Voice input** uses OpenAI's or Gemini's voice model with your key from that provider.

## 💡 Try these

> "Summarize this page in a few bullet points."

> "Compare the three laptops I have open and put the prices and specs in a table."

> "Find a portable Bluetooth speaker on Amazon that is water-resistant, under $50, with at least 10 hours of battery."

> "Extract the top 10 headlines from TechCrunch in the last 24 hours and save them as a CSV file."

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Nanobrowser-x64.7z](../../releases) | Run installer → launch Nanobrowser |
| **Linux x64** | [Nanobrowser-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Nanobrowser-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

On first run the welcome page opens and helps you connect a cloud provider or a local model; you can also do it later in Settings → Providers. Click the Nanobrowser icon in the toolbar, or press `Alt+Shift+N`, to open the side panel on the current tab.

## 📄 License

Nanobrowser is licensed under the Apache License 2.0.
