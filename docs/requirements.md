# dbtool 需求讨论记录

> 状态：**讨论中**。本文件随讨论逐项增补，未讨论的部分不预先展开。
> 创建日期：2026-12-29

---

## 1. 已确认

- 用 **Rust** 实现一个数据库工具，第一版聚焦数据库迁移。
- 当前阶段只编写需求文档，暂不写实现代码。
- 需求按议题逐项讨论、逐项确认后再落到文档。
- 前期只需支持 **MySQL 或 PostgreSQL**，但架构上要考虑后续扩展到其他数据库。
- **核心程序不直接依赖具体数据库驱动**；数据库相关操作隔离在独立的适配 crate 中，核心只面向抽象接口编程。
- 采用 **Cargo workspace 多 crate** 结构隔离各单元，不使用独立进程/app（详见第 3 节）。
- **按分层复用设计**：通用核心模块可复用，**迁移只是其中一个功能模块**；不做 DBeaver 类通用数据库客户端功能，但底层能力分层要为将来扩展留好接口。

## 2. 项目定位（初步，可调整）

以可复用的数据库访问底座为核心，在其上构建以数据库迁移为首的若干功能模块。迁移模块以文件形式管理 Schema 版本演进，支持向前应用与向后回滚，保证各环境的数据库结构可复现。

## 3. 架构与模块边界（已确认）

### 3.1 工作区结构

分层原则：`driver-api` 与 `drivers/` 同级，通用核心 `core/` 不含任何迁移概念，功能模块统一放在 `modules/` 下：

```
dbtool/
├── Cargo.toml                    # [workspace] + [workspace.dependencies]
├── driver-api/                   # lib: 通用数据库能力 trait
├── drivers/                      # 具体数据库实现
│   ├── pg/                       # lib
│   └── mysql/                    # lib
├── core/                         # lib: 可复用的通用核心
├── modules/                      # 数据库无关的功能模块
│   └── migration/                # lib: 数据库无关的迁移引擎
├── adapters/
│   └── migration/                # 按数据库拆分的迁移方言适配器
│       ├── postgres/            # lib: 方言实现 + 内置 SQL 常量
│       └── mysql/               # lib: 方言实现 + 内置 SQL 常量
└── cli/                          # bin: 组装层（唯一 exe）
```

### 3.2 各 crate 职责与产出类型

| 目录 | crate 名 | 类型 | 职责 |
| --- | --- | --- | --- |
| `driver-api` | `dbtool-driver-api` | lib（rlib） | 定义**通用**数据库能力 trait 与共享类型：连接、执行、事务、元数据查询、并发锁、方言信息、错误类型；**不包含迁移专属概念** |
| `drivers/pg` | `dbtool-driver-pg` | lib（rlib） | 实现 trait，持有 PostgreSQL 连接池与方言行为 |
| `drivers/mysql` | `dbtool-driver-mysql` | lib（rlib） | 实现 trait，持有 MySQL 连接池与方言行为 |
| `core` | `dbtool-core` | lib（rlib） | 可复用底座：配置与连接串解析、连接管理、SQL 执行与事务封装、元数据访问、错误与日志抽象；零驱动依赖、零迁移概念 |
| `modules/migration` | `dbtool-migration` | lib（rlib） | 数据库无关的迁移引擎：迁移文件发现、版本排序、校验和、状态机、up/down 调度、`MigrationDialect` 契约；不包含具体数据库判断或 SQL；依赖 `core` 与 `driver-api` |
| `adapters/migration/postgres` | `dbtool-migration-postgres` | lib（rlib） | PostgreSQL 迁移方言实现及内置 SQL 常量；依赖 `dbtool-migration` |
| `adapters/migration/mysql` | `dbtool-migration-mysql` | lib（rlib） | MySQL 迁移方言实现及内置 SQL 常量；依赖 `dbtool-migration` |
| `cli` | `dbtool-cli` | **bin（唯一 exe）** | 解析命令与连接串 → 同时选择 driver 与功能模块所需的方言适配器 → 注入并调用模块 |

### 3.3 依赖规则与扩展方式

- 依赖方向：`drivers/*` → `driver-api`；`core` → `driver-api`；`modules/*` → `core` + `driver-api`；`adapters/migration/*` → `modules/migration`；`cli` → `core` + `modules/*` + `drivers/*` + `adapters/*`。适配器不反向修改迁移引擎。
- 迁移专属内容（版本号、校验和、记录表、状态机）只放在 `modules/migration` 及其 `adapters/migration/`，不渗入 `core` 或 `driver-api`；具体记录表 SQL 只放在数据库适配器中，通过通用执行能力读写。
- **新增功能模块** = 在 `modules/` 下新增一个数据库无关的 crate，复用 `core` 与 `driver-api`；**新增数据库** = 在 `drivers/` 下新增连接实现，并按需在 `adapters/` 下增加该模块的方言适配器。功能与数据库两个扩展方向正交。
- `dbtool-cli` 通过 Cargo feature 决定编译进哪些驱动与模块，运行时按连接串 scheme 分发。
- 只有需要"不重新编译即新增数据库"或"隔离原生库崩溃风险"时，才升级为独立进程/app 或动态库插件；当前不采用。

### 3.4 依赖来源

内部 crate 不必发布到 crates.io，Cargo 支持以下来源，按需选用：

| 来源 | 写法 | 适用场景 |
| --- | --- | --- |
| 本地/workspace 路径 | `dbtool-driver-api = { path = "../driver-api" }` | 同一 workspace 或同机多项目 |
| Git 仓库 | `dbtool-driver-api = { git = "...", tag = "v0.1.0" }` | 私有库、未发布、直接跟主干 |
| crates.io / 私有 registry | `dbtool-driver-api = "0.1.0"` | 公开发布或企业内网源 |

由 `Cargo.lock` 锁定具体版本或 commit，保证构建可复现。rlib 通常不直接以文件路径手工链接，交由 Cargo 编译与链接；rlib 只能被 Rust 项目直接引用，其他语言需通过 CLI 或 FFI 封装。

### 3.5 `driver-api` 接口设计

**设计原则**（来自已确认诉求）：

1. **只管连接，不管 SQL**：SQL 原文由外部传入，不做 SQL 构建、占位符统一改写、语句重写或 ORM 映射。
2. **只取能力交集**：不追求覆盖数据库全部特性，只暴露各目标数据库都能稳定提供的最小能力，保证兼容性。
3. **不泄漏驱动细节**：trait 不暴露具体连接池、驱动类型或数据库专有类型；驱动内部实现自由。
4. **输出 JSON 兼容**：查询结果以类似 record 的键值记录返回，只保留 JSON 兼容的数据格式，日期时间用时间戳表示。
5. **错误可诊断**：统一错误类型，但保留底层原始错误与出错 SQL 片段，不做信息擦除。

**已确认的接口约束**：

- `execute` **只接受单条 SQL**，多语句由上层处理；不做参数绑定。
- `begin / commit / rollback` 为**必需方法**；不支持事务的数据库通过能力声明与兼容策略处理（见 3.6）。
- 连接池内建在驱动实现中，对 trait 透明、拿来即用（见 3.7）。

**最小接口草案**（签名为同步示意，最终同步/异步随 D7 确定）：

```rust
pub type Record = serde_json::Map<String, serde_json::Value>;

pub trait DbDriver: Send + Sync {
    fn name(&self) -> &'static str;                 // "postgres" / "mysql"
    fn schemes(&self) -> &'static [&'static str];   // ["postgres", "postgresql"]
    fn connect(&self, url: &str) -> Result<Box<dyn DbConnection>>;
}

pub trait DbConnection: Send {
    fn backend_name(&self) -> &'static str;
    fn capabilities(&self) -> Capabilities;
    fn execute(&mut self, sql: &str) -> Result<ExecResult>;  // 单条 SQL 原文
    fn query(&mut self, sql: &str) -> Result<Vec<Record>>;   // JSON 兼容记录
    fn begin(&mut self) -> Result<()>;
    fn commit(&mut self) -> Result<()>;
    fn rollback(&mut self) -> Result<()>;
    fn ping(&mut self) -> Result<()>;
}

pub struct Capabilities {
    pub supports_transaction: bool,          // 是否支持事务 API
    pub supports_transactional_ddl: bool,    // DDL 是否可回滚
}
```

**数据类型约定（已确认）**：

- `ExecResult`：`rows_affected: u64`。
- `Record`：列名 → `serde_json::Value`，直接可序列化为 JSON，不引入 `chrono` 等第三方类型依赖。
- 日期/时间：统一转为 **Unix 毫秒时间戳**（`i64`）。
- `DECIMAL` / `NUMERIC`：转**字符串**以保证精度，不转 JSON 数字。
- `BLOB` / `BYTEA`：待定（见下方主流方案对比）。
- `Error`：`Connection / Execute / Query / Transaction / Unsupported / Backend(Box<dyn Error + Send + Sync>)`，执行类错误附带 SQL 片段。

**BLOB 处理调研（主流 CSV 导出做法）**：CSV 是文本格式，无法无损承载原始二进制，主流方案有四类：

| 方案 | 代表工具 | 特点 |
| --- | --- | --- |
| **Base64 字符串** | DBeaver、DataGrip 导出选项、通用实践 | 文本安全、无损、CSV/JSON 均可直接写入，体积约 +33% |
| **Hex 字符串** | DBeaver、MySQL `HEX()`、PostgreSQL `bytea` 文本格式 `\x...` | 同样无损、可读性好于原始字节，体积约 +100% |
| **导出为独立文件，CSV 存文件名/路径** | DBeaver「导出到文件 / Binary files」、DataGrip「保存 LOB」 | 适合图片/文档等大对象，但导出器需管理文件系统 |
| **跳过或置空** | DBeaver「不导出该字段」 | 最简单，丢失数据 |

**建议**：`driver-api` 的 `query` 保持纯 JSON 兼容，BLOB 默认 **Base64 字符串**（与主流 CSV 导出一致，连接层不引入二进制编码分支）；将来若需要「导出为独立文件」，由上层功能模块另行处理，不污染薄连接层。

### 3.5.1 CSV 承载迁移数据的 Base64 约定（讨论中）

以 CSV 作为迁移数据载体时，需提前约定以下事项，避免往返丢数据：

**表头约定（已确认）**：CSV **不写表头**。源列名、列顺序与源列类型/可空性由 CSV 同级的 `source/<source_table>/meta.json` 的 `columns[]` 提供，CSV 第一行就是第一条数据。导出按 `source/<source_table>/meta.json.columns[].name` 的顺序写列；导入时按 `target/<target_table>/meta.json.columns[].source` / `name` 映射到目标列，并严格校验每行字段数；不得根据首行猜列名，也不提供自动识别表头选项。这样可避免表头与列映射不一致造成错列，并让 CSV 保持为纯数据文件。

1. **编码形式**：使用标准 Base64（RFC 4648，字符集 `A-Z a-z 0-9 + / =`，保留 padding），不用 MIME 折行版本（避免 CRLF 破坏 CSV 行结构），不用无 padding 变体。标准 Base64 **不含逗号、双引号、CR 或 LF**，因此不会与 CSV 的逗号分隔、引号转义或换行规则冲突；`+`、`/`、`=` 在 CSV 中都按普通字符处理。若另行使用 URL-safe Base64，则字符集变为 `-`、`_`，同样不含 CSV 特殊字符，但本项目仍固定使用标准 Base64。
   > **可读性替代方案（讨论中，尚未替换标准 Base64）**：若希望编码结果不含任何标点，可选标准 Base32（字符集 `A-Z`、`2-7`，可省略末尾 `=` padding），仅含字母和数字，CSV 完全无需转义，体积比 Base64 大约 20%。Hex 同样只有字母和数字且更直观，但体积约为原始数据的 2 倍。Base58 无标点但实现与校验规则不如 Base32 通用。理论上可使用 Base128，但其 128 个码字必然包含 ASCII 控制字符，不能安全作为单行 CSV 文本，因此不作为候选；若限定为可见 ASCII 字符，则最多只能构造 Base94 一类编码，Base85/Base91 虽更紧凑，但仍可能包含 CSV 引号、逗号等字符，或需要额外转义。若采用 Base32，需将 3.5.1 第 1 条及「Base64」相关命名统一替换，不能只改编码器而保留旧文件格式。

   > **普通文本的 CSV 转义**：Base64 字段本身不含逗号、双引号或换行，但普通文本字段可能包含这些字符，必须交给标准 CSV 库处理，不能手工拼接。字段包含逗号、双引号、CR 或 LF 时，用双引号包裹；字段内部的双引号写成两个双引号。例如文本 `他说:"你好,世界"` 导出为 `"他说:""你好,世界"""`，导入时由 CSV 解析器还原，不能先做全局字符串替换。编码仅针对 BLOB/二进制字段，不能把普通文本一律 Base64，否则需要额外类型清单。

