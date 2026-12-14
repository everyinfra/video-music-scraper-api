# Dailymotion API

[English](#english) · [中文](#中文)

## English

This repo reads public Dailymotion data with Python or curl. You can search videos by keyword and read a video's details, a channel's profile, and the channel's videos. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 6 capabilities: <https://everyinfra.com/en/dailymotion-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/dailymotion
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search football --out videos.csv
python main.py video "<video url>" --out video.json
python main.py channel https://www.dailymotion.com/euronews-en
python main.py channel-videos https://www.dailymotion.com/euronews-en --out channel_videos.csv
```

- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"dailymotion","action":"search","params":{"keyword":"football"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `video`, `channel`, and `channel_videos` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `video` | $1.39 |
| `channel` | $1.39 |
| `channel_videos` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 2 Dailymotion capabilities are on the platform page: <https://everyinfra.com/en/dailymotion-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_en_pricing>

### All endpoints and prices

6 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Video details | `video` | $1.39 |
| Comments | `comments` | $1.39 |
| Channel | `channel` | $1.39 |
| Channel videos | `channel_videos` | $1.39 |
| Playlist | `playlist` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/dailymotion-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |
| `is_live` | Whether the item is live content. |
| `thumbnail_url` | Thumbnail link, lower resolution than image_url. |
| `channel_id` | Channel ID. |
| `channel_name` | Channel name. |
| `channel_url` | Channel link. |
| `created_at` | Creation time, same format as posted_at. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_sec` | Video length in seconds, the same value as duration_seconds (both names are returned). |

All parameters and fields: <https://everyinfra.com/en/dailymotion-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_en_fields_search>

#### `video` (video details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `description` | Summary or description, usually shorter than text. |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |
| `view_count` | Views or plays. null means not disclosed, not 0. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `tags` | Array of tags. |
| `is_live` | Whether the item is live content. |
| `thumbnail_url` | Thumbnail link, lower resolution than image_url. |
| `channel_id` | Channel ID. |
| `channel_name` | Channel name. |
| `channel_url` | Channel link. |
| `created_at` | Creation time, same format as posted_at. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_sec` | Video length in seconds, the same value as duration_seconds (both names are returned). |

All parameters and fields: <https://everyinfra.com/en/dailymotion-api/video?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_en_fields_video>

#### `channel` (channel)

| Field | Meaning |
|---|---|
| `channel_id` | Channel ID. |
| `username` | Username (@handle). |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `display_name` | Display name; can differ from username. |
| `description` | Summary or description, usually shorter than text. |
| `url` | Link to the record on the platform. |
| `avatar_url` | Avatar image link. |
| `follower_count` | Followers. null means not disclosed, not 0. |
| `video_count` | Number of videos: for channel, the total videos in the channel; for playlist, the videos in that playlist. |
| `recent_videos` | Recently published videos, each with its title, link, view count, duration and so on; absent when there are none. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/dailymotion-api/channel?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_en_fields_channel>

#### `channel_videos` (channel videos)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `description` | Summary or description, usually shorter than text. |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |
| `view_count` | Views or plays. null means not disclosed, not 0. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `category` | Category name in the platform's own taxonomy, not normalized across platforms. |
| `tags` | Array of tags. |
| `is_live` | Whether the item is live content. |
| `thumbnail_url` | Thumbnail link, lower resolution than image_url. |
| `channel_id` | Channel ID. |
| `channel_name` | Channel name. |
| `channel_url` | Channel link. |
| `created_at` | Creation time, same format as posted_at. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_sec` | Video length in seconds, the same value as duration_seconds (both names are returned). |

All parameters and fields: <https://everyinfra.com/en/dailymotion-api/channel_videos?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_en_fields_channel_videos>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search football --out videos.csv` | 2026-11-29 19:30 | 10 | $0.001389 |
| `python main.py video "<video url>" --out video.json` | 2026-11-29 19:30 | 1 | $0.001389 |
| `python main.py channel https://www.dailymotion.com/euronews-en` | 2026-11-29 19:31 | 1 | $0.001389 |
| `python main.py channel-videos https://www.dailymotion.com/euronews-en --out channel_videos.csv` | 2026-11-29 19:31 | 20 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Dailymotion 公开数据：按关键词搜视频，读视频详情、频道资料和频道视频。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.39，失败不收费。这个平台全部 6 个接口：<https://everyinfra.com/dailymotion-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/dailymotion
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search football --out videos.csv
python main.py video "<视频链接>" --out video.json
python main.py channel https://www.dailymotion.com/euronews-en
python main.py channel-videos https://www.dailymotion.com/euronews-en --out channel_videos.csv
```

- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"dailymotion","action":"search","params":{"keyword":"football"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`video`、`channel`、`channel_videos` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 视频详情 | `video` | $1.39 |
| 频道资料 | `channel` | $1.39 |
| 频道视频 | `channel_videos` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 6 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 视频详情 | `video` | $1.39 |
| 评论 | `comments` | $1.39 |
| 频道资料 | `channel` | $1.39 |
| 频道视频 | `channel_videos` | $1.39 |
| 播放列表 | `playlist` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/dailymotion-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `duration_seconds` | 时长，单位秒。 |
| `is_live` | 是否为直播内容。 |
| `thumbnail_url` | 缩略图链接，分辨率低于 image_url。 |
| `channel_id` | 频道 ID。 |
| `channel_name` | 频道名。 |
| `channel_url` | 频道链接。 |
| `created_at` | 创建时间，格式同 posted_at。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_sec` | 视频时长，单位秒，与 duration_seconds 同值（两个名字都返回）。 |

完整参数和字段：<https://everyinfra.com/dailymotion-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_zh_fields_search>

#### `video`（视频详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `description` | 简介或描述，通常比 text 短。 |
| `duration_seconds` | 时长，单位秒。 |
| `view_count` | 浏览/播放数。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `tags` | 标签数组。 |
| `is_live` | 是否为直播内容。 |
| `thumbnail_url` | 缩略图链接，分辨率低于 image_url。 |
| `channel_id` | 频道 ID。 |
| `channel_name` | 频道名。 |
| `channel_url` | 频道链接。 |
| `created_at` | 创建时间，格式同 posted_at。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_sec` | 视频时长，单位秒，与 duration_seconds 同值（两个名字都返回）。 |

完整参数和字段：<https://everyinfra.com/dailymotion-api/video?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_zh_fields_video>

#### `channel`（频道资料）

| 字段 | 含义 |
|---|---|
| `channel_id` | 频道 ID。 |
| `username` | 用户名（@handle）。 |
| `name` | 名称。 |
| `display_name` | 显示名，可能与 username 不同。 |
| `description` | 简介或描述，通常比 text 短。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `avatar_url` | 头像图片链接。 |
| `follower_count` | 粉丝数。 |
| `video_count` | 视频数：channel 是频道视频总数，playlist 是该播放列表里的视频数。 |
| `recent_videos` | 最近发布的视频列表，每项是一个视频（标题、链接、播放数、时长等）；没有时不出现这个字段。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/dailymotion-api/channel?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_zh_fields_channel>

#### `channel_videos`（频道视频）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `description` | 简介或描述，通常比 text 短。 |
| `duration_seconds` | 时长，单位秒。 |
| `view_count` | 浏览/播放数。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `category` | 分类名称，取值为原平台的分类体系，未做跨平台归一。 |
| `tags` | 标签数组。 |
| `is_live` | 是否为直播内容。 |
| `thumbnail_url` | 缩略图链接，分辨率低于 image_url。 |
| `channel_id` | 频道 ID。 |
| `channel_name` | 频道名。 |
| `channel_url` | 频道链接。 |
| `created_at` | 创建时间，格式同 posted_at。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_sec` | 视频时长，单位秒，与 duration_seconds 同值（两个名字都返回）。 |

完整参数和字段：<https://everyinfra.com/dailymotion-api/channel_videos?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=dailymotion_zh_fields_channel_videos>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search football --out videos.csv` | 2026-11-29 19:30 | 10 | $0.001389 |
| `python main.py video "<视频链接>" --out video.json` | 2026-11-29 19:30 | 1 | $0.001389 |
| `python main.py channel https://www.dailymotion.com/euronews-en` | 2026-11-29 19:31 | 1 | $0.001389 |
| `python main.py channel-videos https://www.dailymotion.com/euronews-en --out channel_videos.csv` | 2026-11-29 19:31 | 20 | $0.001389 |

`video` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "xby5bsu",
  "title": "Attack! Wild Football! - Full Episodes",
  "description": "Attack! Wild Football! Completed Movie <br />#Short Drama #S…",
  "duration_seconds": 6688,
  "view_count": 15,
  "like_count": 0,
  "comment_count": 0,
  "category": "FUN",
  "tags": [
    "#short",
    "#fullmovie",
    "#englishsub"
  ],
  "duration_sec": 6688
}
```
