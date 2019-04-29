Configuring GitHub branch policies

Reference:
- https://help.github.com/en/articles/configuring-protected-branches

- master is the latest release. No one makes direct commits to master. Only "release branches" get merged into master. Merges into master, release, and development branches are only completed via pull requests.
- "Release branches" are birthed from development, and are tagged after creation.
- development is the source of truth of what developers make pull requests to, via "feature/bug fix branches"
- "feature/bug fix branches" are created by the individuals, and they're to include the minimal amount of changes in order to accomplish their goal
- Pull requests are made to merge one branch into the other, e.g. a feature branch into development. They can have various requirements, like
  1. all tests must pass before one can be completed, and/or
  2. a minimum amount of reviewers must approve the pull request before one can be completed.

The typical flow of things is:
1. A feature/bug fix user story is created as a GitHub issue with a unique id
2. A feature/bug fix branch is created locally using a naming convention prefixed with the issue id
3. Work is done to the branch, and once done, is submitted as a pull request into development for testing/review
4. Reviewers perform code review and test the code. If they find bugs, they can leave comments in the pull request for the requester to fix/resolve
5. Once everything is good to go, the reviewer can approve/complete the pull request
6. When completing pull requests into development, you typically "squash merge" the commit and delete the branch afterward
   - However, when completing pull requests into master, or other feature branches, they are not squashed. Also, release branches are not deleted.

Changelog:
* Added branch policy to master and development branches
* Added members to organization
* Added the "A Team"
    Changed permissions from Read to Write
* How to add repo permissions to team:
    Go to https://github.com/orgs/centennialarts/teams/a-team/repositories
    Add repo
    Change permission from Read to Write of the repo that was just added to the team
* Added members to "A Team"
* Created issues and assigned members to issues