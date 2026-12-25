# Later · A Quiet Shelf

> A little space for stories you haven't watched, and stories you want to remember.
>
> 把故事先放在这里，等生活空出来一点。

**AI Agent Application · Product Design · Reusable Skill**

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Muse-orange)

## 01 · Product Overview | 产品概述

Later is an AI-powered personal media collection and viewing journal, built as a reusable Skill for an AI assistant.

It combines intelligent media retrieval, natural language interaction, persistent data management, and a ticket-inspired visual experience.

Instead of manually searching for posters and filling in movie information, users can simply tell their assistant what they want to watch or what they have watched.

Later 是一个基于 AI Agent 的个人影视收藏与观影记录产品。通过自然语言交互、影视信息检索、结构化数据管理和票根式视觉设计，降低影视收藏与记录的操作成本。

## 02 · Product Preview | 产品展示

### Core Experience · 核心体验

\<p align="center">   \<img src="screenshots/01-watchlist.png" width="30%" />   \<img src="screenshots/02-ticket-collection.png" width="30%" />   \<img src="screenshots/03-viewing-detail.png" width="30%" /> \</p>

\<p align="center">   Watchlist 待看 · Ticket Collection 我的票根 · Viewing Journal 观影记录 \</p>

### Key Features · 特色功能

\<p align="center">   \<img src="screenshots/04-smart-search.png" width="30%" />   \<img src="screenshots/10-ticket-actions.png" width="30%" />   \<img src="screenshots/06-share-poster.png" width="30%" /> \</p>

\<p align="center">   Smart Search 智能检索 · Ticket Management 票根管理 · Shareable Poster 长图分享 \</p>

- **Smart Collection** — Retrieve media information and real posters with minimal input.
- **Personal Journal** — Keep viewing dates, ratings and personal reflections.
- **Visual Sharing** — Turn viewing memories into shareable ticket-style images.
- **AI Agent Interaction** — Manage your collection through natural language or the visual interface.


## 03 · AI Agent Workflow | 智能体交互

Later supports two interaction modes: a graphical interface and natural language conversation with an AI assistant.

用户既可以通过可视化界面管理影视收藏，也可以直接通过自然语言让 Agent 完成操作。

### Case 01 — Natural Language Collection

**自然语言收藏与信息补全**

User:

> 给我在 Later 里添加白日梦想家。因为我朋友说很好看。

The assistant:

1. Identifies the user's collection intent.
2. Extracts the media title and personal reason.
3. Retrieves matching media information and poster.
4. Writes structured information into the collection Space.
5. Returns the operation result.

<p align="center">
  <img src="screenshots/07-agent-add.png" width="43%" />
  <img src="screenshots/08-agent-add-result.png" width="43%" />
</p>

In this example, the initial Chinese-title search did not return the desired result. The assistant retried using the English title and successfully added the work.

This demonstrates a retrieval fallback workflow rather than fabricated metadata.

### Case 02 — Targeted Data Update

**自然语言精准修改**

User:

> 帮我把 Later 里《冰雪奇缘》的评分修改为4星，其他信息保持不变。

The assistant identifies the existing record, updates the requested rating from 3.5 to 4 stars, and reports the result.

<p align="center">
  <img src="screenshots/12-agent-update.png" width="43%" />
  <img src="screenshots/13-agent-update-result.png" width="43%" />
</p>

The interface reflects the updated rating. Unrelated fields are intended to remain unchanged.

## 04 · Intelligent Media Retrieval | 智能影视检索

Users can enter a media title to retrieve:

- Original title
- Release year
- Category and genre
- Short synopsis
- Real poster artwork
- Source and provenance links

Retrieved information remains editable before saving.

<p align="center">
  <img src="screenshots/04-smart-search.png" width="43%" />
  <img src="screenshots/05-customization.png" width="43%" />
</p>

### Retrieval & Error Handling

- **Ambiguity handling:** Present candidates for works with identical or similar names.
- **Duplicate guard:** Check existing records before adding a title.
- **Retrieval fallback:** Retry with alternative titles when appropriate.
- **Missing information:** Use honest placeholders instead of fabricated facts.
- **Human control:** Allow manual corrections and poster replacement.
- **Provenance:** Retain information and poster source links.

## 05 · Collection Lifecycle | 收藏生命周期

The product is designed around the transition from an unwatched ticket to a personal viewing memory.

```mermaid
flowchart TD
    A[Discover a title] --> B[Search and retrieve]
    B --> C[Review media information]
    C --> D[Add to watchlist]
    D --> E[Mark as watched]
    E --> F[Add rating and reflection]
    F --> G[Keep ticket stub]
    G --> H[Export shareable image]
    G --> I[Move back to watchlist]
```

<p align="center">
  <img src="screenshots/10-ticket-actions.png" width="30%" />
  <img src="screenshots/11-edit-ticket.png" width="30%" />
  <img src="screenshots/09-viewing-actions.png" width="30%" />
</p>

Core interactions include:

- Category filtering
- Watchlist and watched status management
- Half-star ratings
- Viewing dates and reflections
- Editable media information
- Custom poster uploads
- Explicit deletion confirmation

## 06 · Visual Design & Sharing | 视觉设计与分享

Later uses a warm cream, deep-blue and mustard color palette inspired by physical cinema tickets.

The design transforms a functional collection tool into a personal archive of stories and memories.

### Design Principles

- Minimal interaction and low recording friction.
- Ticket-inspired cards with perforated edges.
- Poster-based accent colors.
- Distinct visual layouts for unwatched and watched titles.
- Mobile-first interface.
- Personal reflections prioritized over public ratings.

