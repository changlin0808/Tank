# 基金/战令功能策划文档

本目录用于存放基金、战令、等级基金等付费成长类功能的策划资料。

本功能的文件锚点为 `fund-battle-pass`，详见 [docs/codex/FILE_ANCHORS.md](/Users/fuchanglin/Tank/docs/codex/FILE_ANCHORS.md)。

## 文档列表

| 文件 | 类型 | 说明 |
| --- | --- | --- |
| `【2026Q2】【功能】基金战令【潘敏】.docx` | 功能策划文档 | 描述基金/战令的设计目的、设计思路、功能概述、奖励路线和相关规则。 |
| `基金战令功能与配置说明.md` | 功能与配置说明 | 结合功能文档、`GradedFund.xlsx`、`GradedFundInfo.xlsx`、`ActivityTimeConfig.xlsx`、`GameConfig.xlsx` 说明功能逻辑和字段含义。 |

## 关联配置

- [配置表/GradedFund.xlsx](/Users/fuchanglin/Tank/配置表/GradedFund.xlsx)：基金/战令展示、付费项、奖励、条件说明和资源配置。
- [配置表/GradedFundInfo.xlsx](/Users/fuchanglin/Tank/配置表/GradedFundInfo.xlsx)：基金/战令条件档位、免费奖励和超值奖励明细配置。
- [配置表/ActivityTimeConfig.xlsx](/Users/fuchanglin/Tank/配置表/ActivityTimeConfig.xlsx)：基金/战令入口、开放时间、入口排序、功能跳转配置。
- [配置表/GameConfig.xlsx](/Users/fuchanglin/Tank/配置表/GameConfig.xlsx)：当前包含 `等级基金 / GradeFund / 150001` 这一条基金相关全局参数。

后续分析或改表时，应先阅读本目录下的功能策划文档，再回到对应配置表中定位具体字段。
