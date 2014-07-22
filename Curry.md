Curry is the part of Supermarket that watches and evaluates pull requests on GitHub repositories. It helps automate the process of checking to see if contributors to Chef Software Inc.'s open source projects are authorized to do so. A user is authorized to contribute if they have signed the ICLA or are part of their company's CCLA signature.

Supermarket admins can add GitHub repositories for Curry to watch. This is accessed via the drop down menu nav in the upper right corner of the user interface.

For each repository it watches, Curry subscribes to "pull_request" events in the repository's PubSubHubbub hub.
Whenever a pull request is opened or updated, GitHub sends Supermarket a request with basic information regarding the action. Curry processes the action by first checking to see if all commit authors on the Pull Request are authorized to contribute. If so, Curry adds a label to the Pull Request indicating as much. Otherwise, Curry leaves a comment with the list of commit authors who are not authorized to contribute and a link to information on Chef Software, Inc.'s CLA.

When a repository is added, Curry will evaluate and annotate all existing open pull requests on the repository. Evaluating an existing repository will do the same.

Whenever a user on Supermarket becomes authorized to contribute, Curry checks if that user has any open pull requests on the repositories that Curry subscribes to. If that person is a committer on any open pull requests, Curry will re-evaluate those pull requests.

If a committer in a pull request does not have a verified email address, Curry will leave a comment on the pull request stating so. At that point, that committer will need to be manually verified.

## Diagram

Below is a diagram in mind map form of Curry's decision-making process. The raw mind map can be found [in Trello](https://trello.com/c/PeJhrjVC).

[![Curry Actions](http://imgh.us/curry_actions.svg)](http://imgh.us/curry_actions.svg)