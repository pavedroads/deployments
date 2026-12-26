# Proposal

## Why

Somebody has to be able to say, at any time, what runs in production and who agreed to it. Without one place for it, the answer is spread over GitHub, OpenRiti and people's heads. This repository is that place, and also the one where a yes counts.

## What Changes

- One file for each app and each place, with every value that is true there
- Only Pave can write here, and everybody can read
- Every change is a pull request that Pave opens and merges. For production a person says yes in between
- The difference in the pull request is all that will change
- Going back passes at once
- The history of a file is the log: who asked, who agreed, which image, which run record
- GitHub's view of deployments shows how far a release is

## Capabilities

### New Capabilities

- `cells`: which files are here, who can write them, what the history tells, how a file ends
- `change-by-request`: how something changes here, what the request shows, when it counts, how going back passes

### Modified Capabilities

None. This is the first change.

## Impact

- `platform-cli/releases` and `platform-cli/github-link` write here. `platform-clusters/delivery` follows it. `security-guardrails/approval` sets the check.
- It leans on `company-specs/cell-file` for the form of a file and on `company-org/github-settings` for the rule on main and the rights of the App `pave`.
- Nobody in a team works in this repository. They read it, and change `app.yaml`.
- Public in the demo, private at work.
