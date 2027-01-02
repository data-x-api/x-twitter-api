# Twitter (X) API alternative without a developer account: search tweets, read profiles, replies, followers and trends

English | [简体中文](README.zh-CN.md)

The X (Twitter) API from DataXAPI searches tweets with X's search operators and reads posts, replies, quotes, user profiles, followers, threads, communities, lists and trends as JSON. There are 21 endpoints from $0.0003 a call, and you need no X developer account or login. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-x-twitter-api) ($0.10 of free trial credit, up to 333 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-x-twitter-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-x-twitter-api) · [Connect your AI in one command](#let-your-ai-use-it-one-command)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| Search tweets with X's search operators | [`x.posts.search`](https://dataxapi.com/apis/x/posts/search/?ref=gh-x-twitter-api) | $0.002 a call | [Read](https://dataxapi.com/guides/x-search-posts-by-keyword/) |
| Watch what an account posts | [`x.users.posts.list`](https://dataxapi.com/apis/x/users/posts/list/?ref=gh-x-twitter-api) | $0.002 a call |  |
| Read the replies to a tweet | [`x.posts.replies.list`](https://dataxapi.com/apis/x/posts/replies/list/?ref=gh-x-twitter-api) | $0.002 a call | [Read](https://dataxapi.com/guides/x-post-replies/) |
| Read a whole thread | [`x.threads.posts.list`](https://dataxapi.com/apis/x/threads/posts/list/?ref=gh-x-twitter-api) | $0.0003 an item, at most $0.015 a call |  |
| Export an account's followers | [`x.users.followers.list`](https://dataxapi.com/apis/x/users/followers/list/?ref=gh-x-twitter-api) | $0.0001 an item, at most $0.02 a call |  |
| Trends of a country | [`x.trends.list`](https://dataxapi.com/apis/x/trends/list/?ref=gh-x-twitter-api) | $0.009 a call | [Read](https://dataxapi.com/guides/x-trends-by-country/) |

## Let your AI use it: one command

Works for Claude Code, Codex, Cursor and WorkBuddy. [Sign up](https://dataxapi.com/signin/?button=gh-x-twitter-api) (free trial, no card), install Node.js 20 or later, open the client once and quit it, then run:

```bash
npx -y dataxapi@latest connect
```

Check the code in your browser and approve. There is no key to copy. It backs up your config and adds only the DataXAPI entry; add `--undo` to remove it. Open the client again and ask:

> What have people on X said about our product this week? Group the complaints.

Looking up endpoints and prices is free, so you can have it quote first. For other clients, see [manual setup](#use-it-in-claude-cursor-or-chatgpt-mcp).

## No code: export free on the site

Open the page, paste a link and save the CSV. **No sign-up**, free, with a daily limit:

- [X reply export](https://dataxapi.com/tools/x-reply-export/?ref=gh-x-twitter-api): the first 100

To export while you browse, use the [browser extension](https://dataxapi.com/tools/browser-extension/?ref=gh-x-twitter-api): one click saves comments, posts and search results to Excel, pay per use past the free part.

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-x-twitter-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# X post search: $0.002 a call
curl -G "https://api.dataxapi.com/v1/x/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=weather forecast'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.x.posts.search(query="weather forecast")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

Or run the script in `examples/`: Python 3.9 or later and nothing else. It tells you the cost first and makes the calls only when you add `--yes`.

| Script | What it does | Command |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | Takes a few pages and saves them as CSV | `cd examples && python3 quickstart.py 'weather forecast' --english` |

To watch accounts, keywords and posts on X every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

## What you get

A real call of 2026-12-25, `x.posts.search` with `query=standing desk review`: 20 items for $0.002. Some of them:

| Content | Published | Views | Likes | Comments | Saves | Reposts |
|---|---|---:|---:|---:|---:|---:|
| merry christmas to me! just bought a new standing desk with the money I… | 2026-12-19 | 1816 | 84 | 43 | 0 | 1 |
| Taking standing desk recommendations. Preferably L shaped, adjustable, w… | 2026-12-22 | 698 | 11 | 4 | 2 | 2 |
| ErgoDriven Tempo Automatic Standing Desk review: An impressively well-bu… | 2026-07-03 | 3372 | 0 | 0 | 0 | 1 |
| If you can, invest in yourself and buy a standing desk. You won’t ever r… | 2026-12-20 | 1009 | 17 | 2 | 2 | 0 |
| UPLIFT V3 Standing Desk #REVIEW Stability, Style, and Smarter Design #St… | 2025-09-17 | 583 | 5 | 0 | 1 | 3 |

Fields of each item: `id`, `url`, `type`, `text`, `lang`, `published_at`, `author.id`, `author.username`, `author.name`, `author.avatar_url`, `author.verified`, `author.followers`, `metrics.likes`, `metrics.comments`, `metrics.favorites`, `metrics.views`, `metrics.reposts`, `images`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 21 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Posts | [X post search](https://dataxapi.com/apis/x/posts/search/?ref=gh-x-twitter-api) | Find X posts by search terms, most popular or newest first; the terms may use X's own search operators, such as from:handle. | $0.002 a call | `x.posts.search` |
| Posts | [X post replies](https://dataxapi.com/apis/x/posts/replies/list/?ref=gh-x-twitter-api) | Get a page of the replies under an X post by its ID, in the platform's order of relevance; a reply on X is itself a post and is returned as one. | $0.002 a call | `x.posts.replies.list` |
| Posts | [X article detail](https://dataxapi.com/apis/x/posts/article/get/?ref=gh-x-twitter-api) | Get the long-form article attached to an X post by the post's ID: title, full text, author, time published, and its like, reply and view counts. | $0.002 a call | `x.posts.article.get` |
| Posts | [X post detail](https://dataxapi.com/apis/x/posts/get/?ref=gh-x-twitter-api) | Get one X post by ID or link: text, author, time posted, and its like, reply, retweet, quote, bookmark and view counts. | $0.0003 a call | `x.posts.get` |
| Posts | [X post quotes](https://dataxapi.com/apis/x/posts/quotes/list/?ref=gh-x-twitter-api) | Get a page of the X posts that quote a post, newest first or most popular first. | $0.0003 an item, at most $0.006 a call | `x.posts.quotes.list` |
| Posts | [X post retweeters](https://dataxapi.com/apis/x/posts/retweeters/list/?ref=gh-x-twitter-api) | Get a page of the accounts that retweeted an X post, by the post's ID: handle, name, bio, follower count. | $0.002 a call | `x.posts.retweeters.list` |
| Posts | [X video transcript](https://dataxapi.com/apis/x/posts/transcript/get/?ref=gh-x-twitter-api) | Get what is said in the video of an X post by ID or link, as one text; videos up to two minutes long. | $0.002 a call | `x.posts.transcript.get` |
| Accounts | [X user posts](https://dataxapi.com/apis/x/users/posts/list/?ref=gh-x-twitter-api) | Get a page of the posts on an X user's profile by handle, newest first; tab chooses the posts, replies or media tab. The posts tab holds the account's retweets: ext.is_retweet marks them, with the original post's ID and its author's ID. | $0.002 a call | `x.users.posts.list` |
| Accounts | [X user followers](https://dataxapi.com/apis/x/users/followers/list/?ref=gh-x-twitter-api) | Get a page of the accounts following an X user, up to 200 a page, newest followers first. | $0.0001 an item, at most $0.02 a call | `x.users.followers.list` |
| Accounts | [X user following](https://dataxapi.com/apis/x/users/following/list/?ref=gh-x-twitter-api) | Get a page of the accounts an X user follows, up to 200 a page. | $0.0001 an item, at most $0.02 a call | `x.users.following.list` |
| Accounts | [X user profile](https://dataxapi.com/apis/x/users/get/?ref=gh-x-twitter-api) | Get an X user's profile by handle or ID: name, bio, follower and following counts, whether it has a badge and which (a business's gold, a government's grey), the location it gives, its website; up to 100 IDs in one request. | $0.0004 an item, at most $0.04 a call | `x.users.get` |
| Accounts | [X user mentions](https://dataxapi.com/apis/x/users/mentions/list/?ref=gh-x-twitter-api) | Get a page of the posts that mention an X user, newest first. | $0.0003 an item, at most $0.006 a call | `x.users.mentions.list` |
| Accounts | [X user search](https://dataxapi.com/apis/x/users/search/?ref=gh-x-twitter-api) | Find X accounts by search terms, about 20 a page: handle, name, bio, follower count, verification. | $0.0004 an item, at most $0.008 a call | `x.users.search` |
| Threads | [X thread context](https://dataxapi.com/apis/x/threads/posts/list/?ref=gh-x-twitter-api) | Get the posts of an X thread by the ID of any post in it: the root post, the author's follow-ups and the replies among them. | $0.0003 an item, at most $0.015 a call | `x.threads.posts.list` |
| Trends and hot lists | [X trends](https://dataxapi.com/apis/x/trends/list/?ref=gh-x-twitter-api) | Get the top 30 of what is trending on X now, with rank: worldwide, or in one country. | $0.009 a call | `x.trends.list` |
| Communities | [X community posts](https://dataxapi.com/apis/x/communities/posts/list/?ref=gh-x-twitter-api) | Get a page of the posts in an X community by the community's ID. | $0.0003 an item, at most $0.006 a call | `x.communities.posts.list` |
| Communities | [X community profile](https://dataxapi.com/apis/x/communities/get/?ref=gh-x-twitter-api) | Get an X community by its ID: name, description, members, moderators, how people join, when it was created. | $0.0004 a call | `x.communities.get` |
| Communities | [X community members](https://dataxapi.com/apis/x/communities/members/list/?ref=gh-x-twitter-api) | Get a page of the accounts that have joined an X community, by the community's ID, about 20 a page: handle, name, bio, follower count, verification. | $0.0004 an item, at most $0.008 a call | `x.communities.members.list` |
| Lists | [X list posts](https://dataxapi.com/apis/x/lists/posts/list/?ref=gh-x-twitter-api) | Get a page of the posts on an X list's timeline by the list's ID, newest first, about 100 a page. | $0.002 a call | `x.lists.posts.list` |
| Lists | [X list followers](https://dataxapi.com/apis/x/lists/followers/list/?ref=gh-x-twitter-api) | Get accounts that follow an X list, by the list's ID, up to 20: handle, name, bio, follower count, verification. This page only, with no further page. | $0.0004 an item, at most $0.008 a call | `x.lists.followers.list` |
| Lists | [X list members](https://dataxapi.com/apis/x/lists/members/list/?ref=gh-x-twitter-api) | Get a page of the accounts an X list is made of, by the list's ID, 20 a page: handle, name, bio, follower count, verification. | $0.0004 an item, at most $0.008 a call | `x.lists.members.list` |

## Use it in Claude, Cursor or ChatGPT (MCP)

The one-command way is [above](#let-your-ai-use-it-one-command). To set it up by hand, get a key first. Claude Code:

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

## Questions

### Do I need an X developer account?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### How is this different from the official X API?

[X's own API](https://docs.x.com/x-api/getting-started/pricing) is pay-per-use through a developer account: $0.005 for each post read, by its pricing page in December 2026. With DataXAPI a search is $0.002 for a page of about 20 posts.

### Twitter (X) API alternatives in 2026: price per 1,000 tweets compared

X's own API charges $5 for 1,000 tweets ($0.005 a post read). With DataXAPI a search, or an account's latest posts, is $0.002 a call of about 20, so 1,000 tweets come to about $0.1, with no subscription and no X developer account. The other services' public prices run from $0.1 to $1.5 per 1,000, some after a monthly plan (each read on its pricing page on 2026-12-03). The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/x-twitter-api-alternatives-price-per-1000-tweets/?ref=gh-x-twitter-api

### Watching X (Twitter) accounts, and the official API costs too much: what now?

20 accounts checked once a day come to $1.2 a month with DataXAPI: x.users.posts.list reads an account's latest posts by its handle, about 20 for $0.002 a call, with no X developer account. X's own API charges by what it returns: $0.005 for each post read, as its pricing page said on 2026-11-04. DataXAPI reads X (Twitter) with 20+ endpoints, from $0.0003 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/watch-x-accounts-official-api-too-expensive/?ref=gh-x-twitter-api

### How to get only an X account's own posts, without retweets

1 call a page: x.users.posts.list with the username, tab=posts by default, gives the profile's Posts tab at $0.002 a page; its retweets are marked by ext.is_retweet, and leaving them out leaves the account's own posts. tab=replies gives only the account's own replies, tab=media its posts with media. DataXAPI reads X (Twitter) with 20+ endpoints, from $0.0003 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/x-own-posts-without-retweets/?ref=gh-x-twitter-api

### How do I get X (Twitter) trends for a country?

Call DataXAPI's X (Twitter) trends with the country's two-letter code as region, and you get its top 30 trends with their rank. Ten countries are covered: US, GB, CA, AU, IN, JP, DE, FR, BR and MX; without region the list is worldwide. DataXAPI reads X (Twitter) with 20+ endpoints, from $0.0003 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/how-to-get-x-trends-for-a-country/?ref=gh-x-twitter-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [Xiaohongshu (RedNote)](https://github.com/data-x-api/xiaohongshu-api), [WeChat](https://github.com/data-x-api/wechat-api), [WeChat Channels](https://github.com/data-x-api/wechat-channels-api), [Weibo](https://github.com/data-x-api/weibo-api), [Bilibili](https://github.com/data-x-api/bilibili-api), [Zhihu](https://github.com/data-x-api/zhihu-api), [Kuaishou](https://github.com/data-x-api/kuaishou-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [TikTok](https://github.com/data-x-api/tiktok-api), [YouTube](https://github.com/data-x-api/youtube-api), [Reddit](https://github.com/data-x-api/reddit-api), [Instagram](https://github.com/data-x-api/instagram-api), [Ad libraries](https://github.com/data-x-api/ad-library-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog b69f90945cac4a0f, price book 202; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-x-twitter-api) has the current ones.</sub>
