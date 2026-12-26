# OneCloud

Deploy and operate apps, databases and scheduled jobs on [OneCloud](https://www.onecloud.im) from Claude, ChatGPT and Codex.

The plugin contains the OneCloud connector and three skills: getting started, deploying, and troubleshooting. You can ask for things like:

- "Deploy this folder to OneCloud and give me the URL."
- "Why did my latest deployment fail? Fix it."
- "Add a PostgreSQL database to my project and connect my app to it."
- "Were there any errors in the last hour?"

## Install

In Claude Code:

```text
/plugin install onecloud --marketplace nbase-io/onecloud-plugin
```

For other apps, see the [guide](https://docs.onecloud.im/en/tools/mcp/).

## Sign in

You need a OneCloud account. The first time a tool is used, your browser opens the OneCloud sign-in page, where you choose which permissions to grant. The plugin contains no keys, and your AI app stores the connection. It reaches only projects your account can already use.

Disconnect at any time in the OneCloud console under **Account settings > Connected apps**.

## Tools

The plugin offers the tools needed to deploy and operate apps. It has no tools that make payments, reveal secret values or run shell commands. To use every OneCloud tool, connect `https://dash.onecloud.im/mcp` directly instead; see the [guide](https://docs.onecloud.im/en/tools/mcp/).

## What it sends

Tool calls go to `https://dash.onecloud.im/mcp`. They contain what the task needs, such as project names, settings, and the source files you ask to deploy. Deleting, rolling back, and removing domains or variables need your approval.

## Help

- [Guide](https://docs.onecloud.im/en/tools/mcp/)
- [Support](https://dash.onecloud.im/support)
- [Privacy policy](https://dash.onecloud.im/privacy)
- [Terms of service](https://dash.onecloud.im/terms)
