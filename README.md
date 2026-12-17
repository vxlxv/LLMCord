# LLMCord

**Run AI directly inside Discord.**

LLMCord is a Python-based Discord bot that lets you use AI models from your Discord server. Choose how you want to connect: run models locally with Ollama, use an API key, or connect through supported account-based tools such as Codex- or Antigravity-style integrations.

No separate API key is needed for local Ollama or supported account-based authentication.

<p align="left">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=vxlxv.LLMCord" alt="Repository views">
  <img src="https://img.shields.io/github/last-commit/vxlxv/LLMCord" alt="Last commit">
  <img src="https://img.shields.io/github/commit-activity/m/vxlxv/LLMCord" alt="Commit activity">
  <img src="https://img.shields.io/github/stars/vxlxv/LLMCord?style=flat" alt="GitHub stars">
  <img src="https://img.shields.io/github/forks/vxlxv/LLMCord?style=flat" alt="GitHub forks">
  <img src="https://img.shields.io/github/issues/vxlxv/LLMCord" alt="Open issues">
</p>

---

## What is it?

LLMCord connects a Discord bot to an AI backend. Once configured, you can interact with AI from Discord instead of switching between different applications.

The idea is simple: use the AI setup you already have, connect it to your bot, and chat from your server.

## Supported backends

| Backend | What it does |
|---|---|
| **Ollama** | Run models locally on your own machine. |
| **API providers** | Connect using a provider's API key. |
| **Account-based tools** | Use supported integrations such as Codex- or Antigravity-style authentication without entering a separate API key. |

The backend you use is up to you. You don't need to use a paid API if you prefer running a local model.

## Features

- AI conversations directly through Discord.
- Python-based and self-hostable.
- Support for local models through Ollama.
- Support for API-key-based providers.
- Support for account-based authentication integrations.
- Uses your own Discord bot token.
- Choose the backend that fits your setup.

## Getting started

### Requirements

- Python installed.
- A Discord bot and its token.
- An AI backend: Ollama, an API provider, or a supported account-based integration.

### Installation

Clone the repository:

```bash
git clone https://github.com/vxlxv/LLMCord.git
cd LLMCord
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

**Windows**

```bash
.venv\Scripts\activate
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### Configuration

Create your configuration using the project's example config or the format expected by LLMCord.

You'll need to provide:

- Your Discord bot token.
- Your selected AI backend.
- Any backend-specific settings, such as a local Ollama address or API key.

For account-based integrations, follow the authentication instructions for the integration you're using.

**Keep your Discord bot token and API keys private.** Never commit them to GitHub or share them publicly.

### Running LLMCord

Start the bot using the project's Python entry point:

```bash
python bot.py
```

Once connected, the bot should appear online in your Discord server.

## Project structure

The project is written in Python. Its exact structure may change as development continues.

```text
LLMCord/
├── bot.py
├── requirements.txt
├── README.md
└── ...
```

## Security

Your Discord bot token grants access to your bot. Treat it like a password.

- Store credentials in environment variables or a local config file.
- Keep secrets out of commits.
- Don't share your tokens in screenshots, logs, or support requests.
- Only grant the bot the Discord permissions it actually needs.

## Contributing

Contributions, bug reports, and suggestions are welcome.

1. Fork the repository.
2. Create a branch for your changes.
3. Make and test your changes.
4. Open a pull request with a description of what you changed.

## Issues

Found a bug or have an idea? Open an issue on the [GitHub Issues page](https://github.com/vxlxv/LLMCord/issues).

---

<p align="center">
  <b>LLMCord</b><br>
  AI in Discord, using the backend you choose.
</p>
