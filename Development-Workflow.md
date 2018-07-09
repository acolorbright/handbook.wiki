* Production branch is `master`, with branch protection on
* When starting on an issue, assign it to yourself if it is not already assigned to you. Then create a branch from `master` with name starting with issue number, e.g. `402-search`
* Push work to same branch on origin
* Open a pull request against `master`. [Include "Closes #[issue number]" in the description to link the PR to the issue](https://help.github.com/articles/closing-issues-using-keywords/).
* If the PR is not immediately ready for review, add `[WIP]` to the start of the name
* Use [Heroku review apps](https://devcenter.heroku.com/articles/github-integration-review-apps) where it makes sense for the project
* When the PR is ready for review, request a review from a team member
* The PR must pass [[Continuous-Integration]] and code review
* The reviewer should review the PR and either approve or request changes via comments. The reviewer should not update the PR directly themselves.
* Developer should make any requested changes (or discuss), then notify the reviewer that the PR has been updated so that they can review the updates.
* Once the reviewer has approved the PR, it is up to the developer to merge the PR.
* You might like to read more about how we approach automated [Testing](https://github.com/acolorbright/handbook/wiki/Tests).