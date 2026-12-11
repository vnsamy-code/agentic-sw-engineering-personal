# 🛡️ Claude Code harness

> ⚠️ **Use at your own risk. This is an ongoing experiment.**
> These profiles are a work in progress. Key names, defaults and behavior change between Claude Code versions, and the deny rules are **not** a security boundary. 🚧 Test them in a throwaway environment first. 🧪

Personal Claude Code settings profiles for **ephemeral, throwaway agents**: playgrounds, small TypeScript experiments, spike branches. I'm sharing them in case the ideas are useful for your own setup. They're tuned to my workflow, so treat them as a starting point, not a standard.

## 🎯 Goals

1. **Spend fewer tokens.** Medium effort, capped thinking and output, earlier compaction, and no reads of dependency trees or lockfiles.
2. **Track the latest Sonnet** without pinning a version, using the `sonnet` alias.
3. **Keep the agent away from secrets** and stop it from changing its own config.
4. **Keep Claude credited** as co-author, with no model names and no session links in commits or PRs.

## 📁 Files

| File | What it is |
|---|---|
| `lean.json` | Model, effort, token caps, a small deny list (`node_modules`, lockfiles) and attribution |
| `no-spy-agent-settings.subset.json` | Telemetry off, attribution, and a 26-rule deny list for secrets and self-modification |
| `no-spy-agent-settings.full.json` | Same, with a much longer deny list (251 rules) |
| `lean-no-spy.subset.json` | `lean` + `no-spy subset` in one file. My daily driver. |
| `lean-no-spy.full.json` | `lean` + `no-spy full`, for when I don't trust what I'm pointing the agent at |

`--settings` takes one file, which is why the merged profiles exist. Every file in this folder is a standalone profile.

## ⚡ What's in the lean profile

- `"model": "sonnet"` follows the newest Sonnet alias.
- `"effortLevel": "medium"` works when passed through `--settings`. Claude Code ignores it in `~/.claude/settings.json` for current models.
- `MAX_THINKING_TOKENS`, `CLAUDE_CODE_MAX_OUTPUT_TOKENS` and `BASH_MAX_OUTPUT_LENGTH` set hard ceilings. They are limits, not spend.
- `"autoCompactWindow": 100000` compacts the context earlier.
- Telemetry, error reporting, auto-update and non-essential traffic are switched off through `env`.

## 🤝 Attribution

```json
"attribution": {
  "commit": "Co-Authored-By: Claude <noreply@anthropic.com>",
  "pr": "Authored with Claude",
  "sessionUrl": false
}
```

This keeps the credit and drops the model name and the session link.

## 🚀 Usage

```bash
# from the repo root
claude --settings ./claude/lean-no-spy.subset.json
```

In a sandbox, pass the same flag to the agent. Check how your launcher forwards arguments.

Layer the profile on top of your existing user settings, not instead of them. If your sandbox keeps its auth config (for example an `apiKeyHelper`) in `~/.claude/settings.json`, don't overwrite that file.

## 🚨 Read this before trusting the deny rules

- **They are not a security boundary.** Read and Edit denies cover Claude's built-in file tools and some Bash commands. A script the agent writes and runs (`node -e`, `python -c`) can still read files, and Bash patterns are easy to get around. For real isolation use the OS sandbox, a network allowlist, a scrubbed environment, and don't mount secrets at all.
- **The full list is noisy.** It blocks things like `.vscode`, `.husky`, `.github/workflows` edits and `~/.config` writes. Use the subset for day-to-day work.
- **Some rules may block normal work:** `.env.*` also blocks `.env.example`, and `**/.npmrc` blocks a project `.npmrc`.

## ✅ Verification status

Tested against Claude Code 2.1.345 on Linux:

- All files parse and load with no settings error.
- Read and Edit denies were blocked in canary tests (`.env`, `*.pem`, a fake `~/.ssh` file, `.git/hooks`, `.github/workflows`).
- `Bash(env)` and `Bash(printenv *)` were denied.

Not verified:

- Whether denies apply to Grep and Glob (the build I tested had neither tool).
- The macOS-specific rules.
- A few env var names (`CLAUDE_CODE_MAX_OUTPUT_TOKENS`, `DISABLE_NON_ESSENTIAL_MODEL_CALLS`, `DISABLE_BUG_COMMAND`, `DISABLE_FEEDBACK_COMMAND`) appear in the CLI binary, or on the docs' env-var page, rather than in the settings reference.
- The `attribution` trailer on a real commit.

Key names and behavior change between versions. Check the [official settings reference](https://code.claude.com/docs/en/settings-reference) before relying on any of this.

## 📚 Reference

- [Claude Code settings reference](https://code.claude.com/docs/en/settings-reference): every settings key, env var and permission rule format used in these files.

## 📜 License

Personal use. Share it, adapt it, no warranty.