2. **区分 NULL / 空字符串 / 空 BLOB**：三者在 CSV 中都可能表现为空字段，必须配套约定——SQL NULL 使用专门标记 `\\N`，空字符串和零字节 BLOB 均导出为空字段，由 schema 中的列类型区分。`\\N` 并非 CSV 标准，而是本项目约定的控制标记；它正好与 PostgreSQL COPY 文本格式、MySQL `LOAD DATA` 的常见空值标记一致，便于将来使用原生导入通道，但应用读取 CSV 时仍须自行实现，不能依赖通用 CSV 库。若普通文本保留原文，则字面量 `\\N` 必须额外转义；若采用文本统一 Base64，则 Base64 字符集不含反斜杠，天然不会与 NULL 标记冲突。

   **控制标记命名规则（建议）**：以反斜杠 `\\` 开头作为控制值命名空间，当前仅定义 `\\N` = SQL NULL。未来新增 `\\T`、`\\F` 等标记时须登记在格式规范中，不按列类型临时发明。控制标记必须独占整个 CSV 字段，不能与普通内容拼接。Base64 文本和 BLOB 不含反斜杠，数值、时间戳和精度字符串也不含反斜杠，因此正常数据不会进入该命名空间。导入器遇到未登记的 `\\X` 应报格式错误，不静默当成普通字符串；若未来允许不编码文本，则字面反斜杠必须先转义为 `\\\\`。`source/<source_table>/meta.json` 与 `target/<target_table>/meta.json` 中的列名、转换函数与文件路径等控制字段不参与此规则；CSV 没有表头，且文件路径应另行限制不能以 `\\` 开头。使用 PostgreSQL COPY / MySQL LOAD DATA 原生导入时，还需分别验证转义字符配置与转义规则，不能假设项目标记与数据库规则完全等价。
3. **类型元数据**：CSV 本身没有 schema，BLOB 与普通文本都可能是 Base64 风格字符串；源列类型在计划阶段从源库 catalog 探测并落到该表 `source/<source_table>/meta.json.columns[].type`（含 `nullable`，字段名为 `name`），导入时目标端列类型仍从目标库 catalog 实时读取，结合源 `meta.json.columns[]` 与目标 `target/<target_table>/meta.json.columns[]` 决定哪些列是 binary、哪些是 decimal、哪些是 timestamp，按类型解码与转换，并执行 `convert` 指定的值转换函数。
4. **大对象策略**：Base64 体积增加约 33%，图片/文档等大 BLOB 不宜内嵌 CSV；建议 CSV 存文件路径，二进制内容外置为文件。
5. **避免用电子表格手工编辑**：Excel 等工具有单元格长度限制且可能改写长文本，Base64 大字段可能被截断；CSV 应由程序生成和消费。
6. **导入方式**：不要手拼超长 INSERT，优先使用批量导入/LOAD DATA/COPY，避免撞数据库单包或 SQL 长度限制。
7. **完整性校验**：不单独记录 CSV 的字节数、行数或 SHA-256，需要时直接读文件；日志不打印 Base64 内容（既冗长又可能泄密）。
8. **往返测试**：覆盖随机字节、空 BLOB、含 `0x00`、非 UTF-8 字节、超长字段，确保 CSV 编解码往返一致。

**文本统一编码方案（讨论中）**：可以让所有数据库文本类型（`TEXT`、`CHAR`、`VARCHAR` 等）在 CSV 中统一使用标准 Base64，避免逗号、引号、换行和首尾空格带来的 CSV 转义问题。此时普通文本不再保留原文，必须由运行时探测的列类型标明哪些列按 Base64 编码，不能仅凭字段外观猜测类型。建议保持数值、毫秒时间戳、DECIMAL 精度字符串和列名为可读形式，仅对文本值编码；若未来要求所有值统一编码，则需另行定义每列类型与编码，不能混用猜测规则。代价是文本体积增加约 33%、可读性下降，且导出和导入两端必须严格对称。NULL 标记与文件路径等控制字段不参与文本编码；CSV 不包含表头，源列名只存在于 `source/<source_table>/meta.json.columns[].name`。

### 3.5.4 CSV 字段格式的来源（提案：不生成 manifest，源信息与目标映射分置两份 meta.json）

**问题**：CSV 本身只有文本，不携带类型、编码、NULL 标记或精度信息。工具不能可靠地从字段值反推格式——Base64 文本、DECIMAL 字符串和毫秒时间戳都只是普通字符串。因此字段格式必须来自**数据库 catalog 探测出的源字段信息与列映射**，而不是运行时猜测。

**不单独生成 manifest.json，也不记录 CSV 的字节数、行数与 SHA-256 校验码**：导出缓存就是 `source/<source_table>/[0-9]{9}.csv` 本身，需要行数、字节数或内容时直接读文件即可；源侧导出状态与 offset 记在同级 `source/<source_table>/status.json`，目标侧导入状态与 offset 记在 `target/<target_table>/status.json`。`work_dir` 内需要持久化的信息只有：

- `index.json`：源/目标端完整连接信息（`driver`、`host`、`port`、`database`、`username`、`password`、`max_connections`，其中 `password` 为工具内部加密后的密文）与 `task` 段的 yaml 任务配置快照（表清单、映射规则、并发数与任务开关）；不定义解析后的表结构；
- `source/<source_table>/meta.json`：源侧信息，含 `index_key`、`row_estimate`、`avg_row_bytes` 与 `columns[]`（每项含 `name`、`type`、`nullable`，数组顺序即 CSV 列序）；不记录表名与映射；
- `source/<source_table>/status.json`：源侧导出状态与 offset（`status`、`create_at`、`updated_at`、`last_csv_file`、`last_csv_line`、`last_key`、`last_error`），与 CSV 同级；
- `target/<target_table>/meta.json`：目标侧映射信息，含 `source`（源表名）与 `columns[]`（每项含 `name` 目标列名、`source` 源列名，按需含 `convert` 转换函数）；不记录类型与可空性；
- `target/<target_table>/status.json`：目标侧导入状态与 offset（字段布局同 `status.json`）；
- 固定 CSV 契约：UTF-8 无 BOM、LF 换行、无表头、逗号分隔、标准 CSV 引号转义、NULL 为 `\\N`。

源列类型与可空性在计划阶段从源库 catalog 探测后落到 `source/<source_table>/meta.json`（如 MySQL `information_schema`、PostgreSQL `information_schema` / `pg_catalog`）；目标端列类型、长度、字符集、主键与索引**不落盘**，在导入/建表阶段实时从目标库 catalog 读取，避免快照与 catalog 漂移。

**导入流程**：读取 `source/<source_table>/meta.json`、`target/<target_table>/meta.json` 与 `index.json` → 从目标库 catalog 读取列定义 → 校验目标表列的数量、映射与类型兼容性 → 按 `target/<target_table>/meta.json.columns[]` 的 `source`/`name` 对应关系逐列解码、执行 `convert` 转换函数并转换类型 → 从 CSV 第一行开始写入目标库。CSV 无表头，任何一行字段数与源 `meta.json.columns[]` 不一致均拒绝导入。目标库实际类型与源类型不同，由导入模块显式转换，不交给连接层猜测。目标库已有默认值、额外列、主键与约束也由导入模块处理。

**类型信息的获取**：`driver-api` 仍不承担通用 schema 反射。导出/导入模块通过数据库特定查询读取 catalog，不静默按 CSV 内容猜测。

**格式兼容策略**：不做格式版本与跨版本兼容层；字段缺失、类型不匹配时拒绝导入，不自动把无法识别的字符串当文本，也不自动截断超长值。

**明确不做（一期）**：SQL DSL / 查询构建器、参数绑定与占位符改写、Schema 元数据反射、嵌套事务与 savepoint、连接池参数抽象、语句自动拆分与方言改写、任何迁移语义（版本号/校验和/记录表）。

### 3.5.2 大字段写入与迁移边界（一期明确不支持）

**场景**：源数据库某列是 1 GB 的长文本，需要写入目标数据库。

**一期范围（已确认）**：暂不考虑 BLOB/大字段流式读写。`query() -> Vec<Record>` 只承诺处理有界大小的记录；连接层不提供流式读取、流式写入、自动分片、大对象暂存或原生批量加载能力。CSV/Base64 的约定仅适用于一期支持范围内的字段，不承诺可承载任意大小数据。

**原因与边界记录**：

- 1 GB 字段通过 `query()`、JSON/CSV 拷贝后拼接 SQL，可能产生数倍内存占用，并超过目标库单包、SQL 长度或客户端缓冲限制。
- 真正的流式搬运需要数据库特定的导出/加载或分块暂存实现，不能作为薄连接层的隐式行为。
- 当前设计不把「支持任意大小字段」作为兼容性承诺；上层发现超限数据时应明确报错，而不是静默截断或假装成功。
- 未来若新增该能力，应作为独立数据模块处理，并额外设计流式文件/管道、字符边界、资源限制、断点续传和完整性校验。

### 3.5.3 单条 SQL 大小限制的自动探测（讨论中）

**原则**：运行时从数据库读取实际限制，不要求用户手动填写数据库参数；仍保留显式覆盖项，用于适配代理、连接器或应用自身的保守策略。

- **MySQL / MariaDB**：驱动建立会话后读取 `@@SESSION.max_allowed_packet`（单位字节）。`SHOW VARIABLES LIKE 'max_allowed_packet'` 也可读取，但直接使用会话变量更适合已建立连接的限制。以字节而非字符数计算。
- **限制来源**：实际可用大小可能还受服务端全局配置、客户端/连接器缓冲、代理网关限制影响；会话值是程序默认依据，但不承诺覆盖所有中间设备。驱动连接失败时可能尚未取得限制，需在连接建立后再探测。
- **PostgreSQL**：不存在与 MySQL `max_allowed_packet` 完全对应的参数，不虚构同名能力；单条 SQL/结果大小主要受内存、协议消息长度、磁盘及运行环境影响。可声明「无固定应用层上限」，由上层另设保守的资源上限。
- **接口形态**：由 `driver-api` 的能力信息返回「已知硬限制 / 无已知固定限制 / 未知」，例如 `max_statement_bytes: Option<u64>`。连接层只负责获取并暴露事实，不自动截断 SQL、不自动拆分语句。
- **校验责任**：调用方在发送前按 UTF-8 字节数检查；超过已知限制时返回包含限制值和实际大小的错误。超限后的拆分属于上层策略，不放进薄连接层。
- **覆盖规则**：用户显式配置值优先于自动探测值，但只允许调小；调大需明确承担数据库或中间件拒绝执行的风险。
- **资源上限**：即使数据库没有固定限制，连接层和上层仍应有可配置的请求大小上限，避免无限内存占用。具体默认值待定。

**建议结论**：采用「数据库自动探测 + 上层资源兜底 + 可选显式调小」，而不是让用户手动查询并填写 `max_allowed_packet`。

### 3.6 事务兼容方案（讨论中）

事务 API 保持必需，但不同数据库的事务能力差异需要显式暴露，而不是靠静默降级掩盖：

