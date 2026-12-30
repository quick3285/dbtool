# dbtool 文档索引

> 快速恢复上下文请先读本文件；完整细节与变更历史见 [requirements.md](requirements.md)。当前阶段只做需求设计，尚无 Rust 实现。
>
> **维护规则：每次需求讨论有实质进展后，必须同步更新本索引的进度、决策速查与待确认项；若修改了完整需求文档，也要同步其版本号和变更记录。**

## 1. 当前进度

- 项目名：`dbtool`
- 需求文档版本：v0.69（2026-12-30，草案）
- 已确定：分层架构、驱动内嵌与运行时选择、D1 具体连接池分别实现、连接配置、CSV 两阶段落盘方向、一期不做大字段流式读写。
- **3.12.1 `work_dir` 通用模板草案（v0.69，尚未整体定稿）**：`work_dir` 直接对应一次任务，无任务子目录；根目录 `index.json` 保存源/目标端完整连接信息（`driver`/`host`/`port`/`database`/`username`/`password`/`max_connections`，密码内部加密为 `enc:AES-GCM:<base64>`、密钥由工具内部管理不落盘）与 `task` 段 yaml 任务配置快照（`tables`、`mapping`、`worker_count`、`auto_delete_cache`、`create_table`、`truncate_table`；`work_dir` 由所在目录推导不重复落盘），续跑自包含、不依赖原 yaml 文件，不定义解析后的表结构；源侧元信息落在 CSV 同级的 `source/<source_table>/meta.json`（`index_key`、`row_estimate`/`avg_row_bytes`、`columns[]` 的 `name`/`type`/`nullable`，顺序即 CSV 列序，不建顶层 `meta/` 目录），源侧导出状态与 offset 落在同级 `source/<source_table>/status.json`；目标侧映射落在 `target/<target_table>/meta.json`（`source` 源表名、`columns[]` 的 `name`/`source` 列映射与可选 `convert` 值转换函数，不记录类型与可空性），目标侧导入状态与 offset 落在 `target/<target_table>/status.json`；统计结果放在 `result/`，含 `result/tables.json`（仅记录全部需要迁移的源表名数组）与按表拆分的 `result/<source_table>.json`（仅 `rows`、`finished_at`、`total_bytes`、`duration_seconds`、`status` 五项，状态为 `pending`/`running`/`completed`/`failed`）；`index.json` 新增 `dirs` 目录命名映射（`source`/`target`/`result`/`log` 名字 → 相对 `work_dir` 的目录路径，不枚举表子目录、不含具体文件）；新增 `log/` 目录，每个 worker 独占一份 `worker<N>` 开头日志文件，超过 10 MiB 滚动到下一个序号文件；目标端列定义与索引仍实时从 catalog 读取；`source/<source_table>/[0-9]{9}.csv` 为全部导出缓存（9 位数字递增、不生成 manifest、不记录 CSV 字节数/行数/SHA-256），顺序执行、先写文件后写状态，两份状态采用相同扁平结构（含 `create_at` 创建时间、`updated_at` 更新时间与各自 `last_error`），无哈希/指纹/版本号、不做跨版本兼容、表与字段信息全局不冗余、时间统一 `YYYY-MM-dd HH:mm:ss`；主键由系统直接从源库 catalog 探测并写入源 `meta.json.index_key`（支持多字段联合主键、无主键校验退出）；导入直接 INSERT + 续跑首个片段同事务 DELETE 后 INSERT 对齐，支持强制关闭后继续；`auto_delete_cache` 仅删 CSV、保留 `meta.json` 与 `status.json`；完整文件模板见 `examples/workdir-sample/`。待定：自动建表索引范围与 `create_table` 默认值、并发失败即停、batch_size / catalog 探测归属 / 跨库 DDL 转换 / last_error.part 改名。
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
| CSV | 无表头；第一行即数据；列顺序由同级 `source/<table>/meta.json.columns[].name` 决定，源列类型/可空性在该文件，目标端类型实时从 catalog 读取 | 3.5.1、3.5.4 |
| NULL | 使用 `\N`；空字符串/空 BLOB 用空字段加类型信息区分 | 3.5.1 |
| 字段信息无冗余 | 不生成 manifest、不记录 CSV 字节数/行数/SHA-256、不建顶层 `meta/` 目录；完整连接信息（密码加密）与 yaml 任务配置仅在 `index.json`，源字段/类型/可空/`index_key`/估算仅在 `source/<table>/meta.json`，目标表/列映射与 `convert` 转换函数仅在 `target/<target_table>/meta.json`，目标端列定义/主键/索引实时从 catalog 读取 | 3.5.4、3.12.1 |
| 配置 | YAML，顶层单数据库结构，无环境、无 version 包装 | 3.10 |
| 配置命名 | `<名称>.<类型>.yaml`，连接为 `xxx.conn.yaml` | 3.10 |
| TLS | 强制开启并验证证书，无关闭开关 | 3.10 |
| 密码 | 直接使用 `password` 字段；暂不支持环境变量占位符 | 3.10 |
| 连接池配置 | 仅顶层 `max_connections`，其余内部默认 | 3.10 |
| 集群 | 一期只支持单端点，不实现集群发现/故障转移 | 3.10 |
| 迁移任务配置 | `source`/`target`/`mapping` 三 scope + 顶层 `worker_count`、可选 `work_dir` / `auto_delete_cache` / `create_table` / `truncate_table`；batch 自动、失败即停并记进度 | 3.11 |
| 数据流向 | 两阶段落盘（导出 CSV → 自动导入），不做直连流式；导出缓存默认保留，按表统计 `result/<source_table>.json` 与待迁移表名列表 `result/tables.json` 始终保留 | 3.12 |
| work_dir 模板 | `work_dir` 直接对应一次任务，无任务子目录与顶层 `meta/`；根目录 `index.json` 放完整连接信息（密码内部加密）+ yaml 任务配置快照（`task` 段）+ `dirs` 目录命名映射（名字 → 固定功能目录路径，不枚举表子目录、不含具体文件）；源侧 `source/<source_table>/meta.json` 保存源字段/类型/可空、`index_key` 与估算，源侧导出状态在同级 `source/<source_table>/status.json`，目标侧 `target/<target_table>/meta.json` 保存表/列映射与 `convert` 转换函数，CSV 为 `source/<source_table>/[0-9]{9}.csv`，目标侧导入状态按表拆 `target/<target_table>/status.json`（无全局锁）；结果在 `result/`（`tables.json` 全部待迁移表名 + `<source_table>.json` 每表统计）；日志在 `log/`（每 worker 一份 `worker<N>` 开头文件，超 10 MiB 滚动）；无哈希/指纹/版本号、不做跨版本兼容、时间统一 `YYYY-MM-dd HH:mm:ss`、`auto_delete_cache` 仅按表删 CSV 并保留 `meta.json` 与 `status.json` | 3.12.1、examples/workdir-sample |
| 索引键与续跑恢复 | 主键由系统直接从源库 catalog 探测并写入 `source/<source_table>/meta.json` 的 `index_key`（支持多字段联合主键，无主键校验退出），锚点统一字符串数组；直接 INSERT、不做 UPSERT，续跑首个片段同事务 DELETE 后 INSERT 对齐，以后直接 INSERT；导出/导入顺序执行、先写文件后写状态（写文件失败则不写状态），强制关闭后按导出 offset 覆盖重导最后一个 part、可继续 | 3.12.1 |
| 增量范围 | 一期不做增量同步 / CDC；单次迁移按源表只读/停写约定 | 3.12 |
| D1 驱动实现 | 各 driver 用具体连接池分别实现，`core` 收敛会话门面样板；不采用 `sqlx::Any` | 第 4 节 |

