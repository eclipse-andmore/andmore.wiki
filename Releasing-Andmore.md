The Andmore project has the following release artifacts through it's process.

* Nightly
* Milestones
* Releases

The project follows the git-flow methodology for working with Git repositories to manage the releases.

![](http://websites-development.com/sites/default/files/git_branch_strategy.png)

The develop branch houses the main development code line, master contains stable code from milestones and releases.   A release branch represents a potential release to be be given to the public.  This could be a milestone or a official stable release.    When it is determined that a release branch is ready for public consumption it is merged to master and develop, and is tagged.
