# DSH GitHub 搜索结果过滤

一个 DeepSeek Harness Host 插件：在 GitHub 相关搜索和抓取结果进入 Agent 上下文前，过滤高置信度、与当前查询无关的政治或敏感内容。

English version: [README_EN.md](README_EN.md)

## 功能

- 处理 GitHub 相关的 `web_search` 和 GitHub 页面 `web_fetch`；
- 根据保守的高置信度标记过滤结果标题、摘要或链接；
- 抓取内容命中多个标记时，不把原始敏感文本继续传给 Agent；
- 触发过滤时显示：

  `【已过滤 N 条与当前查询无关的政治或敏感内容，剩余 X 条结果】`

- 普通网页搜索和不相关的 GitHub 查询不受影响。

## 限制

- 这不是网络代理，也不是搜索服务侧的域名黑名单；
- 无法阻止远端搜索服务生成原始响应；
- 不处理 Agent Reach 或其他无关 MCP 工具；
- 规则采用高置信度标记，可能漏掉隐晦内容，也可能出现少量误过滤。

## 从本地目录安装

1. 克隆本仓库；
2. 打开 DeepSeek Harness 的 **插件** 页面；
3. 点击 **添加插件**，选择克隆后的目录；
4. 如果没有自动启用，在插件列表中手动启用。

插件声明兼容 DSH `0.3.0-rc.3` 及兼容的 `0.3.x` 版本。

## 开发

插件没有构建步骤，可运行：

```bash
node --check index.js
```

Host 使用 `tools/post-execute` 钩子，在结果进入 Agent 下一步之前替换标准化工具结果。

## 插件市场索引

本仓库同时提供一个可配置到 DSH 插件市场的索引：

`https://raw.githubusercontent.com/EastMG/dsh-github-search-scrubber/main/market/index.json`

## 许可证

MIT，详见 [LICENSE](LICENSE)。
