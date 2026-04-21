# ask

A tiny Bash command-line tool that sends prompts to any OpenAI-compatible chat completions API and prints the reply to stdout.

## Requirements

- `bash`, `curl`, `jq`
- An API key for an OpenAI-compatible provider (Gemini, Groq, OpenAI, OpenRouter, ...)

## Install

```bash
git clone https://github.com/sucreistaken/ask.git
cd ask
chmod +x ask
# optional: put it on your PATH
sudo cp ask /usr/local/bin/
```

## Configuration

`ask` reads three environment variables:

| Variable | Example |
|---|---|
| `ASK_API_URL` | `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions` |
| `ASK_MODEL`   | `gemini-2.5-flash` |
| `ASK_API_KEY` | your provider's API key |

Add them to your shell profile (e.g. `~/.bashrc`):

```bash
export ASK_API_URL="https://generativelanguage.googleapis.com/v1beta/openai/chat/completions"
export ASK_MODEL="gemini-2.5-flash"
export ASK_API_KEY="your-key-here"
```

Other compatible providers, for reference:

| Provider | URL | Example model |
|---|---|---|
| Gemini   | `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions` | `gemini-2.5-flash` |
| Groq     | `https://api.groq.com/openai/v1/chat/completions` | `llama-3.3-70b-versatile` |
| OpenAI   | `https://api.openai.com/v1/chat/completions` | `gpt-4o-mini` |
| OpenRouter | `https://openrouter.ai/api/v1/chat/completions` | `meta-llama/llama-3.3-70b-instruct` |

## Usage

```bash
# All arguments are joined into one prompt
ask "Establishment dates of" "Turkey" "Azerbaijan" "Japan"

# Piped input (stdin) is appended to the argument prompt
cat script.sh | ask "Explain what this Bash script does in simple terms:"

# Argv only
ask "Create a bash one-liner to list files larger than 10MB using ls and awk"

# Stdin only
echo "uname -a output: $(uname -a)" | ask
```

### Handy alias

```bash
alias ask-fix="ask 'Correct any grammatical, spelling, or punctuation errors in the input text. Input text:'"
ask-fix Rhythim
```

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Missing dependency, missing env var, or no prompt provided |
| 2 | API error (non-200 HTTP, missing fields in response, network error) |

## Known limitations

- **No streaming.** The whole reply is buffered, then printed.
- **No conversation history.** Every call is one-shot — previous messages are not remembered.
- **Hard-coded system prompt.** It is fixed to: `"You are a CLI tool. Output plain text only. No yapping. Keep the output concise."` Change the script if you need a different one.
- **No retries.** Rate limits and transient errors fail immediately with exit code 2.
- **Plain-text output only.** No JSON / markdown post-processing.
- **No request timeout flag** — relies on `curl` defaults.

## License

MIT — see [LICENSE](LICENSE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
