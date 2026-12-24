# 微信公众号历史文章目录批量导出 CSV 和 Markdown

[English](README.en.md) · [OneFeedAPI](README.md)

已知公众号编号时可直接列文章。只有名称时先搜索，核对同名账号后再选择。搜索也会占一次请求预算。导出内容是文章索引，链接缺失的标题仍可保留，不包含文章全文。

<!-- task-install -->

## 导出后检查缺页

[查看技能说明](https://github.com/onefeedapi/skills/tree/main/wechat-article-archive)

```sh
npx skills add onefeedapi/skills --skill wechat-article-archive
```

仅用本地记录。三行链接依次为 A、A、B，只有 A 有正文。分别列出唯一文章数、可导出全文数和缺失清单，不自动补抓。

<details>
<summary>其他任务，按需选择一条命令</summary>

[微信公众号原文核查](https://github.com/onefeedapi/skills/tree/main/wechat-claim-check)

`npx skills add onefeedapi/skills --skill wechat-claim-check`

[公众号修订与转载核对](https://github.com/onefeedapi/creator-desk/tree/main/wechat-reissue)

`npx skills add onefeedapi/creator-desk --skill wechat-reissue`

</details>

<!-- /task-install -->

## 示例与结果核对

在仓库根目录运行。
```sh
python3 export.py --demo --out demo-articles
```
以下是 [样例输入](sample.json) 中的第一条记录。
```json
{
  "id": "a1",
  "title": "新品预告",
  "url": "https://example.org/a"
}
```
先查看输出目录中的 rows.csv。更换目录名后再运行，避免覆盖已有文件。

## 相关接口与参数

- [微信公众号账号搜索](https://onefeedapi.com/zh/apis/wechat_mp/accounts/search/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=reference_zh)
- [微信公众号文章列表](https://onefeedapi.com/zh/apis/wechat_mp/accounts/articles/list/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=reference_zh)

仅使用已授权的公开数据。样例中的记录是虚构的。实时请求可能计费，翻页前请查看单次费用并设置预算。

[免费注册并领取试用额度](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=guide_zh&capability=wechat_mp.accounts.articles.list) · [查看定价](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=guide_zh)
