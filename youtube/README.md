# YouTube API

[English](#english) · [中文](#中文)

## English

This repo reads public YouTube data with Python or curl. You can search videos by keyword, read video details and comments, and look up a channel's profile and videos. You need one EveryInfra API key and no platform account or cookie. These 5 capabilities cost $0.56 to $0.78 per 1,000 calls, and failed calls are not charged. All 27 capabilities: <https://everyinfra.com/en/youtube-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_en_intro>

### Quick start

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/youtube
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<your API key>
python main.py search "camping gear" --out videos.csv
python main.py video "<video url>" --out video.json
python main.py comments "<video url>" --out comments.csv
python main.py channel "<channel url>"
python main.py videos "<channel url>" --out channel_videos.csv
```

- Take the video link from the `url` field of a `search` result, for example https://www.youtube.com/watch?v=<video id>.
- For `channel` and `videos`, pass a channel link. Use the `author_url` from a `search` result, for example https://www.youtube.com/@<handle>.
- Without `--out`, the command prints the first 3 rows as JSON. With `--out`, it saves a .csv or .json file. The CSV has a BOM, so Excel opens it without garbled text.
- Register at everyinfra.com, then create the API key in the console. Steps: <https://everyinfra.com/en/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_en_quickstart#quickstart>

### curl

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"youtube","action":"search","params":{"keyword":"camping gear"}}'
```

All capabilities use the same URL. Change `action` and `params` to call another one. Examples for `video`, `comments`, `profile`, and `user_posts` are in [examples/curl.sh](examples/curl.sh).

### Price

| `action` | Per 1,000 calls |
|---|---|
| `search` | $0.78 |
| `video` | $0.56 |
| `comments` | $0.56 |
| `profile` | $0.56 |
| `user_posts` | $0.56 |

- Billing is per call, about $0.00056 to $0.00078 each. Failed calls, parameter errors and authentication failures are not charged, and neither are empty results.
- Prices for the other 16 YouTube capabilities are on the platform page: <https://everyinfra.com/en/youtube-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_en_pricing>

### All endpoints and prices

27 endpoints are live, with prices as of 2026-12-14. To call one that the example does not use, keep the same URL and change `action`.

| Endpoint | `action` | Per 1,000 calls |
|---|---|---|
| Search | `search` | $0.78 |
| Details | `profile` | $0.56 |
| Posts by user | `user_posts` | $0.56 |
| Video details | `video` | $0.56 |
| Comments | `comments` | $0.56 |
| Followers | `followers` | $0.56 |
| Transcript | `transcript` | $0.56 |
| Shorts | `shorts` | $0.56 |
| Comment replies | `comment_replies` | $0.79 |
| Related posts | `related_posts` | $0.56 |
| Channel ID lookup | `resolve_channel` | $0.56 |
| Community posts | `community_posts` | $0.56 |
| Channel post | `community_post` | $0.56 |
| Channel post comments | `community_post_comments` | $0.56 |
| Search in channel | `search_in_channel` | $0.56 |
| Shorts search | `shorts_search` | $0.79 |
| Account search | `user_search` | $0.56 |
| Search suggestions | `search_suggest` | $0.56 |
| Video formats | `video_formats` | $0.56 |
| Media download links | `media_links` | $0.56 |
| Format stream URL | `stream_url` | $0.56 |
| Channel live streams | `channel_lives` | $0.56 |
| Channel playlists | `channel_playlists` | $0.56 |
| Playlist videos | `playlist_videos` | $0.56 |
| Video search | `video_search` | $0.56 |
| Hashtag | `hashtag` | $0.79 |
| Recommended Shorts | `recommended_shorts` | $0.79 |

Parameters and fields for each endpoint: <https://everyinfra.com/en/youtube-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_en_all>

### Fields

These are the fields that the 5 capabilities returned in our test. Each meaning is the first sentence of the field's entry in the API documentation. The link under each table has the full text.

#### `search` (keyword search)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `author_username` | Author's username (@handle), usually usable in URLs. |
| `author_id` | Author's unique ID on the platform. |
| `author_url` | Link to the author's profile on the platform. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `view_count` | Views or plays. null means not disclosed, not 0. |
| `duration` | Duration. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `thumbnail_url` | Thumbnail link, lower resolution than image_url. |
| `search_rank` | Position in this search's results, starting at 1. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/youtube-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_en_fields_search>

#### `video` (video details)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `author_username` | Author's username (@handle), usually usable in URLs. |
| `author_id` | Author's unique ID on the platform. |
| `author_url` | Link to the author's profile on the platform. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `view_count` | Views or plays. null means not disclosed, not 0. |
| `duration` | Duration. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `thumbnail_url` | Thumbnail link, lower resolution than image_url. |
| `is_comments_disabled` | Whether comments are turned off. |
| `is_members_only` | Whether the video is for members only. |
| `is_paid_partnership` | Whether the video includes a paid promotion. |
| `author_follower_count` | Author's follower count. null means not disclosed. |
| `author_video_count` | Total number of videos on the channel. |
| `author_view_count` | Total views of the channel. |
| `author_created_at` | When the channel was created, ISO 8601 in UTC; absent on some results. |
| `description_links` | Links in the video description: text, url. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/youtube-api/video?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_en_fields_video>

#### `comments` (comments)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `reply_count` | Replies, usually replies to a comment. null means not disclosed. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `is_reply` | Whether this is a reply. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/youtube-api/comments?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_en_fields_comments>

#### `profile` (profile or object details)

| Field | Meaning |
|---|---|
| `channel_id` | Channel ID (starts with UC). |
| `name` | Name of the object itself, for account, product and business capabilities. |
| `url` | Link to the record on the platform. |
| `bio` | Profile bio written by the account; may contain line breaks and emoji. |
| `subscriber_count` | Subscriber count. |
| `video_count` | Number of videos. |
| `view_count` | Views or plays. null means not disclosed, not 0. |
| `is_verified` | Whether the platform verified the account. null means it cannot be determined. |
| `location` | Location description passed through as is; the format varies by platform. |
| `avatar_url` | Avatar image link. |
| `banner_url` | Channel banner. |
| `created_at` | Creation time, same format as posted_at. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |

All parameters and fields: <https://everyinfra.com/en/youtube-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_en_fields_profile>

#### `user_posts` (user content)

| Field | Meaning |
|---|---|
| `id` | The record's unique ID on the platform. |
| `url` | Link to the record on the platform. |
| `title` | Title. null when the platform has no titles (for example text-only posts). |
| `text` | Body text with HTML removed, returned in full and never cut short (on a few platforms the list results themselves carry only an excerpt; the platform's field notes say so). |
| `author_name` | Author's display name. |
| `author_username` | Author's username (@handle), usually usable in URLs. |
| `author_id` | Author's unique ID on the platform. |
| `author_url` | Link to the author's profile on the platform. |
| `like_count` | Likes. null means the platform or this capability does not disclose it; it is not 0. |
| `comment_count` | Comments. null means not disclosed, not 0. |
| `view_count` | Views or plays. null means not disclosed, not 0. |
| `duration` | Duration. |
| `posted_at` | Publish time in ISO 8601, UTC (for example 2026-08-07T12:34:56+00:00). |
| `thumbnail_url` | Thumbnail link, lower resolution than image_url. |
| `author_follower_count` | Author's follower count. null means not disclosed. |
| `search_rank` | Position in this search's results, starting at 1. |
| `platform` | Source platform identifier, the same as platform in the request (for example xiaohongshu, tiktok). |
| `hashtags` | Hashtags in the text, in order of appearance; absent when there are none. |

All parameters and fields: <https://everyinfra.com/en/youtube-api/user_posts?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_en_fields_user_posts>

### Tested

Before release, we ran the 5 commands in Quick start against the live API with this repo's code.

| Command | Time (Singapore, UTC+8) | Rows | Charged |
|---|---|---|---|
| `python main.py search "camping gear" --out videos.csv` | 2026-11-25 12:07 | 10 | $0.000778 |
| `python main.py video "<video url>" --out video.json` | 2026-11-25 12:07 | 1 | $0.000556 |
| `python main.py comments "<video url>" --out comments.csv` | 2026-11-25 12:07 | 20 | $0.000556 |
| `python main.py channel "<channel url>"` | 2026-11-25 12:07 | 1 | $0.000556 |
| `python main.py videos "<channel url>" --out channel_videos.csv` | 2026-11-25 12:08 | 10 | $0.000556 |

## 中文

本仓库用 Python 或 curl 读 YouTube 公开数据：按关键词搜视频，读视频详情和评论，查频道资料和频道视频。只需一把 EveryInfra API Key，不用平台账号和 Cookie。这 5 个接口每千次 $0.56 到 $0.78，失败不收费。这个平台全部 27 个接口：<https://everyinfra.com/youtube-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_zh_intro>

### 快速开始

```bash
git clone https://github.com/everyinfra/video-music-scraper-api.git
cd video-music-scraper-api/youtube
pip install -r requirements.txt
export EVERYINFRA_API_KEY=<你的 API Key>
python main.py search "camping gear" --out videos.csv
python main.py video "<视频链接>" --out video.json
python main.py comments "<视频链接>" --out comments.csv
python main.py channel "<频道链接>"
python main.py videos "<频道链接>" --out channel_videos.csv
```

- 视频链接用 `search` 结果里的 `url`，形如 https://www.youtube.com/watch?v=<视频 ID>。
- `channel` 和 `videos` 传频道链接，用 `search` 结果里的 `author_url`，形如 https://www.youtube.com/@<handle>。
- 不加 `--out` 时打印前 3 条 JSON；加 `--out` 存成 .csv 或 .json。CSV 带 BOM，Excel 直接打开不乱码。
- API Key 在 everyinfra.com 注册后到控制台创建，步骤见 <https://everyinfra.com/docs?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_zh_quickstart#quickstart>

### 用 curl 调

```bash
curl -X POST https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"youtube","action":"search","params":{"keyword":"camping gear"}}'
```

所有能力都发到同一个地址，换 `action` 和 `params` 就行；`video`、`comments`、`profile`、`user_posts` 的写法见 [examples/curl.sh](examples/curl.sh)。

### 价格

| 能力 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $0.78 |
| 视频详情 | `video` | $0.56 |
| 评论 | `comments` | $0.56 |
| 主页或对象详情 | `profile` | $0.56 |
| 用户内容 | `user_posts` | $0.56 |

- 按调用次数计费，每次约 $0.00056 到 $0.00078。失败、参数错误和鉴权失败不收费，空结果也不收费。

### 全部接口和价格

这个平台线上共 27 个接口，2026-12-14 的价格。上面示例没用到的，用同一个地址换 `action` 就能调。

| 接口 | `action` | 每千次 |
|---|---|---|
| 关键词搜索 | `search` | $0.78 |
| 主页或对象详情 | `profile` | $0.56 |
| 用户内容 | `user_posts` | $0.56 |
| 视频详情 | `video` | $0.56 |
| 评论 | `comments` | $0.56 |
| 粉丝数量 | `followers` | $0.56 |
| 视频文稿 | `transcript` | $0.56 |
| Shorts 短视频 | `shorts` | $0.56 |
| 评论回复 | `comment_replies` | $0.79 |
| 相关推荐作品 | `related_posts` | $0.56 |
| 频道链接和编号互查 | `resolve_channel` | $0.56 |
| 频道帖子 | `community_posts` | $0.56 |
| 频道帖子详情 | `community_post` | $0.56 |
| 频道帖子评论 | `community_post_comments` | $0.56 |
| 频道内搜索 | `search_in_channel` | $0.56 |
| Shorts 关键词搜索 | `shorts_search` | $0.79 |
| 账号搜索 | `user_search` | $0.56 |
| 搜索联想词 | `search_suggest` | $0.56 |
| 视频格式信息 | `video_formats` | $0.56 |
| 作品下载链接 | `media_links` | $0.56 |
| 单个格式的播放地址 | `stream_url` | $0.56 |
| 频道直播 | `channel_lives` | $0.56 |
| 频道播放列表 | `channel_playlists` | $0.56 |
| 播放列表视频 | `playlist_videos` | $0.56 |
| 视频搜索 | `video_search` | $0.56 |
| 话题内容 | `hashtag` | $0.79 |
| 推荐 Shorts | `recommended_shorts` | $0.79 |

每个接口的参数和返回字段：<https://everyinfra.com/youtube-api?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_zh_all>

### 返回字段

下面是这 5 个能力实测返回的字段，含义取自接口文档每条说明的第一句，完整说明在每张表下面的链接里。

#### `search`（关键词搜索）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_username` | 作者用户名（@handle），通常可用于拼 URL。 |
| `author_id` | 作者在原平台的唯一 ID。 |
| `author_url` | 作者在原平台的主页链接。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `view_count` | 浏览/播放数。 |
| `duration` | 时长。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `thumbnail_url` | 缩略图链接，分辨率低于 image_url。 |
| `search_rank` | 在这次搜索结果里的名次，从 1 开始。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/youtube-api/search?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_zh_fields_search>

#### `video`（视频详情）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_username` | 作者用户名（@handle），通常可用于拼 URL。 |
| `author_id` | 作者在原平台的唯一 ID。 |
| `author_url` | 作者在原平台的主页链接。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `view_count` | 浏览/播放数。 |
| `duration` | 时长。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `thumbnail_url` | 缩略图链接，分辨率低于 image_url。 |
| `is_comments_disabled` | 是否关闭评论。 |
| `is_members_only` | 是否会员专享视频。 |
| `is_paid_partnership` | 是否含付费推广。 |
| `author_follower_count` | 作者粉丝数。 |
| `author_video_count` | 频道视频总数。 |
| `author_view_count` | 频道总播放量。 |
| `author_created_at` | 频道创建时间，ISO 8601 格式、UTC；部分结果没有。 |
| `description_links` | 视频简介里的链接：text、url。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/youtube-api/video?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_zh_fields_video>

#### `comments`（评论）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `like_count` | 点赞数。 |
| `reply_count` | 回复数，通常用于评论的子回复。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `is_reply` | 是否为回复。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/youtube-api/comments?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_zh_fields_comments>

#### `profile`（主页或对象详情）

| 字段 | 含义 |
|---|---|
| `channel_id` | 频道 ID（UC 开头）。 |
| `name` | 名称。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `bio` | 个人简介，账号自己填写的文本。 |
| `subscriber_count` | 订阅数。 |
| `video_count` | 视频数。 |
| `view_count` | 浏览/播放数。 |
| `is_verified` | 是否为平台认证账号（蓝V等）。 |
| `location` | 地理位置描述，原文透传，格式随平台而异。 |
| `avatar_url` | 头像图片链接。 |
| `banner_url` | 频道横幅。 |
| `created_at` | 创建时间，格式同 posted_at。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |

完整参数和字段：<https://everyinfra.com/youtube-api/profile?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_zh_fields_profile>

#### `user_posts`（用户内容）

| 字段 | 含义 |
|---|---|
| `id` | 该记录在原平台上的唯一标识。 |
| `url` | 该记录在原平台上的可访问链接。 |
| `title` | 标题。 |
| `text` | 正文内容，已去除 HTML 标签，全文返回、不截断（个别平台的列表结果本身只有摘要，以该平台的字段说明为准）。 |
| `author_name` | 作者昵称（显示名）。 |
| `author_username` | 作者用户名（@handle），通常可用于拼 URL。 |
| `author_id` | 作者在原平台的唯一 ID。 |
| `author_url` | 作者在原平台的主页链接。 |
| `like_count` | 点赞数。 |
| `comment_count` | 评论数。 |
| `view_count` | 浏览/播放数。 |
| `duration` | 时长。 |
| `posted_at` | 发布时间，ISO 8601 格式、UTC 时区（如 2026-08-07T12:34:56+00:00）。 |
| `thumbnail_url` | 缩略图链接，分辨率低于 image_url。 |
| `author_follower_count` | 作者粉丝数。 |
| `search_rank` | 在这次搜索结果里的名次，从 1 开始。 |
| `platform` | 数据来源平台标识，与请求里的 platform 一致（如 xiaohongshu、tiktok）。 |
| `hashtags` | 正文里的话题标签数组，按出现顺序；没有时不出现这个字段。 |

完整参数和字段：<https://everyinfra.com/youtube-api/user_posts?utm_source=github&utm_medium=example_repo&utm_campaign=video-music-scraper-api&utm_content=youtube_zh_fields_user_posts>

### 实测记录

发布前用本仓的代码对线上接口跑过一遍，命令就是「快速开始」里的 5 条。

| 命令 | 时间（新加坡时间） | 返回条数 | 扣费 |
|---|---|---|---|
| `python main.py search "camping gear" --out videos.csv` | 2026-11-25 12:07 | 10 | $0.000778 |
| `python main.py video "<视频链接>" --out video.json` | 2026-11-25 12:07 | 1 | $0.000556 |
| `python main.py comments "<视频链接>" --out comments.csv` | 2026-11-25 12:07 | 20 | $0.000556 |
| `python main.py channel "<频道链接>"` | 2026-11-25 12:07 | 1 | $0.000556 |
| `python main.py videos "<频道链接>" --out channel_videos.csv` | 2026-11-25 12:08 | 10 | $0.000556 |

`video` 返回的一条（正文截到 60 字，作者字段没放进来）：

```json
{
  "id": "uWrxqBSvB3o",
  "title": "Weird New Camping Gear Everyone's Buying",
  "text": "In this video, I handed 7 pieces of outdoor gear to Jon for …",
  "like_count": 2575,
  "comment_count": 203,
  "view_count": 205141,
  "duration": "00:20:29",
  "posted_at": "2026-01-31T16:01:27+00:00"
}
```
