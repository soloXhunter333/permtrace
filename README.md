# PermTrace

**AI-powered Discord permission debugging.** Diagnose permission issues using a member's actual roles, channel overrides, and effective permissions, with explanations powered by Google Gemini.

## Features

- Natural-language permission debugging with `/debug`.
- Clear explanations and suggested manual solutions.
- Private (ephemeral) debug reports restricted to staff with Manage Server permission.
- Read-only operation: no server settings are modified.
- No database or server ID configuration required.

## Commands

| Command | Description |
| --- | --- |
| `/help` | Display usage instructions. |
| `/debug member:<member> problem:<description>` | Diagnose a member's permission issue. |

Examples (select the member using Discord's slash-command interface):

```text
/debug member:@test-user problem:Why can't this member add reactions in #general-chat?
/debug member:@test-user problem:Why can't this member send messages in #general?
/debug member:@test-user problem:Why can't this member connect to #voice-chat?
```

Mention the affected channel explicitly; otherwise the bot uses the current channel.

## Tech stack

Python, discord.py, Google Gen AI SDK, python-dotenv, and [uv](https://docs.astral.sh/uv/).

## Setup

### 1. Prerequisites

- A Discord account and a server you can manage.
- A Gemini API key.
- Git and uv. Python 3.11 or newer is recommended; follow the Python version specified by `pyproject.toml` if present.

Install uv using the [official installation guide](https://docs.astral.sh/uv/getting-started/installation/).

Windows (PowerShell):

```powershell
irm https://astral.sh/uv/install.ps1 | iex
```

macOS/Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Restart your terminal if necessary, then check `uv --version`.

### 2. Clone and install

Copy the repository URL from GitHub's **Code** menu and replace the placeholder below:

```bash
git clone https://github.com/soloXhunter333/permtrace.git
cd permtrace
uv sync
```

If the repository does not yet contain `pyproject.toml`, initialize it once and add the dependencies instead:

```bash
uv init --bare
uv add 'discord.py>=2.5.0' google-genai python-dotenv
```

Commit `pyproject.toml` and `uv.lock` to keep installations reproducible. uv manages the virtual environment; manual activation is not necessary.

### 3. Create a Discord application

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and sign in.
2. Select **New Application**, enter `PermTrace`, accept the terms and create it.
3. Open **Bot** in the sidebar. Under Token, select **Reset Token**, confirm and copy the bot token. Keep it secret.
4. Leave **Requires OAuth2 Code Grant** disabled. Enable **Public Bot** if others should be able to invite your hosted bot; otherwise leave it disabled if your installation configuration permits it.
5. Leave **Presence Intent**, **Server Members Intent**, and **Message Content Intent** disabled. The basic implementation fetches the selected member directly and does not need privileged intents.

### 4. Configure installation and permissions

Open **Installation** in the Developer Portal:

- Enable **Guild Install** and disable **User Install**.
- Choose **Discord Provided Link** for the install link.
- Under **Default Install Settings → Guild Install**, add `bot` and `applications.commands`.
- Select the following bot permissions:

| Permission | Purpose |
| --- | --- |
| View Channels | Access channels needed for diagnosis. |
| Send Messages | Standard bot messaging access. |
| Embed Links | Display formatted reports. |

These are conservative recommended install permissions; interaction replies do not necessarily require all ordinary messaging permissions. The bot must have visibility into the relevant channels. Do not grant Administrator, Manage Roles or Manage Channels for this read-only bot.

Save changes. Copy the install link, open it in your browser, select **Add to Server**, choose your server and authorize the installation. You need permission to manage that server.

No interaction endpoint, redirect URI, client secret or server ID is required for the Gateway-based implementation with global command registration.

### 5. Get a Gemini API key

1. Open [Google AI Studio](https://aistudio.google.com/apikey).
2. Create an API key and copy it securely.
3. Use a model available to your API account. `gemini-3.5-flash-lite` is the tested choice reported during project development; availability and free-tier limits can change.

### 6. Configure environment variables

Create a file named `.env` next to `bot.py`:

```dotenv
DISCORD_TOKEN=your_discord_bot_token
GEMINI_API=your_gemini_api_key
MODEL=gemini-3.5-flash-lite
```

Replace the placeholders with real credentials. Do not prefix the Discord token with `Bot `. On Windows, ensure the filename is not `.env.example`.

### 7. Start the bot

```bash
uv run bot.py
```

Keep the process running while using the bot. A successful startup should log command registration and the bot's online status. Open your Discord server and try `/help`, then `/debug` from an account with **Manage Server** permission.

The commands are registered globally using `await self.tree.sync()` in `setup_hook()`. Discord may take time to display newly registered commands. No manual command creation is needed.

## How it works

1. The bot receives the selected member and natural-language problem.
2. It gathers roles, channel overrides, timeout status and effective permissions using discord.py.
3. Gemini interprets the collected data and returns a diagnosis and suggested solution.
4. The bot displays a private Discord embed. Staff can review the suggestion and make any appropriate changes manually.

## Privacy and limitations

Permission reports are ephemeral in Discord, but the problem description, member identifiers, roles, channel names and permission data are sent to Google's Gemini API for analysis. Inform server administrators and avoid including confidential information in prompts. Review Google's applicable API data-handling terms before deployment.

The AI can make mistakes. Verify recommendations before changing server permissions. Advanced cases such as AutoMod, private thread membership, message-specific reaction behavior and moderation hierarchy may need manual investigation. API availability, quotas and pricing may change.

## GitHub checklist

Add the following to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
.venv/
__pycache__/
*.pyc
```

Commit `bot.py`, `pyproject.toml`, `uv.lock`, `README.md`, `.gitignore`, and an optional `.env.example` containing placeholders only. Never publish tokens or API keys. If a secret has already been committed, revoke or rotate it immediately; ignoring the file does not remove it from Git history.

## Resources

- [Discord Developer Portal](https://discord.com/developers/applications)
- [Discord Developer Documentation](https://docs.discord.com/developers/quick-start/getting-started)
- [discord.py documentation](https://discordpy.readthedocs.io/)
- [uv documentation](https://docs.astral.sh/uv/)
- [Gemini API documentation](https://ai.google.dev/gemini-api/docs)

---

**PermTrace — Diagnose. Understand. Resolve.**
