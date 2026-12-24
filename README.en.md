# Export a WeChat Official Account article index to CSV and Markdown

[简体中文](README.zh-CN.md) · [OneFeedAPI](README.md)

Use the publisher ID to go straight to its articles. If you only have a name, budget for a search first and verify the account. The export is a reading index with titles and available links. It does not archive article bodies.

## Try the example and check the result

Run from the repository root.
```sh
python3 export.py --demo --out demo-articles
```
First record from the [input fixture](sample.json).
```json
{
  "id": "a1",
  "title": "新品预告",
  "url": "https://example.org/a"
}
```
Open rows.csv in the output directory. Choose a new folder for each run.

## Endpoint reference

- [WeChat Official Account name search](https://onefeedapi.com/apis/wechat_mp/accounts/search/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=reference_en)
- [WeChat Official Account articles](https://onefeedapi.com/apis/wechat_mp/accounts/articles/list/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=reference_en)

Use only public data you are authorized to process. Sample records are fictional. Live calls may incur charges. Review the price and set a budget before requesting another page.

[Sign up for trial credit](https://onefeedapi.com/en/console/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=guide_en&capability=wechat_mp.accounts.articles.list) · [Pricing](https://onefeedapi.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export&utm_content=guide_en)
