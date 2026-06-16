# 限时礼包功能资料

本目录收纳限时礼包相关策划资料，主要覆盖礼包触发弹窗、倒计时展示、升档/升降档规则、VIP 档位礼包、支付购买、到期处理和配置表维护。

本功能的文件锚点为 `limited-gift`，详见 [docs/codex/FILE_ANCHORS.md](/Users/fuchanglin/Tank/docs/codex/FILE_ANCHORS.md)。

## 文档列表

| 文件 | 类型 | 说明 |
| --- | --- | --- |
| [限时礼包功能策划.md](/Users/fuchanglin/Tank/docs/design/限时礼包/限时礼包功能策划.md) | Markdown 工作稿 | 由原始 Word 整理生成，后续日常修改以此文件为准；发布功能时再按正式模板导出正式文档。 |
| [【2026Q1】【功能】限时礼包【朱天禹】.docx](/Users/fuchanglin/Tank/docs/design/限时礼包/【2026Q1】【功能】限时礼包【朱天禹】.docx) | 原始归档文档 | 描述限时礼包的设计目的、入口弹窗、触发条件、礼包类型、购买和到期规则。 |
| [限时礼包功能与配置说明.md](/Users/fuchanglin/Tank/docs/design/限时礼包/限时礼包功能与配置说明.md) | 功能与配置说明 | 结合功能文档、`LimitedGiftGroup.xlsx` 和 `LimitedGift.xlsx` 说明功能逻辑和字段含义。 |

## 维护规则

- 日常修改限时礼包功能规则时，直接修改 [限时礼包功能策划.md](/Users/fuchanglin/Tank/docs/design/限时礼包/限时礼包功能策划.md)。
- 原始 Word 只作为归档和溯源材料。
- 配置字段解释和改表说明继续维护在 [限时礼包功能与配置说明.md](/Users/fuchanglin/Tank/docs/design/限时礼包/限时礼包功能与配置说明.md)。
- 用户明确说“发布功能”时，再根据 Markdown 工作稿和正式模板生成发布文档。

## 功能要点

- 入口：主界面限时礼包按钮，显示剩余时间最短礼包的倒计时。
- 触发：玩家满足 `LimitedGiftGroup.Condition` 全部条件后触发礼包。
- 展示：礼包按剩余时间从小到大排序，界面可通过页签切换多个礼包。
- 类型：支持固定礼包、升档礼包、升降礼包和 VIP 档位礼包。
- 购买：通过 `LimitedGift.ChangeId` 关联充值表拉起支付，每个礼包只能购买一次。
- 到期：界面外到期后移除；若玩家停留在礼包界面，倒计时停在 `00:00:00`，关闭后再刷新列表和入口。

## 关联配置

- [配置表/LimitedGiftGroup.xlsx](/Users/fuchanglin/Tank/配置表/LimitedGiftGroup.xlsx)：礼包触发条件、展示资源、礼包类型、礼包组、礼包 ID 序列和持续时间。
- [配置表/LimitedGift.xlsx](/Users/fuchanglin/Tank/配置表/LimitedGift.xlsx)：礼包商品明细、特殊展示商品、掉落奖励、充值项和返利比。

后续分析或改表时，应先阅读本目录下的功能策划文档，再回到对应配置表中定位具体字段。

