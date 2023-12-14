## Improvements

- Added support for Google Tag Manager. You can now set a Google Tag Manager container ID to manage Google Tags on Supermarket. ([#3187](https://github.com/chef/supermarket/pull/3187))
- Added support for OneTrust cookie consent so you can display a cookie consent notification on Supermarket. ([#3187](https://github.com/chef/supermarket/pull/3187))
- Updated logo and favicon to use Progress Chef branding. ([#3186](https://github.com/chef/supermarket/pull/3186))
- Updated footer to include links to Privacy Policy & Cookie Policy. ([#3186](https://github.com/chef/supermarket/pull/3186))

## Breaking changes

If you've been using a Google Analytics ID to track activity on Supermarket, you must now set `default['supermarket']['enable_gtag']` to `'true'`. For more information, see the [Supermarket configuration documentation](https://docs.chef.io/supermarket/config_rb_supermarket/). 