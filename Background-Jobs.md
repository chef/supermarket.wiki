These are the various background jobs that get run on a regular schedule using [Sidetiq](https://github.com/tobiassvn/sidetiq).

## OAuth Token Refresher

[to be documented]

## Sitemap Refresher

There is a Sidetiq job that gets run daily at midnight which refreshes
Supermarket's sitemap. It is using the
[sitemap_generator](https://github.com/kjvarga/sitemap_generator) gem.