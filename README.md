# X / Twitter 数据接口（X API）：帖子搜索、用户、关注、长串、社区、趋势

**X API · Twitter API · tweet search · Twitter followers · X trends**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-x-twitter-api) 的X（推特）接口说明和能直接跑的脚本：21 个接口，一把 Key，按次付费，$0.0001 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-x-twitter-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-x-twitter-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 全部 21 个接口

### 社区

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [X 社群帖子](https://dataxapi.com/zh/apis/x/communities/posts/list/?ref=gh-x-twitter-api) | 按社群编号取一页这个 X 社群里的帖子。 | 每条 $0.0003，一次最多 $0.006 | `x.communities.posts.list` |
| [X 社群资料](https://dataxapi.com/zh/apis/x/communities/get/?ref=gh-x-twitter-api) | 按社群编号取 X 社群的资料：名称、简介、成员数、管理员人数、加入方式、创建时间。 | $0.0004 一次 | `x.communities.get` |
| [X 社群成员](https://dataxapi.com/zh/apis/x/communities/members/list/?ref=gh-x-twitter-api) | 按社群编号取一页加入了这个 X 社群的账号，每页约 20 个：账号名、显示名、简介、粉丝数、是否认证。 | 每条 $0.0004，一次最多 $0.008 | `x.communities.members.list` |

### 列表

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [X 列表帖子](https://dataxapi.com/zh/apis/x/lists/posts/list/?ref=gh-x-twitter-api) | 按列表编号取一页这个 X 列表时间线上的帖子，从最新的开始，每页约 100 条。 | $0.002 一次 | `x.lists.posts.list` |
| [X 列表关注者](https://dataxapi.com/zh/apis/x/lists/followers/list/?ref=gh-x-twitter-api) | 按列表编号取关注了这个 X 列表的账号，最多 20 个：账号名、显示名、简介、粉丝数、是否认证。只有这一页，不能往后翻。 | 每条 $0.0004，一次最多 $0.008 | `x.lists.followers.list` |
| [X 列表成员](https://dataxapi.com/zh/apis/x/lists/members/list/?ref=gh-x-twitter-api) | 按列表编号取一页这个 X 列表收录的账号，每页 20 个：账号名、显示名、简介、粉丝数、是否认证。 | 每条 $0.0004，一次最多 $0.008 | `x.lists.members.list` |

### 内容

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [X 长文详情](https://dataxapi.com/zh/apis/x/posts/article/get/?ref=gh-x-twitter-api) | 按帖子编号取这条 X 帖子附带的长文：标题、全文、作者、发布时间、点赞、回复和浏览数。 | $0.002 一次 | `x.posts.article.get` |
| [X 帖子详情](https://dataxapi.com/zh/apis/x/posts/get/?ref=gh-x-twitter-api) | 按帖子编号或链接取一条 X 帖子：正文、作者、发布时间、点赞、回复、转推、引用、书签和浏览数。 | $0.0003 一次 | `x.posts.get` |
| [X 帖子引用列表](https://dataxapi.com/zh/apis/x/posts/quotes/list/?ref=gh-x-twitter-api) | 按帖子编号取一页引用它的 X 帖子，可按时间或按热门排。 | 每条 $0.0003，一次最多 $0.006 | `x.posts.quotes.list` |
| [X 帖子回复列表](https://dataxapi.com/zh/apis/x/posts/replies/list/?ref=gh-x-twitter-api) | 按帖子编号取一页这条 X 帖子下面的回复，按平台的相关度排；X 的回复本身是帖子，按帖子返回。 | $0.002 一次 | `x.posts.replies.list` |
| [X 帖子转推用户](https://dataxapi.com/zh/apis/x/posts/retweeters/list/?ref=gh-x-twitter-api) | 按帖子编号取一页转推了这条 X 帖子的账号：账号名、显示名、简介、粉丝数。 | $0.002 一次 | `x.posts.retweeters.list` |
| [X 帖子搜索](https://dataxapi.com/zh/apis/x/posts/search/?ref=gh-x-twitter-api) | 按搜索词找 X 帖子，可按热门或最新排；搜索词里可以用 X 自己的搜索语法，如 from:账号名。 | $0.002 一次 | `x.posts.search` |
| [X 视频字幕](https://dataxapi.com/zh/apis/x/posts/transcript/get/?ref=gh-x-twitter-api) | 按帖子编号或链接取 X 帖子里的视频说的话，全文；只支持两分钟以内的视频。 | $0.002 一次 | `x.posts.transcript.get` |

### 长串

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [X 帖子对话串](https://dataxapi.com/zh/apis/x/threads/posts/list/?ref=gh-x-twitter-api) | 按对话串里任意一条帖子的编号，取这条对话串的帖子：主帖、作者的续帖和其中的回复。 | 每条 $0.0003，一次最多 $0.015 | `x.threads.posts.list` |

### 热榜和趋势

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [X 趋势榜](https://dataxapi.com/zh/apis/x/trends/list/?ref=gh-x-twitter-api) | 取 X 当前的趋势榜前 30 条，带名次；可以取全球的，也可以取某个国家的。 | $0.009 一次 | `x.trends.list` |

### 账号

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [X 用户粉丝列表](https://dataxapi.com/zh/apis/x/users/followers/list/?ref=gh-x-twitter-api) | 按账号名取一页关注该 X 用户的账号，每页最多 200 个，从最新关注的开始。 | 每条 $0.0001，一次最多 $0.02 | `x.users.followers.list` |
| [X 用户关注列表](https://dataxapi.com/zh/apis/x/users/following/list/?ref=gh-x-twitter-api) | 按账号名取一页该 X 用户关注的账号，每页最多 200 个。 | 每条 $0.0001，一次最多 $0.02 | `x.users.following.list` |
| [X 用户资料](https://dataxapi.com/zh/apis/x/users/get/?ref=gh-x-twitter-api) | 按账号名或编号取 X 用户资料：显示名、简介、粉丝数、关注数、是否有认证标和是哪种（企业金标、政府灰标）、自填的地点、网站；可一次传最多 100 个编号。 | 每条 $0.0004，一次最多 $0.04 | `x.users.get` |
| [X 用户提及](https://dataxapi.com/zh/apis/x/users/mentions/list/?ref=gh-x-twitter-api) | 按账号名取一页提及该 X 用户的帖子，从最新的开始。 | 每条 $0.0003，一次最多 $0.006 | `x.users.mentions.list` |
| [X 用户帖子列表](https://dataxapi.com/zh/apis/x/users/posts/list/?ref=gh-x-twitter-api) | 按账号名取一页该 X 用户主页上的帖子，从最新的开始；用 tab 选帖子、回复或媒体分栏。帖子分栏里有这个账号的转推，ext.is_retweet 标出来，并给原帖编号和原帖作者编号。 | $0.002 一次 | `x.users.posts.list` |
| [X 用户搜索](https://dataxapi.com/zh/apis/x/users/search/?ref=gh-x-twitter-api) | 按搜索词找 X 账号，每页约 20 个：账号名、显示名、简介、粉丝数、是否认证。 | 每条 $0.0004，一次最多 $0.008 | `x.users.search` |

## 真实返回长什么样

**X 帖子搜索**（`x.posts.search`，参数 `{"query":"weather forecast"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "url": "https://example.com/…",
        "type": "video",
        "text": "…",
        "lang": "en",
        "published_at": "2026-10-12T00:44:12.000Z",
        "author": {
          "id": "…",
          "username": "…",
          "name": "…",
          "avatar_url": "https://example.com/…",
          "verified": true,
          "followers": 7425
        },
        "metrics": {
          "likes": 238,
          "comments": 37,
          "favorites": 145,
          "views": 8357,
          "reposts": 121
        },
        "images": [],
        "hashtags": [],
        "mentions": [
          {
            "id": "…",
            "username": "…",
            "name": "…"
          }
        ],
        "post_id": null,
        "parent_id": null
      }
    ]
  },
  "page": {
    "next_cursor": "example-cursor-1",
    "cursor_expires_at": "2026-10-12T20:10:39.000Z",
    "has_more": true,
    "returned": 20
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-x-twitter-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/x/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=weather forecast'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 'weather forecast'` |

更完整的小工具：

- [data-x-api/social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯 X 账号、关键词和帖子，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord

## 接进 AI（MCP）

Claude Code：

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

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

The X (Twitter) API from DataXAPI searches tweets with X's search operators and reads posts, replies, quotes, user profiles, followers, threads, communities, lists and trends as JSON. There are 21 endpoints from $0.0003 a call, and you need no X developer account or login. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-x-twitter-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-x-twitter-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-x-twitter-api)

### All 21 endpoints

#### Posts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [X article detail](https://dataxapi.com/apis/x/posts/article/get/?ref=gh-x-twitter-api) | Get the long-form article attached to an X post by the post's ID: title, full text, author, time published, and its like, reply and view counts. | $0.002 a call | `x.posts.article.get` |
| [X post detail](https://dataxapi.com/apis/x/posts/get/?ref=gh-x-twitter-api) | Get one X post by ID or link: text, author, time posted, and its like, reply, retweet, quote, bookmark and view counts. | $0.0003 a call | `x.posts.get` |
| [X post quotes](https://dataxapi.com/apis/x/posts/quotes/list/?ref=gh-x-twitter-api) | Get a page of the X posts that quote a post, newest first or most popular first. | $0.0003 an item, at most $0.006 a call | `x.posts.quotes.list` |
| [X post replies](https://dataxapi.com/apis/x/posts/replies/list/?ref=gh-x-twitter-api) | Get a page of the replies under an X post by its ID, in the platform's order of relevance; a reply on X is itself a post and is returned as one. | $0.002 a call | `x.posts.replies.list` |
| [X post retweeters](https://dataxapi.com/apis/x/posts/retweeters/list/?ref=gh-x-twitter-api) | Get a page of the accounts that retweeted an X post, by the post's ID: handle, name, bio, follower count. | $0.002 a call | `x.posts.retweeters.list` |
| [X post search](https://dataxapi.com/apis/x/posts/search/?ref=gh-x-twitter-api) | Find X posts by search terms, most popular or newest first; the terms may use X's own search operators, such as from:handle. | $0.002 a call | `x.posts.search` |
| [X video transcript](https://dataxapi.com/apis/x/posts/transcript/get/?ref=gh-x-twitter-api) | Get what is said in the video of an X post by ID or link, as one text; videos up to two minutes long. | $0.002 a call | `x.posts.transcript.get` |

#### Accounts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [X user followers](https://dataxapi.com/apis/x/users/followers/list/?ref=gh-x-twitter-api) | Get a page of the accounts following an X user, up to 200 a page, newest followers first. | $0.0001 an item, at most $0.02 a call | `x.users.followers.list` |
| [X user following](https://dataxapi.com/apis/x/users/following/list/?ref=gh-x-twitter-api) | Get a page of the accounts an X user follows, up to 200 a page. | $0.0001 an item, at most $0.02 a call | `x.users.following.list` |
| [X user profile](https://dataxapi.com/apis/x/users/get/?ref=gh-x-twitter-api) | Get an X user's profile by handle or ID: name, bio, follower and following counts, whether it has a badge and which (a business's gold, a government's grey), the location it gives, its website; up to 100 IDs in one request. | $0.0004 an item, at most $0.04 a call | `x.users.get` |
| [X user mentions](https://dataxapi.com/apis/x/users/mentions/list/?ref=gh-x-twitter-api) | Get a page of the posts that mention an X user, newest first. | $0.0003 an item, at most $0.006 a call | `x.users.mentions.list` |
| [X user posts](https://dataxapi.com/apis/x/users/posts/list/?ref=gh-x-twitter-api) | Get a page of the posts on an X user's profile by handle, newest first; tab chooses the posts, replies or media tab. The posts tab holds the account's retweets: ext.is_retweet marks them, with the original post's ID and its author's ID. | $0.002 a call | `x.users.posts.list` |
| [X user search](https://dataxapi.com/apis/x/users/search/?ref=gh-x-twitter-api) | Find X accounts by search terms, about 20 a page: handle, name, bio, follower count, verification. | $0.0004 an item, at most $0.008 a call | `x.users.search` |

#### Communities

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [X community posts](https://dataxapi.com/apis/x/communities/posts/list/?ref=gh-x-twitter-api) | Get a page of the posts in an X community by the community's ID. | $0.0003 an item, at most $0.006 a call | `x.communities.posts.list` |
| [X community profile](https://dataxapi.com/apis/x/communities/get/?ref=gh-x-twitter-api) | Get an X community by its ID: name, description, members, moderators, how people join, when it was created. | $0.0004 a call | `x.communities.get` |
| [X community members](https://dataxapi.com/apis/x/communities/members/list/?ref=gh-x-twitter-api) | Get a page of the accounts that have joined an X community, by the community's ID, about 20 a page: handle, name, bio, follower count, verification. | $0.0004 an item, at most $0.008 a call | `x.communities.members.list` |

#### Lists

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [X list posts](https://dataxapi.com/apis/x/lists/posts/list/?ref=gh-x-twitter-api) | Get a page of the posts on an X list's timeline by the list's ID, newest first, about 100 a page. | $0.002 a call | `x.lists.posts.list` |
| [X list followers](https://dataxapi.com/apis/x/lists/followers/list/?ref=gh-x-twitter-api) | Get accounts that follow an X list, by the list's ID, up to 20: handle, name, bio, follower count, verification. This page only, with no further page. | $0.0004 an item, at most $0.008 a call | `x.lists.followers.list` |
| [X list members](https://dataxapi.com/apis/x/lists/members/list/?ref=gh-x-twitter-api) | Get a page of the accounts an X list is made of, by the list's ID, 20 a page: handle, name, bio, follower count, verification. | $0.0004 an item, at most $0.008 a call | `x.lists.members.list` |

#### Threads

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [X thread context](https://dataxapi.com/apis/x/threads/posts/list/?ref=gh-x-twitter-api) | Get the posts of an X thread by the ID of any post in it: the root post, the author's follow-ups and the replies among them. | $0.0003 an item, at most $0.015 a call | `x.threads.posts.list` |

#### Trends and hot lists

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [X trends](https://dataxapi.com/apis/x/trends/list/?ref=gh-x-twitter-api) | Get the top 30 of what is trending on X now, with rank: worldwide, or in one country. | $0.009 a call | `x.trends.list` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-x-twitter-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/x/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=weather forecast'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.x.posts.search(query="weather forecast")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

To watch accounts, keywords and posts on X every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

### Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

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

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "What have people on X said about our product this week? Group the complaints." Your AI can look up endpoints and prices free before it spends anything.

### Questions

**Do I need an X developer account?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

**How is this different from the official X API?**

[X's own API](https://docs.x.com/x-api/getting-started/pricing) is pay-per-use through a developer account: $0.005 for each post read, by its pricing page in December 2026. With DataXAPI a search is $0.002 for a page of about 20 posts.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 30b184ddb847bd12、价格版本 150；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-x-twitter-api) 为准。</sub>
