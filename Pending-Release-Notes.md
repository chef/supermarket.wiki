
## Bug Fixes
- Updated content security policy to allow script and style from google analytics [#2649](https://github.com/chef/supermarket/pull/2649) ([RajeshPaul38](https://github.com/RajeshPaul38))

## Enhancements
- Supermarket now ships with a toggle for enabling/disabling protection from host header attacks [#2684](https://github.com/chef/supermarket/pull/2684) ([RajeshPaul38](https://github.com/RajeshPaul38)).
- Cookstyle settings now have Chef/Security and InSpec/Deprecation cops enabled for checks [#2575](https://github.com/chef/supermarket/pull/2575) ([tas50](https://github.com/tas50)) 

## Packaging
- We now have a habitat package for the rails supermarket app, the sidekiq worker as well as wrapped versions of (core/) nginx, redis and postgresql with templating/defaults for supermarket [#2453](https://github.com/chef/supermarket/pull/2453) ([saghoshprogress](https://github.com/saghoshprogress)) 
- Docs update for upgrading to version 5.0 [#2626](https://github.com/chef/supermarket/pull/2626) ([RajeshPaul38](https://github.com/RajeshPaul38)) 
- Remove unused git dependency [#2429](https://github.com/chef/supermarket/pull/2429) ([dheerajd-msys](https://github.com/dheerajd-msys)) 
- Removed unused supported platforms metric [#2576](https://github.com/chef/supermarket/pull/2576) ([pratixha](https://github.com/pratixha)) 

## Security
- The following version upgrades are now live with this release of Supermarket
    - honeycomb-beeline from 2.8.2 to 2.10.0 in /src/supermarket [#2685](https://github.com/chef/supermarket/pull/2685)
    - karma devDependencies updated [#2663](https://github.com/chef/supermarket/pull/2663) ([pratixha](https://github.com/pratixha)) 
    - puma from 5.6.2 to 5.6.4 in /src/supermarket [#2665](https://github.com/chef/supermarket/pull/2665)
    - mixlib-shellout from 3.2.5 to 3.2.6 in /src/supermarket/engines/fieri [#2666](https://github.com/chef/supermarket/pull/2666) 
    - pg from 1.3.4 to 1.3.5 in /src/supermarket [#2667](https://github.com/chef/supermarket/pull/2667) ([dependabot[bot]]
    - rails from 6.1.4.6 to 6.1.5 in /src/supermarket/engines/fieri [#2641](https://github.com/chef/supermarket/pull/2641) 
    - honeycomb-beeline from 2.8.2 to 2.9.0 in /src/supermarket [#2661](https://github.com/chef/supermarket/pull/2661) 
    - aws-sdk-s3 from 1.112.0 to 1.113.0 in /src/supermarket [#2624](https://github.com/chef/supermarket/pull/2624)

