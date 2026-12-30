# work_dir 通用模板（提案，讨论中）

本目录即 `work_dir` 本身，以 `examples/demo.migration.yaml` 的一次完整迁移（MySQL → PostgreSQL，3 张表）作实例。`README.md` 仅为模板说明，不属于运行时产物。

**模板原则**：固定格式、无版本号、无兼容层、无任务/配置/索引级哈希与指纹；表与字段信息全局不冗余，每个事实只有一个权威落点；所有时间字段统一 `YYYY-MM-dd HH:mm:ss`。`work_dir` 对应一次迁移任务，不同任务使用各自的 `work_dir`（省略配置时默认与执行的配置文件同级）。

## 1. 目录树

```text
work_dir/
├── index.json                              # 完整连接信息（密码加密）+ yaml 任务配置快照 + dirs 目录命名映射
├── source/
│   └── <source_table>/                     # 目录名 = 安全转义后的源表名
│       ├── meta.json                       # index_key、row_estimate、avg_row_bytes、源字段 columns[]
│       ├── status.json                     # 源侧导出状态与 offset（与 CSV 同级）
│       ├── 000000001.csv                   # 9 位编号、无表头 CSV，第一行即数据
│       └── 000000002.csv
├── target/
│   └── <target_table>/                     # 目录名 = 安全转义后的目标表名
│       ├── meta.json                       # 映射信息：source（源表名）、目标字段 columns[] 与 convert
│       └── status.json                     # 目标侧导入状态与 offset（worker 独占写）
├── result/
│   ├── tables.json                         # 全部需要迁移的源表名列表
│   └── <source_table>.json                 # 每表一份统计 JSON（始终保留）
└── log/
    ├── worker0.log                         # worker 0 独占日志，超过 10 MiB 滚动
    ├── worker0.1.log
    └── worker1.log                         # worker 1 独占日志
```

## 2. 命名与格式约定

- `work_dir` 下不再建任务子目录；`<source_table>` / `<target_table>` 分别直接作 `source/` 与 `target/` 的子目录名（仅对非 `[A-Za-z0-9_-]` 字符做 `_XX` 字节转义，重名报错、不加哈希），两侧目录内文件名统一为 `meta.json` 与 `status.json`（源侧另有 CSV）。
- CSV 文件名：`source/<source_table>/000000001.csv` 起 9 位数字递增，按序导出、按序导入；写入中的临时文件统一带 `.tmp` 后缀，启动时清理。
- CSV 固定契约：UTF-8 无 BOM、LF 换行、无表头、逗号分隔、标准 CSV 引号转义、SQL NULL 为 `\N`；**列顺序由同级 `source/<source_table>/meta.json` 的 `columns[]` 数组顺序给出**（数组第 N 项对应 CSV 第 N 列）。
- `index.json` 的 `dirs` 是按用途命名的目录映射（名字 → 相对 `work_dir` 的目录路径），只收录固定功能目录 `source`、`target`、`result`、`log`，不枚举 `table1` 等按表生成的子目录、也不记录任何具体文件；调用方通过 `index.json.dirs.<名字>` 访问对应目录路径。`result/tables.json` 仅记录全部需要迁移的源表名。
- `index.json`、源 `meta.json`、`target/*/meta.json` 与状态文件均不设 checksum/校验码，也不单独生成 manifest；CSV 的字节数、行数需要时直接读文件即可。
- 所有 JSON 状态文件采用「临时文件 + fsync + rename」原子写入；时间统一 `YYYY-MM-dd HH:mm:ss`。
- 日志按 worker 隔离：`log/worker<N>.log`（`N` 从 0 起，与 `task.worker_count` 对应），每个 worker 独占写自己的日志文件，无共享锁；单文件达到 10 MiB（10 × 1024 × 1024 字节）后滚动到下一个序号文件 `worker<N>.1.log`、`worker<N>.2.log` …，续跑时从该 worker 的最大序号文件继续追加，不覆盖历史日志；日志中不输出明文密码。

