# Video and Music Scraper API

[English](#english) · [中文](#中文)

## English

Read public data from 6 platforms with Python or curl. Each platform has its own folder that runs on its own. You need one EveryInfra API key and no platform account or cookie.

| Platform | What the example reads | Per 1,000 calls | All endpoints |
|---|---|---|---|
| [YouTube](youtube/) | Search videos by keyword, read video details and comments, and look up a channel's profile and videos | $0.56 to $0.78 | [27](https://everyinfra.com/en/youtube-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_en_table) |
| [Twitch](twitch/) | Search channels by keyword, read a channel's profile and clips, and list live streams in a category and the top games | $1.39 | [6](https://everyinfra.com/en/twitch-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=twitch_en_table) |
| [Spotify](spotify/) | Search tracks, artists, albums and playlists by keyword, and read a track, an album and an artist's profile | $1.39 | [12](https://everyinfra.com/en/spotify-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_en_table) |
| [SoundCloud](soundcloud/) | Search tracks and playlists by keyword and read a track's details and an artist's profile | $1.39 | [6](https://everyinfra.com/en/soundcloud-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_en_table) |
| [Dailymotion](dailymotion/) | Search videos by keyword and read a video's details, a channel's profile, and the channel's videos | $1.39 | [6](https://everyinfra.com/en/dailymotion-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_en_table) |
| [Odysee](odysee/) | Search videos by keyword and read the content under a tag and what is trending | $1.39 | [4](https://everyinfra.com/en/odysee-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_en_table) |

The last column is the number of live endpoints for that platform, 61 in total.

### Quick start

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/youtube
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "camping gear"
```

For another platform, go to its folder. The commands are in that folder's README. Create the API key in the console: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=en_quickstart#quickstart>

### Claude and Cursor (MCP)

The remote MCP URL is <https://api.everyinfra.com/mcp>. Add the `Authorization: Bearer` header with your API key. EveryInfra runs the server, so you install no local program.

Claude Code:

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor and other clients that read `mcp.json` ([examples/mcp.json](examples/mcp.json)):

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Custom connectors in Claude on the web and desktop, and ChatGPT, accept only a URL. Enter <https://api.everyinfra.com/mcp/all>, sign in to EveryInfra when asked, and allow access. You do not need to enter a key. Full steps: <https://everyinfra.com/en/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=en_mcp>

### Price

Billing is per call, with no monthly fee. Set per-key USD spend caps and RPM limits in the console. A few endpoints count "this item does not exist" as one call, and the platform's README says so. Prices: <https://everyinfra.com/en/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=en_pricing>

Follow applicable law and each platform's terms when you use the data. When you use personal information such as nicknames and avatars, keep only the fields you need.

## 中文

6 个平台的公开数据，用 Python 或 curl 读。每个平台一个目录，能单独运行。只需一把 EveryInfra API Key，不用平台账号和 Cookie。

| 平台 | 示例里有什么 | 每千次 | 全部接口 |
|---|---|---|---|
| [YouTube](youtube/) | 按关键词搜视频，读视频详情和评论，查频道资料和频道视频 | $0.56 到 $0.78 | [27](https://everyinfra.com/youtube-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_zh_table) |
| [Twitch](twitch/) | 按关键词搜频道，读频道资料和直播切片，看某个分类正在直播的频道和热门游戏 | $1.39 | [6](https://everyinfra.com/twitch-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=twitch_zh_table) |
| [Spotify](spotify/) | 按关键词搜歌曲、艺人、专辑和歌单，读单曲、专辑和艺人资料 | $1.39 | [12](https://everyinfra.com/spotify-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_zh_table) |
| [SoundCloud](soundcloud/) | 按关键词搜曲目和歌单，读单曲详情和艺人资料 | $1.39 | [6](https://everyinfra.com/soundcloud-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_zh_table) |
| [Dailymotion](dailymotion/) | 按关键词搜视频，读视频详情、频道资料和频道视频 | $1.39 | [6](https://everyinfra.com/dailymotion-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_zh_table) |
| [Odysee](odysee/) | 按关键词搜视频，读标签下的内容和平台热门 | $1.39 | [4](https://everyinfra.com/odysee-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_zh_table) |

「全部接口」一列是这个平台在线上一共有多少个接口，这 6 个平台合计 61 个。

### 快速开始

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/youtube
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "camping gear"
```

换平台就进另一个目录，命令写在那个目录的 README 里。API Key 在控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=zh_quickstart#quickstart>

### 接进 Claude、Cursor（MCP）

远程 MCP 地址是 <https://api.everyinfra.com/mcp>，请求头加 `Authorization: Bearer` 和 API Key；服务器由 EveryInfra 运行，不用装本地程序。

Claude Code：

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp --header "Authorization: Bearer <API Key>"
```

Cursor 等读 `mcp.json` 的客户端（[examples/mcp.json](examples/mcp.json)）：

```json
{
  "mcpServers": {
    "everyinfra": {
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer <API Key>"
      }
    }
  }
}
```

Claude 网页版和桌面版的自定义连接器、ChatGPT 只能填网址：填 <https://api.everyinfra.com/mcp/all>，连接时登录 EveryInfra 并允许，不用填 Key。完整步骤见 <https://everyinfra.com/mcp-server?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=zh_mcp>

### 怎么收费

按调用次数计费，没有月费。支持在控制台设置单 Key 消费上限与 RPM 速率限制。个别接口查到「内容不存在」也算一次调用，写在那个平台的 README 里。价格见 <https://everyinfra.com/pricing?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=zh_pricing>

用数据时请遵守所在地法律和平台条款，用到昵称、头像等个人信息时只留业务用得上的字段。

<!-- ecosystem-shelf -->
## Official EveryInfra Ecosystem (156 Platforms · 1,595 Structured APIs)

- **Cloud CLI** (no local Chrome/cookies): [`everyinfra/everyinfra-cli`](https://github.com/everyinfra/everyinfra-cli) (`npx @everyinfra/cli` · `uvx --from everyinfra-cli everyinfra`)
- **Dify Marketplace Official Plugin**: [EveryInfra on Dify Marketplace](https://marketplace.dify.ai/plugins/everyinfra/everyinfra)
- **n8n Verified Community Node**: [`n8n-nodes-everyinfra@0.2.3`](https://github.com/everyinfra/n8n-nodes-everyinfra)
- **Official Chrome Extension**: [EveryInfra on Chrome Web Store](https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk)
- **MCP Server & SDKs** (Node · Python · Go · Ruby · LangChain · CrewAI · LlamaIndex · Haystack · PydanticAI · OpenAI Agents · Vercel AI): [`everyinfra/everyinfra-agent-plugins`](https://github.com/everyinfra/everyinfra-agent-plugins)
- **Full API Docs & Console**: [everyinfra.com/en/docs](https://everyinfra.com/en/docs?ref=d1-repo-vidapi-b1)
<!-- /ecosystem-shelf -->

## Updates

One data API test like the ones above, every day on Telegram: [t.me/everyinfra](https://t.me/everyinfra)

每天一条数据接口实测，发在 Telegram 频道：[t.me/everyinfra](https://t.me/everyinfra)

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com](https://everyinfra.com/en/youtube-api?ref=d1-repo-vidapi-b1)
<!-- /company-info -->

## License

MIT
