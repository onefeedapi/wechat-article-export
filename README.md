# 微信公众号历史文章目录批量导出 CSV 和 Markdown · Export a WeChat Official Account article index to CSV and Markdown

[中文教程](README.zh-CN.md) · [English guide](README.en.md)

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=readme_zh&capability=wechat_mp.accounts.articles.list) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=readme_zh) · [Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=readme_en&capability=wechat_mp.accounts.articles.list) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=readme_en)

| 中文接口文档 | API reference |
|---|---|
| [微信公众号账号搜索](https://onefeedapi.com/zh/apis/wechat_mp/accounts/search/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=reference_zh) | [WeChat Official Account name search](https://onefeedapi.com/apis/wechat_mp/accounts/search/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=reference_en) |
| [微信公众号文章列表](https://onefeedapi.com/zh/apis/wechat_mp/accounts/articles/list/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=reference_zh) | [WeChat Official Account articles](https://onefeedapi.com/apis/wechat_mp/accounts/articles/list/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=reference_en) |

按公众号 ID 翻页，导出标题、链接和时间，不含正文。按名称搜索时请留意搜号按条收费，示例单次上限可能拒绝搜号。

Export an article index, not article bodies. Account lookup can cost up to $1.20. Review pricing before increasing caps.

也可以用 --query NAME 替换来源参数，搜索首页后按编号选择一个结果。搜索会单独计费。Use --pick N for an explicit 1-based selection. Pages are limited per run. The CSV survives interruption.

```sh
python3 export.py --demo --out offline
python3 export.py --dry-run --id ACCOUNT_ID --max-price 0.02 --max-budget 0.10 --max-pages 5
```

**Live mode · 真实模式** — Install `python3 -m pip install onefeedapi`, set `ONEFEED_API_KEY` in your environment, replace example values and change `--dry-run` to `--live`. Use a new output directory for each run. The estimate is a ceiling, not a quote. The server can reject low caps. Successful empty pages may use credits. Failed requests are free.

默认不联网。单次上限与本次运行的总预算均以美元计。剩余额度不足单次上限时提前停止。超时或回执异常不自动重试，重跑前请先核对账单。旧版 report.py 命令独立于新版预算控制。

<!-- task-install -->

## 导出后检查缺页 · Audit the archive before sharing it

[查看技能说明 · Review instructions](https://github.com/onefeedapi/skills/tree/main/wechat-article-archive)

```sh
npx skills add onefeedapi/skills --skill wechat-article-archive
```

仅用本地记录。三行链接依次为 A、A、B，只有 A 有正文。分别列出唯一文章数、可导出全文数和缺失清单，不自动补抓。

Given links A, A and B with text only for A, keep two unique index entries and one complete article. Mark B as missing. Do not fetch it automatically.

<details>
<summary>其他任务 · Choose one command</summary>

[微信公众号原文核查 · wechat-claim-check](https://github.com/onefeedapi/skills/tree/main/wechat-claim-check)

`npx skills add onefeedapi/skills --skill wechat-claim-check`

[公众号修订与转载核对 · wechat-reissue](https://github.com/onefeedapi/creator-desk/tree/main/wechat-reissue)

`npx skills add onefeedapi/creator-desk --skill wechat-reissue`

</details>

<!-- /task-install -->

## WeChat article index to CSV

公众号文章目录导出。输入一个或多个已保存的文章列表响应，按文章编号或链接去重，同一篇保留第一次出现的记录。仅导出标题、时间和链接，不下载正文。 Export a deduplicated article index from saved public account pages.

## Offline demo · 离线运行

Python 3.9+ with the standard library. Uses synthetic records by default. No API key or network access.

```sh
python3 -m unittest
python3 report.py --out demo.csv
```

## Saved responses · 使用已有响应

Save each successful API JSON response as a separate UTF-8 file containing data.items. Keep private data outside version control. Existing output files are never overwritten.

```sh
python3 report.py private/page1.json private/page2.json --out result.csv
```

[OneFeedAPI Console](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&capability=wechat_mp.accounts.articles.list) · [wechat_mp.accounts.articles.list](https://onefeedapi.com/zh/apis/wechat_mp/accounts/articles/list/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export)

脚本不发起请求。获取新数据可能按页计费，请先核对[价格](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export)。

**[公众号历史文章目录导出](https://onefeedapi.com/zh/guides/wechat-official-account-articles/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=field_note)**

先用 CSV 检查日期范围与重复链接，再把 Markdown 目录交给编辑。两种文件都只提供索引，不包含文章正文。

Use CSV for date checks and Markdown as a reading list. Both point to the originals.
