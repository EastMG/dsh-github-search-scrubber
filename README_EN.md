# DSH GitHub search scrubber

A small Host plugin for [DeepSeek Harness](https://github.com/deepseek-ai/DeepSeek-Harness) that filters high-confidence, unrelated political or sensitive content from GitHub-related search and fetch results before they continue into the Agent context.

中文版本：[README.md](README.md)

## What it does

- Handles GitHub-related `web_search` calls and GitHub-hosted `web_fetch` calls.
- Removes search results whose title, snippet, or URL matches a conservative marker list.
- Replaces contaminated fetched text without exposing the original content.
- Shows a compact notice when filtering happens:

  `【已过滤 N 条与当前查询无关的政治或敏感内容，剩余 X 条结果】`

- Leaves ordinary web searches and unrelated GitHub searches unchanged.

## What it does not do

- It is not a network proxy or a provider-side blacklist.
- It cannot prevent the remote search provider from generating the original response.
- It does not inspect Agent Reach or unrelated MCP tools.
- The marker list is intentionally conservative: subtle political content may be missed, and rare false positives are possible.

## Install from a local checkout

1. Clone this repository.
2. In DeepSeek Harness, open **Plugins** and choose **Add plugin**.
3. Select the cloned `github-search-scrubber` directory.
4. Enable the plugin if it is not enabled automatically.

The bundle declares compatibility with DSH `0.3.0-rc.3` and later compatible `0.3.x` releases.

## Development

The plugin has no build step. Check the Host module with:

```bash
node --check index.js
```

The Host hook is `tools/post-execute`; it replaces the normalized result before the next Agent step sees it.

## Plugin market index

This repository also contains a DSH plugin-market index:

`https://raw.githubusercontent.com/EastMG/dsh-github-search-scrubber/main/market/index.json`

## License

MIT. See [LICENSE](LICENSE).
