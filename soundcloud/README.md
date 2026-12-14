# SoundCloud API

[English](#english) · [中文](#中文)

## English

This repo reads public SoundCloud data with Python or curl. You can search tracks and playlists by keyword and read a track's details and an artist's profile. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 6 capabilities: <https://everyinfra.com/en/soundcloud-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/soundcloud
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search lofi --out tracks.csv
python main.py track "<track url>" --out track.json
python main.py artist "<artist url>"
python main.py playlists lofi --out playlists.csv
```

- For `track`, pass a track link. For `artist`, pass a soundcloud.com/<artist> page (a track link also works; the artist part is used). The `url` and `artist_url` from a `search` result work.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"soundcloud","action":"search","params":{"keyword":"lofi"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `track`, `artist`, and `search_playlists` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `track` | $1.39 |
| `artist` | $1.39 |
| `search_playlists` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 2 SoundCloud capabilities are on the platform page: <https://everyinfra.com/en/soundcloud-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_en_pricing>

### All endpoints and prices

6 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| User search | `search_users` | $1.39 |
| Playlist search | `search_playlists` | $1.39 |
| Track | `track` | $1.39 |
| Artist details | `artist` | $1.39 |
| Playlist | `playlist` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/soundcloud-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `tags` | Array of tags. |
| `duration_sec` | Duration in **seconds** (note: other platforms use duration_ms in milliseconds). |
| `artist_name` | Artist name. |
| `artist_url` | Artist's profile page. |
| `artist_avatar_url` | Artist's avatar. |
| `artist_follower_count` | Artist's follower count. |
| `artist_verified` | Whether the artist is verified. |
| `play_count` | Play count. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `repost_count` | Reposts (as distinct from quote posts). null means not disclosed. |
| `download_count` | Number of downloads. |
| `artwork_url` | Cover image. |
| `license` | Copyright license type (including Creative Commons licenses; check before making derivative works). |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |
| `genre` | Genre. |

All parameters and fields: <https://everyinfra.com/en/soundcloud-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_en_fields_search>

#### `track` (track)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `genre` | Genre. |
| `tags` | Array of tags. |
| `duration_sec` | Duration in **seconds** (note: other platforms use duration_ms in milliseconds). |
| `artist_name` | Artist name. |
| `artist_url` | Artist's profile page. |
| `artist_avatar_url` | Artist's avatar. |
| `artist_follower_count` | Artist's follower count. |
| `artist_verified` | Whether the artist is verified. |
| `play_count` | Play count. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `repost_count` | Reposts (as distinct from quote posts). null means not disclosed. |
| `download_count` | Number of downloads. |
| `artwork_url` | Cover image. |
| `license` | Copyright license type (including Creative Commons licenses; check before making derivative works). |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |

In this test `text`, `genre`, and `tags` were empty. Not every record has a value for them.

All parameters and fields: <https://everyinfra.com/en/soundcloud-api/track?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_en_fields_track>

#### `artist` (artist details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `username` | Username (@handle). |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `bio` | Profile bio written by the account; may contain line breaks and emoji. |
| `avatar_url` | Avatar image link. |
| `city` | City name in the platform's language, not normalized. |
| `country` | Country or region: a full name or an ISO code depending on the platform, not normalized. |
| `follower_count` | Followers. null means not disclosed, not 0. |
| `following_count` | Accounts followed. null means not disclosed, not 0. |
| `track_count` | Number of tracks. |
| `playlist_count` | Number of playlists. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `is_verified` | Whether the platform verified the account. null means it cannot be determined. |
| `is_pro` | Whether it is a paid Pro account. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

In this test `bio` and `city` were empty. Not every record has a value for them.

All parameters and fields: <https://everyinfra.com/en/soundcloud-api/artist?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_en_fields_artist>

#### `search_playlists` (playlist search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `url` | Link to the record on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `genre` | Genre. |
| `track_count` | Number of tracks. |
| `duration_sec` | Duration in **seconds** (note: other platforms use duration_ms in milliseconds). |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `repost_count` | Reposts (as distinct from quote posts). null means not disclosed. |
| `is_album` | Whether it is an album. |
| `artwork_url` | Cover image. |
| `artist_name` | Artist name. |
| `artist_url` | Artist's profile page. |
| `artist_verified` | Whether the artist is verified. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |

All parameters and fields: <https://everyinfra.com/en/soundcloud-api/search_playlists?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_en_fields_search_playlists>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search lofi --out tracks.csv` | 2026-11-29 19:16 | 20 | $0.001389 |
| `python main.py track "<track url>" --out track.json` | 2026-11-29 19:16 | 1 | $0.001389 |
| `python main.py artist "<artist url>"` | 2026-11-29 19:16 | 1 | $0.001389 |
| `python main.py playlists lofi --out playlists.csv` | 2026-11-29 19:17 | 20 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 SoundCloud 公开数据：按关键词搜曲目和歌单，读单曲详情和艺人资料。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.39，失败不收费。这个平台全部 6 个接口：<https://everyinfra.com/soundcloud-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/soundcloud
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search lofi --out tracks.csv
python main.py track "<曲目链接>" --out track.json
python main.py artist "<艺人主页>"
python main.py playlists lofi --out playlists.csv
```

- `track` 传具体曲目链接；`artist` 传 soundcloud.com/<作者> 主页（给曲目链接也会截出作者）。两者都可用 `search` 结果里的 `url` 和 `artist_url`。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"soundcloud","action":"search","params":{"keyword":"lofi"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`track`、`artist`、`search_playlists` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 单曲详情 | `track` | $1.39 |
| 艺人或创作者资料 | `artist` | $1.39 |
| 播放列表搜索 | `search_playlists` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 6 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 用户搜索 | `search_users` | $1.39 |
| 播放列表搜索 | `search_playlists` | $1.39 |
| 单曲详情 | `track` | $1.39 |
| 艺人或创作者资料 | `artist` | $1.39 |
| 播放列表 | `playlist` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/soundcloud-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `tags` | 标签数组。 |
| `duration_sec` | 时长，**单位秒**（注意与别的平台 duration_ms 毫秒不同）。 |
| `artist_name` | 音乐人名称。 |
| `artist_url` | 音乐人主页。 |
| `artist_avatar_url` | 音乐人头像。 |
| `artist_follower_count` | 音乐人粉丝数。 |
| `artist_verified` | 音乐人是否认证。 |
| `play_count` | 播放量。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `repost_count` | 转发数（区别于引用转发）。 |
| `download_count` | 下载数。 |
| `artwork_url` | 封面图。 |
| `license` | 版权许可类型（含 CC 协议，做二创前必看）。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_seconds` | 时长，单位秒。 |
| `genre` | 流派。 |

完整参数和字段：<https://everyinfra.com/soundcloud-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_zh_fields_search>

#### `track`（单曲详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `genre` | 流派。 |
| `tags` | 标签数组。 |
| `duration_sec` | 时长，**单位秒**（注意与别的平台 duration_ms 毫秒不同）。 |
| `artist_name` | 音乐人名称。 |
| `artist_url` | 音乐人主页。 |
| `artist_avatar_url` | 音乐人头像。 |
| `artist_follower_count` | 音乐人粉丝数。 |
| `artist_verified` | 音乐人是否认证。 |
| `play_count` | 播放量。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `repost_count` | 转发数（区别于引用转发）。 |
| `download_count` | 下载数。 |
| `artwork_url` | 封面图。 |
| `license` | 版权许可类型（含 CC 协议，做二创前必看）。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_seconds` | 时长，单位秒。 |

这次实测里 `text`、`genre`、`tags` 是空的，不是每条记录都有。

完整参数和字段：<https://everyinfra.com/soundcloud-api/track?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_zh_fields_track>

#### `artist`（艺人或创作者资料）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `username` | 用户名（@handle）。 |
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `bio` | 个人简介，账号自己填写的文本。 |
| `avatar_url` | 头像图片链接。 |
| `city` | 城市名，用原平台的语言书写，未做中英归一。 |
| `country` | 国家或地区。 |
| `follower_count` | 粉丝数。 |
| `following_count` | 关注数。 |
| `track_count` | 曲目数。 |
| `playlist_count` | 歌单数。 |
| `like_count` | 点赞数。 |
| `is_verified` | 是否为平台认证账号（蓝V等）。 |
| `is_pro` | 是否为 Pro 付费账号。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

这次实测里 `bio`、`city` 是空的，不是每条记录都有。

完整参数和字段：<https://everyinfra.com/soundcloud-api/artist?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_zh_fields_artist>

#### `search_playlists`（播放列表搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `title` | 标题。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `genre` | 流派。 |
| `track_count` | 曲目数。 |
| `duration_sec` | 时长，**单位秒**（注意与别的平台 duration_ms 毫秒不同）。 |
| `like_count` | 点赞数。 |
| `repost_count` | 转发数（区别于引用转发）。 |
| `is_album` | 是否为专辑。 |
| `artwork_url` | 封面图。 |
| `artist_name` | 音乐人名称。 |
| `artist_url` | 音乐人主页。 |
| `artist_verified` | 音乐人是否认证。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_seconds` | 时长，单位秒。 |

完整参数和字段：<https://everyinfra.com/soundcloud-api/search_playlists?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=soundcloud_zh_fields_search_playlists>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search lofi --out tracks.csv` | 2026-11-29 19:16 | 20 | $0.001389 |
| `python main.py track "<曲目链接>" --out track.json` | 2026-11-29 19:16 | 1 | $0.001389 |
| `python main.py artist "<艺人主页>"` | 2026-11-29 19:16 | 1 | $0.001389 |
| `python main.py playlists lofi --out playlists.csv` | 2026-11-29 19:17 | 20 | $0.001389 |

`track` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": 970578727,
  "title": "Sinh Ra Đã Là Thứ Đối Lập Nhau Freak D Lofi Ver  Emcee L Da LAB ft Badbie",
  "duration_sec": 240,
  "artist_follower_count": 3351,
  "play_count": 13344410,
  "like_count": 81025,
  "comment_count": 2448,
  "repost_count": 2003,
  "download_count": 0,
  "posted_at": "2021-01-22T14:19:24+00:00",
  "duration_seconds": 240
}
```
