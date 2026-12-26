# Design

## Context

Three meet in this repository: Pave writes, people read and say yes, and the clusters follow. A merge here is the first lock in front of production, and `platform-clusters/last-check` is the second.

The file for refunds in production exists as an example, 35 lines. The program that makes it was tried on the example apps: the same input gives the same letters. On 25 December a file in this form became running programs in a real cluster within seven seconds. On GitHub we tried the check `approval` with a workflow in the place of the App. Pave itself does not exist yet.

## Goals / Non-Goals

- **Goals:** whoever says yes sees everything that will change. Whoever asks a year later finds it.
- **Non-Goals:** what a file holds (`company-specs/cell-file`), who must say yes (`security-guardrails/approval`), how a cluster follows (`platform-clusters/delivery`), how calls are shared out (`platform-cli/releases`).

## Decisions

**A repository of its own.** In an app's repository its team can write. Here nobody can, so one look at the rights is enough. Looked at: a folder in each app, where a team could change production past Pave. And a branch for each environment: branches drift apart, and a merge between them carries more than anybody sees.

**Git holds the cell file and not OpenRiti's objects.** For refunds those are about 30 objects with more than 2,000 lines. Nobody would read them, and a second truth could hide there. The cell maker in the platform cluster makes them from the cell file (`platform-clusters/delivery`). Looked at: both side by side, as many do. Then somebody has to prove, each time, that the two say the same.

**A folder for each app, a file for each place.** So the history of one file is the story of one app in one place, and two apps never wait for each other's merge.

**Development and staging go the same way.** One way to write means one rule for main without an exception. It costs about a minute for each merge. Looked at: letting Pave write there directly. Then the rule needs a name that may go around it, and GitHub allows that for a whole branch, never for one folder. So the same name would open production.

**The yes counts for one difference.** A request that waited while the file changed is made again. `pave-approval` takes its check back by itself, so a broken Pave can't merge the old one. Looked at: letting GitHub merge what does not touch the same lines. It would bring back a version that somebody took out at night.

**GitHub's view of deployments is a window, not a lock.** Pave writes there how far a release is. GitHub's environments with their own approval are not used: they ask a fixed list of people, and know neither who wrote a change nor who is away.

**Dependabot never offers an image here** (`company-org/dependency-updates`). Its block for images would read the cell files and offer newer ones, past staging.

## Risks / Trade-offs

- [Somebody who controls Pave writes other settings, doors or copies] → They need the yes of an approver, and the page of `pave-approval` shows the difference from GitHub, not from Pave. Only the program itself has a second lock.
- [Everybody can read here which version runs, with which partner] → This is a demo with invented apps. At work the repository is private.
- [An owner of the organisation can switch the rule off] → The hourly check puts it back and tells Security (`company-org/github-settings`), and a change that is not Pave's is told within a minute. The check on the approval machine tells it, so also while Pave is down. Production still asks for the permit.
- [GitHub is down] → Nothing new goes out. What runs goes on, and one person can go back by hand.
- [Pave is down] → The two owners, one from Platform and one from Security, open and merge the file together, with the check and the permit of the approval machine. Nobody moves calls by steps then: the new version gets all of them once it is healthy (`platform-clusters/delivery`). Pave later finds a change that is not its own, and the record says why.
- [The view on GitHub says one thing and the file another] → The file and the run record count.

## Not tried yet

- One App opens the pull request, and another one sets the check that lets it in.
- `approval` that passes by itself for development and staging, once `repository.yml` is green, and how long that takes.
- The App `pave` writing in GitHub's view of deployments. It has the right (`company-org/settings/apps.yaml`).
- Two requests for the same app in the same second.
