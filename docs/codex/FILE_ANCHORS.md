# 文件锚点注册表

本文档用于维护“关键词 -> 文件”的快速索引。后续当用户提到某个系统、活动、配置项或策划术语时，Codex 应优先查本文件，快速定位需要读取的配置表或功能文档。

## 使用规则

- 文件入库暗号为 `入库`。用户传文件时带有该暗号，表示该文件需要纳入本项目资料管理。
- 收到带暗号的文件后，应先读取内容判断归属，再放入合适目录，并更新本锚点表。
- 用户提到玩法、系统、活动、配置项时，先在“关键词/同义词”里找最接近的锚点。
- 命中功能锚点时，优先读取功能策划文档，再读取关联配置表。
- 命中配置锚点时，优先读取 `配置表/csv/` 下对应同名 `.csv`，避免解析二进制 `.xlsx`；必要时再回看 [CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) 的字段说明，只有需要确认公式、工作簿结构或 CSV 同步状态时才读取 `.xlsx`。
- 如果一个词同时命中多个锚点，按“优先打开”顺序读取。
- 新增文件后，应同步补充本表，避免文件进入仓库但无法被关键词快速找到。
- 入库原始文件保持原文件名；Codex 派生出的策划说明类 Markdown 文档优先使用中文文件名。

## 功能系统锚点

| 锚点 | 关键词/同义词 | 优先打开 | 关联文件 | 用途 |
| --- | --- | --- | --- | --- |
| `ad-mini-program` | 广告、广告小程序、激励视频、激励视频广告、微信广告、观看广告、免广、特权免广、签到补签、广告补签、广告任务、广告刷新、体力领取、双倍奖励、广告加载失败、广告播放中断、广告次数 | [docs/design/广告小程序/广告小程序功能策划.md](/Users/fuchanglin/Tank/docs/design/广告小程序/广告小程序功能策划.md) | [docs/design/广告小程序/README.md](/Users/fuchanglin/Tank/docs/design/广告小程序/README.md)、[docs/design/广告小程序/广告小程序功能策划完善版.docx](/Users/fuchanglin/Tank/docs/design/广告小程序/广告小程序功能策划完善版.docx)、[docs/design/广告小程序/【待审核】【功能模块】广告小程序【潘敏】.docx](/Users/fuchanglin/Tank/docs/design/广告小程序/【待审核】【功能模块】广告小程序【潘敏】.docx) | 理解广告小程序/激励视频广告设计、观看流程、奖励发放、免广判断、入口关联和异常处理。 |
| `fund-battle-pass` | 基金、战令、基金战令、等级基金、成长基金、进阶战令、免费路线、付费路线、超值福利、基础福利、星级通行证、至尊通行证、条件参数、奖励档位 | [docs/design/基金战令/基金战令功能策划.md](/Users/fuchanglin/Tank/docs/design/基金战令/基金战令功能策划.md) | [docs/design/基金战令/基金战令功能与配置说明.md](/Users/fuchanglin/Tank/docs/design/基金战令/基金战令功能与配置说明.md)、[docs/design/基金战令/【2026Q2】【功能】基金战令【潘敏】.docx](/Users/fuchanglin/Tank/docs/design/基金战令/【2026Q2】【功能】基金战令【潘敏】.docx)、[GradedFund.csv](/Users/fuchanglin/Tank/配置表/csv/GradedFund.csv)、[GradedFundInfo.csv](/Users/fuchanglin/Tank/配置表/csv/GradedFundInfo.csv)、[ActivityTimeConfig.csv](/Users/fuchanglin/Tank/配置表/csv/ActivityTimeConfig.csv)、[GameConfig.csv](/Users/fuchanglin/Tank/配置表/csv/GameConfig.csv)、[GradedFund.xlsx](/Users/fuchanglin/Tank/配置表/GradedFund.xlsx)、[GradedFundInfo.xlsx](/Users/fuchanglin/Tank/配置表/GradedFundInfo.xlsx)、[ActivityTimeConfig.xlsx](/Users/fuchanglin/Tank/配置表/ActivityTimeConfig.xlsx)、[GameConfig.xlsx](/Users/fuchanglin/Tank/配置表/GameConfig.xlsx) | 理解基金/战令设计、奖励路线、购买项、入口、活动展示和字段含义。 |
| `limited-gift` | 限时礼包、限时付费礼包、礼包弹窗、倒计时礼包、升档礼包、升降礼包、VIP档位礼包、礼包触发、礼包到期、礼包购买、GiftType、GiftGroup、GiftId、Condition、Duration | [docs/design/限时礼包/限时礼包功能策划.md](/Users/fuchanglin/Tank/docs/design/限时礼包/限时礼包功能策划.md) | [docs/design/限时礼包/README.md](/Users/fuchanglin/Tank/docs/design/限时礼包/README.md)、[docs/design/限时礼包/限时礼包功能与配置说明.md](/Users/fuchanglin/Tank/docs/design/限时礼包/限时礼包功能与配置说明.md)、[docs/design/限时礼包/【2026Q1】【功能】限时礼包【朱天禹】.docx](/Users/fuchanglin/Tank/docs/design/限时礼包/【2026Q1】【功能】限时礼包【朱天禹】.docx)、[LimitedGiftGroup.csv](/Users/fuchanglin/Tank/配置表/csv/LimitedGiftGroup.csv)、[LimitedGift.csv](/Users/fuchanglin/Tank/配置表/csv/LimitedGift.csv)、[LimitedGiftGroup.xlsx](/Users/fuchanglin/Tank/配置表/LimitedGiftGroup.xlsx)、[LimitedGift.xlsx](/Users/fuchanglin/Tank/配置表/LimitedGift.xlsx) | 理解限时礼包触发弹窗、剩余时间排序、固定/升档/升降/VIP 档位礼包、购买和到期规则。 |

