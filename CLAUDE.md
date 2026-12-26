# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with the GRANGER PowerPoint automation project.

## Project Overview

GRANGER-PPT is a PowerPoint automation tool that enables:
- **Autonomous presentation updates** based on GRANGER ecosystem changes
- **Agent-driven modifications** using natural language commands via llm_call
- **Integration with granger_hub** for event-driven updates
- **Programmatic creation and editing** of PowerPoint presentations
- **Data-driven content** from ArangoDB queries

## Key Architecture

### Autonomous System
- **AutonomousPresenter** (core/autonomous.py): Monitors GRANGER data and updates presentations
- **AgentInterface** (core/agent_interface.py): Natural language interface for AI agents
- Similar to how `/granger-verify` generates whitepapers, this system keeps presentations current

### Core Components
- **PresentationBuilder** (core/builder.py): Creates presentations from scratch
- **PresentationEditor** (core/editor.py): Modifies existing presentations
- **CLI Interface** (cli/app.py): Command-line tools using Typer

### Integration Points
- **llm_call**: For intelligent content generation and natural language commands
- **granger_hub**: For monitoring ecosystem events and triggering updates
- **arangodb**: Data source for presentation content

## Development Commands

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate

# Install package
pip install -e .

# Run tests
pytest tests/

# CLI usage
granger-ppt --help
granger-ppt create --title "My Presentation"
granger-ppt edit presentation.pptx --find "old" --replace "new"
granger-ppt monitor config.json
```

## Autonomous Update Flow

1. **Monitor**: AutonomousPresenter watches specified ArangoDB collections
2. **Detect**: Changes trigger update events
3. **Plan**: LLM generates update plan based on changes
4. **Execute**: Presentations updated incrementally or rebuilt
5. **Notify**: granger_hub notified of completion

## Agent Commands

Agents can use natural language commands:
- "Update the Q1 report with latest metrics from papers collection"
- "Create a 10-slide presentation about our AI research"
- "Add new findings from paper ID 12345 to the research overview"

## Key Dependencies
- python-pptx: PowerPoint file manipulation
- llm_call: AI-powered content generation
- granger_hub: Event monitoring (when available)
- arangodb: Data source
- pandas: Data processing
- matplotlib/seaborn: Chart generation

## Implementation Notes
- Presentations map to ArangoDB collections for automatic updates
- Agent interface allows Claude and other AIs to manage presentations
- Similar architecture to whitepaper generation for consistency
- Supports templates, charts, tables, and multimedia content