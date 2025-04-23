## To contribute code

1. Clone the repo.
2. Find an issue that isn't in progress.
3. Ask any questions (for clarification or explanation) on the issue, so that they can be seen. If it's code related tag [@blaise17](https://github.com/blaise17) or [@psi77](https://github.com/psi77). If it's requirements related tag [@joereddington](https://github.com/joereddington). Include your design choices and reasoning on the issue to make the PR process faster and easier.
4. **Remember you are not the target user**.
5. Make a branch of the format `<yourname>/issue#<issueno>/<description>` and move the issue to in progress, assigning yourself.
6. Make the code changes required INCLUDING TESTS. PRs without tests will not be approved.
7. Submit a PR to develop, including "Closes #<issueno>" in the description.
8. Make sure the checks pass, if they don't find out why and fix them.
9. Request a review from either [@blaise17](https://github.com/blaise17) or [@psi77](https://github.com/psi77) or both.
10. Make any required changes from reviews.
11. **Squash and merge** your PR into develop once it has been approved and has passed the checks. We use squash and merge here so that develop only ever contains working commits. 
12. Check the [staging deployment](https://equalitytime.github.io/teststaging) works as expected.
13. Rejoice. You've made the world a better place.


## To do a release
1. Create a PR from develop to master.
2. Make sure the checks pass, if they don't find out why and fix them.
3. Request a review from [@joereddington](https://github.com/joereddington) and either [@blaise17](https://github.com/blaise17) or [@psi77](https://github.com/psi77).
4. **Merge** the PR into master once it has been approved and has passed the checks. We use merge here so that master contains all the commits contained on develop.
5. Create a PR from master to develop to bring the stupid merge commit back and make develop up to date. 
6. Make sure the checks pass, if they don't find out why and fix them.
7. Request a review from either [@blaise17](https://github.com/blaise17) or [@psi77](https://github.com/psi77) or both.
8. **Merge** the PR into develop once it has been approved and has passed the checks. We use merge here so that develop knows it's up to date with master and has the same commit.
9. Check the [live deployment](https://equalitytime.github.io/ovfplayer) works as expected.
10. Rejoice. You've made the world a better place.
