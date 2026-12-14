# Odysee API

[English](#english) · [中文](#中文)

## English

This repo reads public Odysee data with Python or curl. You can search videos by keyword and read the content under a tag and what is trending. You need one EveryInfra API key and no platform account or cookie. These 3 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 4 capabilities: <https://everyinfra.com/en/odysee-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/odysee
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search bitcoin --out videos.csv
python main.py tag science --out tag.csv
python main.py trending --out trending.csv
```

- For `tag`, pass a content tag (a leading # is fine), not a free-text keyword. `--sort popular` ranks by support received, not by view count.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"odysee","action":"search","params":{"keyword":"bitcoin"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `tag` and `trending` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `tag` | $1.39 |
| `trending` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- `search` is billed by the rows you ask for: every 20 rows count as one call, and blocks that come back with no rows are not charged.
- `trending` is billed by the rows you ask for: every 20 rows count as one call, and blocks that come back with no rows are not charged.

### All endpoints and prices

4 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $1.39 |
| Trending | `trending` | $1.39 |
| Posts by user | `user_posts` | $32.00 |
| Tag | `tag` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/odysee-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_en_all>

### Fields

These are the fields that the 3 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `description` | Summary or description, usually shorter than text. |
| `channel_name` | Channel name. |
| `channel_id` | Channel ID. |
| `url` | Link to the record on the platform. |
| `thumbnail_url` | Thumbnail link, lower resolution than image_url. |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |
| `view_count` | Views or plays. null means not disclosed, not 0. |
| `published_at` | Publish time. |
| `tags` | Array of tags. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_sec` | Duration in seconds, the same value as duration_seconds (both names are returned); null for content that is not video or audio. |

All parameters and fields: <https://everyinfra.com/en/odysee-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_en_fields_search>

#### `tag` (tag)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `description` | Summary or description, usually shorter than text. |
| `channel_name` | Channel name. |
| `channel_id` | Channel ID. |
| `channel_url` | Channel link. |
| `url` | Link to the record on the platform. |
| `thumbnail_url` | Thumbnail link, lower resolution than image_url. |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |
| `published_at` | Publish time. |
| `media_type` | Media type. |
| `languages` | Content languages. |
| `tags` | Array of tags. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_sec` | Duration in seconds, the same value as duration_seconds (both names are returned); null for content that is not video or audio. |

All parameters and fields: <https://everyinfra.com/en/odysee-api/tag?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_en_fields_tag>

#### `trending` (trending list)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `description` | Summary or description, usually shorter than text. |
| `channel_name` | Channel name. |
| `channel_id` | Channel ID. |
| `url` | Link to the record on the platform. |
| `thumbnail_url` | Thumbnail link, lower resolution than image_url. |
| `duration_seconds` | Duration in seconds. null for content that is not video or audio. |
| `view_count` | Views or plays. null means not disclosed, not 0. |
| `published_at` | Publish time. |
| `tags` | Array of tags. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `duration_sec` | Duration in seconds, the same value as duration_seconds (both names are returned); null for content that is not video or audio. |

All parameters and fields: <https://everyinfra.com/en/odysee-api/trending?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_en_fields_trending>

### Tested

Before release, we ran the 3 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search bitcoin --out videos.csv` | 2026-12-06 09:52 | 20 | $0.001389 |
| `python main.py tag science --out tag.csv` | 2026-12-06 09:52 | 20 | $0.001389 |
| `python main.py trending --out trending.csv` | 2026-12-06 09:52 | 20 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Odysee 公开数据：按关键词搜视频，读标签下的内容和平台热门。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 3 个接口每千次 $1.39，失败不收费。这个平台全部 4 个接口：<https://everyinfra.com/odysee-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/odysee
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search bitcoin --out videos.csv
python main.py tag science --out tag.csv
python main.py trending --out trending.csv
```

- `tag` 传内容标签（可带 #），不是全文关键词；`--sort popular` 按内容获得的支持金额排，不是按观看数。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"odysee","action":"search","params":{"keyword":"bitcoin"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`tag`、`trending` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 标签内容 | `tag` | $1.39 |
| 热榜 | `trending` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。
- `search` 按要的条数计费，每 20 条算一次调用，没返回数据的部分不收费。
- `trending` 按要的条数计费，每 20 条算一次调用，没返回数据的部分不收费。

### 全部接口和价格

这个平台线上共 4 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 热榜 | `trending` | $1.39 |
| 用户内容 | `user_posts` | $32.00 |
| 标签内容 | `tag` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/odysee-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_zh_all>

### 返回字段

下面是这 3 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `title` | 标题。 |
| `description` | 简介或描述，通常比 text 短。 |
| `channel_name` | 频道名。 |
| `channel_id` | 频道 ID。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `thumbnail_url` | 缩略图链接，分辨率低于 image_url。 |
| `duration_seconds` | 时长，单位秒。 |
| `view_count` | 浏览/播放数。 |
| `published_at` | 发布时间。 |
| `tags` | 标签数组。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_sec` | 内容时长，单位秒，与 duration_seconds 同值（两个名字都返回）；不是视频或音频的内容为 null。 |

完整参数和字段：<https://everyinfra.com/odysee-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_zh_fields_search>

#### `tag`（标签内容）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `title` | 标题。 |
| `description` | 简介或描述，通常比 text 短。 |
| `channel_name` | 频道名。 |
| `channel_id` | 频道 ID。 |
| `channel_url` | 频道链接。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `thumbnail_url` | 缩略图链接，分辨率低于 image_url。 |
| `duration_seconds` | 时长，单位秒。 |
| `published_at` | 发布时间。 |
| `media_type` | 媒体类型。 |
| `languages` | 内容语言。 |
| `tags` | 标签数组。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_sec` | 内容时长，单位秒，与 duration_seconds 同值（两个名字都返回）；不是视频或音频的内容为 null。 |

完整参数和字段：<https://everyinfra.com/odysee-api/tag?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_zh_fields_tag>

#### `trending`（热榜）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `title` | 标题。 |
| `description` | 简介或描述，通常比 text 短。 |
| `channel_name` | 频道名。 |
| `channel_id` | 频道 ID。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `thumbnail_url` | 缩略图链接，分辨率低于 image_url。 |
| `duration_seconds` | 时长，单位秒。 |
| `view_count` | 浏览/播放数。 |
| `published_at` | 发布时间。 |
| `tags` | 标签数组。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `duration_sec` | 内容时长，单位秒，与 duration_seconds 同值（两个名字都返回）；不是视频或音频的内容为 null。 |

完整参数和字段：<https://everyinfra.com/odysee-api/trending?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=odysee_zh_fields_trending>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 3 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search bitcoin --out videos.csv` | 2026-12-06 09:52 | 20 | $0.001389 |
| `python main.py tag science --out tag.csv` | 2026-12-06 09:52 | 20 | $0.001389 |
| `python main.py trending --out trending.csv` | 2026-12-06 09:52 | 20 | $0.001389 |

`search` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "e31b86a4eddfb16cb548e5ba8878a4661842a232",
  "title": "Why I'm Not Voting in 2024 (hint: the Woman Question)",
  "duration_seconds": "4262",
  "view_count": "110001",
  "published_at": "2024-11-01T18:04:33+00:00",
  "tags": "trump election;incel;manosphere;red pill;christ pill",
  "duration_sec": "4262"
}
```
