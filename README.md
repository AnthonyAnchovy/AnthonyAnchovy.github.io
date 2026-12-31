# anthonyanchovy.github.io

Anthony Oliveira's site: election forecasts and interactive graphics.

The pages are at the root (`*.html`, `assets/`, `img/`) and read the JSON in `data/`. The models that write that JSON
are in `source/portfolio/`. To rebuild:

    cd source
    pip install -r requirements.txt
    python -m portfolio.build --today 2026-12-22

A workflow does the same every morning. The 2026 midterm scorecard is finished, so its results are kept as data and
not rebuilt.
