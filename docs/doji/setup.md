# Set up Doji

Doji needs an AI to answer it. Pick one of two kinds of source: a subscription you already pay for, run through the assistant program installed on your computer, or an API key from a provider. You can switch at any time, and the choice applies to Doji everywhere, including Pine Studio.

![The AI Assistant settings page](/images/settings/ai.png)

## Use a subscription

If you already pay for one of these, Doji can answer through it without an API key. Both are programs you install and sign in to yourself; DegenView starts the one you turn on and reads what it prints. This is available on macOS and Linux, but not on Windows or in the Flatpak.

| | What it is | Install and sign in |
| --- | --- | --- |
| **Claude Code** | Anthropic's own program, answering on a personal Claude Pro or Max plan | [Setup](https://code.claude.com/docs/en/setup), then `claude auth login` |
| **Qoder** | Qoder's command-line assistant, answering on your Qoder plan | [Setup](https://docs.qoder.com/cli/overview), then `qodercli login` |

1. Install the program, or update it with `claude update` or `qodercli update`.
2. In a terminal, sign in with `claude auth login` or `qodercli login`.
3. In DegenView, open **Settings ▸ AI Assistant** and turn on **Use my Claude subscription** or **Use my Qoder subscription**. Each has its own switch, and only the one you turn on answers.

![The two subscription switches, each with its own status](/images/doji/subscriptions.png)

**Check Claude Code** and **Check Qoder** look again and tell you what they found, including which version and where it lives:

| It says | What to do |
| --- | --- |
| **Signed in** | Nothing. You are ready. |
| **Not installed** | Install the program, then check again. **Get Claude Code** or **Get Qoder** opens its setup page. |
| **Not signed in** | Sign in in a terminal, then check again. |
| **Needs an update** | Run `claude update` or `qodercli update`, then check again. |
| **Not your subscription** | Claude Code would not answer straight through a personal Pro or Max plan: it uses a cloud provider, a gateway, an API key, or a Team or Enterprise account. Remove that setup, run `claude auth login` with your personal Claude account, then check again. |

DegenView never sees or keeps either sign-in, and never reads the files holding it. What a subscription may be used for is up to the plan you bought. If in doubt, use an API key instead.

DegenView runs the program with its own tools switched off, so it can only answer Doji and use the chart tools DegenView gives it. It is not your MCP server from Settings ▸ MCP: the link is made for one chat, with a key that lives only while that chat runs.

## Use an API key

1. Open **Settings ▸ AI Assistant** and leave both subscription switches off.
2. Choose a provider: **OpenAI**, **Anthropic**, **Google Gemini**, **DeepSeek**, **xAI Grok**, **Mistral**, **Groq**, **OpenRouter**, **OpenCode** or **OpenAI-compatible** (your own server, for example Ollama or LM Studio).
3. Paste your **API Key**. **Get API Key** opens the provider's page for making one. It is saved as you enter it.
4. Pick a **Model** from the list your key gives. You can also type a name.

For an **OpenAI-compatible** server, also enter its **Server Base URL**. It can start with `https://`, or with `http://` for a server on your own computer or local network: use its IP address (for example `http://192.168.1.6:8080/v1`) or a `.local` name. Over `http://`, your key and messages are not encrypted on that network. A key is optional there.

**OpenCode** is [OpenCode Go](https://opencode.ai/docs/go/), a subscription that gives you models from many makers with one key. Paste a key from your OpenCode workspace. The workspace's privacy settings can block some models. Doji then shows OpenCode's message, which says what to turn on.

On macOS the key goes to the Keychain, on Linux to the system's secret service, and on Windows to Windows Credential Manager. **Remove Key** deletes it.

Only OpenAI, Anthropic, Google Gemini and xAI Grok are sent chart pictures. With the others, Doji works from the numbers.

## Switch from the chat

The line under Doji's title shows who is answering. Click it, and **Answers from** chooses between **API key**, **Claude Code** and **Qoder**. Under **Model**, Claude Code offers **Default model**, **Sonnet**, **Opus** and **Haiku**; Qoder lists the models its own program names, with **Default model** first. A model belongs to the assistant it is named for, so switching away and back finds it again. With an API key, **Change model in Settings…** takes you to the settings page.

![The menu under Doji's title, choosing who answers](/images/doji/engine-menu.png)

## Privacy and cost

- Your messages, and what Doji reads to answer them (prices, drawings, scripts and chart pictures), are sent to the provider you chose, or to your subscription's program. DegenView runs no server in between.
- With an API key you pay the provider for every request, or, with OpenCode Go, use up your plan's allowance. One question can take several calls to the model, so long chats cost more.
- With a subscription, questions count toward your plan's limits. When a plan's limit is reached, Doji says so.
