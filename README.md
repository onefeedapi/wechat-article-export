# WeChat article index to CSV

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

[OneFeedAPI Console](https://onefeedapi.com/console/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export) · [wechat_mp.accounts.articles.list](https://onefeedapi.com/zh/apis/wechat_mp/accounts/articles/list/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export)

脚本不发起请求。获取新数据可能按页计费，请先核对[价格](https://onefeedapi.com/zh/pricing/?utm_source=github&utm_medium=referral&utm_campaign=wechat-article-export)。
