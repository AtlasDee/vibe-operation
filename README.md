# vibe-operation

两个给 Claude Code 用的技能，内容为中文：

| 技能 | 做什么 |
|---|---|
| **vibe-operation**（运营技能，1.6.0） | 把运营工作按「定目标 → 拆目标 → 看指标 → 找问题 → 出方案 → 验证 → 复盘」走一遍，产出诊断报告、活动方案、复盘等文档 |
| **vibe-recommend**（推荐系统知识库） | 回答推荐算法怎么选、怎么评测、冷启动怎么做，以及背后的数学 |

> **当前状态**：vibe-operation 通过了结构、引用和敏感信息的机械检查，也做过几轮审查，但还没有用真实运营问题从头到尾验证过。重要结论请自己复核。

## 安装

两种方式任选，以 vibe-operation 为例（vibe-recommend 换掉名字即可）：

- 下载根目录的 [`vibe-operation.skill`](vibe-operation.skill)（ZIP 格式，顶层目录为 `vibe-operation/`），解压到 `~/.claude/skills/`；
- 或把 [`_src/vibe-operation/`](_src/vibe-operation/) 整个目录复制到 `~/.claude/skills/vibe-operation/`。

装好后重开 Claude Code 会话。两个技能可以单独装；一起装时，运营技能遇到推荐算法问题会转给 vibe-recommend。技能只有 Markdown 文件，没有脚本，也没有运行时依赖。

## vibe-operation：运营技能

### 能做什么

直接描述问题即可，例如：

| 你可以这样说 | 它会给出 |
|---|---|
| 「最近两周次日留存掉了，帮我查原因」 | 诊断报告：先排除口径变化和常规波动，再拆因子、列待验证的假设 |
| 「做一次流失用户召回」 | 召回方案：名单与排除规则、触达设计、对照组、止损条件 |
| 「写个节日活动方案」「复盘这次活动」 | 活动方案或复盘，带行动项、负责人和期限 |
| 「这个渠道买量能回本吗」「写投放方案」 | 渠道评估表、投放方案，写明归因方式与出价 |
| 「广告变现怎么做」 | 广告变现方案：收入拆解、广告位、密度护栏 |
| 「季度收入目标怎么拆」 | 目标卡：目标公式、因子和对应的杠杆 |
| 「做流失预警模型」「A/B 结果显著吗」 | 建模方案、效果评估方案 |
| 「给这份方案打个分」 | 按「快速体检」表逐行判断，列出没通过的项和改法 |

诊断、召回、建模三类任务有分步流程，关键步骤会停下来等你确认。示范产出见 [`examples.md`](_src/vibe-operation/references/examples.md)，文档模板见 [`templates.md`](_src/vibe-operation/references/templates.md)。

### 它坚持的几件事

- **不编数**：拿不到的基线、口径、成本写「待更新」；书里的数字只当示例，不当行业基准。
- **口径先行**：先写清指标怎么算，再谈高低。
- **结论带证据等级**：从 D0（仅按方法推理）到 D4（落地后复盘确认），现象和归因分开标。
- **方案要能验证、能叫停**：写明验证方法、止损条件和护栏指标，优先用随机对照。
- **合规红线**：触达名单先排除自我限制、未成年嫌疑、已退订等用户；不对脆弱用户加码；抽奖规则与概率如实公示。技能不提供法律结论，具体要求请找法务或合规确认。
- **对外动作只出草稿**：发公告、推送、改线上配置，都要你点名同意。

### 使用前要知道

- 方法主要来自游戏、电商和广告行业，部分内容有时代局限。用到别的业务时，要先对应术语、重新确认口径，见 [`sources.md`](_src/vibe-operation/references/sources.md)。
- 技能不自带数据。会话里有数据查询工具时可以配合使用，没有时它会列出需要你提供的数据。

## vibe-recommend：推荐系统知识库

| 部分 | 内容 |
|---|---|
| 第 1–8 章 | 评测指标与 A/B 测试、协同过滤、冷启动、标签、上下文、社交推荐、系统架构、评分预测 |
| 第 9–13 章 | 相关数学：线性代数、集合与图论、概率统计、优化、数值解与拟合 |
| 附录 | [术语表](_src/vibe-recommend/glossary.md)、[模式表](_src/vibe-recommend/patterns.md)、[速查表](_src/vibe-recommend/cheatsheet.md) |

可以按主题问（「冷启动怎么做」「ItemCF 和 UserCF 怎么选」），也可以按章节问（「讲讲 ch05」）。

## 目录

```
_src/
├─ vibe-operation/
│  ├─ SKILL.md            # 入口：任务路线、工作流、铁律、合规红线
│  └─ references/         # 16 份参考文件：各主题方法、流程、模板、示范、来源
└─ vibe-recommend/
   ├─ SKILL.md            # 入口：核心框架与章节索引
   ├─ chapters/           # 13 章
   └─ glossary.md · patterns.md · cheatsheet.md
vibe-operation.skill      # 安装包，由 _src/ 打包生成
vibe-recommend.skill      # 安装包，由 _src/ 打包生成
Public-log/changelog.md   # 更新日志
```

更新记录见 [`Public-log/changelog.md`](Public-log/changelog.md)。

## 相关技能

- [vibe-designing](https://github.com/AtlasDee/vibe-designing)：运营方案要落成产品需求时，写 PRD、做设计稿。
- [vibe-development](https://github.com/AtlasDee/vibe-development)：按 PRD 做技术方案和开发。
- [vibe-projectmanager](https://github.com/AtlasDee/vibe-projectmanager)：排期、拆任务、跟进度、复盘。

## 来源与许可

两个技能用自己的话整理书中的方法与框架，不提供原书。书籍版权归原作者和出版方所有。

| 来源 | 用在哪 |
|---|---|
| 《游戏数据分析的艺术》（于洋） | vibe-operation |
| 《游戏运营：高手进阶之路》（饭大官人） | vibe-operation |
| 《数据挖掘与数据化运营实战》（卢辉） | vibe-operation |
| 《计算广告》第 3 版（刘鹏、王超） | vibe-operation |
| 《推荐系统实践》（项亮） | vibe-recommend；vibe-operation 的推荐位要点 |
| 《数学手册》第 10 版（布龙施泰因等） | vibe-recommend |
| [wondelai/skills](https://github.com/wondelai/skills)（MIT，© 2025 Wondel.ai sp. z o.o.） | vibe-operation 的写法结构，只借思路 |
| [dataease/SQLBot](https://github.com/dataease/SQLBot)（改版 GPLv3，© 2025 FIT2CLOUD） | vibe-operation 的问数规则，只借思路，未使用其提示词与代码 |

本仓库目前没有附许可证。
