# bp4spark

Best practices for Spark.

**English** | [中文](README.zh-CN.md)

A curated collection of reusable Agent Skills for `@Spark` workflows.

## Available Skills

| Skill | Description | Files |
| --- | --- | --- |
| `spark-diverge-decompose-converge` | Run a 3-step product and feature planning workflow (Diverge -> Decompose -> Converge) incrementally inside a single Spark canvas before building V1. | [`SKILL.md`](skills/spark-diverge-decompose-converge/SKILL.md) |
| `spark-research-briefing` | Research breaking tech/AI news, model releases, earnings, or benchmark screenshots and build a publication-grade 1440px 6-band visual research briefing in Spark for long-image export or 4-slice Twitter sharing. | [`SKILL.md`](skills/spark-research-briefing/SKILL.md) · [Usage Guide](skills/spark-research-briefing/README.md) |

## Installation

Install with the Agent Skills CLI:

```bash
npx skills add Tiee7/bp4spark --skill spark-diverge-decompose-converge
npx skills add Tiee7/bp4spark --skill spark-research-briefing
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
        ├── SKILL.md
        ├── README.md         # optional usage guide (English)
        └── README.zh-CN.md   # optional usage guide (Chinese)
```

## License

See [LICENSE](LICENSE).