## 3. 各文件模板与职责（唯一权威落点）

| 文件 | 写入时机 | 可变性 | 职责 |
| --- | --- | --- | --- |
| `index.json` | 连接检查阶段 | 一次写入，后续只读 | `source` / `target` 两端完整连接信息（`driver`、`host`、`port`、`database`、`username`、`password`、`max_connections`；`database` 为迁移配置覆盖后的实际值，`password` 为加密密文）、`task` 段的 yaml 任务配置快照（表清单、映射规则、并发数与任务开关），以及 `dirs` 目录命名映射（名字 → 固定功能目录路径，不枚举表子目录、不含具体文件）；续跑自包含，不依赖原 yaml 文件 |
| `source/<table>/meta.json` | 任务计划阶段 | 一次写入，后续只读 | 源侧元信息：`index_key`（自动捕捉的索引键字段名数组）、`row_estimate`、`avg_row_bytes`、`columns[]`；`columns[]` 每项含 `name`（源列名）、`type`（源库原始类型）、`nullable`（是否允许 NULL），顺序即 CSV 列序；不记录表名与映射 |
| `target/<target_table>/meta.json` | 任务计划阶段 | 一次写入，后续只读 | 映射信息：`source`（源表名，指向 `source/<source_table>/`）、`columns[]`；每项含 `name`（目标列名）、`source`（源列名，对应源 `meta.json.columns[].name`），有值转换时附 `convert`（转换函数，如 `@trim()`）；不记录类型与可空性 |
| `source/<table>/status.json` | 每导出完一个 CSV 文件后 | 原子替换；worker 独占 | 源侧导出状态：`status`、`create_at`、`updated_at`、`last_csv_file`、`last_csv_line`、`last_key`、`last_error`；与 CSV 同级，描述这批 CSV 的导出进度 |
| `source/<table>/[0-9]{9}.csv` | 按序分批导出 | 只读 | 纯数据；导出缓存的全部内容 |
| `target/<target_table>/status.json` | 每批导入事务提交后 | 原子替换；worker 独占自己的文件 | 目标侧导入状态：`status`、`create_at`、`updated_at`、`last_csv_file`、`last_csv_line`、`last_key`、`last_error`；任务级状态由各表两份状态推导 |
| `result/tables.json` | 计划阶段创建 | 一次写入，后续只读 | 仅记录全部需要迁移的源表名（数组），不记录统计数值、路径或映射 |
| `result/<source_table>.json` | 计划阶段创建（初始 `pending`），表完成时定稿 | 原子替换；worker 独占 | 每表一份，仅含 `rows`（条数）、`finished_at`（完成时间）、`total_bytes`（总数据量，CSV 字节数）、`duration_seconds`（耗时，秒）、`status`（`pending` / `running` / `completed` / `failed`）；始终保留 |
| `log/worker<N>[.<seq>].log` | 运行期间持续追加 | worker 独占；超 10 MiB 滚动 | 每个 worker 单独一份运行日志，`worker0` 开头；按 `YYYY-MM-dd HH:mm:ss` 记录阶段、表、批次与错误，不输出明文密码；不受 `auto_delete_cache` 影响 |

**`index.json` 示例**（密码为示例占位密文，实际由工具内部加密生成）：

```json
{
  "source": {
    "driver": "mysql",
    "host": "127.0.0.1",
    "port": 3306,
    "database": "source_db",
    "username": "app_user",
    "password": "enc:AES-GCM:EXAMPLE_CIPHERTEXT_SOURCE",
    "max_connections": 8
  },
  "target": {
    "driver": "postgres",
    "host": "127.0.0.1",
    "port": 5432,
    "database": "target_db",
    "username": "app_user",
    "password": "enc:AES-GCM:EXAMPLE_CIPHERTEXT_TARGET",
    "max_connections": 8
  },
  "task": {
    "tables": ["table1", "table2", "orders"],
    "mapping": {
      "table": ["table1 -> t_table1", "* -> @prefix(t_)"],
      "column": ["table1.name -> p_name", "*.* -> @prefix(t_)"],
      "value": ["table1.name -> @trim()", "table1.*.bpchar -> @trim()", "*.*.bpchar -> @trim()"]
    },
    "worker_count": 2,
    "auto_delete_cache": false,
    "create_table": true,
    "truncate_table": false
  },
  "dirs": {
    "source": "source",
    "target": "target",
    "result": "result",
    "log": "log"
  }
}
```

