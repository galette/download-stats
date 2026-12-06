# Galette download statistics

A daily snapshot of the download counters GitHub keeps for every release asset of
[galette/galette](https://github.com/galette/galette/releases),
[galette/nightly](https://github.com/galette/nightly/releases) and every repository of
[galette-plugins](https://github.com/galette-plugins), archived ones included.

## Data

`data/<year>.csv`, one line per asset and per day:

```
date,repo,tag,asset,download_count
"2026-12-06","galette/galette","1.3.4","galette-1.3.4.tar.bz2",1234
```

`download_count` is GitHub's running total since the asset was uploaded, not a daily
figure: downloads over a period are the difference between its last and first day. The
first day collected is the baseline, nothing before it can be recovered. A nightly archive
is replaced whenever its project changes, and its count starts again from zero.

Downloads through https://galette.eu/download/ are redirected to these assets, so they are
counted here as well as in awstats on galette.eu.

## How it works

[`.github/workflows/collect.yml`](.github/workflows/collect.yml) runs `bin/collect` every
day and commits the result as `github-actions[bot]` when something changed. Only public data
is read, with the workflow's own token. Run it again the same day and that day's lines are
replaced rather than duplicated.
