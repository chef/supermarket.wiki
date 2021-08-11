This page stores work in progress release notes for Supermarket

## Supermarket 3.5.0

### Bug Fixes

- Updated the Octokit gem for interacting with GitHub to avoid deprecation e-mails from GitHub and failures running cookbook quality metrics after DATE HERE
- Many dead links throughout Supermarket have been fixed.

### Enhancements

- Product names in Supermarket have been updated to match current product names.
- Deprecated cookbooks will now show at the bottom of search results.
- Links to EOL Chef Provisioning drivers have been removed from the Tools tab.
- Error messages have been improved when some, but not all of the required S3 environmental variables are set.
- Links to `botbotirc` have been removed as this service is no longer operational.
- The preset list of platforms in search filters has been updated to include only common platforms.

### Packaging

#### Reduced Package Size

The package size of Supermarket has been reduced by X% by removing excessive Ruby and NodeJS dependencies and better cleaning up files within our packages.

#### RPM Package Digests

The file digest in Chef Infra Server RPM packages has been updated from MD5 to SHA256 to prevent failures installing on some FIPS-enabled systems.

#### Ubuntu FIPS Support

Our Ubuntu packages are now FIPS compliant for all your FedRAMP needs.

### RHEL 8 Packages

We improved our RHEL 8 packages with additional RHEL 8 optimizations and EL8 in the filename.

### Security

#### Redirection Improvements

Supermarket now includes improved validation within URL redirects to avoid potential spoofing.

#### Rails 6.1.4

The rails engine that powers Supermarket has been updated from 5.2.4.4 to 6.1.4. This new release adds significant new capabilities to the rails that will enable future development work. It also resolves the following CVEs:

- CVE-2021-22903
- CVE-2021-22902
- CVE-2021-22904
- CVE-2021-22885
- CVE-2021-22881
- CVE-2021-22880
- CVE-2020-8166

#### Ruby 2.7.4

Ruby has been updated from 2.6.6 to 2.7.4 to improve performance and resolve the following CVEs:

- CVE-2020-25613
- CVE-2021-28965
- CVE-2021-31810
- CVE-2021-32066
- CVE-2021-31799

#### PostgreSQL 9.3.25

PostgreSQL has been updated from 9.3.18 to 9.3.25 to resolve a large number of bugs as well as the following CVEs:

- CVE-2018-10915
- CVE-2018-1058
- CVE-2018-1053
- CVE-2017-15098
- CVE-2017-12172

#### Nginx 1.20.1

Nginx has been updated from 1.18 to 1.20.1. This new release includes significant performance improvements, bugfixes and a fix for CVE-2021-23017.

#### Nokogiri 1.12.3

Nokogiri has been updated from 1.11.1 to 1.12.3 to resolve the following CVEs:

- CVE-2019-20388
- CVE-2020-24977
- CVE-2021-3517
- CVE-2021-3518
- CVE-2021-3537
- CVE-2021-3541

#### NodeJS Runtime Removal

Supermarket has switched from a full installation of EOL NodeJS 0.10 to an embedded release bundled within Ruby. This resolves a large number of CVEs and reduces the overall attack surface.

#### Python Runtime Removal

With the removal of the full NodeJS runtime from Supermarket it is also no longer necessary to bundle Python 2.7 as part of Supermarket. This resolves multiple CVEs and reduces the overall attack surface.


