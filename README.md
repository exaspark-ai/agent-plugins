# ExaSpark

Build, launch and run websites and Android apps from your coding agent. [ExaSpark](https://exaspark.ai) hosts the project and gives it a database, sign-in, file storage, Stripe payments, its own domain, email, images, video and analytics.

The plugin adds two things:

- **Eleven skills** that teach the agent how to do each job, from the first preview to a rollback.
- **ExaSpark's MCP server**, so the agent can read and change your projects. You sign in once in the browser, and the agent can then do in your projects what you can.

Then ask for what you want: "Put this site online", "Add a sign-up with Google", "Sell a monthly plan for $19", "Why did fewer people order last week?"

## Install

| In | Do this |
|---|---|
| Claude Code | `/plugin install exaspark --marketplace exaspark-ai/agent-plugins` |
| Codex | `codex plugin marketplace add exaspark-ai/agent-plugins`, then `codex plugin add exaspark@exaspark` |
| Antigravity | `agy plugin install https://github.com/exaspark-ai/agent-plugins/tree/main/plugins/exaspark` |
| Cursor | `npx exaspark skill install --host cursor` and `npx exaspark mcp install --host cursor` |
| Claude, ChatGPT and other apps | Add a custom connector with the address `https://builder.exaspark.ai/mcp/all` |

## The command line

Where the agent can run commands, the skills use the `exaspark` command. It sends your code to ExaSpark, checks it, publishes it and does everything else the tools do. `npx exaspark` runs it without installing anything; it needs Node.js 22 or newer and Git.

```sh
npx exaspark auth login
npx exaspark --help
```

## Your data

The agent works with your ExaSpark account and sees what you see. [Your connected agents](https://builder.exaspark.ai/agent/authorize) lists every one that can, and disconnects it.

[Privacy](https://exaspark.ai/privacy) · [Terms](https://exaspark.ai/terms) · [MIT License](LICENSE)
