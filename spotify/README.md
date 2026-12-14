# Spotify API

[English](#english) · [中文](#中文)

## English

This repo reads public Spotify data with Python or curl. You can search tracks, artists, albums and playlists by keyword, and read a track, an album and an artist's profile. You need one EveryInfra API key and no platform account or cookie. These 4 capabilities cost $1.39 per 1,000 calls, and failed calls are not charged. All 12 capabilities: <https://everyinfra.com/en/spotify-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/spotify
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "lofi beats" --out tracks.csv
python main.py track "<track url>"
python main.py album <album id> --out album.json
python main.py artist "https://open.spotify.com/artist/06HL4z0CvFAxyc27GXpf02" --out artist.json
```

- For `track`, `album` and `artist`, pass an open.spotify.com link, a spotify:type:ID URI or a bare ID. The subcommand decides what kind of object it is.
- `search` looks for tracks by default; `--content-type` switches to artists, albums or playlists.
- For `album`, you can use the `album_id` from a `track` result.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"spotify","action":"search","params":{"keyword":"lofi beats"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `track`, `album`, and `artist` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $1.39 |
| `track` | $1.39 |
| `album` | $1.39 |
| `artist` | $1.39 |

- Billing is per call, about $0.0014 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 3 Spotify capabilities are on the platform page: <https://everyinfra.com/en/spotify-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_en_pricing>

### All endpoints and prices

12 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Details | `profile` | $1.39 |
| Search | `search` | $1.39 |
| Artist details | `artist` | $1.39 |
| Track | `track` | $1.39 |
| Album | `album` | $1.39 |
| Playlist | `playlist` | $1.39 |
| Podcast | `podcast` | $1.39 |
| Artist albums | `artist_albums` | $1.39 |
| Podcast show | `show` | $0.96 |
| Show episodes | `show_episodes` | $0.96 |
| Podcast episode | `episode` | $1.39 |
| User profile | `user` | $1.39 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/spotify-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_en_all>

### Fields

These are the fields that the 4 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `type` | Record type; values depend on the capability (for example video / image / text). |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `artists` | List of participating artists. |
| `album_name` | Album name. |
| `image_url` | Image link. |
| `duration_ms` | Duration in **milliseconds** (not seconds; divide by 1000 for seconds). |
| `is_explicit` | Whether it contains explicit content. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/spotify-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_en_fields_search>

#### `track` (track)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `artists` | List of participating artists. |
| `album_name` | Album name. |
| `duration_ms` | Duration in **milliseconds** (not seconds; divide by 1000 for seconds). |
| `play_count` | Play count. |
| `track_number` | Position of the track within the album. |
| `disc_number` | Disc number of the track within its album, from 1 (track). |
| `is_explicit` | Whether it contains explicit content. |
| `release_date` | Release date. |
| `preview_url` | Link to a 30-second preview clip; may be null. |
| `image_url` | Image link. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `album_id` | Album ID. |
| `album_type` | Album type (album/single/compilation). |

All parameters and fields: <https://everyinfra.com/en/spotify-api/track?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_en_fields_track>

#### `album` (album)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `album_type` | Album type (album/single/compilation). |
| `artists` | List of participating artists. |
| `release_date` | Release date. |
| `label` | Record label. |
| `copyright` | Copyright information. |
| `track_count` | Total number of tracks. |
| `image_url` | Image link. |
| `tracks` | List of tracks. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/spotify-api/album?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_en_fields_album>

#### `artist` (artist details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `bio` | Profile bio written by the account; may contain line breaks and emoji. |
| `monthly_listener_count` | Monthly listener count. |
| `follower_count` | Followers. null means not disclosed, not 0. |
| `world_rank` | Global rank. |
| `image_url` | Image link. |
| `header_image_url` | Profile header image. |
| `album_count` | Number of albums. |
| `single_count` | Number of singles. |
| `compilation_count` | Number of compilations. |
| `top_cities` | Cities with the most listeners. |
| `top_tracks` | Top tracks. |
| `related_artists` | Recommended related artists. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/spotify-api/artist?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_en_fields_artist>

### Tested

Before release, we ran the 4 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search "lofi beats" --out tracks.csv` | 2026-11-25 13:20 | 20 | $0.001389 |
| `python main.py track "<track url>"` | 2026-11-25 13:20 | 1 | $0.001389 |
| `python main.py album <album id> --out album.json` | 2026-11-25 13:20 | 1 | $0.001389 |
| `python main.py artist "https://open.spotify.com/artist/06HL4z0CvFAxyc27GXpf02" --out artist.json` | 2026-11-25 13:20 | 1 | $0.001389 |

## 中文

本仓库用 Python 或 curl 读 Spotify 公开数据：按关键词搜歌曲、艺人、专辑和歌单，读单曲、专辑和艺人资料。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 4 个接口每千次 $1.39，失败不收费。这个平台全部 12 个接口：<https://everyinfra.com/spotify-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/spotify
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "lofi beats" --out tracks.csv
python main.py track "<单曲链接>"
python main.py album <专辑 ID> --out album.json
python main.py artist "https://open.spotify.com/artist/06HL4z0CvFAxyc27GXpf02" --out artist.json
```

- `track`、`album`、`artist` 传 open.spotify.com 链接，也可以传 spotify:类型:ID 或裸 ID；查哪类由子命令决定。
- `search` 默认搜歌曲，`--content-type` 换成 artists、albums、playlists。
- `album` 可用 `track` 结果里的 `album_id`。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"spotify","action":"search","params":{"keyword":"lofi beats"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`track`、`album`、`artist` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $1.39 |
| 单曲详情 | `track` | $1.39 |
| 专辑 | `album` | $1.39 |
| 艺人或创作者资料 | `artist` | $1.39 |

- 按调用次数计费，每次约 $0.0014。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 12 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 主页或对象详情 | `profile` | $1.39 |
| 关键词搜索 | `search` | $1.39 |
| 艺人或创作者资料 | `artist` | $1.39 |
| 单曲详情 | `track` | $1.39 |
| 专辑 | `album` | $1.39 |
| 播放列表 | `playlist` | $1.39 |
| 播客 | `podcast` | $1.39 |
| 歌手的专辑 | `artist_albums` | $1.39 |
| 播客节目详情 | `show` | $0.96 |
| 播客节目的单集 | `show_episodes` | $0.96 |
| 播客单集详情 | `episode` | $1.39 |
| 用户资料 | `user` | $1.39 |

每个接口的参数和返回字段：<https://everyinfra.com/spotify-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_zh_all>

### 返回字段

下面是这 4 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `type` | 记录类型，取值随能力而定（如 video / image / text）。 |
| `name` | 名称。 |
| `artists` | 参与艺人列表。 |
| `album_name` | 专辑名称。 |
| `image_url` | 图片链接。 |
| `duration_ms` | 时长，**单位毫秒**（不是秒，除以 1000 才是秒）。 |
| `is_explicit` | 是否含限制级内容。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/spotify-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_zh_fields_search>

#### `track`（单曲详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `artists` | 参与艺人列表。 |
| `album_name` | 专辑名称。 |
| `duration_ms` | 时长，**单位毫秒**（不是秒，除以 1000 才是秒）。 |
| `play_count` | 播放次数。 |
| `track_number` | 该曲在专辑中的序号。 |
| `disc_number` | 曲目在专辑里的碟号（第几张碟），从 1 开始（track）。 |
| `is_explicit` | 是否含限制级内容。 |
| `release_date` | 发行日期。 |
| `preview_url` | 30 秒试听片段链接，可能为 null。 |
| `image_url` | 图片链接。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `album_id` | 专辑 ID。 |
| `album_type` | 专辑类型（album/single/compilation）。 |

完整参数和字段：<https://everyinfra.com/spotify-api/track?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_zh_fields_track>

#### `album`（专辑）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `album_type` | 专辑类型（album/single/compilation）。 |
| `artists` | 参与艺人列表。 |
| `release_date` | 发行日期。 |
| `label` | 唱片公司。 |
| `copyright` | 版权信息。 |
| `track_count` | 曲目总数。 |
| `image_url` | 图片链接。 |
| `tracks` | 曲目列表。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/spotify-api/album?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_zh_fields_album>

#### `artist`（艺人或创作者资料）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `name` | 名称。 |
| `bio` | 个人简介，账号自己填写的文本。 |
| `monthly_listener_count` | 月听众数。 |
| `follower_count` | 粉丝数。 |
| `world_rank` | 全球排名。 |
| `image_url` | 图片链接。 |
| `header_image_url` | 主页头图。 |
| `album_count` | 专辑数量。 |
| `single_count` | 单曲数量。 |
| `compilation_count` | 合辑数量。 |
| `top_cities` | 听众最多的城市。 |
| `top_tracks` | 热门曲目。 |
| `related_artists` | 相关艺人推荐。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/spotify-api/artist?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=spotify_zh_fields_artist>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 4 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search "lofi beats" --out tracks.csv` | 2026-11-25 13:20 | 20 | $0.001389 |
| `python main.py track "<单曲链接>"` | 2026-11-25 13:20 | 1 | $0.001389 |
| `python main.py album <专辑 ID> --out album.json` | 2026-11-25 13:20 | 1 | $0.001389 |
| `python main.py artist "https://open.spotify.com/artist/06HL4z0CvFAxyc27GXpf02" --out artist.json` | 2026-11-25 13:20 | 1 | $0.001389 |

`track` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "4BBVbCXtGYRkRhVtQIverK",
  "play_count": 3893
}
```
