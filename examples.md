# Examples (fictional data only)

All titles, ratings, and reflections below are invented for illustration. They are not anyone's real collection. Poster fields are described, not included — posters are retrieved at runtime and stored in each user's own Space.

## Example records

```json
[
  {
    "titleZh": "雾桥来信",
    "titleOriginal": "Letters from the Fog Bridge",
    "year": 2024,
    "category": "电影",
    "genre": "剧情 / 悬疑",
    "synopsis": "守桥人收到一封来自三十年前的信，决定替陌生人完成未寄出的告别。",
    "reason": "朋友说结尾的长镜头值得在大银幕看。",
    "status": "watchlist",
    "addedDate": "2026-01-03",
    "posterUrl": "<stored in space blob storage>",
    "posterSourceUrl": "<provenance link recorded at retrieval>",
    "sourceUrl": "<provenance link recorded at retrieval>"
  },
  {
    "titleZh": "深夜食堂街",
    "titleOriginal": "Midnight Food Street",
    "year": 2023,
    "category": "剧集",
    "genre": "生活 / 喜剧",
    "synopsis": "一条只在午夜营业的小吃街，每集一位带着心事来的客人。",
    "status": "watched",
    "addedDate": "2025-11-20",
    "watchedDate": "2025-12-01",
    "rating": 4.5,
    "reflection": "（虚构示例）第三集那碗阳春面把我看饿了，也把我看哭了。节奏慢但每集都有回甘，适合冬天晚上慢慢看。"
  },
  {
    "titleZh": "冰原之上",
    "titleOriginal": "Above the Ice Field",
    "year": 2022,
    "category": "纪录片",
    "genre": "自然",
    "synopsis": "跟随科考队在冰原上度过一个极夜，记录光与生命的耐心。",
    "status": "watchlist",
    "addedDate": "2026-01-05"
  }
]
```

Notes:

- The documentary record has no poster field: when no reliable poster is found, the cover stays an honest placeholder until the user uploads one. Never fill it with a generated or lookalike image.
- `reason` （想看理由） is shown on the ticket in preference to `synopsis`.
- Category tabs （电影 / 剧集 / 纪录片） appear because titles of those categories exist; an 动画 tab appears only after the first animation title is added.

## Conversation flows

### Add by name (same-name candidates)

> **User:** 把《信号》加到 Later
>
> **Assistant:** 搜到几个同名的，你要哪一部？
> 1. 信号 Signal · 2016 · 剧集 · 犯罪/悬疑
> 2. 信号 The Signal · 2024 · 剧集 · 科幻/惊悚
> 3. SIGNAL · 纪录片 · 环境
>
> **User:** 第一个
>
> **Assistant:** 已加入待看：信号 (2016)，海报和简介都填好了。现在待看共 4 张。

### Duplicate guard

> **User:** 再加一次《信号》2016
>
> **Assistant:** 已经有这张票了——信号 (2016) 在待看里，2026-01-03 加入的。要查看已有票根，还是仍然再加一张？

### Mark watched with reflection

> **User:** 《深夜食堂街》看完了，4 星半。感想：第三集那碗阳春面把我看饿了，也把我看哭了。
>
> **Assistant:** 票根收好了：深夜食堂街，观看于今天，4.5 星，感想已存。点开票根可以导出长图。

### Poster not found (honest gap)

> **User:** 加一下《雾桥来信》
>
> **Assistant:** 信息找到了（2024，剧情/悬疑），但没找到可靠的官方海报，我先留了占位封面，没有拿假图凑数。你可以截图上传，我帮你裁成封面；或者之后我再帮你找。

### Delete requires confirmation

> **User:** 把《冰原之上》删了
>
> **Assistant:** 确认删除待看里的《冰原之上》(2022) 吗？删了就恢复不了。
>
> **User:** 确认
>
> **Assistant:** 已删除。现在待看共 3 张。