- `source` / `target` 与 yaml 连接配置字段一一对应（含 `username`、`password`、`max_connections`），`database` 取迁移配置覆盖后的实际值；`connect` 路径不落盘，因为连接信息已完整合并。
- `password` 存工具内部加密后的密文（`enc:AES-GCM:<base64>`，密钥由工具内部管理、不写入 `work_dir`），连接时自动解密，日志与错误输出不出现明文；密文只防止 `work_dir` 明文留存密码，不保证跨机器复制 `work_dir` 后仍可解密。
- `task` 保存 yaml 中除 `work_dir` 外的任务级配置：`tables`、`mapping`（`table` / `column` / `value` 规则原样保留）、`worker_count`、`auto_delete_cache`、`create_table`、`truncate_table`。`work_dir` 由 `index.json` 所在目录推导，不重复落盘。
- `dirs` 目录命名映射：键为固定功能目录的名字（`source`、`target`、`result`、`log`），值为相对 `work_dir` 的目录路径，程序通过 `index.json.dirs.<名字>` 访问；不枚举 `table1` 等按表生成的子目录，也不记录具体文件，表目录与目录内文件由文件系统枚举。
- 续跑只读取 `index.json` 与各表 `meta.json` / `status.json` 即可恢复任务，不再依赖原 `xxx.migration.yaml` 与 `xxx.conn.yaml`；续跑校验时对比 `index.json` 的 `source` / `target`（密码解密后）与 `task` 配置。

**源侧 `source/<table>/meta.json` 示例**：

```json
{
  "index_key": ["id"],
  "row_estimate": 1234,
  "avg_row_bytes": 96,
  "columns": [
    { "name": "id", "type": "int(11)", "nullable": false },
    { "name": "name", "type": "varchar(64)", "nullable": true },
    { "name": "code", "type": "varchar(32)", "nullable": true },
    { "name": "created_at", "type": "bigint", "nullable": true }
  ]
}
```

**目标侧 `target/t_table1/meta.json` 示例**：

```json
{
  "source": "table1",
  "columns": [
    { "name": "t_id", "source": "id" },
    { "name": "p_name", "source": "name", "convert": "@trim()" },
    { "name": "t_code", "source": "code" },
    { "name": "t_created_at", "source": "created_at" }
  ]
}
```

`convert` 存的是 `mapping.value` 解析出的转换函数（`@函数名(入参)`，如 `@trim()`），在写入目标列前对源值执行；无需转换的列省略该字段。目标端列类型、主键与索引不落盘，在导入/建表时实时从目标库 catalog 读取。

**`result/tables.json` 示例**（仅记录全部需要迁移的源表名）：

```json
["table1", "table2", "orders"]
```

**`result/<source_table>.json` 示例**（`result/table1.json`，文件名即源表名，内部不重复记录表名）：

```json
{
  "rows": 5,
  "finished_at": "2026-12-29 21:00:12",
  "total_bytes": 129,
  "duration_seconds": 12,
  "status": "completed"
}
```

- `rows`：该表迁移条数；`finished_at`：完成时间（`YYYY-MM-dd HH:mm:ss`，未完成为 `null`）；`total_bytes`：该表 CSV 总字节数（保留在统计中，删缓存后仍可查）；`duration_seconds`：从任务开始到完成的耗时（秒，未完成为 `null`）。
- `status`：`pending`（待处理）/ `running`（处理中）/ `completed`（已完成）/ `failed`（处理失败），计划阶段建初始 `pending` 文件，开始处理改 `running`，结束后定稿。

