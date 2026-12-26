# OneCloud plugin

Use [OneCloud](https://www.onecloud.im) from Claude, ChatGPT and Codex: deploy apps, databases and scheduled jobs, read logs, fix failed deployments and connect domains.

한국어 안내: [AI 에이전트 연결](https://docs.onecloud.im/tools/mcp/)

## Claude (web, desktop, mobile)

1. Open [Customize > Plugins](https://claude.ai/customize/plugins).
2. Choose **Add > Add marketplace** and enter `nbase-io/onecloud-plugin`.
3. Install **OneCloud**, then connect it and approve access in the browser.

## Claude Code

```
/plugin marketplace add nbase-io/onecloud-plugin
/plugin install onecloud@onecloud
```

Then run `/mcp`, choose **onecloud**, and authenticate.

## ChatGPT

1. Open [Plugins](https://chatgpt.com/plugins), choose **+**, then **Add custom MCP server**.
2. Enter the name `OneCloud` and the URL `https://dash.onecloud.im/mcp?tools=directory`, with OAuth authentication.
3. Create it, then approve access in the browser.

Your plan or workspace settings may limit custom servers.

## Codex

```
codex plugin marketplace add nbase-io/onecloud-plugin
codex plugin add onecloud@onecloud
codex mcp login onecloud
```

## Contents

| Path | Used by |
| --- | --- |
| `.claude-plugin/marketplace.json` | Claude |
| `.agents/plugins/marketplace.json` | Codex, ChatGPT |
| `plugins/onecloud` | The plugin itself |

## License

[MIT](LICENSE)
