# nderf-scraped

Crawler and parser for the English near-death experience archive at
[nderf.org](https://www.nderf.org/Archives/archivelist.htm), for personal research.

This repo only fetches and structures the data. The analysis, a pre-registered study of who
people report meeting, lives in [nderf-analysis](https://github.com/srosebattles/nderf-analysis),
whose README explains the whole project. The scraped data lives in a private repository,
nderf-raw-data, kept as this repo's `data/` folder or beside it.

The code here contains no account text and can be shared. **`data/` is a separate git
repository**, ignored by this one, so the scraped text never ends up in this repo's history.

## Terms

NDERF's user agreement says accounts are jointly copyrighted by NDERF and the people who shared
them, and may be used "exclusively for private, personal, or research use". **Do not publish or
redistribute the account text.** The `data/` repository's remote, if it has one, must be private.

## Usage

Needs Node 22+ (`nvm use` picks up `.nvmrc`).

```bash
npm install
git init data            # first time only: data/ is its own (private) repository
npm run crawl     # download into data/raw/ (resumable; ~1.5–2 hours from scratch)
npm run parse     # data/raw/ -> data/accounts/*.jsonl and data/index_entries.jsonl
npm test
```

Crawl options (after `--`):

- `--delay <ms>`: minimum gap between requests (default 1000).
- `--per-index <n>`: only the first *n* accounts from each index page, for a quick sample.
- `--refresh-indexes`: re-download the index pages and the search-site listing to pick up newly
  posted accounts. Without it, ones already in `data/raw/` are reused. Account pages are never
  re-downloaded.

Set `NDERF_CONTACT` to add contact details to the crawler's User-Agent so the site's
operators have a way to contact you.

## Layout

```
src/crawl.js               fetch index pages and account pages into data/raw/
src/parse.js               turn data/raw/ into JSONL, offline
src/lib/                   URL/paths, polite fetcher, index-page, account-page and
                           search-listing code
data/                      separate private git repository, ignored here:
  raw/                     raw HTML (and search-listing JSON) mirror + fetch_log.jsonl
  accounts/*.jsonl         one record per account, one file per archive half-year
  index_entries.jsonl      one record per index-page listing
SCHEMA.md                  field reference and caveats
```

`data/raw/` is the source of truth: the parser can be changed and re-run any number of times
without touching the site.

[CHALLENGES.md](CHALLENGES.md) collects what made this archive tricky to scrape and how the code
handles each problem.

## For researchers

[SCHEMA.md](SCHEMA.md) describes every field of a parsed account: the narratives, the
questionnaire's questions and answers (with the scraper's split of a menu answer from the comment
after it), the Background fields, NDERF's classification and editor tags, and the posting dates.
Its last section, "Things to keep in mind when analysing," lists the caveats: what the parser
can't tell apart, and where NDERF's own pages disagree with each other.

## Design notes

- **Polite by default.** One request at a time, at least a second apart, with a User-Agent that
  says what the crawler is; network errors, rate limits (429), and server errors are retried with
  exponential backoff, honoring `Retry-After`. Account pages are downloaded once and never again.
- **Raw pages are the source of truth.** Crawling and parsing are separate steps: the parser
  works offline from the saved HTML, so it can be fixed and re-run without touching the site.
  Every request is logged in `fetch_log.jsonl`.
- **The data never enters this repository.** `data/` is its own git repository with a private
  remote, and `.gitignore` excludes it here.
- **Tests use synthetic pages** that mimic NDERF's markup and hold no account text
  (`npm test`).

## What gets crawled

- The 52 half-year archive pages linked from `Archives/archivelist.htm` (1998 onward).
- `Archives/NDERF_NDEs.html`: recent accounts not yet moved to a half-year page.
- `Archives/exceptional.html`: NDERF's list of exceptional accounts.
- Every account page those link to: mostly `www.nderf.org/Experiences/…`, plus a few recent
  ones on the newer `search.nderf.org/experience/…` pages.
- The newer search site's listing, newest first, as far as the site serves it. It returns an
  error after page 49 (about 1,000 accounts, back to late 2021), and the crawler stops there
  rather than trying to get around it. Accounts in that listing that the static archive doesn't
  link to, or links to a dead page, are downloaded too (see SCHEMA.md).

As of the October 2026 crawl, 11 listed account links are dead on NDERF's side (404; switching
`.htm`/`.html` doesn't help). They show up as `404` in `data/raw/fetch_log.jsonl`. Five of them
are recovered from the search site, and a few others are also listed under a different URL,
which is crawled. One page is only a "this page has moved" notice; the account it points to is
crawled too.

Not included: the sister site oberf.org (OBEs, after-death communications, etc. that aren't on
NDERF's index pages) and the non-English archives.

## License

The code is MIT-licensed ([LICENSE](LICENSE)), copyright 2026 Sarah Rose Battles. The license
covers this repository's code and documentation only. It grants no rights to NDERF's pages or
the accounts the crawler downloads, which belong to NDERF and the people who shared them.
