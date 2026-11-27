# Current-Events News Collector

Collect RSS articles into a text corpus for current-events study and question-generation experiments. This collector does not require a language model.

## Run locally

Requires Python 3.10+, Git, and internet access.

```sh
git clone https://github.com/TanishC4444/CEUILnewsScraper.git
cd CEUILnewsScraper
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python news_scraper.py
```

On Windows, activate with `.venv\Scripts\activate`. Review `FEEDS` in `news_scraper.py` before running. Output is written under `articles/`, including `news_articles.txt`. Each invocation processes the configured feeds and then exits. Use Ctrl+C to interrupt a long run.

## Status and troubleshooting

Dependencies and source configuration were checked. Live extraction and current publisher compatibility have not been verified end to end. If a feed yields no content, check its URL and publisher accessibility; article extraction depends on the remote page structure. This repository contains historical corpus data and is not a finished news service.

[Detailed project guide](docs/project-guide.md)