| 数据库类型 | 事务 API | DDL 回滚 | 兼容策略 |
| --- | --- | --- | --- |
| PostgreSQL | 支持 | 支持 | 默认事务包裹整个迁移，失败可完整回滚 |
| MySQL / MariaDB | 支持 | 多数 DDL 隐式提交 | `supports_transaction = true`、`supports_transactional_ddl = false`；迁移模块需知道"单条语句原子、整次迁移不可回滚" |
| 不支持事务的数据库 | 不支持 | 不支持 | `supports_transaction = false`，`begin/commit/rollback` 返回 `Unsupported` 错误，不静默 no-op |

**已确认策略**：当 `supports_transaction = false` 或 `supports_transactional_ddl = false` 时：

- 默认**拒绝执行**，需显式开启非事务模式（安全优先，避免给出虚假的原子性承诺）；
- 显式开启后允许执行，但记录告警，并由迁移模块标记失败状态以便人工恢复；
- `supports_transactional_ddl` 的差异对 MySQL 是必修课，具体语义在 D4（事务与失败恢复策略）中定。

### 3.7 连接池策略（讨论中）

目标：**拿来即用，不增加 API 复杂度**。

- 连接池交由各 driver 内部管理，`DbDriver::connect(url)` 返回一个 `Box<dyn DbConnection>`，背后可以是池化会话；trait 签名不暴露 `Pool` 类型，也不引入 `r2d2`/`deadpool` 等池库到接口层。
- 提供开箱即用的默认参数（如最大连接数、超时），不要求调用方配置；需要调整时按 3.10 已确认的顶层 `max_connections` 字段传入，不改 trait。
- 会话从池中借用，离开作用域自动归还；上层按普通连接使用即可。

> 注：原「通过连接串参数调池」的待确认项已由 3.10 的顶层 `max_connections` 取代，不再讨论。

**trait 与连接复用方案（建议）**：`DbDriver` 是无状态的驱动工厂/能力提供者，`DbConnection` 是带池的会话门面，不等于一条裸数据库连接。一次 `connect(url)` 创建的会话门面内部持有共享连接池；`execute` / `query` 每次从池中借连接，执行完毕自动归还。这样上层重复调用同一个会话即可复用物理连接，不需要知道池的存在。连接池可以由 driver 实例持有并在多次 `connect` 间共享；若一期 CLI 每次命令只创建一个会话，则在该会话生命周期内复用即可。

**事务必须固定物理连接**：调用 `begin` 后，该会话从池中借出并持有一条连接，直到 `commit` / `rollback` 成功或失败后归还；事务期间的 `execute` / `query` 必须使用这条连接，不能重新从池中借，否则会跑到另一个连接上而看不到未提交数据。状态至少区分 `Idle` 与 `InTransaction`；事务未结束时不允许再次 `begin`，不允许同一会话并发执行命令。事务结束后清理事务状态并归还连接；归还前确认没有残留事务，异常路径也要 rollback 或丢弃该物理连接。

**复用不等于跨进程缓存**：连接池复用发生在同一进程、同一会话或共享池内。CLI 分多次启动时，上一次进程退出的连接不会留给下一次进程；服务器端断连由池的校验与重连机制处理。需要多个并行任务时，各任务持有自己的会话门面，共享同一个池；不要跨线程共享同一个 `&mut DbConnection`，也不要把事务连接交给并行任务。

### 3.8 数据库专属 SQL 与能力信息的组织（草案）

**迁移引擎与数据库无关（已确认）**：`modules/migration` 中的迁移发现、版本排序、校验和、状态机和执行流程不判断数据库种类，也不包含 MySQL/PostgreSQL 名称或专属 SQL，只依赖 `MigrationDialect` trait。方言契约可以定义在迁移模块中，但各数据库的方言实现与内置 SQL 常量移到独立的 `adapters/migration/` 目录，由 CLI/组装层同时注入 driver 与方言实现。这样迁移模块本身可在不引入任何具体数据库方言的情况下独立测试和复用。新增数据库时分别增加 driver 与迁移方言适配器，两者都不需要修改迁移引擎。

**接口组织结论（已确认）**：对外只建立统一的 trait 契约，不为每个数据库定义一套完全不同的上层 API；每个数据库必须提供自己的实现。即「一份 trait、多份实现」，而不是「每库一套 trait」。调用方面向 `MigrationDialect` / `SchemaInspector` 编程，组装层按数据库选择实现。若某能力不适用，返回结构化能力值或 `Unsupported`，不增加 `if mysql` / `if postgres` 分支，也不把 `Option<String>` 返回的原始 SQL 暴露给普通调用方。内置 SQL 直接作为各数据库 adapter 的 Rust 字符串常量，由对应方法返回 SQL 原文，不创建独立 `.sql` 资源文件，也不使用 `include_str!`。原因是 adapter 已经按数据库物理隔离，一期 SQL 数量有限，直接放在实现中最简单，避免额外的文件组织和资源打包约定。每个数据库一份实现，但共用同一份 trait。

```rust
// 仅示意，不包含具体实现
pub trait MigrationDialect: Send + Sync {
    fn create_history_table(&self) -> &str;
    fn load_applied_migrations(&self) -> &str;
    fn acquire_lock(&self, key: &str) -> Option<&str>;
    fn schema_inspector(&self) -> Option<&dyn SchemaInspector>;
}
```

上例中 `acquire_lock` 的参数当前约定为调用方提供的受控锁标识；若需要数据库返回结构化能力或结果，应以结构化方法表达，而不是让调用方解析原始查询输出。Unsupported 能力通过错误或能力声明处理。

**原则**：SQL 原文直通不等于所有 SQL 都散落在业务代码或交给用户配置。需要按职责分三类：

1. **连接级能力探测**：由 driver 内部完成，对上层暴露结构化结果。例如 MySQL 读取 `@@SESSION.max_allowed_packet`，上层得到 `max_statement_bytes`；事务能力、数据库版本等也由 driver 查询或直接提供。用户无需编写这些 SQL，driver 不暴露原始查询过程。
2. **数据格式/结构信息**：通过独立、可选的通用 catalog 探测接口提供，例如 `SchemaInspector` 返回表、列、类型、可空性、主键与估算信息等。它不包含迁移语义，供导出/导入模块实时读取结构并生成每表的 `meta.json`。该接口是否进入一期、是否先由用户提供 schema，单独确认；不能让 `driver-api` 承诺尚未实现的通用元数据能力。
3. **迁移专属 SQL**：记录表 DDL、加锁、状态读写等属于迁移方言适配层，不能塞进通用 driver-api，也不能混入数据库无关的迁移引擎。`modules/migration` 定义 `MigrationDialect` 契约与核心流程，`adapters/migration/` 为 PostgreSQL/MySQL 各提供一份实现，SQL 作为常量按数据库集中放在各自实现中、随版本测试：

```text
modules/migration/
└── src/
    └── dialect.rs          # MigrationDialect 契约；不含具体数据库判断

adapters/migration/
├── postgres/
│   └── src/lib.rs          # PostgreSQL 实现 + 内置 SQL 常量
└── mysql/
    └── src/lib.rs          # MySQL 实现 + 内置 SQL 常量
```

`MigrationDialect` 只描述迁移行为并生成对应 SQL；拿到 `DbConnection` 后执行，具体驱动仍只负责执行原文 SQL。CLI/组装层根据所选数据库同时选择 driver 与 migration dialect，核心迁移流程只依赖 trait，不出现 `if backend == "mysql"`。

**组合关系**：

- 加数据库：在 `drivers/` 增加连接实现，并在 `adapters/migration/` 增加对应迁移方言；
- 加迁移方言：在 `adapters/migration/` 增加实现和 SQL，不改迁移引擎；
- 加数据结构导出能力：实现 `SchemaInspector` 或由数据模块使用数据库特定查询；
- 三层可以独立演进，不把迁移 SQL 塞进通用连接层。

**SQL 版本策略**：迁移专属 SQL 作为格式/代码版本管理，不放在用户迁移目录中，也不允许用户随意覆盖核心记录表语句。数据库大版本差异通过方言内部判断或能力信息处理，上层不感知具体语法。

**已确认**：采用「driver 内探测能力 + 可选 SchemaInspector + 迁移模块独立 dialect adapter」的三类组织方式；统一 trait、每库一份实现，迁移专属 SQL 直接写在各 adapter 的 Rust 字符串常量中，不使用独立 `.sql` 文件或 `include_str!`。这些 SQL 属于工具内置实现，不放在用户迁移目录，也不允许用户覆盖；含受控参数的语句必须使用明确且经过校验的构造规则，不允许直接拼接不可信输入。

### 3.9 驱动选择与运行时装配（已确认）

**运行时可以根据配置自动选择驱动，但只能从编译进二进制的驱动中选择。** Rust 的 rlib 不能在运行时像安装 JDBC 驱动那样自动发现并加载；feature 控制编译进哪些驱动，配置和连接串决定本次使用哪个已编译驱动。

**配置示例**：

```toml
[database]
url = "mysql://user:password@localhost:3306/app"
```

也支持显式指定：

```toml
[database]
driver = "mysql"
url = "mysql://..."
```

默认根据 URL scheme 匹配；显式 `driver` 存在时校验其与 scheme 是否一致，防止连错数据库。

**选择机制**：CLI 在启动时建立注册表，注册本次构建包含的驱动：

```rust
// 仅示意
let mut drivers: HashMap<&str, Arc<dyn DbDriver>> = HashMap::new();
drivers.insert("postgres", Arc::new(PostgresDriver::new()));
drivers.insert("mysql", Arc::new(MySqlDriver::new()));

let driver = drivers.get(scheme).ok_or(UnsupportedDriver)?;
```

迁移方言适配器使用同样的注册方式，按同一 backend 标识选择，再与 driver 一起注入迁移引擎。注册表是启动时的一次性装配，不在每次执行迁移时写一长串 `if/else`。编译期 feature 决定注册哪些驱动，运行时配置决定选用哪个注册项。

**未编译驱动**：如果配置选择 MySQL，但构建只启用了 PostgreSQL，则启动时明确报「未启用/未编译 MySQL 驱动」，并提示可用驱动列表；不能回退到其他数据库，也不能假装连接成功。

**默认加载方式（已确认）**：采用编译期 feature + 启动注册表，不做 C ABI 动态库或独立进程插件。一期 MySQL 与 PostgreSQL 的驱动 crate 本身体积很小；编译后的二进制增量主要取决于驱动依赖、TLS、连接池和异步运行时。使用纯 Rust MySQL 驱动（如 SQLx MySQL）无需随包分发大型原生驱动库；若选用依赖系统客户端库的实现，则需另行评估原生依赖与跨平台分发。是否启用 TLS、默认构建包含哪些驱动及最终二进制大小，在实现选型后通过 release 构建实测，不在需求阶段承诺具体数值。

**边界**：当前方案支持「配置自动选择已编译驱动」，不支持「不重新编译即可添加全新数据库」。Rust **支持动态链接**，`cdylib` 可生成供 C 风格 ABI 调用的动态库，也可通过 `libloading` 在运行时加载；但 Rust 默认的 trait 对象、泛型和 `rlib` 元数据没有跨编译器版本稳定的 Rust ABI，不能把任意 Rust driver rlib 当作稳定插件直接加载。若未来确需不重新编译主程序，需专门设计 C ABI 插件协议、版本协商、错误传递和内存所有权规则，或采用独立进程插件。当前一期不采用。

**动态加载复杂度评估（讨论记录）**：C ABI 插件的基本原型复杂度中等，但生产可用复杂度高。主要工作不只是加载 `.so`，还包括 trait 对象的 C 兼容封装、字符串/记录/字节缓冲的所有权与释放、panic 跨 FFI 边界拦截、错误码传递、异步运行时与线程安全、插件 API 版本协商、连接池和事务资源生命周期，以及不同 rustc/目标平台构建的兼容测试。独立进程插件可隔离崩溃并简化内存所有权，但需要定义 IPC 协议、传输大数据、处理子进程退出与断线重连；对迁移工具而言通常更重。结论：若只是配置切换已编译数据库，注册表方案足够；只有“第三方无需重编译主程序即可加数据库”成为硬需求时，才建议做独立进程插件，C ABI 动态库作为后续选项，而非一期默认方案。

