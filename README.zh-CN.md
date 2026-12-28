# 推特（X）数据 API · 不用开发者账号：搜推文、用户、粉丝、回复、长推、各国热搜

简体中文 | [English](README.md)

官方 X API 按读取的帖子条数收费。这里不用开发者账号，用代码或 AI 搜推文、取任意账号的推文和粉丝、读回复和长推，查各国热搜。21 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-x-twitter-api) Key 都能调，按次付费，$0.0003 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-x-twitter-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-x-twitter-api) · [一条命令接进 AI](#让-ai-直接用一条命令接好)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 按关键词和高级搜索语法搜推文 | [`x.posts.search`](https://dataxapi.com/zh/apis/x/posts/search/?ref=gh-x-twitter-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/x-search-posts-by-keyword.md) |
| 盯一个账号发了什么 | [`x.users.posts.list`](https://dataxapi.com/zh/apis/x/users/posts/list/?ref=gh-x-twitter-api) | $0.002 一次 |  |
| 读一条推文下的回复 | [`x.posts.replies.list`](https://dataxapi.com/zh/apis/x/posts/replies/list/?ref=gh-x-twitter-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/x-post-replies.md) |
| 把一串长推读成一篇 | [`x.threads.posts.list`](https://dataxapi.com/zh/apis/x/threads/posts/list/?ref=gh-x-twitter-api) | 每条 $0.0003，一次最多 $0.015 |  |
| 导出一个账号的粉丝 | [`x.users.followers.list`](https://dataxapi.com/zh/apis/x/users/followers/list/?ref=gh-x-twitter-api) | 每条 $0.0001，一次最多 $0.02 |  |
| 查某个国家的热搜 | [`x.trends.list`](https://dataxapi.com/zh/apis/x/trends/list/?ref=gh-x-twitter-api) | $0.009 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/x-trends-by-country.md) |

## 让 AI 直接用：一条命令接好

WorkBuddy、Claude Code、Codex、Cursor 都能这样接。[先注册](https://dataxapi.com/zh/signin/?button=gh-x-twitter-api)（免费试用，不用绑卡），电脑装好 Node.js 20 以上，把要接的客户端打开过一次再退出，然后在终端运行：

```bash
npx -y dataxapi@latest connect
```

核对浏览器里的验证码，点同意就接好了，不用复制 Key。它先备份原来的配置，只加 DataXAPI 这一项；想撤销，末尾加 `--undo`。重开客户端，直接说：

> 看看最近一周 X 上怎么评价我们的产品，把抱怨归归类

查接口和价格免费，可以让它先报价再取。别的客户端看[手动配置](#接进-aimcp)。

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-x-twitter-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# X 帖子搜索：$0.002 一次
curl -G "https://api.dataxapi.com/v1/x/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=weather forecast'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.x.posts.search(query="weather forecast")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 'weather forecast'` |

## 真实返回长什么样

2026-12-25 真跑的一次 X 帖子搜索（`x.posts.search`，`query=standing desk review`），返回 20 条，花了 $0.002。其中几条：

| 内容 | 发布 | 播放 | 点赞 | 评论 | 收藏 | 转发 |
|---|---|---:|---:|---:|---:|---:|
| merry christmas to me! just bought a new standing desk with the money I… | 2026-12-19 | 1816 | 84 | 43 | 0 | 1 |
| Taking standing desk recommendations. Preferably L shaped, adjustable, w… | 2026-12-22 | 698 | 11 | 4 | 2 | 2 |
| ErgoDriven Tempo Automatic Standing Desk review: An impressively well-bu… | 2026-07-03 | 3372 | 0 | 0 | 0 | 1 |
| If you can, invest in yourself and buy a standing desk. You won’t ever r… | 2026-12-20 | 1009 | 17 | 2 | 2 | 0 |
| UPLIFT V3 Standing Desk #REVIEW Stability, Style, and Smarter Design #St… | 2025-09-17 | 583 | 5 | 0 | 1 | 3 |

每条带的字段：`id`、`url`、`type`、`text`、`lang`、`published_at`、`author.id`、`author.username`、`author.name`、`author.avatar_url`、`author.verified`、`author.followers`、`metrics.likes`、`metrics.comments`、`metrics.favorites`、`metrics.views`、`metrics.reposts`、`images`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 21 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 内容 | [X 帖子搜索](https://dataxapi.com/zh/apis/x/posts/search/?ref=gh-x-twitter-api) | 按搜索词找 X 帖子，可按热门或最新排；搜索词里可以用 X 自己的搜索语法，如 from:账号名。 | $0.002 一次 | `x.posts.search` |
| 内容 | [X 帖子回复列表](https://dataxapi.com/zh/apis/x/posts/replies/list/?ref=gh-x-twitter-api) | 按帖子编号取一页这条 X 帖子下面的回复，按平台的相关度排；X 的回复本身是帖子，按帖子返回。 | $0.002 一次 | `x.posts.replies.list` |
| 内容 | [X 长文详情](https://dataxapi.com/zh/apis/x/posts/article/get/?ref=gh-x-twitter-api) | 按帖子编号取这条 X 帖子附带的长文：标题、全文、作者、发布时间、点赞、回复和浏览数。 | $0.002 一次 | `x.posts.article.get` |
| 内容 | [X 帖子详情](https://dataxapi.com/zh/apis/x/posts/get/?ref=gh-x-twitter-api) | 按帖子编号或链接取一条 X 帖子：正文、作者、发布时间、点赞、回复、转推、引用、书签和浏览数。 | $0.0003 一次 | `x.posts.get` |
| 内容 | [X 帖子引用列表](https://dataxapi.com/zh/apis/x/posts/quotes/list/?ref=gh-x-twitter-api) | 按帖子编号取一页引用它的 X 帖子，可按时间或按热门排。 | 每条 $0.0003，一次最多 $0.006 | `x.posts.quotes.list` |
| 内容 | [X 帖子转推用户](https://dataxapi.com/zh/apis/x/posts/retweeters/list/?ref=gh-x-twitter-api) | 按帖子编号取一页转推了这条 X 帖子的账号：账号名、显示名、简介、粉丝数。 | $0.002 一次 | `x.posts.retweeters.list` |
| 内容 | [X 视频字幕](https://dataxapi.com/zh/apis/x/posts/transcript/get/?ref=gh-x-twitter-api) | 按帖子编号或链接取 X 帖子里的视频说的话，全文；只支持两分钟以内的视频。 | $0.002 一次 | `x.posts.transcript.get` |
| 账号 | [X 用户帖子列表](https://dataxapi.com/zh/apis/x/users/posts/list/?ref=gh-x-twitter-api) | 按账号名取一页该 X 用户主页上的帖子，从最新的开始；用 tab 选帖子、回复或媒体分栏。帖子分栏里有这个账号的转推，ext.is_retweet 标出来，并给原帖编号和原帖作者编号。 | $0.002 一次 | `x.users.posts.list` |
| 账号 | [X 用户粉丝列表](https://dataxapi.com/zh/apis/x/users/followers/list/?ref=gh-x-twitter-api) | 按账号名取一页关注该 X 用户的账号，每页最多 200 个，从最新关注的开始。 | 每条 $0.0001，一次最多 $0.02 | `x.users.followers.list` |
| 账号 | [X 用户关注列表](https://dataxapi.com/zh/apis/x/users/following/list/?ref=gh-x-twitter-api) | 按账号名取一页该 X 用户关注的账号，每页最多 200 个。 | 每条 $0.0001，一次最多 $0.02 | `x.users.following.list` |
| 账号 | [X 用户资料](https://dataxapi.com/zh/apis/x/users/get/?ref=gh-x-twitter-api) | 按账号名或编号取 X 用户资料：显示名、简介、粉丝数、关注数、是否有认证标和是哪种（企业金标、政府灰标）、自填的地点、网站；可一次传最多 100 个编号。 | 每条 $0.0004，一次最多 $0.04 | `x.users.get` |
| 账号 | [X 用户提及](https://dataxapi.com/zh/apis/x/users/mentions/list/?ref=gh-x-twitter-api) | 按账号名取一页提及该 X 用户的帖子，从最新的开始。 | 每条 $0.0003，一次最多 $0.006 | `x.users.mentions.list` |
| 账号 | [X 用户搜索](https://dataxapi.com/zh/apis/x/users/search/?ref=gh-x-twitter-api) | 按搜索词找 X 账号，每页约 20 个：账号名、显示名、简介、粉丝数、是否认证。 | 每条 $0.0004，一次最多 $0.008 | `x.users.search` |
| 长串 | [X 帖子对话串](https://dataxapi.com/zh/apis/x/threads/posts/list/?ref=gh-x-twitter-api) | 按对话串里任意一条帖子的编号，取这条对话串的帖子：主帖、作者的续帖和其中的回复。 | 每条 $0.0003，一次最多 $0.015 | `x.threads.posts.list` |
| 热榜和趋势 | [X 趋势榜](https://dataxapi.com/zh/apis/x/trends/list/?ref=gh-x-twitter-api) | 取 X 当前的趋势榜前 30 条，带名次；可以取全球的，也可以取某个国家的。 | $0.009 一次 | `x.trends.list` |
| 社区 | [X 社群帖子](https://dataxapi.com/zh/apis/x/communities/posts/list/?ref=gh-x-twitter-api) | 按社群编号取一页这个 X 社群里的帖子。 | 每条 $0.0003，一次最多 $0.006 | `x.communities.posts.list` |
| 社区 | [X 社群资料](https://dataxapi.com/zh/apis/x/communities/get/?ref=gh-x-twitter-api) | 按社群编号取 X 社群的资料：名称、简介、成员数、管理员人数、加入方式、创建时间。 | $0.0004 一次 | `x.communities.get` |
| 社区 | [X 社群成员](https://dataxapi.com/zh/apis/x/communities/members/list/?ref=gh-x-twitter-api) | 按社群编号取一页加入了这个 X 社群的账号，每页约 20 个：账号名、显示名、简介、粉丝数、是否认证。 | 每条 $0.0004，一次最多 $0.008 | `x.communities.members.list` |
| 列表 | [X 列表帖子](https://dataxapi.com/zh/apis/x/lists/posts/list/?ref=gh-x-twitter-api) | 按列表编号取一页这个 X 列表时间线上的帖子，从最新的开始，每页约 100 条。 | $0.002 一次 | `x.lists.posts.list` |
| 列表 | [X 列表关注者](https://dataxapi.com/zh/apis/x/lists/followers/list/?ref=gh-x-twitter-api) | 按列表编号取关注了这个 X 列表的账号，最多 20 个：账号名、显示名、简介、粉丝数、是否认证。只有这一页，不能往后翻。 | 每条 $0.0004，一次最多 $0.008 | `x.lists.followers.list` |
| 列表 | [X 列表成员](https://dataxapi.com/zh/apis/x/lists/members/list/?ref=gh-x-twitter-api) | 按列表编号取一页这个 X 列表收录的账号，每页 20 个：账号名、显示名、简介、粉丝数、是否认证。 | 每条 $0.0004，一次最多 $0.008 | `x.lists.members.list` |

## 接进 AI（MCP）

一条命令接好的办法在[上面](#让-ai-直接用一条命令接好)。要自己配，先拿 Key。Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

接上以后直接用中文问，比如：看看最近一周 X 上怎么评价我们的产品，把抱怨归归类。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### 推特（X）API 替代方案：每 1,000 条推文多少钱，逐家对比

X 官方 API 读 1,000 条推文 $5（每条 $0.005）。用 DataXAPI，搜帖子或取一个账号最新的帖子每次 $0.002、约 20 条，1,000 条约 $0.1，不用订阅，也不用 X 开发者账号。其他几家公开的价格在 $0.1 到 $1.5 之间，有的要先买月度套餐（2026-12-03 读取各家价格页）。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/x-twitter-api-alternatives-price-per-1000-tweets/?ref=gh-x-twitter-api

### 盯推特账号，X 官方 API 太贵怎么办

20 个账号每天查一次，用 DataXAPI 一个月 $1.2：x.users.posts.list 按账号名取最新帖子，约 20 条一次 $0.002，不用 X 开发者账号。X 官方按返回的内容计价，读一条帖子 $0.005（2026-11-04 读取它的价格页）。DataXAPI 有多个X（推特）接口，一次 $0.0003 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/watch-x-accounts-official-api-too-expensive/?ref=gh-x-twitter-api

### 怎么只取一个 X（推特）账号自己发的帖子，不要转推？

1 次调用一页：x.users.posts.list 传账号名，默认 tab=posts 取主页“帖子”栏，$0.002 一页；栏里的转推用 ext.is_retweet 标出，去掉这些就是他自己发的。tab=replies 只给他自己发的回复，tab=media 是带图和视频的。DataXAPI 有多个X（推特）接口，一次 $0.0003 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/x-own-posts-without-retweets/?ref=gh-x-twitter-api

### 怎么查某个国家的 X 热搜？

调 DataXAPI 的 X（推特）趋势榜接口，region 传国家的两位代码，就能拿到这个国家当前前 30 个趋势和名次。支持 10 个国家：US、GB、CA、AU、IN、JP、DE、FR、BR、MX；不传 region 是全球榜。DataXAPI 有多个X（推特）接口，一次 $0.0003 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/how-to-get-x-trends-for-a-country/?ref=gh-x-twitter-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯 X 账号、关键词和帖子，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[小红书](https://github.com/data-x-api/xiaohongshu-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[视频号](https://github.com/data-x-api/wechat-channels-api)、[微博](https://github.com/data-x-api/weibo-api)、[B站](https://github.com/data-x-api/bilibili-api)、[知乎](https://github.com/data-x-api/zhihu-api)、[快手](https://github.com/data-x-api/kuaishou-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[TikTok](https://github.com/data-x-api/tiktok-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Reddit](https://github.com/data-x-api/reddit-api)、[Instagram](https://github.com/data-x-api/instagram-api)、[广告库](https://github.com/data-x-api/ad-library-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 9194569bbaff070c、价格版本 191；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-x-twitter-api) 为准。</sub>
