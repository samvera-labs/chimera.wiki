Scratch page to address issue [#1](https://github.com/samvera-labs/chimera/issues/1), "Determine how to collaboratively use GitHub branching and pull requests".  Once there's a consensus we will tighten up this page into a codified contributing guide.

#### Initial thoughts:

Developer's contributing to Chimera will follow a "Gitflow inspired" workflow which should be a fair representation of practices followed by the Samvera community for solution bundles and core components. Anything we do the same as the community makes it that much easier to work in both the Chimera project and Samvera sprints without having to readjust. In a nutshell, this basically looks like:
* Developer works locally on topic branches
* Developer pushes topic branch to Chimera repository
* Developer creates pull request (PR) from their branch against master
* Developer requests reviewers or mentions specific user or group to initiate a review
* Reviewers merge the commits in PR to master after a review process

For this to work smoothly developer's should understand and follow these principals of the workflow:
* Begin a topic branch from current master unless collaborating where work is already started in a branch.
* Keep topic branches close to master at all times (i.e. rebasing) to avoid costly merge problems during PR process.
* Unless creating a work in progress PR, try to ensure that the test suite and code quality checks are passing locally.
* Follow the PR template so that the reviewer has everything needed to effectively review; also ensures there is good requirements tracing (i.e. references to issue numbers)
* Make sure you are engaging in the review process to keep the PR alive so that it doesn't fall behind - the longer it goes unmerged the more likely conflicts are going to occur.

#### Practices we should borrow from Samvera:

* Maintain a good contributing document. This document is a start but [Hyrax commits theirs to the repo](https://github.com/samvera/hyrax/blob/master/.github/CONTRIBUTING.md).
* Maintain a template that is filled in when PR is created. The one [Hyrax maintains](https://github.com/samvera/hyrax/blob/master/.github/PULL_REQUEST_TEMPLATE.md) is good.
* Similarly, we can also ensure good requirements and consistent issues using a template like the [one in Hyrax](https://github.com/samvera/hyrax/blob/master/.github/ISSUE_TEMPLATE.md).
