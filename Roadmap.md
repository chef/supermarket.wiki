Here is a rough roadmap that corresponds to the main outcomes we hope to achieve
through improving the Chef community experience:

- Better facilitation for signing and managing Contribor License Agreements (CLA). :heavy_check_mark: 
- Storing community member information and presenting it in a more user friendly and manageable way. :heavy_check_mark: 
- Establishing a low barrier to entry for individuals to contribute and improve the community experience. :heavy_check_mark: 
- Improving the Cookbooks API to provide more relevant information about individual cookbooks. :heavy_check_mark: 
- Chef Server cookbook API. :heavy_check_mark: 
- Dependency API. :heavy_check_mark: 
- Incorporating other community tools like knife plugins, ohai plugins, and chef tools.
- Improving Cookbook ratings using automatic multi-factor metascore instead of voting.

-----

Here is a canonical and more detailed roadmap for each milestone starting with milestone 4. 

## Milestone 4

Goals:

- Add the ability for Supermarket users to add (and delete) Chef tools. Chef tools being:
  - knife plugins
  - ohai plugins
  - chef packages (ridley, berkshelf, meez)
- Expand upon search to make chef tools searchable along with cookbooks and users.
  - Context sensitive search based on current page
  - Faceted search interface for selecting search by cookbook, chef tool or person
- Improving Curry to:
  - Be less chatty
  - Be able to evaluate all pull requests on a repo when a repo is added or when trigger within the interface
