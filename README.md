# AI Design SOP — AI设计与视频制作资源库

> AI设计与视频制作SOP资源库 — 音效、方法论、案例分析、Prompt模板

本仓库汇集了AI辅助设计与视频制作的核心工作流资产，涵盖免费音效资源、一人制作SOP方法论、逐镜头视频分析，以及可直接调用的图片/视频Prompt模板库。内容来源于真实制作实践，持续更新。

---

## 目录结构

```
AI-Design-SOP/
├── sound-effects/          # 音频音效资源
├── methodology/            # 视频制作方法论和SOP
├── video-analysis/         # 逐镜头拆解、案例分析
└── prompt-templates/       # 图片/视频Prompt模板库
    ├── image/              # 图片生成Prompt（43个模板）
    └── video/              # 视频生成Prompt（39个模板）
```

---

## 各目录说明

### `/sound-effects` — 音频音效资源

收录免费、可商用或授权明确的音效资源索引，适用于AI视频配音、背景音效制作等场景。

| 文件 | 内容 |
|------|------|
| `001-bbc-sound-effects.md` | BBC音效库（29,000+条专业音效）使用指南，含授权说明、分类索引与在线Mixer使用方法 |

---

### `/methodology` — 视频制作方法论和SOP

记录经过实战验证的AI视频制作工作流，适合独立创作者和小团队参考复用。

| 文件 | 内容 |
|------|------|
| `001-vincent-logic-ai-animation-sop.md` | 一人动画工作室SOP：1人+4个AI工具，75元成本，2天完成45秒修仙漫剧制作全流程（DeepSeek → GPT Image 2.0 → 即梦/可灵 → 豆包TTS） |

---

### `/video-analysis` — 逐镜头拆解、案例分析

对真实AI生成视频作品进行逐镜头解构，提炼可复用的叙事结构、运镜逻辑与Prompt策略。

| 文件 | 内容 |
|------|------|
| `002-vincent-logic-video-deep-analysis.md` | 《渡劫失败后我开了家修真奶茶铺》完整分析报告：逐镜头描述、制作工具链拆解、Prompt策略提炼、可复用模板 |

---

### `/prompt-templates` — 图片/视频Prompt模板库

来自 [open-design-prompts](https://github.com/davidwuw0811-boop/ai-daily-intel/tree/main/open-design-prompts) 的结构化Prompt模板，每个模板均为标准JSON格式，可直接调用主流AI生图/生视频工具。

**图片模板（`/image`，43个）** 涵盖以下类别：

| 类别 | 说明 |
|------|------|
| Profile / Avatar | 头像与人物肖像生成，含写实、动漫、奇幻等风格 |
| Social Media Post | 社交媒体海报、封面设计 |
| Game UI / Screenshot | 游戏截图、HUD界面设计 |
| Illustration | 插画、地图、信息图表 |
| Infographic | 分镜图、说明图 |

**视频模板（`/video`，39个）** 涵盖以下类别：

| 类别 | 说明 |
|------|------|
| 电影级叙事 | 情感特写、赛车追逐、奇幻战斗等电影感镜头 |
| 动画与特效 | 3D动画、变身特效、节拍同步舞蹈 |
| 武侠/古风 | 三国题材、仙侠、功夫动作序列 |
| 角色展示 | 人物出场动效、身份介绍序列 |
| 创意短片 | 治愈系乡村、赛博朋克、复古港风等 |

---

## 使用说明

1. **Prompt模板**：每个 `.json` 文件包含完整的结构化Prompt，可直接复制到 GPT Image、Midjourney、即梦(Seedance)、可灵AI 等工具中使用。
2. **方法论文档**：建议结合实际项目参考，SOP中的工具链和成本数据基于2026年4月的真实制作记录。
3. **音效资源**：使用前请确认授权范围，BBC音效库非商用免费，商用需通过 Pro Sound Effects 付费授权。

---

## 内容来源

本仓库内容从 [ai-daily-intel](https://github.com/davidwuw0811-boop/ai-daily-intel) 精选迁移，专注于AI设计与视频制作方向的实战资产沉淀。

---

## 持续更新

- 新增音效资源索引
- 补充AI视频制作案例分析
- 扩充Prompt模板库（图片 & 视频）
- 更新工具链SOP（跟随主流AI工具迭代）

---

*最后更新：2026年5月*
