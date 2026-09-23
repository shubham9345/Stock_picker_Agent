# Multi-Agent AI Stock Analysis System

A Python-based multi-agent investment research workflow that uses CrewAI to discover trending companies, perform financial research, and recommend the strongest investment opportunity in a target sector.

This project is designed to simulate a research analyst team working together:

- a news-driven company finder,
- a financial researcher,
- a stock selector,
- and a hierarchical manager that coordinates the workflow.

The system searches the latest market news, gathers research context, analyzes investment potential, and produces structured outputs such as company lists, research reports, and final investment decisions.

## Overview

The project runs a CrewAI crew that follows a pipeline:

1. Find trending companies in a sector.
2. Research each company using web search and structured analysis.
3. Select the best company for investment.
4. Send a push notification with the final decision.
5. Save the results to output files.

The default workflow focuses on the Technology sector and uses OpenAI models together with Serper Dev search tools.

## Key Features

- Multi-agent workflow using CrewAI
- Sector-based company discovery from live news and web results
- Structured financial research for shortlisted companies
- Investment recommendation and rationale generation
- Push notification support via Pushover
- Persistent memory support for longer-term context retention
- Output files for trending companies, research summaries, and final decision reports

## Tech Stack

- Python 3.10+
- CrewAI
- Serper Dev Search API
- OpenAI models
- Pushover API (optional push notifications)
- SQLite-based memory storage

## Project Structure

```text
Multi_Agent_AI_Stock_Analysis_System/
├── README.md
├── stock_picker/
│   ├── pyproject.toml
│   ├── report.md
│   ├── uv.lock
│   ├── memory/
│   │   ├── chroma.sqlite3
│   │   ├── long_term_memory_storage.db
│   │   └── 04eb6688-8d89-4eee-a8d7-d2ef2a916e4b/
│   ├── output/
│   │   ├── decision.md
│   │   ├── research_report.json
│   │   └── trending_companies.json
│   └── src/
│       └── stock_picker/
│           ├── __init__.py
│           ├── main.py
│           ├── crew.py
│           ├── config/
│           │   ├── agents.yaml
│           │   └── tasks.yaml
│           └── tools/
│               ├── __init__.py
│               └── push_tool.py
└── .gitignore
```

## Agent Workflow

The crew is configured in `stock_picker/src/stock_picker/config/agents.yaml` and `tasks.yaml`.

### Agents

- `trending_company_finder`
  - Finds 2–3 companies trending in a sector.
  - Uses live news/search to identify interesting companies.

- `financial_researcher`
  - Performs detailed analysis on each trending company.
  - Builds a research report focused on market position, outlook, and investment potential.

- `stock_picker`
  - Reviews research and selects the best investment candidate.
  - Produces a final recommendation and rationale.

- `manager`
  - Acts as the project manager in a hierarchical CrewAI process.
  - Delegates tasks and coordinates execution.

### Tasks

- `find_trending_companies`
  - Outputs a structured list of trending companies.

- `research_trending_companies`
  - Produces a detailed analysis for each shortlisted company.

- `pick_best_company`
  - Chooses the top company and writes the final decision summary.

## Main Implementation

The system bootstraps the crew from `stock_picker/src/stock_picker/main.py` and configures the workflow in `stock_picker/src/stock_picker/crew.py`.

### Execution Flow

```python
inputs = {
    'sector': 'Technology',
    'current_date': str(datetime.now())
}

result = StockPicker().crew().kickoff(inputs=inputs)
print(result.raw)
```

This means the project is currently configured to analyze the Technology sector by default. You can change the sector by editing `main.py`.

## Installation

From the repository root:

```bash
cd stock_picker
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install "crewai[tools]>=0.108.0,<1.0.0"
```

If you use `uv`, the project already includes a lockfile:

```bash
cd stock_picker
uv sync
```

## Environment Variables

Before running the system, configure the required API keys:

```bash
export OPENAI_API_KEY="your-openai-key"
export SERPER_API_KEY="your-serper-key"
```

For push notifications:

```bash
export PUSHOVER_USER="your-pushover-user"
export PUSHOVER_TOKEN="your-pushover-app-token"
```

## Running the Project

After installing dependencies and setting environment variables:

```bash
cd stock_picker
python -m stock_picker.main
```

You can also run the installed console script after package installation:

```bash
stock_picker
```

## Output Files

The crew writes results into the `stock_picker/output` directory:

- `trending_companies.json` — companies found in the news
- `research_report.json` — detailed company analysis
- `decision.md` — final chosen company and rationale

## Memory

The system includes memory configuration for both short-term and long-term knowledge retention:

- `stock_picker/memory/long_term_memory_storage.db`
- `stock_picker/memory/chroma.sqlite3`
- additional vector/memory storage folders in `stock_picker/memory/`

This helps maintain continuity across runs and supports context-aware agent reasoning.

## Notes

- The project is currently tailored toward investment analysis in the Technology sector.
- It uses live search and news discovery, so internet access and valid API credentials are required to generate meaningful results.
- The output is intended for research and educational use rather than as financial advice.

## License

This project does not currently declare a license in the repository metadata, so please check the repository settings and legal requirements before commercial or public redistribution.

## Disclaimer

This project is a research prototype for evaluating AI-powered stock analysis workflows. It does not constitute financial advice, investment guidance, or a recommendation to buy or sell securities.

## Contributing

Contributions are welcome. If you want to improve the research workflow, add better scoring logic, or extend sector coverage, consider updating:

- the agent prompts in `stock_picker/src/stock_picker/config/agents.yaml`
- the tasks in `stock_picker/src/stock_picker/config/tasks.yaml`
- the orchestration logic in `stock_picker/src/stock_picker/crew.py`

## Summary

`Multi_Agent_AI_Stock_Analysis_System` is a CrewAI-based AI research pipeline that automates market screening, company analysis, and investment decision-making using specialized agents. It demonstrates how multiple AI agents can collaborate to discover opportunities, gather evidence, and produce a final stock recommendation.
