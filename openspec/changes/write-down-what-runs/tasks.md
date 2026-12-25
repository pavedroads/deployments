# Tasks

## 1. Prove first how GitHub behaves

- [ ] 1.1 Together with task 1.1 of `guardrails`: in a test repository one App opens a pull request, and a second one sets `approval`. The test merges without the check and is refused, then with it, and it goes
- [ ] 1.2 Together with task 1.4 of `guardrails`: a workflow sets a check with the same name. The test shows that GitHub still refuses the merge. If GitHub accepts it, stop here and tell Security
- [x] 1.3 Together with task 1.4 of `pave`: with the right that `org/settings/apps.yaml` gives it, the App `pave` writes under way, live and failed for one commit into GitHub's view of deployments. The test reads the same back
- [ ] 1.4 Measure the time from a merge in an app to a merged file for development, 20 times, with our own check `repository.yml` in between, because `approval` waits for it. Done when the slowest one is compared with two minutes. If it is slower, `pave/github-link` asks more often after a merge

## 2. The repository

- [ ] 2.1 README, licence, the check that every repository has (`workflows/app-build`), and the rule for main. The test tries to write with the account of an engineer, an approver, somebody from Platform and a workflow, and all four are refused
- [ ] 2.2 No block for images in the settings of Dependabot here. A check shows that the file from `org/dependency-updates` leaves it out
- [ ] 2.3 The files of the five example apps for all three places, made by Pave. The test makes them twice and compares them letter for letter, also with the example of refunds
- [ ] 2.4 A change that is not Pave's, together with task 7.2 of `clusters`. In the test an owner switches the rule off and changes a file, and Security knows it within a minute, also while Pave is off
- [ ] 2.5 A pull request that takes a file out. The test tries it with and without `pave app retire`, and sees that only the first is merged

## 3. The request

- [ ] 3.1 Title, person, difference and what Pave checked. The test asks for refunds v1.1.0 and compares the request with the one in the story
- [ ] 3.2 The lines that a merge leaves in Git. The test reads them back from the history and finds all four. It also reads there which two versions were healthy last, without asking Pave
- [ ] 3.3 A request that got old. The test makes one with a yes, then goes back to an older version. Within a minute the check is gone, also while Pave is off. Then Pave closes the request, and makes a new one that waits for its own yes
- [ ] 3.4 Going back, once by a person and once by a release that does worse. The test sees that nobody is asked, and that the file names the old version within two minutes. A practice app changes its file for production without a person. The same request for refunds waits, and so does a new image of the practice app
- [ ] 3.5 Development and staging pass by themselves. The test sees one image from `main` pass. It is refused with an image from another branch, with the image of another app, from a fork, and when somebody else than Pave opened it
- [ ] 3.6 GitHub's view. The test follows one release and sees under way at 10%, live only after the last step, and failed when it goes back

## 4. Reading it later, and the bad day

- [ ] 4.1 A page on how to read this repository: what runs now, what ran on a given night, what differs between staging and production. Each command on the page is run by the nightly test of `handbook/pages`
- [ ] 4.2 A drill without Pave: the two owners bring in a fix for payouts. The test sees `record: none` in the file and both names in the history, that production asked for the permit, that Security heard of it within a minute, and that the fix got all calls once it was healthy. While there is one real person, that one plays both and the record says so
- [ ] 4.3 One whole release of refunds with both locks. Then the same with a missing yes and with a missing permit, and see that each lock holds alone
