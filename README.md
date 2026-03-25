# PerfSage SLO AI Agents

> AI-powered Service Level Objective (SLO) monitoring, analysis, and automation agents for the PerfSage ecosystem.

## Overview

This repository contains a collection of AI agents designed to automate and enhance SLO monitoring, incident response, and performance optimization workflows. These agents work alongside the [PerfSage SLO Reporter](https://github.com/perfsage/perfsage-slo-reporter) JMeter plugin.

## Agents

### 1. SLO Threshold Agent

Analyzes historical SLO data and recommends optimal threshold configurations.

- `slo_threshold_agent.py` - Main threshold analysis logic
- `models/threshold_model.py` - Machine learning model for threshold prediction
- `prompts/threshold_prompt.md` - LLM prompt templates

### 2. Anomaly Detection Agent

Detects unusual patterns in SLO metrics and generates alerts.

- `anomaly_detector.py` - Time-series anomaly detection
- `models/anomaly_model.py` - Statistical and ML-based detection
- `configs/anomaly_config.yaml` - Configuration

### 3. Incident Response Agent

Automatically generates incident reports and suggests remediation steps.

- `incident_responder.py` - Incident analysis and reporting
- `templates/incident_report.md` - Report templates
- `playbooks/remediation.md` - Runbook templates

### 4. Capacity Planning Agent

Predicts resource requirements based on SLO trends.

- `capacity_planner.py` - Forecasting logic
- `models/capacity_model.py` - Prediction models
- `outputs/capacity_report.md` - Output format

### 5. Alert Noise Reduction Agent

Intelligently deduplicates and prioritizes SLO alerts.

- `alert_dedup.py` - Alert deduplication logic
- `correlation/rules.yaml` - Correlation rules

## Installation

```bash
git clone https://github.com/perfsage/perfsage-slo-ai-agents.git
cd perfsage-slo-ai-agents
pip install -r requirements.txt
```

## Quick Start

```bash
python agents/slo_threshold_agent.py --config configs/default.yaml
python agents/anomaly_detector.py --data data/metrics.csv
```

## Directory Structure

```
perfsage-slo-ai-agents/
├── agents/
│   ├── slo_threshold_agent.py
│   ├── anomaly_detector.py
│   ├── incident_responder.py
│   ├── capacity_planner.py
│   └── alert_dedup.py
├── models/
│   ├── threshold_model.py
│   ├── anomaly_model.py
│   └── capacity_model.py
├── prompts/
│   ├── threshold_prompt.md
│   └── incident_prompt.md
├── configs/
│   ├── default.yaml
│   └── anomaly_config.yaml
├── templates/
│   └── incident_report.md
├── playbooks/
│   └── remediation.md
├── correlation/
│   └── rules.yaml
├── data/
│   └── .gitkeep
├── outputs/
│   └── .gitkeep
├── tests/
│   └── test_agents.py
├── requirements.txt
├── setup.py
├── LICENSE
└── README.md
```

## Configuration

See individual agent configurations in the `configs/` directory. Each agent supports:

- YAML configuration files
- Environment variable overrides
- Dynamic runtime configuration via API

## API Integration

Agents can integrate with:

- Prometheus/Grafana for metrics ingestion
- PagerDuty/Opsgenie for alerting
- Slack/Teams for notifications
- Jira/ServiceNow for incident tracking

## License

MIT License - See [LICENSE](LICENSE) for details.