## 3. 待确认与需清理的旧讨论

1. ~~**D1 连接实现**~~：已确认「具体连接池分别实现」（v0.43），见第 4 节。
2. **文本编码**：用户倾向所有文本统一 Base64，但 3.5.1 仍标为讨论中；需明确确认后统一措辞。
3. **BLOB 编码**：标准 Base64 为建议，Base32 为备选，尚未最终替换为已确认。
4. 3.5.1、3.5.3、3.5.4、3.6、3.7、3.8 标题中的“讨论中/建议/草案”未全部回写为最终状态，阅读时以索引和正文“已确认”标记为准。
5. **数据迁移配置草案**：确认 `mapping` 三层规则优先级（精确优先 + 后写覆盖 vs 纯后写覆盖）、类型模式写法、`worker_count` 调度语义，以及进度记录的存储位置/粒度/续跑校验规则；具体支持的函数白名单与参数语义后续单独定义，当前 `@prefix`/`@trim` 仅演示 `@函数名(入参)` 语法。
6. **任务执行流程（3.12 节）**：① 顺序读取（索引键自动捕捉与游标分页已收敛为 v0.66 草案；源端写入一致性已确认为只读/停写）；② `batch_size` 计算依据；③ 并发 worker 失败即停策略、④ 进度与重试一致性（顺序执行、先写文件后写状态、直接 INSERT + 首个片段对齐）；⑤ “index 配置信息”含义（v0.69：完整连接信息 + yaml 任务配置快照 + `dirs` 全部文件夹索引）与按表统计格式；⑥ catalog 探测接口归属与探测内容；⑦ `create_table` 与 `truncate_table` 的组合规则（续跑由 `source/*/meta.json`、`source/*/status.json`、`target/*/meta.json` 与 `target/*/status.json` 是否存在放行，见 3.12.1）、自动建表索引范围与跨库 DDL 转换范围（主键/唯一/普通索引/外键）。
7. **3.12.1 剩余待确认**：自动建表索引范围与 `create_table` 默认值、并发在途 worker 停止时机、`last_error.part` 是否改名为 `csv_file`；目录结构、文件职责、索引键自动捕捉、导入与强制关闭恢复、续跑校验与统计 JSON 布局已收敛为 v0.69 草案（源 `meta.json` + `status.json`、目标 `meta.json` + `status.json` 分置、结果 `result/tables.json` 全部待迁移表名 + `<source_table>.json`、日志 `log/worker<N>` 滚动、无顶层 `meta/` 目录、无 manifest、无校验码、不做 UPSERT，无主键表校验退出，尚未整体定稿）。

## 4. 文件入口

- 项目说明：[../README.md](../README.md)
- 完整需求与变更记录：[requirements.md](requirements.md)
- 连接配置示例：[../example.conn.yaml](../example.conn.yaml)
- 迁移配置草案：[../example.migration.yaml](../example.migration.yaml)
- 完整场景 demo：[../examples/demo.migration.yaml](../examples/demo.migration.yaml)、[源端 conn](../examples/demo.source.conn.yaml)、[目标端 conn](../examples/demo.target.conn.yaml)
- `work_dir` 通用模板与实例：[../examples/workdir-sample/README.md](../examples/workdir-sample/README.md)
- 后续议题清单：requirements.md 第 5 节
