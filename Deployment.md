The Supermarket cookbook [lives in its own repo]
(https://github.com/opscode-cookbooks/supermarket).

## Deploying with Chef

1. Clone the Supermarket cookbook.

  ```
  $ git clone https://github.com/opscode-cookbooks/supermarket.git
  ```

1. Upload the supermarket cookbook to your Chef server.

  ```
  $ knife cookbook upload supermarket -o path-to-supermarket-chef-repo
  ```

1. Bootstrap a server as a new node.

  ```
  $ knife bootstrap someserver.com -u some-user -N some-node
  ```

1. Change the defaults in `chef/data_bags/apps/supermarket.json` and upload this databag to your Chef server.

  ```
  $ knife data bag from file apps path-to-supermarket-repo/chef/data_bags
  ```

1. Add the supermarket cookbook to your newly bootstraped nodes run list.

  ```
  $ knife node run_list add some-node 'recipe[supermarket]'
  ```

1. Override any default attributes found in
   `chef/cookbooks/supermarket/attributes/default.rb` in a role or environment as
   needed.

1. SSH into your node and run `chef-client` this will deploy supermarket.

  ```
  $ ssh some-user@someserver.com
  $ chef-client
  ```