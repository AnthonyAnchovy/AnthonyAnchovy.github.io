# anthonyanchovy.github.io

Anthony Oliveira's site: election forecasts and interactive graphics.

The pages are at the root (`*.html`, `assets/`, `img/`) and read the JSON in `data/`. The models that write that JSON
are in `source/portfolio/`. To rebuild:

    cd source
    pip install -r requirements.txt
    python -m portfolio.build --today 2026-12-22

The Chicago forecast moved to [The Doubtful Column](https://thedoubtfulcolumn.com/chicago/). Its last numbers here stay as data for the explainer in
`learn.html`, so nothing needs rebuilding every day. A workflow runs the tests when the models change.

The 2026 midterm scorecard is finished, so its results are kept as data and
not rebuilt.
