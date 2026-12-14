# bp4spark

Best practices for Spark.

**English** | [中文](README.zh-CN.md)

A curated collection of reusable Agent Skills for `@Spark` workflows.

## Available Skills

| Skill | Description | Path |
| --- | --- | --- |
| `spark-diverge-decompose-converge` | Run a 3-step product and feature planning workflow (Diverge -> Decompose -> Converge) incrementally inside a single Spark canvas before building V1. | [`skills/spark-diverge-decompose-converge/SKILL.md`](skills/spark-diverge-decompose-converge/SKILL.md) |

## Installation

Install with the Agent Skills CLI:

```bash
npx skills add Tiee7/bp4spark --skill spark-diverge-decompose-converge
```

Or import any `skills/<skill-name>/SKILL.md` directly in your client's Skills Manager.

## Repository Structure

```text
bp4spark/
├── README.md
├── README.zh-CN.md
├── LICENSE
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

## License

See [LICENSE](LICENSE).
