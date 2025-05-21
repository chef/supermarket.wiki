
## Bug Fixes

## Enhancements
- Replaced phantomjs (deprecated) with chrome-headless+cuprite to fix issue with running UI unit tests in latest version of ubuntu to fix the unit test pipelines

## Packaging

## Security
- Postgres version upgrade from 13.4 to 13.18
- Upgraded below dependencies to fix some high impact CVEs:
  - nokogiri
  - rack
  - rexml
  - webrick
  - actionmailer
  - rails

