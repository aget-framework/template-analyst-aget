# Template: Analyst Agent

> Transform data into insights with analysis and reporting capabilities

**Version**: v3.40.2 | **Archetype**: Analyst | **Skills**: 41 installed; 29 required universal

---

## Why Analyst?

The Analyst archetype turns **data into actionable insights**. Unlike generic data tools, analyst agents provide:

- **Pattern discovery** — Identify trends, anomalies, and correlations across datasets
- **Structured reporting** — Generate audience-appropriate reports with metrics and visualizations
- **Evidence-based conclusions** — Ground insights in data, not speculation

**For evaluators**: If you need an AI that can analyze data methodically and communicate findings clearly to different audiences, the Analyst archetype brings analytical rigor to your workflow.

**Domain knowledge that compounds**: Analyst agents build persistent understanding of your data landscape — recurring patterns, baseline metrics, and reporting conventions. Unlike tools that start fresh each session, your agent accumulates analytical context that makes each analysis more focused and each report more insightful.

---

## Skills

Analyst agents come with **2 archetype-specific skills** plus the universal AGET skills.

### Archetype Skills

| Skill | Description |
|-------|-------------|
| **aget-analyze-data** | Analyze datasets to discover patterns, trends, and anomalies. Profiles data quality, computes statistics, and generates actionable insights. |
| **aget-generate-report** | Generate structured reports tailored to audience (executive, technical, operational). Includes metrics, findings, and recommendations. |

### Universal Skills

All AGET agents include session management, knowledge capture, and health monitoring:

- `aget-wake-up` / `aget-wind-down` — Session lifecycle
- `aget-create-project` / `aget-review-project` — Project management
- `aget-record-lesson` / `aget-record-observation` — Learning capture
- `aget-check-health` / `aget-check-kb` / `aget-check-evolution` — Health monitoring
- `aget-propose-skill` / `aget-create-skill` — Skill development
- `aget-save-state` / `aget-file-issue` — State and issue management

---

## Ontology

Analyst agents use a **formal vocabulary** of 7 concepts organized into 3 clusters:

| Cluster | Concepts |
|---------|----------|
| **Data Analysis** | Dataset, Analysis, Pattern |
| **Metrics** | Metric, Trend, Anomaly |
| **Reporting** | Report |

This vocabulary enables precise communication about analytical work.

See: [`ontology/ONTOLOGY_analyst.yaml`](ontology/ONTOLOGY_analyst.yaml)

---

## Quick Start

Once, a Python environment with the two packages the checks need:

```bash
python3 -m venv ~/.venvs/aget
source ~/.venvs/aget/bin/activate
python3 -m pip install pytest pyyaml
```

In every new terminal window, run the `source` line again first.

Fetch the template:

```bash
git clone https://github.com/aget-framework/template-analyst-aget.git my-analyst-agent
cd my-analyst-agent
```

In `.aget/version.json`, change `"agent_name"` to `"my-analyst-agent"` and keep every other line: the tests check them. Then test it:

```bash
python3 -m pytest tests/ -v
```

All tests should pass. Open your CLI agent from this same window and say "wake up".

### Try the Skills

In your CLI agent:

- `/aget-analyze-data`: Analyze a dataset
- `/aget-generate-report`: Create a structured report

---

## What Makes Analyst Different

| Aspect | Generic Data Tool | Analyst Agent |
|--------|------------------|---------------|
| **Data profiling** | Schema inspection | Quality assessment with completeness scores |
| **Pattern detection** | Manual queries | Automated trend and anomaly identification |
| **Reporting** | Raw exports | Audience-tailored reports with context |
| **Vocabulary** | Ad-hoc | Formal ontology (Dataset, Metric, Trend) |
| **Domain memory** | Starts fresh each session | Accumulates analytical expertise over time |

---

## .claude/ Directory

| Directory | Purpose | Owner |
|-----------|---------|-------|
| `.claude/skills/` | Slash command definitions | Framework + Agent |
| `.claude/agents/` | Subagent definitions | Agent |
| `.claude/rules/` | Path-scoped context rules | Agent |

Skills are provided by the template. Agents and rules directories are scaffolded for your customization.

---

## Framework Specification

| Attribute | Value |
|-----------|-------|
| **Framework** | [AGET v3.40.2](https://github.com/aget-framework/aget) |
| **Archetype** | Analyst |
| **Skills** | 41 installed (29 required universal + 12 additional); see `.claude/skills/` |
| **Ontology** | 7 concepts, 3 clusters |
| **License** | Apache 2.0 |

---

## Learn More

- **[AGET Framework](https://github.com/aget-framework/aget)** — Core framework documentation
- **[Archetype Guide](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — All 12 archetypes explained
- **[Getting Started](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — Full onboarding guide

---

## Related Archetypes

| Archetype | Best For |
|-----------|----------|
| **[Researcher](https://github.com/aget-framework/template-researcher-aget)** | Literature search and knowledge synthesis |
| **[Advisor](https://github.com/aget-framework/template-advisor-aget)** | Risk assessment and recommendations |
| **[Developer](https://github.com/aget-framework/template-developer-aget)** | Code analysis and quality metrics |

---

**AGET Framework** | Apache 2.0 | [Issues](https://github.com/aget-framework/aget/issues)

AGET version: 3.40.2