**状态文件示例**（`orders` 两张状态均为完成态）：

`source/orders/status.json`（与 CSV 同级，`last_csv_file` 用相对本表目录的文件名）：

```json
{
  "status": "exported",
  "create_at": "2026-12-29 21:00:00",
  "updated_at": "2026-12-29 21:00:06",
  "last_csv_file": "000000002.csv",
  "last_csv_line": 4,
  "last_key": ["103"],
  "last_error": null
}
```

`target/t_orders/status.json`（`last_csv_file` 用相对 `work_dir` 的 CSV 路径）：

```json
{
  "status": "completed",
  "create_at": "2026-12-29 21:00:00",
  "updated_at": "2026-12-29 21:00:12",
  "last_csv_file": "source/orders/000000002.csv",
  "last_csv_line": 4,
  "last_key": ["103"],
  "last_error": null
}
```

- `status`：源侧 `pending` / `exporting` / `exported` / `failed`；目标侧 `pending` / `importing` / `completed` / `failed`。
- `create_at` 为状态文件创建时间（计划阶段建立初始 `pending` 状态时写入，后续原子更新不再改动）；`updated_at` 为最近一次状态更新时间；两者统一 `YYYY-MM-dd HH:mm:ss` 格式。
- `last_csv_file` 为最后一个已完成 CSV 的文件：源侧 `source/<table>/status.json` 与 CSV 同级，记相对本表目录的文件名（如 `000000002.csv`）；目标侧 `target/<target_table>/status.json` 记相对 `work_dir` 的路径（如 `source/orders/000000002.csv`）。`last_csv_line` 为累计已完成行数；`last_key` 为字符串数组（单列即单元素数组）。
- `last_error` 记录该阶段最近一次错误（`part`、`csv_line`、`message`、`at`），成功时为 `null`。
- 表级状态由两份状态推导：源 `exported` 且目标 `completed` → `Completed`；任一份 `failed` → `Failed`；否则运行中。

**表清单来源**：全新任务由 `index.json.task.tables` 结合 `task.mapping` 规则与 catalog 解析出实际表清单，生成 `source/<table>/meta.json`、`source/<table>/status.json`、`target/<target_table>/meta.json` 与 `target/<target_table>/status.json`；续跑时以 `source/*/meta.json` 枚举已接管的表，以 `target/*/meta.json`（及其中 `source` 字段）核对映射与转换规则。`task.tables` 是配置白名单（可含 `"*"`），`result/tables.json` 记录解析后全部需要迁移的源表名，`source/*/meta.json` 是解析后的实际表集合。

**并发边界**：`index.json.task.worker_count` 个 worker 独占不同表，`source/<table>/`、`target/<target_table>/` 均按表隔离，无共享状态文件与全局锁；`result/<source_table>.json` 由该表 worker 独占写，`result/tables.json` 仅记录全部待迁移表名，任务级总统计由各表文件推导、不单独落盘；每个 worker 独占写 `log/worker<N>.log`（超 10 MiB 滚动），不共享日志文件。

## 4. 索引键自动捕捉与无主键处理

- **自动捕捉**：阶段 3 直接从源库 catalog 探测主键，选中后以源字段名数组写入该表 `source/<table>/meta.json` 的 `index_key`；不写入迁移配置。
- **自动适配 offset 规则**：单列用 `WHERE key > last_key ORDER BY key LIMIT batch_size`；多字段联合主键按字典序元组比较，SQL 展开为 `(c1 > ?) OR (c1 = ? AND c2 > ?) ...` 以命中同序复合索引，不要求键单调。
- **锚点统一为数组**：源 `status.json` 与目标 `target/<target_table>/status.json` 的 `last_key` 均为字符串数组（单列即单元素数组）。
- **无主键则校验退出**：源表无主键时在初始化校验阶段直接报错退出，要求人工补建主键。

