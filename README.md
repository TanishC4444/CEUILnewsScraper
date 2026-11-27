# Current-Events News Collector

An RSS/news-article collector that saves a corpus for the related CEUIL question-generation experiments.

## Setup

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

The source entry point is `news_scraper.py`. Review its corpus paths and configuration before running; the generator additionally needs its configured GGUF model. These commands perform collection or generation, rather than an offline preview.

## Checked status

Source and workflow configuration were inspected and the missing root dependency list was added. Live collection, model loading, and generated-question quality were not retested during this cleanup. Live publisher extraction was not run during cleanup; source page changes and content availability can affect results.

Keep generated data separate from a small, reproducible demonstration. [Detailed project guide](docs/project-guide.md)
