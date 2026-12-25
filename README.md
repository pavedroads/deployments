# platform-deployments

What runs where. One file for each app and environment, complete and readable. [Pave](https://github.com/pavedroads/platform-pave) writes them, a pull request for each change, and the history is the log. What it promises, and how far it is: [the spec](openspec/changes/write-down-what-runs/proposal.md), and [what is done and what is not](openspec/changes/write-down-what-runs/tasks.md).

For everybody who wants to know what runs, since when, and who agreed to it. Nobody needs a right for that.

## Read it in five minutes

`apps/<app>/<environment>.yaml` holds every value with which an app runs in `development`, `staging` or `production`. No file means that the app is not there. Previews of a pull request have none.

`<app>` is the app's own name, such as `payments`. It never changes, whatever its repository on GitHub is called.

```sh
git clone https://github.com/pavedroads/platform-deployments && cd platform-deployments
```

| You want to know | Type |
|---|---|
| what runs in production now | `grep -H '^version:' apps/*/production.yaml` |
| what will change when staging goes to production | `git diff --no-index apps/refunds/production.yaml apps/refunds/staging.yaml` |
| what ran at a certain minute, here 7 o'clock on 25 December 2026 | `git show "$(git rev-list -1 --before='2026-12-25T07:00:00Z' main)":apps/refunds/production.yaml` |
| every change of one app in production, with who asked and who agreed | `git log -p apps/refunds/production.yaml` |
| the last change at all | `git log -1 --stat` |

`record` names the run record that brought the version. `pave why <app>` shows it, from the question to the last step. `none` means that the owners brought it in without Pave: Pave was down, or it did not exist yet.

`version` says what should run. While a release moves its calls step by step, the version before still answers a part of them: `pave release status <app>` shows how many.

## Change something

Nobody writes here by hand, and GitHub refuses it. Every line comes from somewhere else:

| Line | Where it comes from |
|---|---|
| `version`, `image` | a merge into `main` of the app's own repository. Production: `pave release promote <app>`, and an approver says yes |
| `settings`, `copies`, `size`, `openTo`, `calls`, `uses`, `secrets`, `objectives` | `app.yaml` in the app's own repository. They arrive with its next version |
| the number behind a type, such as `api 3.1.0` | the version of the shared build that the app's `ci.yml` names (`versions.yaml` in [platform-golden-paths](https://github.com/pavedroads/platform-golden-paths)) |
| `paused` | `pave app pause` and `pave app resume`. While the line stands here, nothing starts that part |
| `record` | Pave counts it |

Going back needs no yes: `pave release rollback <app> --reason INC-209`.

A secret stands here by its name only. Its value never comes near Git.

## How a file gets here, and into the clusters

1. Pave opens a pull request that changes one file. The description says what was checked, who asked and who read the change.
2. The check `approval` comes from a program of its own, [`pave-approval`](https://github.com/pavedroads/security-guardrails). Development and staging pass by themselves. Production waits for a person.
3. Pave merges. The clusters fetch `main` every 30 seconds, and the cell maker of [platform-pave](https://github.com/pavedroads/platform-pave/tree/main/cells) turns the file into what OpenRiti runs.

Nothing here has a version or a package: `main` is what counts. Nothing here runs with a right to write.

**Not there yet:** the yes of a real person. So far invented people have said yes to production, and each merge says so with the word "rehearsal".

## The practice apps

`practice-letters` is there to try things out. Whatever we do with it disturbs no team.

The two before it, `practice-app` and `practice-caller`, ended on 25 December 2026. Nothing runs behind their files.

## Where the rest is written

[What this repository promises](openspec/changes/write-down-what-runs/proposal.md), [how](openspec/changes/write-down-what-runs/design.md), [what is done and what is not](openspec/changes/write-down-what-runs/tasks.md). The form of a file is the contract [`cell-file`](https://github.com/pavedroads/specs/tree/main/contracts/cell-file). Licence: [MIT](LICENSE).
