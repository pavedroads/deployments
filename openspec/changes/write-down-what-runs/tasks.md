# Tasks

## 1. Prove first how GitHub behaves

- [x] 1.1 Together with task 1.1 of `security-guardrails`: in a test repository one App opens a pull request, and a second one sets `approval`. The test merges without the check and is refused, then with it, and it goes
  - Seen on 25 December, here and not in a test repository: as long as `approval` was missing, GitHub refused seven ways into `main`, for an owner and for the App `pave` alike. With the check of `pave-approval` Pave merged.
- [ ] 1.2 Together with task 1.4 of `security-guardrails`: a workflow sets a check with the same name. The test shows that GitHub still refuses the merge. If GitHub accepts it, stop here and tell Security
  - Seen on 25 December: a status called `approval` that an owner set by hand did not count, and GitHub refused the merge three times. Open: the same from a workflow.
- [x] 1.3 Together with task 1.4 of `platform-cli`: with the right that `company-org/settings/apps.yaml` gives it, the App `pave` writes under way, live and failed for one commit into GitHub's view of deployments. The test reads the same back
  - Seen on 25 December, read back from GitHub for one commit of `refunds` (177444c): under way and live in staging, under way and failed in production.
- [ ] 1.4 Measure the time from a merge in an app to a merged file for development, 20 times, with our own check `repository.yml` in between, because `approval` waits for it. Done when the slowest one is compared with two minutes. If it is slower, `platform-cli/github-link` asks more often after a merge
  - Open: not measured twenty times yet.

## 2. The repository

- [ ] 2.1 README, licence, the check that every repository has (`platform-workflows/app-build`), and the rule for main. The test tries to write with the account of an engineer, an approver, somebody from Platform and a workflow, and all four are refused
  - Seen on 25 December: README, licence, check and rule are there, and GitHub refused an owner and the App `pave` each way of writing to `main`. Open: the same as an engineer, an approver and somebody from Platform. They are invented, and have no account on GitHub.
- [x] 2.2 No block for images in the settings of Dependabot here. A check shows that the file from `company-org/dependency-updates` leaves it out
  - Seen on 25 December: the file here names our pipeline and nothing else. A test in `platform-cli` adds the block for images, and sees Pave take it out again.
- [ ] 2.3 The files of the five example apps for all three places, made by Pave. The test makes them twice and compares them letter for letter, also with the example of refunds
  - Open: Pave made the files of all five apps for all three places. Nobody has made them twice, or compared them with the example.
- [ ] 2.4 A change that is not Pave's, together with task 7.2 of `platform-clusters`. In the test an owner switches the rule off and changes a file, and Security knows it within a minute, also while Pave is off
  - Open: not tried here yet.
- [ ] 2.5 A pull request that takes a file out. The test tries it with and without `pave app retire`, and sees that only the first is merged
  - Open: a request that takes files out without `pave app retire` waits for a yes, as it should. Nobody has retired an app with the command here yet.

## 3. The request

- [ ] 3.1 Title, person, difference and what Pave checked. The test asks for refunds v1.1.0 and compares the request with the one in the story
  - Open: each request says who asked, what changes and what was checked. Nobody has compared the one of refunds v1.1.0 with the story.
- [ ] 3.2 The lines that a merge leaves in Git. The test reads them back from the history and finds all four. It also reads there which two versions were healthy last, without asking Pave
  - Seen on 25 December: the merge of refunds v1.1.0 names who asked, who agreed, the image and the run record. Open: a test that reads them, and the two versions that were healthy last.
- [ ] 3.3 A request that got old. The test makes one with a yes, then goes back to an older version. Within a minute the check is gone, also while Pave is off. Then Pave closes the request, and makes a new one that waits for its own yes
  - Open: tested in `security-guardrails`, where a file that changed on `main` meanwhile ends the yes. Not seen here yet.
- [ ] 3.4 Going back, once by a person and once by a release that does worse. The test sees that nobody is asked, and that the file names the old version within two minutes. A practice app changes its file for production without a person. The same request for refunds waits, and so does a new image of the practice app
  - Seen on 25 December: refunds v1.2.0 did worse and went back by itself. Nobody was asked, and its file named v1.1.0 again a minute later. Open: a person who goes back, and the practice app that needs nobody in production.
- [ ] 3.5 Development and staging pass by themselves. The test sees one image from `main` pass. It is refused with an image from another branch, with the image of another app, from a fork, and when somebody else than Pave opened it
  - Seen on 25 December: an image from `main` passes by itself. Open: the four that have to be refused are tested in `security-guardrails`, and nobody has tried them here.
- [x] 3.6 GitHub's view. The test follows one release and sees under way at 10%, live only after the last step, and failed when it goes back
  - Seen on 25 December, read back from GitHub: refunds v1.1.0 was under way at 10, at 50 and at 100 of 100 calls, and live half an hour after the last step. v1.2.0 was under way at 10 and failed when it went back.

## 4. Reading it later, and the bad day

- [ ] 4.1 A page on how to read this repository: what runs now, what ran on a given night, what differs between staging and production. Each command on the page is run by the nightly test of `company-handbook/pages`
  - Open: the page is the README, and each line in it was typed on 25 December in a fresh clone. The nightly test of the handbook does not run them.
- [ ] 4.2 A drill without Pave: the two owners bring in a fix for payouts. The test sees `record: none` in the file and both names in the history, that production asked for the permit, that Security heard of it within a minute, and that the fix got all calls once it was healthy. While there is one real person, that one plays both and the record says so
  - Open: not played yet.
- [ ] 4.3 One whole release of refunds with both locks. Then the same with a missing yes and with a missing permit, and see that each lock holds alone
  - Seen on 25 December: refunds went to production with both locks, and an image that nobody had said yes to did not start there. Open: the same with a yes and without a permit.
