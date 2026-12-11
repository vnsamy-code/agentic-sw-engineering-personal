# 📦 Docker sbx

> ⚠️ **Use at your own risk. This is an ongoing experiment.**
> Nothing in this folder is implemented yet. This README only describes where I'd like it to go. 🚧

This folder is reserved for configuration for [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) (`sbx`), the tool I use to spin up ephemeral, isolated agent sandboxes. The agent profiles in [`../claude/`](../claude/README.md) are what runs inside the sandbox. This folder is for the sandbox itself.

## 🗺️ Plans

I want to add **sbx kit spec files** here, so a throwaway agent sandbox can be started the same way every time. Roughly:

1. **A lean default kit.** Starts Claude Code with the `claude/lean-no-spy.subset.json` profile already applied, so I don't pass flags by hand.
2. **A stricter kit.** The same, with the full deny list (`claude/lean-no-spy.full.json`) and a tighter network policy, for code I don't trust.
3. **Network policy.** A default-deny egress allowlist (package registry, git host, docs) kept next to the kit, since file deny rules alone can't stop a script from reading or sending data.
4. **Secrets handling.** Rely on the sandbox proxy's credential injection and mount no secrets, instead of putting tokens in the agent's environment.
5. **Ephemeral by default.** Kits assume `sbx run --rm`, so nothing persists after the session.

## ❓ Open questions

- What exact format and fields an sbx kit spec uses. I haven't looked at the current spec yet, so I'm not writing one until I've read it.
- Whether and how `sbx` forwards extra arguments (such as `--settings`) to the agent, or whether the profile has to be mounted or baked into the kit.
- How kits should layer on top of the sandbox's own settings without overwriting its auth config.

## 📌 Status

📝 Planning only. No kit specs exist yet. This README will be replaced with real usage notes once they do.