## 配置表锚点

| 锚点 | 关键词/同义词 | 优先打开 | 关联文件 | 用途 |
| --- | --- | --- | --- | --- |
| `activity-time-config` | 活动、活动入口、活动时间、开放时间、开始时间、结束时间、循环、入口排序、图标、功能跳转、兑换商店、特价商城、超值权益、月卡 | [ActivityTimeConfig.csv](/Users/fuchanglin/Tank/配置表/csv/ActivityTimeConfig.csv) | [ActivityTimeConfig.xlsx](/Users/fuchanglin/Tank/配置表/ActivityTimeConfig.xlsx)、[docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 定位活动入口、开放周期、展示排序、图标资源、功能 ID、商店 ID。 |
| `game-config` | 全局参数、游戏参数、基础参数、客户端参数、心跳、重连、弱网、Loading、加载、战斗参数、默认属性、子弹角度 | [GameConfig.csv](/Users/fuchanglin/Tank/配置表/csv/GameConfig.csv) | [GameConfig.xlsx](/Users/fuchanglin/Tank/配置表/GameConfig.xlsx)、[docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 定位全局体验参数、客户端行为参数和基础战斗数值。 |
| `graded-fund-config` | 基金配置、战令配置、等级基金、充值表ID、一次性付费奖励、条件类型、等级说明、返利比、banner、进度图标、字色 | [GradedFund.csv](/Users/fuchanglin/Tank/配置表/csv/GradedFund.csv) | [GradedFund.xlsx](/Users/fuchanglin/Tank/配置表/GradedFund.xlsx)、[docs/design/基金战令/](/Users/fuchanglin/Tank/docs/design/基金战令/)、[docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 定位基金/战令展示、付费项、奖励、条件说明和 UI 资源配置。 |
| `graded-fund-info-config` | 基金奖励明细、战令奖励明细、条件参数、条件显示、所属FundID、免费奖励、超值奖励、奖励档位 | [GradedFundInfo.csv](/Users/fuchanglin/Tank/配置表/csv/GradedFundInfo.csv) | [GradedFundInfo.xlsx](/Users/fuchanglin/Tank/配置表/GradedFundInfo.xlsx)、[GradedFund.csv](/Users/fuchanglin/Tank/配置表/csv/GradedFund.csv)、[docs/design/基金战令/](/Users/fuchanglin/Tank/docs/design/基金战令/)、[docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 定位基金/战令每个条件档位、免费奖励和付费奖励明细。 |
| `limited-gift-group-config` | 限时礼包组、礼包触发条件、礼包展示图、礼包名称、礼包描述、选择页签、默认页签、礼包类型、固定礼包、升档礼包、升降礼包、VIP档位礼包、礼包组、礼包id序列、持续时间 | [LimitedGiftGroup.csv](/Users/fuchanglin/Tank/配置表/csv/LimitedGiftGroup.csv) | [LimitedGiftGroup.xlsx](/Users/fuchanglin/Tank/配置表/LimitedGiftGroup.xlsx)、[docs/design/限时礼包/](/Users/fuchanglin/Tank/docs/design/限时礼包/)、[docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md)、[LimitedGift.csv](/Users/fuchanglin/Tank/配置表/csv/LimitedGift.csv) | 定位限时礼包触发条件、展示资源、礼包类型、礼包序列和持续时间。 |
| `limited-gift-config` | 限时礼包商品、礼包明细、特殊商品、特殊商品数量、商品内容、掉落表、充值表ID、返利比、ChangeId、Discount | [LimitedGift.csv](/Users/fuchanglin/Tank/配置表/csv/LimitedGift.csv) | [LimitedGift.xlsx](/Users/fuchanglin/Tank/配置表/LimitedGift.xlsx)、[LimitedGiftGroup.csv](/Users/fuchanglin/Tank/配置表/csv/LimitedGiftGroup.csv)、[docs/design/限时礼包/](/Users/fuchanglin/Tank/docs/design/限时礼包/)、[docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 定位限时礼包实际售卖内容、特殊展示商品、掉落奖励、充值项和返利比。 |

## 文档锚点

| 锚点 | 关键词/同义词 | 优先打开 | 关联文件 | 用途 |
| --- | --- | --- | --- | --- |
| `config-reference` | 配置表说明、字段说明、表头结构、导出字段、导出端、c/s、配置参考 | [docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | [ActivityTimeConfig.csv](/Users/fuchanglin/Tank/配置表/csv/ActivityTimeConfig.csv)、[GameConfig.csv](/Users/fuchanglin/Tank/配置表/csv/GameConfig.csv)、[GradedFund.csv](/Users/fuchanglin/Tank/配置表/csv/GradedFund.csv)、[LimitedGiftGroup.csv](/Users/fuchanglin/Tank/配置表/csv/LimitedGiftGroup.csv)、[LimitedGift.csv](/Users/fuchanglin/Tank/配置表/csv/LimitedGift.csv) | 查看配置表通用结构、字段含义、样例数据和改表注意事项。 |
| `config-directory` | 配置表目录、配置文件目录、配置表放哪、配置文件放哪、配置表清单 | [配置表/配置表说明.md](/Users/fuchanglin/Tank/配置表/配置表说明.md) | [docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md) | 查看当前配置表收纳位置和每张表的策划用途。 |
| `project-guidance` | 项目说明、协作说明、语言规则、Codex规则、工作建议、仓库约定 | [AGENTS.md](/Users/fuchanglin/Tank/AGENTS.md) | [docs/codex/FILE_ANCHORS.md](/Users/fuchanglin/Tank/docs/codex/FILE_ANCHORS.md) | 查看项目定位、语言规则、策划侧说明方式和 Codex 工作要求。 |

## 锚点维护规范

新增资料时按以下原则登记：

- 功能策划文档放入 `docs/design/<中文功能名>/`，并在“功能系统锚点”登记；锚点 ID 可保留稳定英文短名，面向策划展示的目录和文档名优先中文。
- 功能文档入库后，必须转换或整理成同目录下的 Markdown 工作稿；原始 Word/PDF 等文件作为归档材料保留。锚点的“优先打开”应指向 Markdown 工作稿，原始文档和正式发布文档放在“关联文件”。
- 配置表统一放入 `配置表/` 目录；新增资料时先判断是否确认为配置表。配置表必须有表头：第 1 行为策划可读中文描述，第 2 行为字段类型，第 3 行为程序用字段名，第 5 行为导出范围。只有符合该结构的才在“配置表锚点”登记，并同步生成主工作表同名 `.csv` 到 `配置表/csv/`。锚点“优先打开”应指向 `.csv`，原始 `.xlsx` 放在“关联文件”。
- Codex 辅助说明放入 `docs/codex/`，并在“文档锚点”登记。
- 原始入库文件不改名；`docs/design/` 下的功能目录优先使用中文命名，除非已有外部规范、工具路径或跨仓库约定明确要求英文；新生成的功能说明、配置说明、总结、索引和计划等 Markdown 文档使用中文命名，便于策划侧阅读。
- 关键词要写策划日常会说的词，不只写文件名或程序字段名。
- “优先打开”只放最能解释问题的文件；其他相关文件放在“关联文件”。

## 带暗号文件处理流程

用户消息中出现 `入库` 且附带文件时，按以下步骤处理：

1. 读取文件名、格式和核心内容，判断它属于哪个系统或配置主题。
2. 如果是功能策划文档，放入 `docs/design/<中文功能名>/`；如果已存在对应系统目录，优先复用。
3. 功能策划文档入库后，立即转换或整理成同目录下的 Markdown 工作稿；后续日常修改默认只改 Markdown 工作稿。
4. 如果 Excel 工作表符合配置表头结构：第 1 行为策划可读中文描述，第 2 行为字段类型，第 3 行为程序用字段名，第 5 行为导出范围，则判断为配置表，默认放入 `配置表/` 目录，并保持原文件名；同时在 `配置表/csv/` 生成主工作表同名 `.csv`。多工作表文件只为同样符合配置表头结构的工作表生成 `表名__工作表名.csv`；辅助页、公式草稿页、资源整理页不生成 CSV。若 Excel 不符合该结构，只按其实际资料类型入库，不生成 CSV。
5. 如果是 Codex 辅助说明、字段解释、索引或工作规范，放入 `docs/codex/`。
6. 为新增文件补充或更新锚点：关键词要覆盖策划常用叫法、系统名、活动名、配置名和重要字段名；功能锚点优先打开 Markdown 工作稿。
7. 如新增了系统目录，同步补充该目录下的 `README.md`，说明文档用途、原始文件、Markdown 工作稿和后续发布文档关系。

## 功能发布流程

用户明确说“发布功能”时，按以下步骤处理：

1. 先读取对应功能目录下的 Markdown 工作稿，确认它是最新修改来源。
2. 按用户提供的正式功能文档模板生成正式文档；未提供模板时，不臆造最终模板样式，应先提示需要模板。
3. 发布生成的正式文档应放回对应 `docs/design/<中文功能名>/` 目录，并在 README 和本锚点表中登记。
4. 发布后如继续修改功能规则，仍回到 Markdown 工作稿修改；正式文档只作为某次发布快照。
