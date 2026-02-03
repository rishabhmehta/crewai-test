# How the Crew Works

## The Flow

```
main.py  →  crew.py  →  agents.yaml + tasks.yaml
(entry)     (wiring)     (config)
```

## 1. `agents.yaml` — Two agents defined

| Agent | Role | What it does |
|-------|------|-------------|
| `researcher` | Senior Data Researcher | Finds cutting-edge info on `{topic}` |
| `reporting_analyst` | Reporting Analyst | Turns research into a detailed report |

Both use `{topic}` as a template variable that gets filled at runtime.

## 2. `tasks.yaml` — Two tasks, run sequentially

1. **`research_task`** → assigned to `researcher` → output: 10 bullet points
2. **`reporting_task`** → assigned to `reporting_analyst` → output: full markdown report

The reporting task receives the research task's output as context automatically.

## 3. `crew.py` — Wires it all together

- `@CrewBase` decorator auto-loads the YAML configs
- Each `@agent` method creates an Agent from the YAML config
- Each `@task` method creates a Task from the YAML config
- `reporting_task` writes its output to `report.md`
- `@crew` method assembles everything with `Process.sequential` (tasks run one after another)

## 4. `main.py` — Entry point

- Sets `inputs = {'topic': 'AI LLMs', 'current_year': '2026'}`
- These variables get interpolated into `{topic}` and `{current_year}` in the YAML files
- Calls `Crewai().crew().kickoff(inputs=inputs)` to start

## In short

You give it a topic → Agent 1 researches it → Agent 2 writes a report → saves to `report.md`. Both agents use gpt-4.1-mini (from your `.env` config).
