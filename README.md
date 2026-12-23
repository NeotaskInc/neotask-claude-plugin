# Neotask for Claude

![Neotask](.claude-plugin/icon.png)

Run your [Neotask](https://neotask.ai) workspace from Claude. Neotask is where your AI agents work for your companies: they plan, run tasks, build boards and ask you before they do anything that needs your say. With this plugin Claude can check on that work, give your agents new tasks, show what is waiting for your approval and keep watch on what needs you.

## What it adds

- **The Neotask connector**: Neotask's remote MCP server at `https://neotask.ai/mcp`. Its tools cover companies, agents, tasks, runs, boards, approvals and more; the [tool catalog](https://neotask.ai/docs/mcp.md) lists each one with what it reads or changes.
- **Four skills**, which Claude uses when they fit and which you can run yourself:

| Command | What it does |
|---|---|
| `/neotask:connect` | Signs you in to Neotask and reports what the connection can do |
| `/neotask:run-task [what to do]` | Gives one of your Neotask agents a task and starts it |
| `/neotask:approvals [approval id]` | Shows the approvals waiting on you and opens each one in Neotask for you to decide |
| `/neotask:watch [company]` | Shows what changed and what needs you now; `/loop 10m /neotask:watch` keeps checking |

## Add it to Claude Code

The steps are in Neotask's [MCP documentation](https://neotask.ai/docs/mcp.md), under Claude Code.

## Sign in

The first time Claude uses a Neotask tool, run `/mcp`, choose `plugin:neotask:neotask` and choose **Authenticate**, or run `/neotask:connect`. Neotask's sign-in opens in your browser: sign in as yourself, choose the Neotask account Claude works in and whether it may only view or also make changes. Claude never sees your password. You can see what it did and disconnect it at any time in Neotask, under Settings > Connected apps.

You need a Neotask account; [sign up at neotask.ai](https://neotask.ai). Some tools depend on your plan and on the features your account has switched on, and Neotask offers Claude only the tools the connection may use.

## What it sends and where

The plugin contains no code: only this manifest, the connector address and the four skills. Claude talks to one service, `https://neotask.ai/mcp`, over HTTPS with the OAuth sign-in above, and sends it only the tool calls Claude makes for you. Neotask keeps every action in your account's history and applies its own approval rules before agents act. See Neotask's [privacy policy](https://neotask.ai/privacy-policy) and [terms](https://neotask.ai/terms).

## Help

[Neotask support](https://neotask.ai/support) and the [MCP documentation](https://neotask.ai/docs/mcp.md).
