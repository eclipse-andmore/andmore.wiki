The Andmore project has the following release artifacts through it's process.

* Nightly
* Milestones
* Releases

The project follows the git-flow methodology for working with Git repositories to manage the releases.

![](http://betterexplained.com/wp-content/uploads/git/git_branch_strategy.png)

The develop branch houses the main development code line, master contains stable code from milestones and releases.   A release branch represents a potential release to be be given to the public.  This could be a milestone or a official stable release.    When it is determined that a release branch is ready for public consumption it is merged to master and develop, and is tagged.

# Milestone Releases

Procedure:

1. Start a new release branch (e.g. release/0.5-M4) using the GitFlow > Start Release action.
1. Publish the new release branch to the GitHub repository using the GitFlow > Publish Release action.
1. Trigger the [Andmore-Release](https://hudson.eclipse.org/andmore/job/Andmore-Release/) build job.  The job is a parameterized build.  It takes the name of the release branch to deploy.  It will not run tests, and skips running find bugs reports as well.  It will copy the output to the andmore/milestone/$RELEASE_VERSION  directory, were $RELEASE_VERSION is the name of the release branch that was entered.
1. Update the CHANGES.md file in the release branch.
1. Finish the release branch using the GitFlow > Finish Release action.  It will create a new tag (e.g. 0.5-M4) and it will merge the release branch into the master and develop branches.  All changes will be done only in the local repository.
1. Push the release tag and the master and develop branches to the GitHub repository.
1. Create a new release in the GitHub repository from the release tag.
1. Update the http://download.eclipse.org/andmore/latest composite update site with the new Andmore milestone.  This update site it registered in the [Eclipse Marketplace](https://marketplace.eclipse.org/content/andmore).
1. Update the Simultaneous Release with the new Andmore milestone.
1. Create new target milestone for the next milestone in Bugzilla.  Move all unresolved bugs from to the next milestone.

# Releases

Releases are official stable releases that anybody can use for daily use.  They will eventually also use the Release job.

# Composite Repositories

Eventually we'll have composite repositories so that as new milestones are released, people can use the composite repository to potentially roll back to prior releases if necessary.  More details to come.