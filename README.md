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

`data/releases.csv` holds the dates of every release, rewritten at each collect:

```
repo,tag,created_at,published_at
"galette/galette","0.7.0","2012-02-20T07:42:33Z","2026-09-03T10:16:46Z"
```

`created_at` is the date of the tagged commit, the version's own; `published_at` is when the
release went out on GitHub, years later for the versions uploaded there afterwards.

Downloads through https://galette.eu/download/ are redirected to these assets when the file
is not on its disk, and nightlies always are: they are counted here as well as in an extra
section of awstats on galette.eu. Those served from the disk are only counted by awstats:
`data/awstats.csv` holds them, per month, read from its history files by
`bin/awstats-extract`:

```
month,path,hits
"2024-03","/download/galette-1.0.3.tar.bz2",123
```

Before April 2024, the releases were served by https://download.tuxfamily.org/galette/, which
still serves the links given out then. `data/tuxfamily.csv`, in the same format, holds them,
read from [its public awstats](https://stats.download.tuxfamily.org/galette/) by
`bin/tuxfamily-fetch --all`, once: the downloads moved for good, TuxFamily only serves old
versions now and is not followed any more. There is nothing from 2025 to July 2026, and since
August 2026 every archive gets about as many downloads as the others, the oldest included:
crawlers, most likely.

Months before 2012 are left out: the figures of the first years are lost (TuxFamily only
counts from July 2011, galette.eu has no history between 2007 and March 2024) or doubtful.

## Statistics page

https://galette.github.io/download-stats/, built by `bin/aggregate` from `data/` into the
`data.json` that [`site/index.html`](site/index.html) reads. GitHub, galette.eu and
TuxFamily are added together there: where an archive was downloaded from matters to nobody.
To look at it locally:

```sh
bin/aggregate && python3 -m http.server -d site
```

## awstats history

awstats keeps one file per month in `/var/lib/awstats/galette.eu/` on the server. Every day,
the server reads this month and the last one with `bin/awstats-extract` and pushes
`data/awstats.csv` here, with `download_stats/` of
[galette-server-scripts](https://github.com/galette/galette-server-scripts). The history
before was read once, from a copy of every file, the months read replacing their lines:

```sh
scp 'ulysses.fr:/var/lib/awstats/galette.eu/awstats*.galette.eu.txt' /some/dir/
bin/awstats-extract /some/dir/awstats*.galette.eu.txt
```

Then commit `data/awstats.csv`: the page is published again.

## How it works

[`.github/workflows/collect.yml`](.github/workflows/collect.yml) runs `bin/collect` every
day and commits the result as `github-actions[bot]` when something changed;
[`.github/workflows/pages.yml`](.github/workflows/pages.yml) then publishes the page. Only public data
is read, with the workflow's own token. Run it again the same day and that day's lines are
replaced rather than duplicated.
