The Andmore project has the following release artifacts through it's process.

* Nightly
* Milestones
* Releases

The project follows the git-flow methodology for working with Git repositories to manage the releases.

![](http://websites-development.com/sites/default/files/git_branch_strategy.png)

The develop branch houses the main development code line, master contains stable code from milestones and releases.   A release branch represents a potential release to be be given to the public.  This could be a milestone or a official stable release.    When it is determined that a release branch is ready for public consumption it is merged to master and develop, and is tagged.

# Milestone Releases

There is a job on the Andmore Hudson Instance that can be used to release or re-release milestones.

https://hudson.eclipse.org/andmore/job/Andmore-Release/

This currently puts everything under the milestone directory by the release version parameter you enter.  The job is a parameterized build.  It takes the name of the release branch to deploy.  It will not run tests, and skips running find bugs reports as well.   It will copy the output to the andmore/milestone/$RELEASE_VERSION  directory, were $RELEASE_VERSION is the name of the release branch that was entered.

# Releases

Releases are official stable releases that anybody can use for daily use.  They will eventually also use the Release job.

# Composite Repositories

Eventually we'll have composite repositories so that as new milestones are released, people can use the composite repository to potentially roll back to prior releases if necessary.  More details to come.
