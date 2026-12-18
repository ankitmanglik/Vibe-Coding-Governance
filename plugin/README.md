# Vibe Coding Governance

Four Claude skills that keep you safe when you build software with AI and don't read the code yourself. Every rule comes from a real, public incident: deleted databases, leaked keys, apps that let strangers see other people's data, and runaway costs.

## The skills

- **safe-vibe-coding**: always-on guardrails. Claude stops and asks before deleting or overwriting anything, keeps secrets out of code and chat, and checks its own work before saying "done".
- **vibe-session-coach**: walks a non-technical person through a calm, structured building session: prepare, plan, build in small steps, check, save and close.
- **vibe-security-review**: a read-only review of an AI-built app for the most common security failures, written so both a technical reviewer and the builder can follow it.
- **launch-readiness**: answers "is this ready to share?" by risk level, and lists only the launch checks that apply to the features your app has.

## Install

In Claude Code, type:

```
/plugin marketplace add ankitmanglik/vibe-coding-governance
/plugin install vibe-coding-governance@vibe-coding-governance-toolkit
```

## What this plugin does and doesn't do

It adds four skills, which are written instructions for Claude. It runs no code, installs no packages, sends no data anywhere, and doesn't change your permission settings.

The full toolkit (policies, procedures, checklists, the incident log, and an optional safety hook) lives at https://github.com/ankitmanglik/vibe-coding-governance.

## Privacy

This plugin collects, stores, and sends no data. See the [privacy policy](PRIVACY.md).

## License

MIT. See LICENSE.
