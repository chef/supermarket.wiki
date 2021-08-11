This page stores work in progress release notes for Supermarket

## Supermarket 3.5.0

### Bug Fixes

- Updated the Octokit gem for interacting with GitHub to avoid deprecation e-mails from GitHub and failures running cookbook quality metrics after DATE HERE
- `supermarket-ctl reconfigure` no longer warns that the bundled Chef Infra Client is end of life.
- Many dead links throughout Supermarket have been fixed.

### Enhancements

- Product names in Supermarket have been updated to match current product names.
- Deprecated cookbooks will now show at the bottom of search results.

### Packaging

### Reduced Package Size

The package size of Supermarket has been reduced by X% by removing excessive Ruby and NodeJS dependencies and better cleaning up files within our packages.

### Security

#### Rails 6.1.4

The rails engine that powers Supermarket has been updated from 5.2.4.4 to 6.1.4. This new release adds significant new capabilities to the rails that will enable future development work. It also resolves the following CVEs:

#### Ruby 2.7.4

Ruby has been updated from 2.6.6 to 2.7.4 to improve performance and resolve the following CVEs:

#### PostgreSQL 9.3.25

PostgreSQL has been updated from 9.3.18 to 9.3.25 to resolve a large number of bugs as well as the following CVEs:

#### NodeJS Runtime Removal

Supermarket has switched from a full installation of EOL NodeJS 0.10 to an embedded release bundled within Ruby. This resolves a large number of CVEs and reduces the package size of Supermarket.

#### OpenSSL

#### Nginx