### 3.9.1 C ABI 驱动插件的具体难点（讨论记录）

C ABI 的难点不是动态库加载，而是把 Rust 的安全对象模型转换成手工管理的跨语言协议。以 `execute` 为例，实际插件边界不会是 `fn execute(&mut self, sql: &str) -> Result<ExecResult>`，而必须类似：

```c
int32_t db_execute(
    DbConnectionHandle *conn,
    const char *sql,
    size_t sql_len,
    ExecResultC *out_result
);
```

Rust 主程序与插件内部仍可以使用 trait，但边界上必须完成以下工作：

1. **Rust 对象改成不透明句柄**：插件内部保存 `Box<MySqlConnection>`，对外只返回整数或指针句柄。主程序不能访问其内部布局；关闭连接、查询结束、插件卸载时都必须准确释放，重复释放或释放后使用会导致未定义行为。
2. **字符串与字节缓冲区显式管理**：C ABI 不拥有 Rust `String`/`Vec` 的自动生命周期。SQL 用「指针 + 长度」传递，避免依赖 NUL 结尾；结果数据需要约定由谁分配、如何查询长度、如何复制、由哪个 `free_*` 函数释放。主程序与插件甚至不能假设使用同一内存分配器。
3. **查询结果不能直接传 `Vec<Record>`**：记录、JSON 值、列名、二进制字段都需要逐层转换。可以设计回调函数、共享缓冲区或分块读取协议，但每种方案都要处理部分失败、缓冲增长和取消。
4. **错误不能直接传 Rust `Error`**：必须定义数字错误码和可诊断消息；原始驱动错误、SQL 上下文、错误链需要序列化或转换成稳定的错误结构。
5. **panic 必须拦截在边界内**：Rust 插件 panic 不能跨越 `extern "C"` 边界。每个导出函数都要 `catch_unwind` 并转换为错误，同时确认构建配置不会让 panic 直接 abort 整个进程。
6. **事务与连接生命周期更复杂**：连接借用、事务状态、连接池归还都不能只靠 Rust 作用域自动处理，必须明确句柄有效期、并发调用约束和关闭顺序。异步驱动还要保证 future 在正确运行时和线程上执行。
7. **ABI 只保证 C 层兼容**：结构体布局、枚举表示、布尔值、默认对齐、平台指针宽度都要固定。`#[repr(C)]` 只解决单个结构体的布局，不自动解决整条调用协议和内存所有权。
8. **版本与卸载规则必须设计**：主程序需协商插件 API 版本；不同版本结构体不能混用。动态库一旦加载，其中的 Rust 运行时、线程和静态资源必须等所有句柄销毁后才能安全卸载，通常最简单的是进程退出时再卸载。
9. **安全与故障隔离较弱**：插件中的内存错误、死锁或 abort 仍可能拖垮主进程；动态库也不会自动提供进程隔离。

**重要区别**：如果插件只暴露「连接、单条 SQL 执行、简单查询」几个函数，工作量是可控的，并非不可实现。真正推高成本的是把现有的 `Box<dyn DbConnection>`、连接池、异步事务、复杂记录和错误类型原样搬过边界。结论仍然是：一期没有必要；未来若做，先限定最小 C ABI，不要试图镜像整个 Rust trait。

### 3.10 数据库连接配置（已确认格式草案）

项目配置统一使用 **YAML**，不混用 TOML/JSON 作为用户配置入口。配置文件统一命名为 `<名称>.<类型>.yaml`：类型表示配置用途，如 `conn`、`logging`、`migration`。数据库连接使用 `xxx.conn.yaml`，例如 `app.conn.yaml`、`order.conn.yaml`；仓库示例为根目录的 `example.conn.yaml`。后续日志配置使用 `xxx.logging.yaml`，迁移配置使用 `xxx.migration.yaml`，以此类推。`xxx` 是项目、服务或部署单元名称，不使用 `config.yaml`、`connect.yaml` 或 `config.dev.yaml` 等缺少名称/类型的命名方式。不同环境通过部署时提供不同的文件名称或路径区分，文件内部没有环境字段。

**顶层结构**：

```yaml
driver: mysql
host: 127.0.0.1
database: app
username: app_user
password: "change-me"
```

- 配置字段直接放在顶层，不设置 `database` 包装层，也不设置 `version` 字段；
- 当前文件只描述一个主数据库连接。多数据库/读写分离不在本期范围内；
- **不区分环境**：开发、测试、生产均使用 `xxx.conn.yaml` 形式的实际文件，由部署流程将其放在不同路径并传给 `--config`；工具不根据环境变量自动挑选或回退到其他文件。

**连接字段**：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `driver` | 是 | `mysql` 或 `postgres`，用于选择已编译驱动及方言；当前不做 URL scheme 推断 |
| `host` | 是 | 数据库主机 |
| `port` | 否 | MySQL 默认 `3306`，PostgreSQL 默认 `5432` |
| `database` | 是 | 数据库名 |
| `username` | 是 | 用户名 |
| `password` | 是 | 数据库密码，直接以 YAML 字符串保存；当前不支持环境变量占位符 |
| `max_connections` | 否 | 连接池最大连接数，省略时使用默认值 |

**连接池简化**：一期只暴露顶层 `max_connections`，不设置 `pool` 包装层。最小空闲连接、获取连接超时、空闲超时、最大生命周期均由 driver 使用内部默认值，不开放用户配置。

**资源限制内建**：用户配置不提供 `limits`。SQL 大小优先采用数据库自动探测到的限制，数据库没有已知固定限制时使用应用层内部兜底；单条查询记录同样使用内部保守上限。超过限制返回明确错误，不截断，也不要求用户配置。

**集群与多节点边界**：一期 `host` / `port` 只描述单个连接端点，工具不实现集群发现、读写分离、故障转移或多地址负载均衡。即使后端是集群，也连接其统一代理/负载均衡入口，由数据库中间件负责节点选择。MySQL/PostgreSQL 的多主机连接串能力不同，若未来直接支持多节点，再单独设计端点列表与故障策略，不在一期伪装成通用集群支持。

**选择与校验规则**：

- CLI 使用 `--config <path>` 指定配置文件；不提供 `--environment`，也不读取默认环境；
- 配置文件不存在、缺少必填连接字段、重复 YAML 键、未知字段、错误类型、非法端口、空密码均明确报错；未知顶层字段同样拒绝，不使用通用版本号字段；
- 密码直接读取 `password` 字段，一期不做 `${ENV_NAME}` 等占位符展开；禁止把密码写入日志、错误或调试输出；落盘到 `work_dir/index.json` 时须内部加密为密文（`enc:AES-GCM:<base64>`），密钥由工具内部管理、不写入 `work_dir`，连接时自动解密；
- 生产与开发通过部署流程提供不同路径下的 `xxx.conn.yaml`，不允许工具自动回退或切换配置文件；
- 包含真实密码的配置文件不得提交到 Git，应通过部署密钥、受限文件权限或秘密管理系统保护；示例文件只保留占位密码；
- **TLS 始终开启并验证服务器证书**，不提供 `tls` 配置段、关闭开关或跳过证书验证选项；数据库未启用 TLS 时连接失败；
- 当前配置只描述连接、密码和最大连接数，不混入迁移目录、版本号等迁移模块配置；后续功能配置使用同一 YAML 文件的独立字段。

### 3.11 数据迁移任务配置（字段草案，待逐项调整）

迁移配置与连接配置分开，实际文件命名为 `xxx.migration.yaml`，仓库示例为 `example.migration.yaml`。用户明确要求按 **`source` / `target` / `mapping`** 三个 scope 组织，任务参数直接平铺在顶层、不单独设 `task` scope；本节描述的是**数据迁移任务**，不是 Schema DDL 版本迁移。原草案中的 `migrations_dir`、`history_table`、`lock_timeout_seconds`、`statement_timeout_seconds`、`allow_non_transactional` 暂时撤回，Schema 迁移配置待 D2～D4 确定后再另行定义。

**三个 scope + 顶层任务字段**：

| 位置 | 字段 | 说明 |
| --- | --- | --- |
| `source` | `connect` | 源端 `xxx.conn.yaml` 路径；相对路径以本配置文件所在目录为基准 |
| `source` | `database` | 源数据库名；覆盖 `connect` 文件中的 `database` |
| `source` | `tables` | 要迁移的源表列表 |
| `target` | `connect` | 目标端 `xxx.conn.yaml` 路径 |
| `target` | `database` | 目标数据库名；覆盖 `connect` 文件中的 `database` |
| `mapping` | `table` | 表名映射规则列表，每项形如 `源表模式 -> 目标表名或函数` |
| `mapping` | `column` | 列名映射规则列表，每项形如 `源表.源列 -> 目标列名或函数` |
| `mapping` | `value` | 值转换规则列表，每项形如 `源表.源列.源类型 -> @函数名(入参)` |
| 顶层 | `worker_count` | 唯一并发数，取代原 `max_concurrent_tables` 与 `max_concurrent_batches` |
| 顶层 | `work_dir` | 可选，迁移工作目录，存放 `index.json`、CSV 导出缓存、进度与统计信息等；相对路径以本配置文件所在目录为基准，省略时默认与执行的配置文件同级 |
| 顶层 | `auto_delete_cache` | 可选，导入成功后是否自动删除导出缓存（仅 CSV）；默认 `false`（保留）；源 `meta.json` / `status.json`、`target/*/meta.json`、`target/*/status.json`、`result/` 与 `log/` 始终保留 |
| 顶层 | `create_table` | 可选，目标表不存在时是否自动创建（含索引）；默认 `true`；目标表已存在则报错 |
| 顶层 | `truncate_table` | 可选，导入前是否先 `TRUNCATE` 目标表；默认 `false`（不清空）；开启后目标表原有数据会被清空且不可回滚 |

**默认执行语义（已确认，不暴露为配置项）**：

- **批量大小自动决定**：`batch_size` 不写入配置，由表元信息（如行数、列宽/平均行大小、目标库包大小限制等）自动计算并在运行时调整；具体计算策略属于数据迁移模块内部实现，不进入 `driver-api`。
- **失败即停**：不提供 `on_failure` 开关，失败时默认立即停止，不预设 `skip` / `continue` 等模式。
- **记住当前进度**：失败停止后记录已完成的表与批次进度，再次运行时从断点继续，避免重复迁移已完成数据；进度记录的存储位置、粒度和续跑校验规则待后续单独定义；
- **工作目录**：迁移过程生成的内容（`index.json`、CSV 缓存、进度、统计结果与 worker 日志等）统一写入 `work_dir`，省略时默认与执行的迁移配置文件同级；目录不存在时自动创建，具体目录结构见 3.12.1。`index.json` 落盘完整连接信息（密码内部加密）、上述任务配置字段的 `task` 快照与 `dirs` 目录命名映射（名字 → 固定功能目录路径，不枚举表子目录、不含具体文件），续跑时自包含、不依赖原 yaml 文件。

**规则 DSL（来自用户提供的配置示意）**：

```yaml
mapping:
  table:
    - "table1 -> t_table1"
    - "* -> @prefix(t_)"
  column:
    - "table1.name -> p_name"
    - "*.* -> @prefix(t_)"
  value:
    - "table1.name -> @trim()"
    - "table1.*.bpchar -> @trim()"
    - "*.*.bpchar -> @trim()"
```

