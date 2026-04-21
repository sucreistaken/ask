# Contributing to ask

Thanks for your interest! This is a tiny single-file Bash project, so contributing is straightforward.

## Reporting issues

Open a GitHub issue with:
- What you ran (the exact command).
- What you expected.
- What actually happened (include stderr).
- Your `bash --version`, `curl --version`, `jq --version`.
- Your provider (Gemini / Groq / OpenAI / ...) — never your API key.

## Proposing changes

1. Fork the repository.
2. Create a topic branch: `git checkout -b feat/short-description`.
3. Make your change. Keep commits small and focused.
4. Run the smoke tests below.
5. Open a pull request describing the motivation and the change.

## Code style

- POSIX-friendly Bash; use `set -euo pipefail`.
- Quote variables (`"$var"`) — always.
- Build JSON with `jq -n --arg ... --arg ...`. Never concatenate strings into JSON.
- Print user-facing errors to stderr with the prefix `ask:`.
- Keep the script free of external dependencies beyond `bash`, `curl`, `jq`.

## Smoke tests (run before opening a PR)

```bash
# 1. Missing env var must fail clearly
unset ASK_API_KEY
./ask "test" || echo "OK: exited $?"

# 2. Argv prompt
export ASK_API_KEY=...   # restore
./ask "say hello in one word"

# 3. Piped stdin
echo "ls -la" | ./ask "explain in one short sentence:"

# 4. Bad API key surfaces a clear error
ASK_API_KEY=bad ./ask "test" || echo "OK: exited $?"
```

## Documentation

- Update `README.md` if you change behavior or add an option.
- Update the "Known limitations" section if you fix one.

## License

By contributing, you agree your contributions will be licensed under the MIT License.