## 5. 顺序执行、进度写入与强制关闭恢复

- **导出与导入均按顺序执行**：单表内按 `000000001.csv`、`000000002.csv` … 依次导出、依次导入。
- **先写文件、后写进度**：每导出完一个 CSV 文件（rename 成功）才原子更新 `source/<table>/status.json` 的 `last_csv_file`、`last_csv_line`、`last_key` 与 `status`；**若 CSV 写入失败则不更新状态**，下次从该 offset 重导该文件。导入同理：单批事务提交成功后才原子更新 `target/<target_table>/status.json`。
- **错误点**：两份状态各自的 `last_error`（`part`、`csv_line`、`message`、`at`）配合对应 offset 即可定位断在哪个阶段（导出看 `source/<table>/status.json`，导入看 `target/<target_table>/status.json`）、哪一批、CSV 第几行与哪个索引键之后。
- **导入直接 INSERT，不做 UPSERT**：目标表已有同主键数据报错；仅续跑模式下对首个片段做一次同事务「按本批唯一键 DELETE → INSERT」对齐，成功后后续全部直接 INSERT。
- **建表放行**：计划阶段即为每张表建立 `source/<table>/meta.json`、`source/<table>/status.json`、`target/<target_table>/meta.json` 与初始 `pending` 的 `target/<target_table>/status.json`，并写入 `create_at`。续跑时已有源目录与目标 meta 的表视为本任务已接管，不再做目标表存在性校验；`truncate_table` 仅在全新导入开始时执行一次。
- **强制关闭（kill -9 / 断电）恢复**：以 `source/<table>/status.json` 的导出 offset 为准，清理 `.tmp` 文件，覆盖重写最后一个未落盘状态的 CSV；导入侧以 `target/<target_table>/status.json` 为准，未落盘状态的已提交批次最多一个，由首个片段对齐覆盖。`result/<source_table>.json` 若停在半路或已完成但统计未落盘，按两份 `status.json` 与 CSV 重新汇总覆盖；`result/tables.json`（表名列表）与 `index.json.dirs`（目录命名映射）同步校正。
- **`auto_delete_cache: true`**：按表在该表导入成功后仅删除 `source/<source_table>/` 下的 CSV 文件（及 `.tmp`），**必须保留 `meta.json` 与 `status.json`**；`target/<target_table>/`、`index.json`、`result/`、`log/` 同样保留（`total_bytes` 已在统计中记录，删 CSV 后统计仍完整）。

## 6. 续跑态示例（失败在 `orders` 第 2 批之前）

`source/orders/status.json`（导出已完成）：

```json
{
  "status": "exported",
  "create_at": "2026-12-29 21:00:00",
  "updated_at": "2026-12-29 21:00:06",
  "last_csv_file": "000000002.csv",
  "last_csv_line": 4,
  "last_key": ["103"],
  "last_error": null
}
```

`target/t_orders/status.json`（导入失败在第 2 批）：

```json
{
  "status": "failed",
  "create_at": "2026-12-29 21:00:00",
  "updated_at": "2026-12-29 21:00:21",
  "last_csv_file": "source/orders/000000001.csv",
  "last_csv_line": 2,
  "last_key": ["101"],
  "last_error": {
    "part": 2,
    "csv_line": 3,
    "message": "target write error",
    "at": "2026-12-29 21:00:21"
  }
}
```

下次执行跳过已完成表，`orders` 从第 2 批（CSV 第 3 行）继续；首个片段按唯一键对齐后，后续直接 INSERT。

## 7. 仍待确认

自动建表索引范围（主键/唯一/普通索引，外键不做）与 `create_table` 默认值、文本统一 Base64；`batch_size` 计算依据；并发失败即停时其余 worker 的停止时机；目标端 catalog 探测接口归属与跨库 DDL 转换范围；`last_error.part` 是否改名为 `csv_file`。
