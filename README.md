# GRANGER PowerPoint Automation 🎯📊

**Create, edit, and manage PowerPoint presentations programmatically with GRANGER data**

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

## 🚀 Overview

GRANGER-PPT is a PowerPoint automation tool that integrates with the GRANGER ecosystem to create data-driven presentations. It can:
- Generate presentations from ArangoDB queries
- Edit existing PowerPoint files programmatically
- Create charts and visualizations from pandas DataFrames
- Apply consistent styling and branding
- Export presentations in multiple formats

## ✨ Key Features

- 📝 **Text Automation**: Find/replace, update metrics, manage bullets
- 📊 **Data Visualization**: Charts, tables, and graphs from live data
- 🎨 **Template Support**: Use corporate templates, maintain branding
- 🔄 **Batch Processing**: Update multiple presentations at once
- 🤖 **AI Integration**: Generate content using llm_call
- 🔍 **Smart Search**: Find slides by content, edit programmatically
- 📤 **Multiple Formats**: Export to PPTX, PDF, or video
- 🔗 **GRANGER Integration**: Direct connection to ArangoDB data

## 📦 Installation

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install from source
git clone https://github.com/grahama1970/granger-ppt.git
cd granger-ppt
pip install -e .

# Install with video support
pip install -e ".[video]"
```

## 🎯 Quick Start

### Create a Presentation from Data

```python
from ppt import PresentationBuilder
from arangodb import ArangoClient

# Connect to data source
db = ArangoClient()
papers = db.query("FOR p IN papers LIMIT 5 RETURN p")

# Create presentation
builder = PresentationBuilder(template="corporate.pptx")
builder.add_title_slide("GRANGER Research Results", "2025 Q1 Report")

for paper in papers:
    builder.add_content_slide(
        title=paper['title'],
        bullets=paper['key_findings'],
        chart_data=paper['metrics']
    )

builder.save("research_report.pptx")
```

### Edit Existing Presentations

```python
from ppt import PresentationEditor

# Open and edit
editor = PresentationEditor("existing_presentation.pptx")

# Update all dates
editor.find_replace("2024", "2025")

# Update specific slides
editor.update_slide(3, {
    "title": "Updated Results",
    "bullets": ["New finding 1", "New finding 2"]
})

# Update from database
latest_metrics = db.get_latest_metrics()
editor.update_metrics(latest_metrics)

editor.save("updated_presentation.pptx")
```

### Generate Charts from Data

```python
from ppt import ChartBuilder
import pandas as pd

# Create chart from DataFrame
df = pd.DataFrame({
    'Month': ['Jan', 'Feb', 'Mar'],
    'Performance': [85, 90, 95]
})

chart = ChartBuilder()
chart.create_line_chart(df, title="Performance Trend")
chart.add_to_slide(builder, slide_number=2)
```

## 🏗️ Architecture

```
src/ppt/
├── core/              # Core functionality
│   ├── builder.py     # Presentation creation
│   ├── editor.py      # Presentation editing
│   ├── charts.py      # Chart generation
│   ├── templates.py   # Template management
│   └── styles.py      # Styling and formatting
├── cli/               # Command-line interface
│   ├── app.py         # Main CLI application
│   ├── commands.py    # CLI commands
│   └── utils.py       # CLI utilities
└── mcp/               # MCP server integration
    └── server.py      # PowerPoint MCP server
```

## 📚 Documentation

- [User Guide](docs/USER_GUIDE.md)
- [API Reference](docs/API_REFERENCE.md)
- [Template Guide](docs/TEMPLATES.md)
- [Examples](examples/)

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=ppt

# Run specific test category
pytest tests/unit/
pytest tests/integration/
```

## 🤝 GRANGER Integration

This tool integrates seamlessly with other GRANGER components:

```python
# Use with Marker extracted content
from marker import process_document
content = process_document("research.pdf")
builder.add_extracted_content(content)

# Use with llm_call for AI-generated content
from llm_call import LLMCall
llm = LLMCall()
summary = llm.summarize(paper_text)
builder.add_ai_summary(summary)

# Pull data from ArangoDB
metrics = db.get_presentation_metrics()
builder.add_metrics_dashboard(metrics)
```

## 🛠️ CLI Usage

```bash
# Create presentation from template
granger-ppt create --template corporate.pptx --output report.pptx

# Edit existing presentation
granger-ppt edit presentation.pptx --find "2024" --replace "2025"

# Generate from database query
granger-ppt generate --query "FOR p IN papers RETURN p" --output papers.pptx

# Batch update presentations
granger-ppt batch-update *.pptx --updates updates.json

# Export to different formats
granger-ppt export presentation.pptx --format pdf
granger-ppt export presentation.pptx --format video --fps 30
```

## 📋 Examples

Check out the [examples/](examples/) directory for:
- Creating presentations from research papers
- Generating conference talks
- Building data dashboards
- Automating report generation
- Template customization

## 🔧 Configuration

Create a `.env` file:

```bash
PYTHONPATH=./src
ARANGODB_URL=http://localhost:8529
ARANGODB_DATABASE=granger
TEMPLATE_DIR=./templates
OUTPUT_DIR=./output
```

## 🚀 Roadmap

- [ ] Real-time collaboration features
- [ ] Web-based presentation editor
- [ ] Advanced animation support
- [ ] PDF import/export improvements
- [ ] Voice narration generation
- [ ] Multi-language support

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

Built for the GRANGER ecosystem using:
- [python-pptx](https://python-pptx.readthedocs.io/) - PowerPoint file manipulation
- [pandas](https://pandas.pydata.org/) - Data manipulation
- [matplotlib](https://matplotlib.org/) - Chart generation
- [typer](https://typer.tiangolo.com/) - CLI framework