# Vibe Coding Governance

Four Claude skills for people building software with AI who don’t read code. The advice draws on [public reports, research and discussions](../incidents/TRACEABILITY.md). You and your reviewer still need to check the results.

## The skills

- **safe-vibe-coding**: always-on guardrails. Claude stops and asks before deleting or overwriting anything, keeps secrets out of code and chat, and checks its own work before saying "done".
- **vibe-session-coach**: walks a non-technical person through a calm, structured building session: prepare, plan, build in small steps, check, save and close.
- **vibe-security-review**: a read-only review of an AI-built app for the most common security failures, written so both a technical reviewer and the builder can follow it.
- **launch-readiness**: answers "is this ready to share?" by risk level, and lists only the launch checks that apply to the features your app has.

## What this plugin does and doesn't do

It adds four skills, which are written instructions for Claude. It runs no code, adds nothing else to your computer, sends no data anywhere, and doesn't change how Claude asks for your permission.

The full toolkit (policies, procedures, checklists, and the incident log) lives at https://github.com/ankitmanglik/vibe-coding-governance.

## Privacy

This plugin collects, stores, and sends no data. See the [privacy policy](PRIVACY.md).

## License

MIT. See LICENSE.