### Shareable Viewing Poster

Users can export their viewing records as a 1080px-wide long image containing the poster, title, viewing date, rating and full reflection.

<p align="center">
  <img src="screenshots/06-share-poster.png" width="50%" />
</p>

The export feature extends the product from private collection to optional social sharing.

## 07 · Product Evolution | 产品演进与技术选型

Later originated as an independently designed WeChat Mini Program for saving and journaling films and TV shows.

During development, external media data integration became a technical constraint. Local and cloud connectivity tests did not establish a reliable end-to-end retrieval path through the existing architecture.

Rather than continuing to invest in additional relay infrastructure, the product was redesigned around an AI assistant's retrieval and action capabilities.

| Dimension | Original Mini Program | AI Agent Skill |
| --- | --- | --- |
| Product form | Standalone application | Persistent AI Space |
| Primary interaction | Graphical interface | Graphical interface + natural language |
| Media retrieval | External media API integration | Assistant-assisted web retrieval |
| Data management | Application-managed records | Persistent Space with published actions |
| Extensibility | Application-specific development | Reusable Skill specification |
| Development status | Search integration paused | Working reference Space |

The transition preserves the original product concept while introducing conversational interaction and a reusable product specification.

### Product Decision

The objective was not to introduce AI for its own sake, but to reduce the friction of collecting, enriching and maintaining personal media records.

本次产品演进保留了原有的核心用户需求与视觉设计，通过 Agent 的检索、工具调用和自然语言交互能力，重新组织产品的实现方式。

## 08 · System Architecture | 系统架构

Conceptual architecture of the Agent-based product:

```mermaid
flowchart TD
    A[User] --> B[AI Assistant]
    A --> C[Visual Space]
    D[Skill Specification] --> B
    B --> E[Intent and Entity Extraction]
    E --> F[Media Retrieval]
    E --> G[Published Space Actions]
    F --> G
    C --> H[Persistent Collection Data]
    G --> H
    H --> C
    C --> I[Viewing Image Export]
```

### Core Components

| Component | Responsibility |
| --- | --- |
| AI Assistant | Natural language interaction and task orchestration |
| Skill | Product rules, retrieval guidelines and interaction specifications |
| Published Actions | Structured collection operations |
| Persistent Space | Media records, personal reflections and poster storage |
| Visual Interface | Collection browsing, editing and image export |

Published actions include `searchtitle`, `addtitle`, `listtitles`, `markwatched`, `setposter` and other collection management operations.

## 09 · Testing & Validation | 测试与验收

The reference Space has been used to demonstrate:

| Scenario | Evidence |
| --- | --- |
| Media search and information autofill | Search interface screenshots |
| Natural language collection | Agent conversation and resulting collection |
| Alternative-title retrieval | Agent-reported search fallback |
| Targeted rating update | Agent conversation and updated interface |
| Category filtering | Collection interface screenshots |
| Viewing journal | Viewing detail screenshots |
| Long-image export | Exported viewing poster |

Additional acceptance criteria, including fresh installation, duplicate prevention, ambiguous titles and error handling, are documented in [ACCEPTANCE.md](ACCEPTANCE.md).

The screenshots demonstrate selected reference-Space workflows. They do not establish universal retrieval accuracy, production-scale reliability or cross-platform compatibility.

## 10 · Installation | 安装与使用

Later is packaged as a reusable AI Skill.

A compatible assistant environment must support Skill instructions, web retrieval, persistent Spaces, file storage and published actions.

1. Add this Skill to your assistant using the installation method supported by your platform.
2. Ask your assistant:

   > Build me a Later space for my film and TV collection.

3. Add your first title through the Space or natural language:

   > Add Signal (2016) to my Later watchlist.

4. Manage your collection through conversation or the visual interface.

The reference implementation was built on Muse. Compatibility with other assistant platforms has not been established.

## 11 · Data & Privacy | 数据与隐私

Each media record may contain:

- Title and original title
- Year, category and genre
- Synopsis and personal collection reason
- Collection status and dates
- Rating and personal reflection
- Poster and accent color
- Information and poster provenance links

Personal collection data belongs in the user's own Space.

- Example data in the Skill package is fictional.
- Private credentials and collection databases are not intended for distribution.
- Posters are retrieved at runtime and stored in the user's Space rather than relying on permanent external hotlinks.
- Deletion requires explicit confirmation.
- Repository screenshots demonstrate the reference product and may contain third-party media artwork.
- Poster artwork remains the property of its respective rights holders and is not covered by the repository's MIT License.

## 12 · Repository Contents | 仓库结构

| File | Purpose |
| --- | --- |
| `SKILL.md` | Product specification, design system and Agent workflow |
| `skill.yaml` | Skill metadata |
| `examples.md` | Fictional example data and conversation flows |
| `ACCEPTANCE.md` | Feature and fresh-install acceptance checklist |
| `screenshots/` | Reference product and interaction demonstrations |
| `LICENSE` | MIT License |

## 13 · Project Status | 项目状态

- Version: 1.0.0
- Platform: Muse
- Project type: Independent AI product project
- Development approach: AI-assisted product design, implementation and iteration
- Distribution: Reusable Skill specification

Later is an evolving personal product. Retrieval quality, platform dependencies and fresh-install reliability remain areas for continued evaluation.

## License

MIT — see [LICENSE](LICENSE).

Third-party media artwork is not covered by this license.

---

**Later · A Quiet Shelf**

*Some stories are waiting to happen. Others are worth keeping.*