- 规则按 **table → column → value** 三层依次应用：`table` 决定目标表名，`column` 决定目标列名，`value` 决定写入前的值转换；
- `*` 为单层通配符；`source.tables` 中 `"*"` 表示匹配全部表；
- `->` 左侧为匹配模式，右侧为固定目标名称或 `@函数名(入参)` 运算符；括号内的入参为字符串，由具体函数解释；
- **演示语法说明**：`@prefix(t_)` 中 `t_` 是传给 `@prefix` 的字符串入参（即前缀字符串），并非固定写死的前缀值；`@trim()` 为无参函数示例。这里的 `@prefix`、`@trim` **仅用于演示 DSL 写法，不代表一期支持的函数清单**，具体支持哪些函数、参数格式与语义后续单独定义；
- `value` 规则支持按源列类型匹配，例如 `table1.*.bpchar` 表示 `table1` 中类型为 `bpchar` 的所有列；
- **优先级（草案）**：精确规则优先于含通配符的规则；相同匹配精度时，后写规则覆盖先写规则。因此示例中的 `table1 -> t_table1` 优先于 `* -> @prefix(t_)`；若同时写 `table1 -> @prefix(t_)` 与 `table1 -> t_table1`，后者覆盖前者；
- 没有命中任何规则时，默认表名、列名原样保留，值不做转换；
- 所有 `@函数` 必须白名单登记，未定义函数、非法模式、多条同优先级冲突规则应在启动配置校验阶段报错或明确按“后写覆盖”处理，不能静默忽略。函数白名单待后续定义。

**默认与校验规则（草案）**：

- `source.tables` 是本次迁移的表白名单；`"*"` 表示全部表，具体表名可与其并存；
- 目标表、目标列和值转换仅由 `mapping` 决定；不再使用上一版结构化的 `mapping.tables[].columns`；
- 源/目标连接配置可以指向不同数据库类型；字段映射与值转换遵循 `target/<target_table>/meta.json`，源列类型与可空性遵循 `source/<source_table>/meta.json`，目标端列类型从 catalog 实时读取；
- `worker_count` 是全局唯一的并发参数，不区分表级并发与批次并发；其调度粒度与事务语义待后续单独讨论；
- 批量大小、失败即停与进度记忆采用上述默认语义，不通过配置文件调节。

**暂不加入的字段**：环境选择、版本号、校验算法、自动建表、行过滤条件、增量同步位点、集群节点、Schema DDL 配置。

**待确认**：规则优先级采用“精确优先 + 后写覆盖”还是纯粹“后写覆盖”；支持的函数白名单、入参格式与语义（后续单独定义，当前示例仅演示 `@函数名(入参)` 语法）；`table1.*.bpchar` 的类型名称是否统一使用源数据库原始类型；`worker_count` 的调度语义；进度记录的存储位置、粒度与续跑校验规则。

### 3.12 数据迁移任务执行流程（草案，待逐项确认）

**启动入口**：命令行接受一个 `xxx.migration.yaml` 配置文件路径，据此建立一次迁移任务。

| 阶段 | 动作 | 失败处理 |
| --- | --- | --- |
| 1. 配置加载与校验 | 读取迁移配置、解析 `mapping` 规则与 `work_dir`；校验字段、路径、未知字段、非法模式与未定义函数 | 校验不通过直接退出，不建立数据库连接 |
| 2. 连接检查 | 按 `source.connect`、`target.connect` 建立并校验两端连接（含 TLS 与能力探测） | 任意一端失败立即报错退出 |
| 3. catalog 读取与初始化 | 使用预置 adapter 读取源/目标 catalog（列定义、主键、行数估算、平均行宽），在工作目录创建 `index.json`（两端完整连接信息，密码内部加密、yaml 任务配置快照与 `dirs` 目录命名映射）与每表 `source/<source_table>/meta.json`（具体目录结构见 3.12.1） | 读取失败报错退出 |
| 4. 任务初始化 | 结合迁移配置与 catalog 信息生成最终任务计划（表清单、表/列映射、值转换规则、目标表结构校验），落盘 `source/<source_table>/status.json`、`target/<target_table>/meta.json`、初始 `target/<target_table>/status.json`、`result/tables.json` 与 `log/` 目录 | 计划非法报错退出 |
| 5. 并发执行 | 按 `worker_count` 异步创建队列，每个 worker 独占处理一张表；单表内按源 `meta.json` 的 `avg_row_bytes` 与 SQL packet 限制计算合理 `batch_size`，逐批迁移 | 默认立即停止；记录已完成进度 |
| 6. 进度与重试 | 迁移过程中记录任务进度 / offset；按数据库行顺序顺序操作；失败后可重试并从断点继续 | 进度需与已提交数据保持一致 |

**待确认问题（本轮提出）**：

1. **顺序读取的索引键与一致性（v0.48 已定稿，见 3.12.1）**：
   - **索引键来源**：阶段 3 直接从源库 catalog 探测主键，写入该表 `source/<source_table>/meta.json` 的 `index_key`，不提供按表显式指定；无主键的表在初始化校验阶段直接报错退出，要求人工补建主键。
   - **键类型**：支持单列与多字段联合主键；多字段按字典序元组比较，SQL 展开为 `(c1 > ?) OR (c1 = ? AND c2 > ?) ...` 以命中同序复合索引；不要求单调性（UUID 等键在全表只读同步下同样可用）。
   - **分页方式**：游标分页（keyset，`WHERE key > last_key ORDER BY key LIMIT batch_size`）替代 `OFFSET`，进度锚点记录最后一条索引键值（统一为字符串数组，单列即单元素数组）而非数值 offset。
   - **迁移期间源端写入（已确认）**：不做增量同步 / CDC，也不处理迁移期间的源端增量变更。单次迁移按**源表在迁移期间只读/停写**约定执行，由调用方在维护窗口或保证无写入的前提下运行；工具在启动阶段给出该前提提示，不承诺并发写入下的数据一致性。持续追增量属于后续独立能力。
2. **`batch_size` 计算依据**：若按列定义的最大长度（如 `TEXT`、`VARCHAR(65535)`）估算，单表可能算出极小的批次甚至 1 行/批。是否改为「实际行宽采样 + 目标库 packet 限制 + 语句开销余量」综合计算？MySQL 的 packet 限制自动探测，PostgreSQL 无对应固定参数时使用内部兜底值。
3. **并发下的失败即停**：多个 worker 并行处理不同表时，某张表失败，其他在途 worker 是立即取消还是等待当前批次结束？已提交批次不回滚，未完成表的状态如何标记？
4. **进度与重试一致性（v0.63 调整，见 3.12.1）**：源侧导出状态与 offset 放在与 CSV 同级的 `source/<source_table>/status.json`，目标侧导入状态与 offset 按表放在 `target/<target_table>/status.json`，均仅记录已完成片段；导入直接 INSERT、不做 UPSERT；续跑首个片段在同事务内按本批唯一键 DELETE 后 INSERT 完成对齐，后续直接 INSERT。
5. **“index 配置信息”的含义（v0.64 调整）**：根目录 `index.json` 保存源/目标端完整连接信息（密码内部加密）与 yaml 任务配置快照（`task` 段），不定义解析后的表结构；源侧字段/类型/可空/索引键落到 `source/<source_table>/meta.json`，目标侧表/列映射与值转换函数落到 `target/<target_table>/meta.json`。
6. **catalog 探测的归属与内容**：阶段 3 的“预置 adapter”是否对应此前约定的 `SchemaInspector`（由 driver 实现，还是独立的 catalog adapter）？需要探测哪些信息才能支撑 batch 计算与字段映射校验（行数估算、平均行宽、列类型/长度/可空性、字符集、主键）；是否由同一 adapter 承担？

**数据流向（已确认）**：采用**两阶段落盘**，不考虑直连流式写入。导出阶段按批读源库并写入 `work_dir/source/<source_table>/000000001.csv` 等 CSV 文件（不生成 manifest），导出完成后自动触发导入阶段，按 CSV 行序与 `target/<target_table>/meta.json` 的映射/转换写入目标库；用户感知上仍是一条命令。

- **导出缓存清理策略**：由 `auto_delete_cache` 控制，默认 `false`，即导入成功后**保留**导出的 CSV 缓存；设为 `true` 时在导入成功后仅删除该表 `[0-9]{9}.csv` 与 `.tmp`，**保留 `source/<source_table>/meta.json`、`source/<source_table>/status.json` 与 `target/<target_table>/meta.json`**。
- **迁移统计信息始终保留**：无论导出缓存是否删除，都保留 `result/` 下的 `result/tables.json`（全部待迁移表名）与按表拆分的 `result/<source_table>.json`，每表仅统计条数、完成时间、总数据量、耗时与状态；具体格式见 3.12.1。
- 阶段 5 对应拆成 **5a 导出**（按 worker 独占表，按游标分页顺序分批写 CSV，每写完一个文件后记录导出 offset）与 **5b 导入**（按 CSV 行序顺序批量写目标库，每批提交后记录导入行号进度），失败重试按所处阶段分别处理；导入成功并清理导出缓存后，统计信息仍可查。
- **目标表创建**：由 `create_table` 控制，默认 `true`。导入前若目标表不存在，则依据源表结构创建目标表并**连同索引一起创建**；若目标表已存在则报错退出。设为 `false` 时要求目标表已存在。
- **导入前清空目标表**：由 `truncate_table` 控制，默认 `false`。开启时，仅在**全新导入**（非续跑）开始时对目标表执行一次 `TRUNCATE TABLE`，随后按 CSV 行序写入；**续跑时不再 TRUNCATE**。不清空时直接追加写入，若目标表已有同主键数据会失败。外键约束由使用方自行解决，工具不做级联；默认 `false` 即为保护，不额外做二次确认。

**建表与清空的组合语义（待确认）**：

1. `create_table: true` 且目标表已存在 → 报错。若要向已有表导入并先清空，需显式设 `create_table: false` + `truncate_table: true`。是否接受这一组合规则？
2. **不采用「自动删除表再重建」（DROP + CREATE）**：DDL 隐式提交、不可回滚，且会破坏外键引用、权限、序列/自增等附属对象，风险与实现成本都高于当前方案；`create_table` 按「不存在则创建（含索引）、存在则报错」实现更安全。
3. **跨库建表与索引转换**：MySQL → PostgreSQL 时，表结构与索引 DDL 不能原样复制，需做源表 DDL 到目标方言的转换（类型映射、自增/序列、索引语法、字符集等）。目前从源库 catalog 探测主键并落到 `source/<source_table>/meta.json` 的 `index_key`，源列类型/可空性也落在该文件，目标表/列映射与值转换函数落到 `target/<target_table>/meta.json`，目标端其余列定义与索引不落盘；是否复制唯一索引/普通索引（外键不做）待单独确认，扩展时只需补探测与 DDL 生成逻辑，不改 `work_dir` 格式。

### 3.12.1 工作目录结构、进度与统计（v0.43 提案，v0.69 通用模板草案）

工作目录结构、命名、文件职责、续跑校验、索引键自动捕捉、导入与强制关闭恢复、统计信息格式已收敛为通用模板草案；「并发失败即停」执行语义仍按 v0.43 提案待确认，未涉及的问题（batch_size、catalog 探测归属、跨库 DDL 转换）仍按原待确认项保留。

#### 目录结构（v0.69 草案：无哈希/指纹/版本号，字段信息不冗余）

`work_dir` 直接对应**一次迁移任务**，其下不再建任务/migration 子目录；不同任务使用各自的 `work_dir`（省略配置时默认与执行的配置文件同级）。续跑由 `index.json`、各表 `source/<source_table>/meta.json`、`source/<source_table>/status.json`、`target/<target_table>/meta.json` 与 `target/<target_table>/status.json` 直接判断，不使用配置哈希、连接指纹或任务 ID 哈希。

**模板原则**：固定格式一次定死，不含 `format_version` / `tool_version` 等版本号，不提供跨版本兼容层；所有时间字段统一 `YYYY-MM-dd HH:mm:ss`；表与字段信息全局不冗余，每个事实只有一个权威落点；后续格式变更直接改模板。

