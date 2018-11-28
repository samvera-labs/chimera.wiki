Scratch page to address issue [#1](https://github.com/samvera-labs/chimera/issues/1), "Determine how to collaboratively use GitHub branching and pull requests".  Once there's a consensus we will tighten up this page into a codified contributing guide.

#### Initial thoughts:

Developer's contributing to Chimera will follow a "Gitflow inspired" workflow which should be a fair representation of practices followed by the Samvera community for solution bundles and core components.  In a nutshell, this basically looks like developers working locally on topic branches, creating pull requests (PR's), then having commits in those PR's merged to master after a review process.

Specifically, developer's should understand and follow these principals of the workflow:
Keep topic branches close to master at all times (i.e. rebasing) to avoid costly merge problems during PR process
Unless creating a work in progress PR, try to ensure that the test suite and code quality checks are passing locally

