# anthonyanchovy.github.io

Anthony Oliveira's site: election forecasts and interactive graphics.

This repository holds the built, static site only. The code that produces it (the models, the data pipeline and
the page sources) lives in [AnthonyAnchovy/TDC_Election_Bot](https://github.com/AnthonyAnchovy/TDC_Election_Bot/tree/main/decision-desk/portfolio),
where `python -m portfolio.build` regenerates everything under `data/`.

Don't edit pages here: they are copied from the source repo by `.github/workflows/sync.yml` every day after the
forecast rebuilds (12:23 UTC), and any change made here would be overwritten. Run that workflow by hand from the
Actions tab to publish a change right away.
