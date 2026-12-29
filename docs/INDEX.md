# dbtool 文档索引

> 快速恢复上下文请先读本文件；完整细节与变更历史见 [requirements.md](requirements.md)。当前阶段只做需求设计，尚无 Rust 实现。
>
> **维护规则：每次需求讨论有实质进展后，必须同步更新本索引的进度、决策速查与待确认项；若修改了完整需求文档，也要同步其版本号和变更记录。**

## 1. 当前进度

- 项目名：`dbtool`
- 需求文档版本：v0.44（2026-12-29）
- 已确定：分层架构、驱动内嵌与运行时选择、D1 具体连接池分别实现、连接配置、CSV/manifest 方向、一期不做大字段流式读写。
- **当前停在 3.12.1 建议草案（待确认）**：工作目录按任务隔离、`index/tables.json` 含义、进度锚点 + UPSERT 幂等续跑、统计信息 JSON 格式；其中待确认 5（index 配置含义）、3（并发失败即停）、4（进度一致性）已给出提案，排序键 / batch_size / meta adapter 归属 / 跨库 DDL 转换仍待定。
- 数据迁移任务配置已按 `source` / `target` / `mapping` 三 scope + 顶层任务字段组织（3.11 节）；`mapping` 按用户示意改为 `table` / `column` / `value` 三层规则 DSL，`@函数名(入参)` 中入参为字符串（`@prefix(t_)` 的 `t_` 即入参），示例函数仅演示语法、具体函数清单后续再定；并发合并为唯一 `worker_count`；批量按表元信息自动决定、失败即停并记住当前进度；新增可选 `work_dir`（默认与执行的配置文件同级）、`auto_delete_cache`（默认 `false` 保留导出缓存）与 `create_table`（默认 `true`，含索引，表已存在则报错）、`truncate_table`（默认 `false`，续跑不重复 TRUNCATE，外键自行解决）；已建立 `examples/` 下的 MySQL → PostgreSQL 完整 demo；任务执行流程已记录草案（3.12 节），两阶段落盘已确认、不做直连流式，其余 6 项细节待确认；Schema DDL 迁移配置待后续定义；D2～D9 尚未展开。

## 2. 已确认决策速查

| 主题 | 结论 | 详细位置 |
| --- | --- | --- |
| 项目结构 | `driver-api/`、`drivers/`、`core/`、`modules/`、`adapters/`、`cli/` | 3.1～3.3 |
| 一期数据库 | 同时支持 MySQL、PostgreSQL；编译期内嵌，配置运行时选择 | 第 4 节、3.9 |
| 驱动加载 | 一份 trait、多份实现；启动注册表装配；不做 C ABI/进程插件 | 3.9、3.9.1 |
| 迁移分层 | `modules/migration` 是数据库无关引擎；方言实现与内置 SQL 在 `adapters/migration/*` | 3.8 |
| driver-api | 薄连接层；单条 SQL 原文执行；返回 JSON 兼容 record；必需事务 API | 3.5 |
| 类型输出 | 日期时间为 Unix 毫秒；DECIMAL 转字符串保精度 | 3.5 |
| 事务降级 | 能力不足默认拒绝，需显式开启非事务模式 | 3.6 |
| 连接复用 | 会话门面持池；普通操作借还；事务固定物理连接，结束后归还 | 3.7 |
| 大字段 | 一期不支持 BLOB/大字段流式读写；超限明确报错 | 3.5.2 |
| SQL 限制 | MySQL 自动读取会话限制；PG 无对应固定参数；上层内部兜底 | 3.5.3 |
| CSV | 无表头；第一行即数据；列顺序由 manifest 决定 | 3.5.1、3.5.4 |
| NULL | 使用 `\N`；空字符串/空 BLOB 用空字段加类型信息区分 | 3.5.1 |
| manifest | 独立 JSON，保存列名、顺序、类型、编码、校验和等 | 3.5.4 |
| 配置 | YAML，顶层单数据库结构，无环境、无 version 包装 | 3.10 |
| 配置命名 | `<名称>.<类型>.yaml`，连接为 `xxx.conn.yaml` | 3.10 |
| TLS | 强制开启并验证证书，无关闭开关 | 3.10 |
| 密码 | 直接使用 `password` 字段；暂不支持环境变量占位符 | 3.10 |
| 连接池配置 | 仅顶层 `max_connections`，其余内部默认 | 3.10 |
| 集群 | 一期只支持单端点，不实现集群发现/故障转移 | 3.10 |
| 迁移任务配置 | `source`/`target`/`mapping` 三 scope + 顶层 `worker_count`、可选 `work_dir` / `auto_delete_cache` / `create_table` / `truncate_table`；batch 自动、失败即停并记进度 | 3.11 |
| 数据流向 | 两阶段落盘（导出 CSV+manifest → 自动导入），不做直连流式；导出缓存默认保留，统计信息始终保留 | 3.12 |
| 增量范围 | 一期不做增量同步 / CDC；单次迁移按源表只读/停写约定 | 3.12 |
| D1 驱动实现 | 各 driver 用具体连接池分别实现，`core` 收敛会话门面样板；不采用 `sqlx::Any` | 第 4 节 |

## 3. 待确认与需清理的旧讨论

1. ~~**D1 连接实现**~~：已确认「具体连接池分别实现」（v0.43），见第 4 节。
2. **文本编码**：用户倾向所有文本统一 Base64，但 3.5.1 仍标为讨论中；需明确确认后统一措辞。
3. **BLOB 编码**：标准 Base64 为建议，Base32 为备选，尚未最终替换为已确认。
4. 3.5.1、3.5.3、3.5.4、3.6、3.7、3.8 标题中的“讨论中/建议/草案”未全部回写为最终状态，阅读时以索引和正文“已确认”标记为准。
5. **数据迁移配置草案**：确认 `mapping` 三层规则优先级（精确优先 + 后写覆盖 vs 纯后写覆盖）、类型模式写法、`worker_count` 调度语义，以及进度记录的存储位置/粒度/续跑校验规则；具体支持的函数白名单与参数语义后续单独定义，当前 `@prefix`/`@trim` 仅演示 `@函数名(入参)` 语法。
6. **任务执行流程（3.12 节）**：① 顺序读取（排序键来源、键类型限制、游标分页；源端写入一致性已确认为只读/停写）；② `batch_size` 计算依据；③ 并发 worker 失败即停策略、④ 进度与重试一致性、⑤ “index 配置信息”含义、统计信息格式 —— ③④⑤ 已有 v0.43 提案（3.12.1 节），待整体确认；⑥ meta adapter 归属与 meta 内容；⑦ `create_table` 与 `truncate_table` 的组合规则（续跑放行见 3.12.1 提案）、跨库建表与索引 DDL 转换范围（主键/唯一/普通索引/外键）。
7. **3.12.1 提案待确认**：任务 ID 规则（配置哈希 vs 用户指定任务名）、UPSERT 幂等策略是否接受、无唯一键表的处理、并发在途 worker 停止时机、统计 JSON 字段布局。

## 4. 文件入口

- 项目说明：[../README.md](../README.md)
- 完整需求与变更记录：[requirements.md](requirements.md)
- 连接配置示例：[../example.conn.yaml](../example.conn.yaml)
- 迁移配置草案：[../example.migration.yaml](../example.migration.yaml)
- 完整场景 demo：[../examples/demo.migration.yaml](../examples/demo.migration.yaml)、[源端 conn](../examples/demo.source.conn.yaml)、[目标端 conn](../examples/demo.target.conn.yaml)
- 后续议题清单：requirements.md 第 5 节
