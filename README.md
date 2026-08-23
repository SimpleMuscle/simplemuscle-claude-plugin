# Simple Muscle Claude Plugin

Simple Muscle helps Claude design complete workout programmes, review recorded training, progress prescriptions, and swap exercises using the user's real workout data. The plugin combines the Simple Muscle remote MCP connector with planning judgment, safety boundaries, explicit write approval, and an independent programme audit for Claude Code and Cowork.

## Prerequisites

You need a [Simple Muscle](https://simplemuscle.ai) account with AI Connection access enabled.

## Install

### Claude Code

After the plugin is published in Anthropic's directory:

```text
/plugin install simplemuscle@claude-plugins-official
```

For source testing, clone this repository and start Claude Code with:

```bash
claude --plugin-dir ./simplemuscle-claude-plugin
```

### Cowork

Open **Customize → Plugins**, find **Simple Muscle** in the plugin marketplace, and select **Install**. Before directory publication, use the Plugins page's upload option with a ZIP containing this repository's plugin files.

## First run

Run `/simplemuscle:setup`. If prompted, run `/mcp`, select `simple-muscle`, and complete OAuth sign-in. The connector uses OAuth 2.0 and does not require a pasted API token.

## Skills and commands

- `/simplemuscle:setup` — verify OAuth and confirm workout access.
- `/simplemuscle:program-design` — apply adaptable programme structure, volume, progression, exercise-order, deload, and safety principles.
- `/simplemuscle:new-plan <brief>` — design a full plan, audit it, confirm it, and create it with one plan write.
- `/simplemuscle:review <window>` — review adherence and lift history, then propose confirmed next-block changes.
- `/simplemuscle:progress <workout>` — present a before/after progression table and update only approved prescriptions.
- `/simplemuscle:swap <exercise>` — find a movement-pattern substitute and apply the confirmed replacement safely.

The plugin also includes the read-only critic `simplemuscle:program-auditor`.

## Connector and authentication

The remote MCP endpoint is [`https://api.simplemuscle.ai/mcp`](https://api.simplemuscle.ai/mcp). Authentication is OAuth 2.0 with dynamic client registration.

## Limits and safety

Completed workout sessions are read-only and cannot be created, edited, or deleted through the plugin. The plugin does not diagnose injuries, prescribe rehabilitation, or replace qualified medical or exercise professionals; pain, injury, and alarming symptoms trigger a stop-and-refer safety boundary. It does not provide nutrition or supplement guidance.

## Privacy and support

Read the [Simple Muscle privacy policy](https://simplemuscle.ai/privacy). Visit [support](https://simplemuscle.ai/contact) or email [hello@simplemuscle.ai](mailto:hello@simplemuscle.ai).

## License

MIT — see [LICENSE](LICENSE).
