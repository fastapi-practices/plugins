# 插件市场数据

`plugins-market.json` 由 `marketplace/collect.ts` 生成，供文档站点 <https://github.com/fastapi-practices/fastapi_best_architecture_docs> 的插件市场页面在运行时读取。

## 数据来源

1. 本仓库的 `plugins-data.json`（PR 合入方式收录的官方插件）
2. GitHub 上带有 `fba-plugin` 主题或同名标签的仓库（无需 PR 即可收录）

## 生成方式

```bash
pnpm collect:marketplace
```

需要 `GITHUB_TOKEN` 环境变量。[采集工作流](https://github.com/fastapi-practices/plugins/actions/workflows/collect-marketplace.yml) 计划在每小时第 11 分钟执行。插件清单、采集脚本或工作流变更时也会触发采集，支持手动运行。

只有市场数据或收录状态变化时才会提交。`generatedAt` 记录市场数据上次更新的时间，最近一次采集时间和结果请查看工作流运行记录。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `plugins-market.json` | 站点读取的市场数据，包含插件信息与仓库统计（stars、许可证、更新时间、收录时间） |
| `marketplace-state.json` | 采集状态，保存每个插件的首次收录时间，丢失会导致上架时间被重置 |

## 字段结构

```jsonc
{
  "generatedAt": "2026-11-14T08:00:00.000Z",
  "validTags": ["auth", "storage", "notification"],
  "plugins": [
    {
      "plugin": { "summary": "S3", "version": "0.0.4", "description": "...", "author": "wu-clan", "tags": ["storage"] },
      "git": { "path": "plugins/s3", "url": "https://github.com/fastapi-practices/s3.git", "branch": "master" },
      // registry 为官方仓库收录，marked 为主题/标签收录
      "source": "registry",
      "stats": { "stars": 4, "forks": 2, "watchers": 1, "license": null, "updatedAt": "...", "listedAt": "..." }
    }
  ]
}
```
