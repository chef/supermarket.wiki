
## Bug Fixes

- Fixed the `/search` API endpoint to properly return the `total` number of cookbooks when the result has been paginated.

## Enhancements

### GitHub Enterprise Support

Supermarket can now be setup to use a corporate GitHub Enterprise installation in user profiles and when performing cookbook quality metrics scans instead of github.com. To enable this you can set new Supermarket attributes for the GitHub URL and authentication options:

* `default['supermarket']['github_enterprise_url']`
* `default['supermarket']['github_client_option_authorize_url']`
* `default['supermarket']['github_client_option_site']`
* `default['supermarket']['github_client_option_access_token_url']`

### Maintenance Message Banner Support

Supermarket now supports setting a text string that will be displayed on login for all users. This is a great way to announce regulatory security requirements or communicate planned maintenance windows. The content of the text can be set with the `default['supermarket']['announcement_text']` attribute.

## Security

### Sidekiq 6.3.1

The Sidekiq job queueing engine used to run cookbook quality evaluation jobs has been updated from 4.2.10 to 6.3.1 in order to resolve CVE-2021-30151.

### Redis 6.2.6

The Redis database used for queueing quality metrics jobs has been updated from 6.2.5 to 6.2.6 to resolve the following CVEs:

- CVE-2021-41099
- CVE-2021-32762
- CVE-2021-32687
- CVE-2021-32675
- CVE-2021-32672
- CVE-2021-32628
- CVE-2021-32627
- CVE-2021-32626

### ca-certs 10-26-2021

The bundled ca-certs file has been updated to the 10-26-2021 release which includes 3 new CA certs.

### Supermarket User

The `supermarket` user account that runs Supermarket is now created as a system account without a working shell for added security.