```text
work_dir/
├── index.json                    # 完整连接信息（密码加密）+ yaml 任务配置快照 + dirs 目录命名映射
├── source/
│   └── <source_table>/           # 目录名 = 安全转义后的源表名
│       ├── meta.json             # 源字段/类型/可空、index_key、估算信息
│       ├── status.json           # 源侧导出状态与 offset（与 CSV 同级）
│       └── 000000001.csv         # 9 位数字递增、顺序分批导出的数据文件，无表头
├── target/
│   └── <target_table>/               # 目录名 = 安全转义后的目标表名
│       ├── meta.json                 # 映射信息：source（源表名）、目标列 columns[] 与 convert
│       └── status.json               # 目标侧导入状态与 offset（worker 独占写，无全局锁）
├── result/
│   ├── tables.json                   # 全部需要迁移的源表名列表
│   └── <source_table>.json           # 每表一份统计 JSON（始终保留）
└── log/
    ├── worker0.log                   # worker 0 独占日志，超过 10 MiB 滚动到 worker0.1.log 等
    └── worker1.log                   # worker 1 独占日志
```

- `<source_table>` / `<target_table>` 分别为源表名、目标表名直接作 `source/` 与 `target/` 的子目录名，仅对非 `[A-Za-z0-9_-]` 字符做 `_XX` 字节转义；转义后若重名则报错处理，不加哈希后缀。两侧目录内文件名统一为 `meta.json` 与 `status.json`（源侧另有 `[0-9]{9}.csv`）。
- **唯一权威落点**：
  - `index.json` 在连接检查阶段一次写入、后续只读，包含 `source` / `target` 两端完整连接信息（`driver`、`host`、`port`、`database`、`username`、`password`、`max_connections`；`database` 为迁移配置覆盖后的实际值，`password` 存工具内部加密后的密文 `enc:AES-GCM:<base64>`、密钥由工具内部管理且不写入 `work_dir`，连接时自动解密，日志与错误不输出明文）、`task` 段的 yaml 任务配置快照（`tables`、`mapping.table` / `mapping.column` / `mapping.value`、`worker_count`、`auto_delete_cache`、`create_table`、`truncate_table`；`work_dir` 由 `index.json` 所在目录推导，不重复落盘），以及 `dirs`（按用途命名的目录映射，键为固定功能目录名 `source` / `target` / `result` / `log`，值为相对 `work_dir` 的目录路径，调用方通过 `index.json.dirs.<名字>` 访问；不枚举 `table1` 等按表生成的子目录、不记录任何具体文件）；不定义解析后的表结构，续跑自包含、不再依赖原 yaml 文件；
  - `source/<source_table>/meta.json` 在任务计划阶段一次写入、后续只读，保存自动捕捉的 `index_key`、`row_estimate`、`avg_row_bytes` 与 `columns[]`（每项含 `name`、`type`、`nullable`，数组顺序即 CSV 列序）；不记录表名与映射；
  - `source/<source_table>/status.json` 在计划阶段创建（初始 `pending`），按批原子更新，保存源侧导出状态与 offset（`status`、`create_at`、`updated_at`、`last_csv_file`、`last_csv_line`、`last_key`、`last_error`），与 CSV 同级；
  - `target/<target_table>/meta.json` 在任务计划阶段一次写入、后续只读，保存 `source`（源表名，指向 `source/<source_table>/`）与 `columns[]`（每项含 `name` 目标列名、`source` 源列名，按需含 `convert` 值转换函数，如 `@trim()`）；不记录类型与可空性；
  - `source/<source_table>/[0-9]{9}.csv` 是导出缓存的全部内容，不单独记录字节数、行数或 SHA-256；
  - 目标端列定义、主键与索引不落盘，在导入/建表时实时从目标库 catalog 读取；
  - 目标侧导入状态按表写在 `target/<target_table>/status.json`（字段布局同 `status.json`），任务级状态由各表两份状态推导，不单独落盘；
  - `result/tables.json` 在计划阶段建立，仅记录全部需要迁移的源表名数组，不记录统计数值、路径或映射；
  - `result/<source_table>.json` 在计划阶段建立初始 `pending`，按表记录 `rows`、`finished_at`、`total_bytes`、`duration_seconds`、`status` 五项统计，由该表 worker 独占写，任务级总统计由各表文件推导、不单独落盘；
  - `log/worker<N>[.<seq>].log` 由每个 worker 独占追加写（`N` 从 0 起，对应 `worker_count` 个 worker），`worker0` 开头，单文件达到 10 MiB（10 × 1024 × 1024 字节）后滚动到 `worker<N>.1.log`、`worker<N>.2.log` …，续跑时从最大序号文件继续追加、不覆盖历史日志；日志不输出明文密码，不受 `auto_delete_cache` 影响。
- **表清单来源**：全新任务由 `source.tables` 结合 `mapping` 规则与 catalog 解析，落盘 `result/tables.json`（全部需要迁移的源表名）、源 `meta.json` 与 `target/<target_table>/meta.json`；续跑时以 `source/*/meta.json` 枚举本任务已接管的全部表，以 `target/*/meta.json` 的 `source` 字段核对表映射，不依赖 `index.json.task.tables`（配置白名单）。
- 写入中的临时文件统一带 `.tmp` 后缀，续跑启动时清理；所有索引键锚点统一为字符串数组（单列即单元素数组）。
- CSV 固定契约：UTF-8 无 BOM、LF 换行、无表头、逗号分隔、标准 CSV 引号转义、SQL NULL 为 `\N`；列顺序由同级源 `meta.json.columns[].name` 决定，解码方式结合源列类型与目标库 catalog 的列类型处理，值转换由目标 `meta.json.columns[].convert` 指定。
- **「index 配置信息」的含义（回应待确认 5）**：明确为根目录的 `index.json`，负责两端完整连接信息（密码加密落盘）、yaml 任务配置快照与 `dirs` 目录命名映射（名字 → 固定功能目录路径，不枚举表子目录、不含具体文件）；源字段/类型/可空/索引键归 `source/<table>/meta.json`，目标表/列映射与值转换函数归 `target/<target_table>/meta.json`，解析后的实际表清单由 `source/*/meta.json` 枚举，全部待迁移表名另记于 `result/tables.json`。
- catalog 探测接口归属仍见待确认 6；此处只约定 `work_dir` 的落盘内容。
- 完整文件模板与实例见 [`examples/workdir-sample/`](../examples/workdir-sample/README.md)。

#### 索引键自动捕捉与无主键处理（v0.48 提案）

- **自动捕捉**：阶段 3 直接从源库 catalog 探测每张表的主键，选中后以字段名数组写入该表 `source/<source_table>/meta.json` 的 `index_key`；不提供按表显式指定。
- **自动适配 offset 规则**：单列用 `WHERE key > last_key ORDER BY key LIMIT batch_size`；**支持多字段联合主键**，按字典序元组比较并展开为 `(c1 > ?) OR (c1 = ? AND c2 > ?) ...`，以命中同序复合索引，避开 MySQL / PostgreSQL 行构造器语法与优化器差异；不要求键单调（UUID 等键在全表只读同步下同样可用）。
- **锚点统一为字符串数组**：`source/<source_table>/status.json` 与 `target/<target_table>/status.json` 的 `last_key` 均为数组，单列即单元素数组，避免大整数精度丢失与单/复合两套格式。
- **无主键则校验退出**：若某源表无主键，该表在任务初始化校验阶段直接报错退出（不生成其导出计划），要求人工在源表补建主键后重试；不做无主键降级路径。

#### 进度粒度、顺序执行与强制关闭恢复（回应待确认 4，v0.49 草案）

采用「**按顺序执行、先写文件/提交数据、后原子落盘进度**」+「**续跑首个片段对齐**」的组合，覆盖两者之间的崩溃窗口：

1. **顺序执行与写入顺序**：单表内导出按 `000000001.csv`、`000000002.csv` … 顺序进行；每写完一个 CSV 文件（`tmp → fsync → rename` 成功）才原子更新同级的 `source/<source_table>/status.json`。导入同样按文件编号顺序进行：单批在目标端以单条事务提交 → 提交成功后立即原子更新 `target/<target_table>/status.json`。**CSV 写入失败则不更新状态**（下次从该 offset 重导该文件）；不写共享状态文件、不追加全局事件日志。
2. **直接 INSERT，不做 UPSERT**：目标表已有同主键数据时报错，保持 3.12 已确认的「不清空时已有同主键数据会失败」保护语义；不做 UPSERT 静默覆盖。
3. **续跑首个片段对齐**：两份状态文件只记录已完成的片段，续跑必然从下一个片段开始；该片段在目标端可能已提交但进度未落盘（此窗口最多影响一个批次）。仅续跑模式下对该片段做一次「同事务内按本批唯一键 DELETE → INSERT」（或先试 INSERT、冲突则同事务删后插）；一旦成功即表示进度与数据对齐，后续片段全部直接 INSERT。全新导入仍直接 INSERT，冲突报错。
4. **状态结构与错误点**：`source/<source_table>/status.json` 与 `target/<target_table>/status.json` 采用相同结构，记录 `status`、`create_at`（状态文件创建时间，计划阶段建立初始 `pending` 时写入、后续原子更新不再改动）、`updated_at`（最近一次状态更新时间）、`last_csv_file`（最后一个已完成 CSV 的文件）、`last_csv_line`（累计行数/offset）、`last_key`（最后一条索引键值数组）；不再记录 `committed_batches` 等可由 `last_csv_file` 推导的冗余字段。`last_csv_file` 的基准按所处目录区分：源侧 `source/<source_table>/status.json` 与 CSV 同级，记相对本表目录的文件名（如 `000000001.csv`）；目标侧 `target/<target_table>/status.json` 记相对 `work_dir` 的路径（如 `source/table1/000000001.csv`）。失败时由所属阶段的文件在 `last_error` 记录 `part`、`csv_line`、`message`、`at`（时间统一 `YYYY-MM-dd HH:mm:ss`），配合对应 offset 即可定位断在哪个阶段（导出看 `status.json`，导入看 `target/<target_table>/status.json`）、哪一批、CSV 第几行与哪个索引键之后；成功时 `last_error` 置为 `null`。
5. **状态层级**：任务级 `Running / Exporting / Importing / Completed / Failed` 由各表状态推导（全部 `Completed` → `Completed`，任一 `Failed` → `Failed`，否则运行中），不单独落盘；源侧 `status` 取 `pending / exporting / exported / failed`，目标侧 `status` 取 `pending / importing / completed / failed`，表级 `Pending / Exporting / Exported / Importing / Completed / Failed` 由这两份 `status` 推导，不单独落盘顶层状态。
6. **续跑校验**（不满足则拒绝续跑并明确报错；不做配置哈希、连接指纹或索引级哈希比对）：
   - `index.json` 的 `source` / `target` 完整连接信息（密码解密后）与 `task` 配置与当前配置解析结果一致；
   - 当前配置解析出的源表清单与 `source/*/meta.json` 一致，目标表/列映射与值转换函数与 `target/*/meta.json` 一致；
   - 不校验 CSV 的字节数或 SHA-256，复用导出缓存时按 `source/<source_table>/status.json` 的 `last_csv_file`（相对本表目录的文件名）与 `last_csv_line` 对齐磁盘上该文件的存在性与累计行数；
   - 各表 `source/<source_table>/status.json` 与 `target/<target_table>/status.json` 的锚点有效（如导入 `last_csv_line` 不超过已完成批次的累计行数）。
