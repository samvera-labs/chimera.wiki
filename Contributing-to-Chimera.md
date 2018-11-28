Scratch page to address issue [#1](https://github.com/samvera-labs/chimera/issues/1), "Determine how to collaboratively use GitHub branching and pull requests".  Once there's a consensus we will tighten up this page into a codified contributing guide.

#### Initial thoughts:

Developer's contributing to Chimera will follow a "Gitflow inspired" workflow which should be a fair representation of practices followed by the Samvera community for solution bundles and core components.  In a nutshell, this basically looks like:
* Developer works locally on topic branches
* Developer pushes topic branch to Chimera repository
* Developer creates pull request (PR) from their branch against master
* Developer requests reviewers or mentions specific user or group to initiate a review
* Reviewers merge the commits in PR to master after a review process

For this to work smoothly developer's should understand and follow these principals of the workflow:
* Begin a topic branch from current master unless collaborating where work is already started in a branch.
* Keep topic branches close to master at all times (i.e. rebasing) to avoid costly merge problems during PR process.
* Unless creating a work in progress PR, try to ensure that the test suite and code quality checks are passing locally.
* Make sure you are engaging in the review process to keep the PR alive so that it doesn't fall behind - the longer it goes unmerged the more likely conflicts are going to occur.

#### Practices we should borrow from Samvera:

Maintain a good contributing document. This document is a start but [Hyrax commits theirs to the repo](https://github.com/samvera/hyrax/blob/master/.github/CONTRIBUTING.md).
