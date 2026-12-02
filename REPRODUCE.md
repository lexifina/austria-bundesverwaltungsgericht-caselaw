# Reproducing this repository

Input: the RIS OGD API v2.6 (Judikatur, Applikation Bvwg, decision texts only), with the same tools as
[austria-verwaltungsgerichtshof-caselaw](https://github.com/lexifina/austria-verwaltungsgerichtshof-caselaw) (`tools/fetch.py`, `tools/build.py` there):

```
python tools/fetch.py <fetched> --apps Bvwg
python tools/build.py bundesverwaltungsgericht <fetched> <empty folder>
```

Each decision is one file and one commit, dated 12:00 Europe/Vienna on the day decided (`Decided:` trailer), with
`Source:` naming its RIS page. This build holds the first 280,000 decisions, to 2026-01-29.