7. **强制关闭（kill -9 / 断电）恢复**：导出阶段以 `source/<table>/status.json` 的 offset 为准——启动时清理 `.tmp` 临时文件，若存在「CSV 已 rename 但状态未更新」的最后一个文件，直接按 `status.json` 的 `last_key` 覆盖重导该文件，无需核对校验和；导入阶段以 `target/<target_table>/status.json` 为准，未落盘状态的已提交批次最多一个，由第 3 条「首个片段对齐」覆盖；`result/<source_table>.json` 若停在半路或已完成但统计未落盘，按两份 `status.json` 与 CSV 重新汇总覆盖；`result/tables.json`（表名列表）与 `index.json.dirs`（目录命名映射）同步校正。因此中途强制关闭后重复执行同一命令即可继续。
8. **续跑与建表/清空规则的衔接（重要修正）**：3.12 已确认 `create_table: true` 时目标表已存在则报错、续跑不重复 TRUNCATE。计划阶段即为每张表创建 `source/<source_table>/meta.json`、`source/<source_table>/status.json`（初始 `status = pending`，写入 `create_at`）、`target/<target_table>/meta.json` 与 `target/<target_table>/status.json`（初始 `status = pending`，写入 `create_at`）、`result/<source_table>.json`（初始 `status = pending`）与 `result/tables.json`，以**源表目录与目标 meta 是否存在**判断本任务是否已接管该表：续跑时已有这两者的表跳过目标表存在性校验，尚未开始的表仍按原规则报错；`truncate_table` 仅在全新导入（任务首次进入导入阶段）执行一次。不再单列 `created_tables` 清单。
9. **并发失败即停（回应待确认 3）**：`worker_count` 个 worker 独占不同表，`source/<source_table>/`、`target/<target_table>/`、`result/<source_table>.json` 与 `log/worker<N>[.<seq>].log` 均按表/按 worker 隔离、各自写自己的文件，无共享状态文件与全局锁；某表失败时立即停止派发新表，其余在途 worker 在**当前批次结束**后停止并把结果与错误点写入各自文件（不中断半个批次，避免 CSV 半行或悬挂事务）。已提交批次保留进度，未完成表保持 `Pending` / `Failed`，下次运行从断点续跑。
10. **续跑入口**：不新增 CLI 参数；重复执行同一迁移命令即自动检测 `work_dir/index.json`、`source/*/meta.json`、`source/*/status.json`、`target/*/meta.json`、`target/*/status.json` 与 `result/tables.json` 并续跑，启动时打印任务状态、已完成表数与断点信息。

#### 统计信息格式（始终保留，不受 `auto_delete_cache` 影响）

统计目录为 `result/`，包含 `result/tables.json`（仅记录全部需要迁移的源表名）与按源表拆分的 `result/<source_table>.json`（文件名即源表标识，内部不重复记录表名）：

```json
["table1", "table2", "orders"]
```

每表统计文件仅含五项：条数、完成时间、总数据量、耗时、状态：

```json
{
  "rows": 5,
  "finished_at": "2026-12-29 21:00:12",
  "total_bytes": 129,
  "duration_seconds": 12,
  "status": "completed"
}
```

- `rows`：该表迁移条数；
- `finished_at`：完成时间（`YYYY-MM-dd HH:mm:ss`，未完成为 `null`）；
- `total_bytes`：总数据量，取该表 CSV 字节数之和；`auto_delete_cache: true` 删除 CSV 前落盘，删缓存后统计仍完整；
- `duration_seconds`：耗时（秒，从任务开始到该表完成，未完成为 `null`）；
- `status`：`pending`（待处理）/ `running`（处理中）/ `completed`（已完成）/ `failed`（处理失败）。
- 计划阶段写入 `result/tables.json`（全部待迁移表名）并为每张表建立初始 `pending` 的 `result/<source_table>.json`；开始处理改 `running`，结束后定稿；由该表 worker 独占原子写入（`tmp → fsync → rename`），任务级总统计由各表文件推导、不单独落盘，也不重复记录连接信息或键值锚点。
- `log/` 下每个 worker 单独一份日志文件，文件名以 `worker0` 开头（如 `worker0.log`、`worker1.log`），单文件达到 10 MiB 后滚动到 `worker<N>.1.log`、`worker<N>.2.log` …；续跑从最大序号文件继续追加，不覆盖历史日志。
- 所有时间字段统一 `YYYY-MM-dd HH:mm:ss`；所有 JSON 状态文件采用「临时文件 + fsync + rename」原子写入，避免崩溃留下半截文件。

**待确认**：自动建表索引范围与 `create_table` 默认值、并发在途 worker 的停止时机、`batch_size` 计算依据、catalog 探测归属与跨库 DDL 转换范围、`last_error.part` 是否改名为 `csv_file`。（工作目录结构、命名、文件职责、索引键自动捕捉、导入与恢复、续跑校验与统计 JSON 字段布局已收敛为 v0.69 通用模板草案，尚未整体定稿；不生成 manifest、不做 CSV 校验码、不做 UPSERT，无主键表校验退出。）

## 4. D1 — 一期支持哪些数据库 + 驱动实现取舍

Rust 没有类似 JDBC 的官方统一驱动标准。现成可复用的是 SQLx 的 `AnyConnectionBackend`（运行时多态，可通过 `install_drivers` 注册第三方驱动，如 `sqlx-odbc`）；但通用数据库能力契约需按本项目在 `driver-api` 中自定义，迁移语义则属于 `modules/migration`。

在已确认的 workspace 结构下，适配层有两种实现方式：

| 方式 | 说明 | 取舍 |
| --- | --- | --- |
| 各 driver crate 直接用具体连接池（如 `PgPool` / `MySqlPool`）实现 trait | 隔离最彻底，无 `AnyValueKind` 类型限制 | 连接/事务样板代码各写一遍 |
| `sqlx::Any` 统一连接层 + 自定义薄 `Dialect` trait | 复用连接/事务/执行，代码量小 | 连接层共享一个 crate，受类型交集限制 |

**已确认**：一期同时支持 **MySQL 与 PostgreSQL**，均采用编译期 feature 内嵌、运行时注册表选择的方式，不做动态插件。各数据库的驱动 crate 与迁移方言适配器分开：`driver-api` 只是契约，真正访问数据库的是 `drivers/mysql`、`drivers/pg`；`adapters/migration/*` 只提供迁移模块所需的数据库专属 SQL 与行为，不负责建立连接或执行通用查询。

### D1 已确认：各 driver 使用具体连接池分别实现（v0.42 建议，v0.43 确认）

**采用「`drivers/mysql` 用 `MySqlPool`、`drivers/pg` 用 `PgPool` 分别实现 trait」**，不引入 `sqlx::Any` 共享连接层。

| 判断依据 | 说明 |
| --- | --- |
| 与既有分层一致 | 3.1～3.3 已确认 `driver-api` 只放契约、`drivers/*` 各持自己的连接池；共享连接层会多出一层跨库抽象，与「一份 trait、多份实现」的边界不对齐 |
| 类型保真 | 3.5 已确认 `DECIMAL` 转字符串保精度、日期时间转 Unix 毫秒、BLOB 按约定编码。`sqlx::Any` 的值类型收敛到 `AnyValueKind` 公共交集，MySQL `DECIMAL` 与 PG `NUMERIC` 的表示差异、时间戳精度与二进制类型的处理容易失真或需要二次解析 |
| 能力探测 | 3.5.3 依赖具体会话读取 MySQL `@@SESSION.max_allowed_packet`，PG 侧需读取版本等能力信息；具体连接池可直接执行对应探测，无需经 `Any` 间接层 |
| TLS 与事务控制 | 3.10 要求 TLS 强制开启并验证证书，3.7 要求事务期间固定物理连接、`Idle/InTransaction` 状态机与异常归还；具体池可直接在池配置与连接借用上落实 |
| 后续扩展空间 | 数据迁移阶段可能需要数据库原生批量通道（如 PostgreSQL `COPY`、MySQL `LOAD DATA`）与更细的会话参数，`Any` 抽象会限制这些能力 |

**样板代码收敛方式**（不新增共享连接层）：

- `driver-api` 仅持有共享类型与接口契约：`Record`、`ExecResult`、`Capabilities`、`Error`;
- `core` 提供与具体池无关的会话门面辅助：事务状态机、重复 `begin` 校验、错误包装与 SQL 片段附带、大小限制校验入口；
- `drivers/mysql`、`drivers/pg` 各自只实现「建池与 TLS 配置 → 借还连接 → 单条 SQL 执行与类型转换 → 能力探测」，重复代码限制在可复用辅助之外的最小范围。

**代价**：两个 driver 各写一份连接/事务样板，但由 `core` 通用辅助收敛；一期只有两个数据库，该代价小于 `Any` 带来的类型与能力损失。

**状态**：已确认（v0.43）。D1 关闭，下一议题转入 3.12 节待确认项，优先定「工作目录结构 + 进度/续跑一致性 + 统计信息格式」。

## 5. 后续议题（尚未展开）

- D2 迁移文件组织方式（单文件分隔符 / up+down 双文件 / Rust 迁移）
- D3 版本号格式（时间戳 / 递增序号）
- D4 事务与失败恢复策略
- D5 一期命令集范围
- D6 配置格式与多环境管理
- D7 同步 vs 异步
- D8 交付形态（仅 CLI / CLI + Rust crate）
- D9 附属能力（dry-run、JSON 输出、seed 等）

