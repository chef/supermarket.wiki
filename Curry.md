Curry is the part of Supermarket that watches and evaluates pull requests on GitHub repositories. It helps automate the process of checking to see if contributors to Chef Software Inc.'s open source projects are authorized to do so. A user is authorized to contribute if they have signed the ICLA or are part of their company's CCLA signature.

Supermarket admins can add repositories for Curry to watch. This is accessed via the drop down menu nav in the upper right corner of the user interface.

Curry subscribes to repositories on GitHub in order to determine if any committers in a pull request are authorized to contribute. By adding a repository, Curry will be notified whenever a pull request is opened or updated. Curry will then leave a comment with the list of committers who are not authorized to contribute and need to sign a CLA. If all is well, Curry will add a label to the pull request letting you know all committers have signed a CLA.

When a repository is added, Curry will evaluate and annotate all existing open pull requests on the repository. Evaluating an existing repository will do the same.

Whenever a user on Supermarket becomes authorized to contribute, Curry checks if that user has any open pull requests on the repositories that Curry subscribes to. If that person is a committer on any open pull requests, Curry will re-evaluate those pull requests.

If a committer in a pull request does not have a verified email address, Curry will leave a comment on the pull request stating so. At that point, that committer will need to be manually verified.

[![Curry Actions](http://imgh.us/curry_actions.svg)](http://imgh.us/curry_actions.svg)