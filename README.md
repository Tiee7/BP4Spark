# bp4spark

Best-practice Agent Skills for Spark (`@Spark`) workflows.

## Available Skills

| Skill | Description | Path |
| --- | --- | --- |
| `spark-diverge-decompose-converge` | 在同一个 Spark 画布中分步完成「发散 → 分解 → 收敛」三阶段产品/功能规划，并输出可直接落地的 V1 MVP 方案。 | [`skills/spark-diverge-decompose-converge/SKILL.md`](skills/spark-diverge-decompose-converge/SKILL.md) |

## Installation

Install via Agent Skills CLI:

```bash
npx skills add Tiee7/bp4spark --skill spark-diverge-decompose-converge
```

Or import any `skills/<skill-name>/SKILL.md` directly in your client's Skills Manager.

## Repository Structure

```text
bp4spark/
├── README.md
├── LICENSE
└── skills/
    └── <skill-name>/
        └── SKILL.md
```
