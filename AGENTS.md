# Tank 项目协作说明

## 语言规则

- 默认使用中文回答用户问题。
- 默认使用中文生成说明文档、参考文档、设计文档、计划、Review 报告和注释性材料。
- 只有在用户明确要求英文，或目标文件、项目规范、外部接口规范已经明确要求英文时，才使用英文。
- 代码标识符、命令、日志关键字、协议字段、错误码、第三方 API 名称等保持原文，不强行翻译。

## 项目定位

这是一个面向策划侧维护的坦克大战游戏配置仓库。当前仓库主要承载游戏配置表，还没有发现业务代码、构建脚本或导表脚本。

后续说明、分析和改表建议应优先从策划工作流出发：先说明“这个配置控制什么玩法或展示效果”“策划通常改哪些列”“改动会影响哪些活动、入口、奖励或资源”，再补充程序字段名、导出端和技术约束。

配置表目录：

- [配置表/ActivityTimeConfig.xlsx](/Users/fuchanglin/Tank/配置表/ActivityTimeConfig.xlsx)：活动入口、活动时间、功能关联、商店关联等配置。
- [配置表/GameConfig.xlsx](/Users/fuchanglin/Tank/配置表/GameConfig.xlsx)：全局游戏参数配置，例如心跳、重连、加载、战斗基础参数等。
- [配置表/GradedFund.xlsx](/Users/fuchanglin/Tank/配置表/GradedFund.xlsx)：等级基金、战令、基金资源与奖励关联配置。
- [配置表/GradedFundInfo.xlsx](/Users/fuchanglin/Tank/配置表/GradedFundInfo.xlsx)：基金/战令条件档位、免费奖励和超值奖励明细配置。

详细字段说明见 [docs/codex/CONFIG_TABLES.md](/Users/fuchanglin/Tank/docs/codex/CONFIG_TABLES.md)。

文件锚点索引见 [docs/codex/FILE_ANCHORS.md](/Users/fuchanglin/Tank/docs/codex/FILE_ANCHORS.md)。当用户提到“基金”“战令”“活动时间”“全局参数”等策划词时，优先通过该索引定位文件。

策划功能文档：

- [docs/design/fund-battle-pass/](/Users/fuchanglin/Tank/docs/design/fund-battle-pass/)：基金/战令功能策划资料，和 `配置表/GradedFund.xlsx`、`配置表/GradedFundInfo.xlsx`、`配置表/ActivityTimeConfig.xlsx` 关联最强。

## 策划侧配置表约定

配置表通常采用前 5 行元数据结构：

- 第 1 行：策划可读字段名。
- 第 2 行：字段类型，例如 `int`、`string`、`Note`。
- 第 3 行：程序导出字段名。
- 第 4 行：索引或保留行，常见值为 `index1`。
- 第 5 行：导出端标记，例如 `c`、`s`、`c/s`。
- 第 6 行起：正式数据；以 `#` 开头的行通常是分组注释。

策划日常改表时主要关注第 1 行字段含义和第 6 行起的数据。第 2-5 行属于导表元信息，通常不应修改。新增字段、改字段名或调整导出端前，应先确认导表工具、客户端和服务端是否都已支持。

## Codex 工作建议

- 文件入库暗号：用户传文件时如果带有 `入库`，表示该文件是本项目需要长期管理的资料。收到后应读取文件内容，判断属于配置表、功能策划文档、规则说明、资源说明还是其他项目资料，放入合适目录，并同步更新 [docs/codex/FILE_ANCHORS.md](/Users/fuchanglin/Tank/docs/codex/FILE_ANCHORS.md)。
- 入库的原始文件保持原文件名；Codex 新生成的功能说明、配置说明、总结、索引、计划等面向策划的 Markdown 文档，优先使用中文文件名。
- 用户提到系统名、活动名、配置项或策划术语时，先查看 [docs/codex/FILE_ANCHORS.md](/Users/fuchanglin/Tank/docs/codex/FILE_ANCHORS.md) 定位相关文件。
- 读取 `.xlsx` 时优先按工作簿结构理解，不要把二进制文件当普通文本处理。
- 面向策划解释时，优先使用第 1 行中文字段名；第 3 行英文导出字段名只作为定位和技术补充。
- 对配置表做批量修改前，先确认策划字段含义、关联资源/奖励/功能 ID，再确认第 3 行导出字段名和第 5 行导出端标记。
- 配置表统一收纳在 `配置表/` 目录；如需继续调整配置表路径，先同步更新文件锚点和说明文档。
- 文档、计划、Review 默认写中文。