## 6. 变更记录

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| v0.1 | 2026-12-29 | 初稿（一次性铺开全部需求，已废弃） |
| v0.2 | 2026-12-29 | 收敛为逐项讨论记录，当前仅展开 D1 |
| v0.3 | 2026-12-29 | 固化 workspace 架构与模块边界（第 3 节），更新 D1 驱动实现取舍 |
| v0.4 | 2026-12-29 | 驱动相关 crate 统一归入独立的 `drivers/` 目录 |
| v0.5 | 2026-12-29 | `driver-api/` 调整为与 `drivers/` 同级，`drivers/` 仅放具体数据库实现 |
| v0.6 | 2026-12-29 | 明确分层复用：通用 `core` 与 `driver-api` 不含迁移概念，迁移归入 `modules/migration`；不做 DBeaver 类功能 |
| v0.7 | 2026-12-29 | 新增 `driver-api` 最小接口草案（3.5 节）：SQL 原文直通、只取能力交集 |
| v0.8 | 2026-12-29 | 确认单条 SQL、JSON 兼容 record 输出与日期时间戳、必需事务；新增事务兼容方案（3.6）与连接池策略（3.7） |
| v0.9 | 2026-12-29 | 确认毫秒时间戳、DECIMAL 保精度字符串、事务能力不足默认拒绝；补充 BLOB 主流 CSV 导出调研与建议 |
| v0.10 | 2026-12-29 | 新增 CSV 承载迁移数据的 Base64 约定与注意事项（3.5.1 节） |
| v0.11 | 2026-12-29 | 记录大字段问题；按一期范围明确不支持 BLOB/大字段流式读写（3.5.2 节） |
| v0.12 | 2026-12-29 | 新增 SQL 大小限制自动探测方案：读取 MySQL 会话参数、PostgreSQL 能力差异与上层资源兜底（3.5.3 节） |
| v0.13 | 2026-12-29 | 新增 CSV 结构清单方案：类型、编码、NULL 规则与校验信息随数据独立保存（3.5.4 节） |
| v0.14 | 2026-12-29 | 新增数据库专属 SQL 与能力信息的三类组织方式：driver 能力探测、结构接口、迁移方言（3.8 节） |
| v0.15 | 2026-12-29 | 项目整体更名为 `database_tool`，目录、文档标题与内部 crate 前缀统一调整 |
| v0.16 | 2026-12-29 | 确认一期同时内嵌 MySQL/PostgreSQL 驱动；区分 driver-api 契约、driver 访问与 migration adapter 方言职责 |
| v0.17 | 2026-12-29 | 补充 trait 下的池化会话、物理连接复用与事务固定连接方案（3.7 节） |
| v0.18 | 2026-12-29 | 迁移方言 SQL 改为直接写在 adapter Rust 常量中，不创建独立 SQL 资源文件 |
| v0.19 | 2026-12-29 | 新增统一 YAML 数据库连接配置规范（3.10 节）与 `config.example.yaml` |
| v0.20 | 2026-12-29 | 配置改为单数据库结构，取消环境字段，开发/测试/生产通过不同 YAML 文件区分 |
| v0.21 | 2026-12-29 | 配置字段改为顶层结构，移除 `database` 包装层与 `version` 字段 |
| v0.22 | 2026-12-29 | TLS 改为强制开启且验证证书；密码直接写入 `password` 字段，暂不支持环境变量占位符 |
| v0.23 | 2026-12-29 | 连接池仅保留顶层 `max_connections`，资源限制改为内部默认；一期仅支持单连接端点，不实现集群语义 |
| v0.24 | 2026-12-29 | 统一配置命名规范：实际文件为 `<名称>.<类型>.yaml`，连接配置使用 `xxx.conn.yaml`，示例为 `example.conn.yaml` |
| v0.25 | 2026-12-29 | CSV 确定不写表头，列名、顺序与类型完全由 manifest 提供 |
| v0.26 | 2026-12-29 | 新增迁移 YAML 配置字段草案（3.11 节）与 `example.migration.yaml` |
| v0.27 | 2026-12-29 | 重做 3.11 数据迁移任务配置：source/target/mapping/task 四 scope，撤回原 Schema 配置草案 |
| v0.28 | 2026-12-29 | 按用户规则示意调整 mapping 为 table/column/value 三层通配规则 DSL，并补充优先级与函数白名单草案 |
| v0.29 | 2026-12-29 | 明确 `@函数名(入参)` 中入参为字符串，示例 `@prefix(t_)` 的 `t_` 是函数入参；函数清单仅为演示，具体支持范围后续再定 |
| v0.30 | 2026-12-29 | 新增 `examples/` 完整 demo；移除 `task` scope，任务参数平铺顶层，并发合并为唯一 `worker_count` |
| v0.31 | 2026-12-29 | 移除 `batch_size` 与 `on_failure` 配置；批量按表元信息自动决定，失败默认停止并记住当前进度 |
| v0.32 | 2026-12-29 | 清理示例配置中的截图业务名，统一改用中性名称 `source_db` / `target_db` |
| v0.33 | 2026-12-29 | 新增顶层可选 `output_dir`，默认与执行的配置文件同级，用于存放迁移输出内容 |
| v0.34 | 2026-12-29 | 新增 3.12 节数据迁移任务执行流程草案，并提出顺序分页、batch 计算、失败即停、进度一致性等 7 项待确认问题 |
| v0.35 | 2026-12-29 | 3.12 节补充数据流向建议：一期推荐「导出 CSV+manifest → 自动导入」两阶段落盘，直连流式留作后续可选 |
| v0.36 | 2026-12-29 | 确认两阶段落盘、不做直连流式；新增 `keep_export_files`（默认导入成功后删除）；统计信息始终保留（统计表、数据范围、总条数） |
| v0.37 | 2026-12-29 | `output_dir` 更名为 `work_dir` 并统一工作目录语义；`keep_export_files` 更名为 `auto_delete_cache`，默认 `false`（保留缓存） |
| v0.38 | 2026-12-29 | 细化 3.12 节顺序读取争议：排序键来源、键类型限制、游标分页与迁移期间源端写入一致性 |
| v0.39 | 2026-12-29 | 确认一期不做增量同步 / CDC，单次迁移按源表只读/停写约定执行 |
| v0.40 | 2026-12-29 | 新增顶层可选 `truncate_before_import`（默认 `false`），导入前按表清空目标表；列出不可回滚、外键与重试语义待确认项 |
| v0.41 | 2026-12-29 | `truncate_before_import` 更名为 `truncate_table`；确认续跑不重复 TRUNCATE、外键自行解决、不做二次确认；新增 `create_table`（默认 `true`，含索引，表已存在则报错） |
| v0.42 | 2026-12-29 | D1 给出建议结论：MySQL/PostgreSQL 各用具体连接池分别实现，不引入 `sqlx::Any` 共享连接层；样板代码由 `core` 通用辅助收敛；清理 3.7 中已被 `max_connections` 取代的旧待确认项 |
| v0.43 | 2026-12-29 | 确认 D1；新增 3.12.1 节建议草案：任务隔离目录结构、index 配置信息含义、进度锚点与 UPSERT 幂等续跑、续跑校验、并发失败即停、统计信息 JSON 格式 |
| v0.44 | 2026-12-29 | 项目整体更名为 `dbtool`：项目目录、文档标题、配置示例注释与内部 crate 前缀统一为 `dbtool` / `dbtool-*` |
| v0.45 | 2026-12-29 | 定稿 3.12.1 `work_dir` 通用模板并新增 `examples/workdir-sample/`：表目录取转义后源表名，移除所有配置/连接/任务/索引级哈希与指纹、移除版本号与跨版本兼容层，续跑校验改为直接比对可读内容，`auto_delete_cache` 按表清理 |
| v0.46 | 2026-12-29 | `work_dir` 下不再建任务子目录，`task.json` 与 `index/tables.json` 合并为根目录 `index.json`，取消 `index/` 目录 |
| v0.47 | 2026-12-29 | 进度按表拆为 `progress/<source_table>.json`，取消全局 `state.json` 与 `journal.ndjson`，消除并发落盘锁与写放大；错误点记入各表 `last_error`，任务级状态由各表状态推导 |
| v0.48 | 2026-12-29 | 定稿排序键自动捕捉与 offset 适配（支持多字段联合主键与多个唯一非空索引择一、无主键表校验退出、锚点统一为字符串数组）；取消 UPSERT 改为直接 INSERT + 续跑首个片段同事务 DELETE 后 INSERT 对齐；补充强制关闭恢复规则；样例锚点同步为数组 |
| v0.49 | 2026-12-29 | 撤回「已定稿」状态改为草案；所有时间统一 `YYYY-MM-dd HH:mm:ss`；取消 `manifest.json` 与 CSV 字节数/行数/SHA-256 校验码，字段信息以 `index.json` + `meta/*.schema.json` 为唯一来源、全局不冗余；`progress/<table>.json` 改为 `export`/`import` 两段状态与 offset（顺序执行、先写文件后写进度、写文件失败则不写进度） |
| v0.50 | 2026-12-29 | 精简 `meta/*.schema.json`：`captured_at` 改 `create_time`，去掉 `side` / `version` / `unique_indexes` / `indexes`，`source_type` / `target_type` 统一为 `type`；排序键只认 `primary_key`、无主键直接校验退出 |
| v0.51 | 2026-12-29 | 去掉 `index.json.created_tables`；续跑建表放行改由 `progress/<source_table>.json` 是否存在推导（计划阶段即建初始 `pending` 进度文件），`index.json` 一次写入后只读 |
| v0.52 | 2026-12-29 | `index.json` 的 `order_by` 更名为 `index_key`；`meta/*.schema.json` 去掉 `primary_key`，主键仅由系统探测并落到 `index_key`，不在 `work_dir` 冗余记录 |
| v0.53 | 2026-12-29 | 取消 `meta/` 目录与两份 `schema.json`；`row_estimate`、`avg_row_bytes` 并入 `index.json.tables[]`，列类型/长度/可空/字符集/主键/索引全部改为从两端数据库 catalog 实时探测、不落盘；`work_dir` 收敛为 `index.json` + `data/` + `progress/` + `stats/`（本版初稿将 `data/` 写作 `export/`） |
| v0.54 | 2026-12-30 | 导出缓存目录由 `export/` 更名为 `data/`，CSV 文件名去掉 `part-` 前缀并改为 9 位数字递增（`000000001.csv` 起） |
| v0.55 | 2026-12-30 | 恢复源字段元信息本地落盘：在 CSV 同级建 `data/<source_table>/meta.json`（源列名/类型/可空、目标表与列映射、`index_key`、`row_estimate`/`avg_row_bytes`，顺序即 CSV 列序，不建 `meta/` 目录）；`index.json` 不再定义表，只保存源/目标端连接信息（`driver`/`host`/`port`/`database`，不含账号密码）；`auto_delete_cache` 仅删 CSV、保留 `meta.json` |
| v0.56 | 2026-12-30 | 导出缓存目录由 `data/` 更名为 `source/`；`meta.json` 去掉 `source_table` / `target_table`（目录名即源表标识，目标表名由 `mapping.table` 规则解析，不重复落盘） |
| v0.57 | 2026-12-30 | `source/<table>/meta.json` 的 `columns[]` 中 `source` 改名为 `name`、去掉 `target`，仅保留 `name`/`type`/`nullable`；新增 `target/<target_table>.meta.json`（`source` 源表名 + `columns[]` 的 `name`/`source` 映射与可选 `convert` 值转换函数），不记录类型与可空性 |
| v0.58 | 2026-12-30 | 源侧导出状态与 offset 从 `progress/<source_table>.json` 拆出，改为与 CSV 同级的 `source/<source_table>/status.json`；`progress/<source_table>.json` 只保留目标侧导入状态与 offset，两份状态采用相同扁平结构（含各自 `last_error`）；`auto_delete_cache` 保留 `status.json` |
| v0.59 | 2026-12-30 | `progress/` 改名为 `status/` 并移入 `target/status/<source_table>.json`；`target/<target_table>.meta.json` 移入 `target/meta/`，目标侧产物统一收敛到 `target/` 下 |
| v0.60 | 2026-12-30 | 两份状态文件中的 `last_part` 改名为 `last_csv_file` |
| v0.61 | 2026-12-30 | `last_csv_file` 的值由 CSV 编号改为具体文件路径 |
| v0.62 | 2026-12-30 | `last_csv_file` 按所处目录区分基准：源侧与 CSV 同级，记相对本表目录的文件名（如 `000000001.csv`）；目标侧记相对 `work_dir` 的路径（如 `source/table1/000000001.csv`） |
| v0.63 | 2026-12-30 | `target/` 改为与 `source/` 相同的按表目录结构与文件命名：`target/<target_table>/meta.json` 与 `target/<target_table>/status.json`（取消 `target/meta/`、`target/status/` 及 `<target_table>.meta.json` 后缀） |
| v0.64 | 2026-12-30 | `index.json` 由「脱敏连接信息」扩展为「完整连接信息（含 `username`、`password`、`max_connections`，密码内部加密为 `enc:AES-GCM:<base64>`）+ `task` 段 yaml 任务配置快照（`tables`、`mapping`、`worker_count`、`auto_delete_cache`、`create_table`、`truncate_table`）」，续跑自包含、不再依赖原 yaml 文件 |
| v0.65 | 2026-12-30 | 两份 `status.json` 新增 `create_at`（状态文件创建时间，计划阶段建立初始 `pending` 时写入、后续更新不再改动），与 `updated_at` 统一 `YYYY-MM-dd HH:mm:ss` 格式 |
| v0.66 | 2026-12-30 | `stats/summary.json` 改为 `summary/<source_table>.json` 每表一份，仅含 `rows`（条数）、`finished_at`（完成时间）、`total_bytes`（总数据量，CSV 字节数）、`duration_seconds`（耗时，秒）、`status`（`pending` / `running` / `completed` / `failed`）；任务级总统计由各表文件推导、不单独落盘 |
| v0.67 | 2026-12-30 | 统计目录 `summary/` 改名为 `result/` 并新增 `result/tables.json`（源表名 → 对应统计文件路径的结果索引）；`index.json` 新增 `dirs` 数组索引各子文件夹（`source`、`target`、`result`、`log`）；新增 `log/` 目录，每个 worker 独占一份 `worker<N>` 开头的日志文件，单文件超过 10 MiB 滚动到下一个序号文件 |
| v0.68 | 2026-12-30 | 明确 `index.json.dirs` 只索引 `work_dir` 下**全部文件夹**（含各表子目录的相对路径），不记录任何具体文件；`result/tables.json` 改为只记录全部需要迁移的源表名（数组），不记录统计路径或映射 |
| v0.69 | 2026-12-30 | `index.json.dirs` 由枚举全部文件夹改为**目录命名映射**（`source` / `target` / `result` / `log` 名字 → 相对 `work_dir` 的目录路径），供调用方通过 `index.json.dirs.<名字>` 访问；不枚举 `table1` 等按表生成的子目录、不含具体文件 |
