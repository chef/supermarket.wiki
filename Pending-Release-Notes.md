
## Bug Fixes

- Fixed the `/search` API endpoint to properly return the `total` number of cookbooks when the result has been paginated.

## Enhancements

### GitHub Enterprise Support

### Maintenance Message Banner Support

### Improved Policyfiles Visibility in Cookbooks

Supermarket cookbook pages now display instructions for using cookbooks with Policyfiles by default instead of Berkshelf. We believe all users should migrate to managing cookbooks and dependencies with Policyfiles, and making this behavior the default makes that more apparent.

## Packaging

## Security

### Sidekiq 6.3.1

The Sidekiq job queueing engine used to run cookbook quality evaluation jobs has been updated from 4.2.10 to 6.3.1 in order to resolve CVE-2021-30151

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