# 🧑‍💻 Cline Bangla

**Bangla rules for your AI coding assistant in VS Code — it talks Bangla, works in small steps, never fakes code.**

## ✨ Features

- `.clinerules` — project rules in Bangla. Cline reads `.clinerules` files automatically (VS Code extension, JetBrains plugin and CLI) and follows them in every task.
- Bangla conversation, small steps, no placeholder code, no secrets in code, ask before adding libraries.

## 🚀 How to use

1. Install Cline from the VS Code Marketplace (`saoudrizwan.claude-dev`) or the JetBrains Marketplace.
2. Copy `.clinerules` into your project's root folder.
3. Open Cline in VS Code and write your task in Bangla — it will answer in Bangla and explain each change in Bangla, while keeping code and comments in English.

## ⚠️ Honest limits

- The rules apply per project — the file must sit in the project's root folder to be picked up.
- The model and provider key come from your own Cline setup; this repo only adds the Bangla rules, not the model.
- Rules guide the assistant — they cannot guarantee it never makes a mistake. Review every change.

## 🇧🇩 বাংলা

**ক্লাইন বাংলা — VS Code-এ বাংলায় এআই কোডিং।**

- `.clinerules` ফাইলটা প্রজেক্টের রুটে রাখলেই ক্লাইন বাংলায় কথা বলবে
- ছোট ছোট ধাপে কাজ করে, ফাঁকা কোড দেয় না, লাইব্রেরি যোগ করার আগে জিজ্ঞেস করে
- কোড আর কমেন্ট ইংরেজিতেই থাকে, ব্যাখ্যা বাংলায়

## 🔗 Related repos

Most repos in this cluster are lightweight wrappers and guides around existing local-LLM tools — they add Bangla prompts, configs and start scripts, not a new model or app. Each one covers a different tool, so pick the one that matches how you want to run a local model.

**Run a model:**

- [jan-bangla](https://github.com/tunnabri-ops/jan-bangla) — Offline Bangla AI chat (Jan) — small-model presets in `models.json` and Bangla prompts
- [textgen-bangla](https://github.com/tunnabri-ops/textgen-bangla) — Bangla assistant character and start scripts for the text-generation-webui chat app
- [llama-cpp-bangla](https://github.com/tunnabri-ops/llama-cpp-bangla) — Bangla terminal chat and a local OpenAI-compatible API server with llama.cpp
- [ollama-bangla](https://github.com/tunnabri-ops/ollama-bangla) — Bangla model (`Modelfile` from `qwen2.5:7b`) and terminal chat for Ollama
- [vllm-bangla](https://github.com/tunnabri-ops/vllm-bangla) — GPU vLLM server (`serve-bangla.sh`) and a stdlib-only Python client for Bangla Q&A
- [open-webui-bangla](https://github.com/tunnabri-ops/open-webui-bangla) — Bangla web chat (Open WebUI) on Docker with Ollama and 3 starter Bangla prompts
- [libre-webui-bangla](https://github.com/tunnabri-ops/libre-webui-bangla) — Bangla web chat (Libre WebUI) with local Ollama plus Groq, OpenRouter, Gemini, Mistral and DeepSeek
- [lobe-chat-bangla](https://github.com/tunnabri-ops/lobe-chat-bangla) — Self-hosted Bangla chat (LobeChat) with 6 ready Bangla assistants
- [anythingllm-bangla](https://github.com/tunnabri-ops/anythingllm-bangla) — Chat with your own documents in Bangla (AnythingLLM + local Ollama)
- [continue-bangla](https://github.com/tunnabri-ops/continue-bangla) — Bangla-first AI coding assistant config, prompts and rules for VS Code (Continue)
- [aider-bangla](https://github.com/tunnabri-ops/aider-bangla) — Bangla terminal pair-programming config (Aider + local Ollama coder model, auto-commit off)
- [langchain-bangla](https://github.com/tunnabri-ops/langchain-bangla) — Bangla chat app with conversation memory and a Bangla summariser (LangChain + Ollama)

**The original Bangla LLM work in this org:**

- [llm-bd](https://github.com/tunnabri-ops/llm-bd) — a Bangla language model built from scratch (64M parameters, PyTorch), with its own pretraining and fine-tuning data — the model-building work behind this cluster of guides and wrappers.
## 📄 License

MIT — use it however you like.
