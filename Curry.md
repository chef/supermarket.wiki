# Curry Notes and Findings

:sparkles:

[Flow diagram of the process.](https://docs.google.com/drawings/d/1IAmkSYxzNm_x9p86pFgxcBsTdyrFfPGa6nUBOZfv5Sk/edit?usp=sharing) <- __Read this first before continuing please.__

* We will want to [create a hook](http://developer.github.com/v3/repos/hooks/#create-a-hook) for each repository that needs to get hit up when a PR is opened - we talked about setting these in ENV variables or creating and interface for managing them
* [GitHub has some awesome docs on using hooks with JSON or PubSubHubbub.](http://developer.github.com/v3/repos/hooks/) - we will want to pick one or the other - probably JSON
* [RequestBin is a solid way to test out HTTP requests.](http://requestb.in/)
* We can probably use [FakeWeb](https://github.com/chrisk/fakeweb) with tests for the posting comments to a PR
* We should consider opening a PR to add Supermarket to the list of GitHub Services: https://github.com/github/github-services & https://github.com/github/github-services/blob/master/CONTRIBUTING.md

## Options for Hearing from GitHub

The two options for hearing from GitHub are either receiving PUT requests from GitHub or using PubSubHubbub.

### JSON

#### To Create a Hook

Creating a hook is fairly simple, awww yeah.

`POST /repos/:owner/:repo/hooks`

Example of JSON that gets sent in the POST to GitHub.

``` json
{
  "name": "web",
  "active": true,
  "events": [
    "push",
    "pull_request"
  ],
  "config": {
    "url": "http://supermarket.getchef.com/monster",
    "content_type": "json"
  }
}
```

Example response from GitHub on successful creation of the hook:

``` text
Status: 201 Created
Location: https://api.github.com/repos/user/repo/hooks/1
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4999
```
``` json
{
  "url": "https://api.github.com/repos/octocat/Hello-World/hooks/1",
  "updated_at": "2011-09-06T20:39:23Z",
  "created_at": "2011-09-06T17:26:27Z",
  "name": "web",
  "events": [
    "push",
    "pull_request"
  ],
  "active": true,
  "config": {
    "url": "http://example.com",
    "content_type": "json"
  },
  "id": 1
}
```

#### To Test Hooks

`POST /repos/:owner/:repo/hooks/:id/tests`

### PubSubHubbub

PubSubHubbub is a technology that I have not spend much time with. I think creating an API end point to receive the PR JSON POST updates from GitHub makes the most sense.

We can expect the hubbub post from GitHub to look something like [their payload response for hooks](https://help.github.com/articles/post-receive-hooks):

``` text
{
  :before     => before,
  :after      => after,
  :ref        => ref,
  :commits    => [{
    :id        => commit.id,
    :message   => commit.message,
    :timestamp => commit.committed_date.xmlschema,
    :url       => commit_url,
    :added     => array_of_added_paths,
    :removed   => array_of_removed_paths,
    :modified  => array_of_modified_paths,
    :author    => {
      :name  => commit.author.name,
      :email => commit.author.email
    }
  }],
  :repository => {
    :name        => repository.name,
    :url         => repo_url,
    :pledgie     => repository.pledgie.id,
    :description => repository.description,
    :homepage    => repository.homepage,
    :watchers    => repository.watchers.size,
    :forks       => repository.forks.size,
    :private     => repository.private?,
    :owner => {
      :name  => repository.owner.login,
      :email => repository.owner.email
    }
  }
}
```

## Approach

1. To start things off, I think we want to spec out creating a hook with GitHub with a PUT request to GitHub. We can then build out that functionality.
1. After that, we can spec out and develop the end point for when GitHub hits up supermarket about a PR being updated.
1. We will then want to handle checking the users in the PR.
1. Based on the user's CLA verification status, we will interact with the Pull Request on GitHub by leaving a comment or interfacing with the the PR interface.
1. Need to handle updating a PR when all of the contributors have signed a CLA
1. Spec out opening a JIRA ticket and managing that.
1. Create solution for managing the repos and JIRA projects that are all hooked up

## Unknowns, Questions & Needs

* What repositories will Super Market need to create hooks for? Will the list change often? Would an interface for managing them make sense?
* Need JIRA credentials and projects to mess around with