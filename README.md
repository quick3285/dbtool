# dbtool

一个用 Rust 实现的模块化数据库工具。首个功能模块是数据库迁移，用于管理数据库 Schema 的版本演进；通用核心与数据库驱动层为后续功能保留复用能力。

## 项目状态

**当前阶段：需求定义与讨论（v0.44）** —— 尚未编写任何代码。快速上下文请先读 [docs/INDEX.md](docs/INDEX.md)。

| 阶段 | 内容 | 状态 |
| --- | --- | --- |
| 1 | 需求文档、关键设计决策确认 | 进行中 |
| 2 | 项目初始化与架构设计 | 未开始 |
| 3 | 核心功能实现 | 未开始 |
| 4 | 测试、文档与发布 | 未开始 |

## 目录结构

```
dbtool/
├── README.md                    # 项目入口与阶段说明
├── example.conn.yaml            # 数据库连接配置示例（实际文件为 xxx.conn.yaml）
├── example.migration.yaml       # 迁移配置字段草案（实际文件为 xxx.migration.yaml）
├── examples/                    # 完整场景 demo（MySQL → PostgreSQL）
│   ├── demo.source.conn.yaml
│   ├── demo.target.conn.yaml
│   └── demo.migration.yaml
└── docs/
    ├── INDEX.md                 # 文档索引、已确认决策与待办
    └── requirements.md          # 完整需求文档与变更记录
```

## 讨论方式

需求文档按议题逐项增补，未讨论的内容不预先展开。已确认的 workspace 架构见 `docs/requirements.md` 第 3 节，D1 驱动实现已确认（第 4 节）；当前讨论项：**3.12.1 工作目录结构、进度与续跑一致性、统计信息格式（建议草案待确认）**。
