This page stores work in-progress release notes for Supermarket

## Supermarket 3.5.x

### Bug Fixes

- Updated the Octokit gem for interacting with GitHub to avoid deprecation e-mails from GitHub and failures running cookbook quality metrics after September 8th, 2021.
- Many dead links throughout Supermarket have been fixed.
- Links to the EOL `botbotirc` service have been removed.

### Enhancements

- Product names in Supermarket have been updated to match current product names and references to EOL products have been removed.
- Deprecated cookbooks will now show at the bottom of search results.
- Links to EOL Chef Provisioning drivers have been removed from the Tools tab.
- Error messages have been improved when some, but not all of the required S3 environmental variables are set.
- The preset list of platforms in search filters has been updated to include only common platforms.
- Users are now prompted to confirm when removing themselves as collaborators from cookbooks.

### Packaging

#### Ubuntu 16.04 Removal

Supermarket packages are no longer produced for Ubuntu 16.04, which went EOL April 2021.

#### RPM Package Digests

The file digest in Chef Infra Server RPM packages has been updated from MD5 to SHA256 to prevent failures installing on some FIPS-enabled systems.

#### Ubuntu FIPS Support

Our Ubuntu packages are now FIPS compliant for all your FedRAMP needs.

#### RHEL 8 Packages

We improved our RHEL 8 packages with additional RHEL 8 optimizations and EL8 in the filename.

### Security

#### Content Security Policy

Supermarket now includes Content Security Policy HTTP response headers for improved security to reduce the change of cross-site scripting attacks.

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

#### OpenResty 1.19.9.1

Supermarket's Nginx 1.18 webserver has been replaced with OpenResty 1.19.9.1. OpenResty is an Nginx based web server offering additional modules and is used by the Chef Infra Server. This new release includes significant performance improvements, bug fixes, and a fix for CVE-2021-23017.

#### Curl 7.77

Curl has been updated from 7.75 to 7.77 to resolve the following CVEs:

- CVE-2021-22897
- CVE-2021-22898
- CVE-2021-22901
- CVE-2021-22922
- CVE-2021-22923
- CVE-2021-22924
- CVE-2021-22925
- CVE-2021-22926

#### Redis 6.2.5

Redis has been updated from 3.0.7 to 6.2.5. This new release includes significant new capabilities and also resolves the following CVEs:

- CVE-2021-32761
- CVE-2021-3470
- CVE-2020-14147
- CVE-2019-10193
- CVE-2019-10192
- CVE-2018-12453
- CVE-2018-12326
- CVE-2018-11219
- CVE-2018-11218
- CVE-2016-10517

#### NodeJS Runtime Removal

Supermarket has switched from a full installation of EOL NodeJS 0.10.35 to an embedded release bundled within Ruby. This resolves a large number of CVEs and reduces the overall attack surface.

#### Python Runtime Removal

With the removal of the full NodeJS runtime from Supermarket, it is also no longer necessary to bundle Python 2.7 as part of Supermarket. This resolves multiple CVEs and reduces the overall attack surface.

