# 文件锚点注册表

本文档用于维护“关键词 -> 文件”的快速索引。后续当用户提到某个系统、活动、配置项或策划术语时，Codex 应优先查本文件，快速定位需要读取的配置表或功能文档。

## 使用规则

- 文件入库暗号为 `入库`。用户传文件时带有该暗号，表示该文件需要纳入本项目资料管理。
- 收到带暗号的文件后，应先读取内容判断归属，再放入合适目录，并更新本锚点表。
- 用户提到玩法、系统、活动、配置项时，先在“关键词/同义词”里找最接近的锚点。
- 命中功能锚点时，优先读取功能策划文档，再读取关联配置表。
- 命中配置锚点时，优先读取对应 `.xlsx`，必要时再回看 [CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) 的字段说明。
- 如果一个词同时命中多个锚点，按“优先打开”顺序读取。
- 新增文件后，应同步补充本表，避免文件进入仓库但无法被关键词快速找到。
- 入库原始文件保持原文件名；Codex 派生出的策划说明类 Markdown 文档优先使用中文文件名。

## 功能系统锚点

| 锚点 | 关键词/同义词 | 优先打开 | 关联文件 | 用途 |
| --- | --- | --- | --- | --- |
| `fund-battle-pass` | 基金、战令、基金战令、等级基金、成长基金、进阶战令、免费路线、付费路线、超值福利、基础福利、星级通行证、至尊通行证、条件参数、奖励档位 | [docs/design/fund-battle-pass/基金战令功能与配置说明.md](/Users/fuchanglin/Tank/docs/design/fund-battle-pass/基金战令功能与配置说明.md) | [docs/design/fund-battle-pass/【2026Q2】【功能】基金战令【潘敏】.docx](/Users/fuchanglin/Tank/docs/design/fund-battle-pass/【2026Q2】【功能】基金战令【潘敏】.docx)、[GradedFund.xlsx](/Users/fuchanglin/Tank/配置表/GradedFund.xlsx)、[GradedFundInfo.xlsx](/Users/fuchanglin/Tank/配置表/GradedFundInfo.xlsx)、[ActivityTimeConfig.xlsx](/Users/fuchanglin/Tank/配置表/ActivityTimeConfig.xlsx)、[GameConfig.xlsx](/Users/fuchanglin/Tank/配置表/GameConfig.xlsx) | 理解基金/战令设计、奖励路线、购买项、入口、活动展示和字段含义。 |

## 配置表锚点

| 锚点 | 关键词/同义词 | 优先打开 | 关联文件 | 用途 |
| --- | --- | --- | --- | --- |
| `activity-time-config` | 活动、活动入口、活动时间、开放时间、开始时间、结束时间、循环、入口排序、图标、功能跳转、兑换商店、特价商城、超值权益、月卡 | [ActivityTimeConfig.xlsx](/Users/fuchanglin/Tank/配置表/ActivityTimeConfig.xlsx) | [docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 定位活动入口、开放周期、展示排序、图标资源、功能 ID、商店 ID。 |
| `game-config` | 全局参数、游戏参数、基础参数、客户端参数、心跳、重连、弱网、Loading、加载、战斗参数、默认属性、子弹角度 | [GameConfig.xlsx](/Users/fuchanglin/Tank/配置表/GameConfig.xlsx) | [docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 定位全局体验参数、客户端行为参数和基础战斗数值。 |
| `graded-fund-config` | 基金配置、战令配置、等级基金、充值表ID、一次性付费奖励、条件类型、等级说明、返利比、banner、进度图标、字色 | [GradedFund.xlsx](/Users/fuchanglin/Tank/配置表/GradedFund.xlsx) | [docs/design/fund-battle-pass/](/Users/fuchanglin/Tank/docs/design/fund-battle-pass/)、[docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 定位基金/战令展示、付费项、奖励、条件说明和 UI 资源配置。 |
| `graded-fund-info-config` | 基金奖励明细、战令奖励明细、条件参数、条件显示、所属FundID、免费奖励、超值奖励、奖励档位 | [GradedFundInfo.xlsx](/Users/fuchanglin/Tank/配置表/GradedFundInfo.xlsx) | [GradedFund.xlsx](/Users/fuchanglin/Tank/配置表/GradedFund.xlsx)、[docs/design/fund-battle-pass/](/Users/fuchanglin/Tank/docs/design/fund-battle-pass/)、[docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 定位基金/战令每个条件档位、免费奖励和付费奖励明细。 |

## 文档锚点

| 锚点 | 关键词/同义词 | 优先打开 | 关联文件 | 用途 |
| --- | --- | --- | --- | --- |
| `config-reference` | 配置表说明、字段说明、表头结构、导出字段、导出端、c/s、配置参考 | [docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | [ActivityTimeConfig.xlsx](/Users/fuchanglin/Tank/配置表/ActivityTimeConfig.xlsx)、[GameConfig.xlsx](/Users/fuchanglin/Tank/配置表/GameConfig.xlsx)、[GradedFund.xlsx](/Users/fuchanglin/Tank/配置表/GradedFund.xlsx) | 查看配置表通用结构、字段含义、样例数据和改表注意事项。 |
| `config-directory` | 配置表目录、配置文件目录、配置表放哪、配置文件放哪、配置表清单 | [配置表/配置表说明.md](/Users/fuchanglin/Tank/配置表/配置表说明.md) | [docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 查看当前配置表收纳位置和每张表的策划用途。 |
| `project-guidance` | 项目说明、协作说明、语言规则、Codex规则、工作建议、仓库约定 | [AGENTS.md](/Users/fuchanglin/Tank/AGENTS.md) | [docs/codex/FILE_ANCHORS.md](/Users/fuchanglin/Tank/docs/codex/FILE_ANCHORS.md) | 查看项目定位、语言规则、策划侧说明方式和 Codex 工作要求。 |

## 锚点维护规范

新增资料时按以下原则登记：

- 功能策划文档放入 `docs/design/<system-name>/`，并在“功能系统锚点”登记。
- 配置表统一放入 `配置表/` 目录；新增配置表在“配置表锚点”登记。
- Codex 辅助说明放入 `docs/codex/`，并在“文档锚点”登记。
- 原始入库文件不改名；新生成的功能说明、配置说明、总结、索引和计划等 Markdown 文档使用中文命名，便于策划侧阅读。
- 关键词要写策划日常会说的词，不只写文件名或程序字段名。
- “优先打开”只放最能解释问题的文件；其他相关文件放在“关联文件”。

## 带暗号文件处理流程

用户消息中出现 `入库` 且附带文件时，按以下步骤处理：

1. 读取文件名、格式和核心内容，判断它属于哪个系统或配置主题。
2. 如果是功能策划文档，放入 `docs/design/<system-name>/`；如果已存在对应系统目录，优先复用。
3. 如果是配置表，默认放入 `配置表/` 目录，并保持原文件名。
4. 如果是 Codex 辅助说明、字段解释、索引或工作规范，放入 `docs/codex/`。
5. 为新增文件补充或更新锚点：关键词要覆盖策划常用叫法、系统名、活动名、配置名和重要字段名。
6. 如新增了系统目录，同步补充该目录下的 `README.md`，说明文档用途和关联配置。
