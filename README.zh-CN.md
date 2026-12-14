# bp4spark

Best practices for Spark.（Spark 最佳实践）

[English](README.md) | **中文**

面向 `@Spark` 工作流的可复用 Agent Skills 仓库。

## 已有技能

| 技能名称 | 简介 | 文件 |
| --- | --- | --- |
| `spark-diverge-decompose-converge` | 在同一个 Spark 画布中分步完成「发散 → 分解 → 收敛」三阶段产品与功能规划，沉淀可直接落地的 V1 MVP 方案。 | [`SKILL.md`](skills/spark-diverge-decompose-converge/SKILL.md) |
| `spark-research-briefing` | 研究科技/AI 新闻、模型发布、财报或跑分截图，在 Spark 中生成 1440px 出版级六段式可视化研报，支持长图导出与 Twitter 四图切分。 | [`SKILL.md`](skills/spark-research-briefing/SKILL.md) · [使用说明](skills/spark-research-briefing/README.zh-CN.md) |

## 安装方式

使用 Agent Skills CLI 一键安装：

```bash
npx skills add Tiee7/bp4spark --skill spark-diverge-decompose-converge
npx skills add Tiee7/bp4spark --skill spark-research-briefing
```

也可以将任意 `skills/<skill-name>/SKILL.md` 直接导入到你所用客户端的技能管理（Skills Manager）中。

## 仓库结构

```text
bp4spark/
├── README.md
├── README.zh-CN.md
├── LICENSE
└── skills/
    └── <skill-name>/
        ├── SKILL.md
        ├── README.md         # 可选：英文使用说明
        └── README.zh-CN.md   # 可选：中文使用说明
```

## 许可证

详见 [LICENSE](LICENSE)。
