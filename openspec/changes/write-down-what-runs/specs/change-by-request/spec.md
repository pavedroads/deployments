# Spec Delta

## Purpose

How something changes in production: one pull request, opened and merged by Pave, with a yes in between.

## ADDED Requirements

### Requirement: One request shows all that will change

Every change to production SHALL be one pull request that Pave opens for whoever asked, and it changes one file. The difference in it SHALL be all that changes. Above it Pave SHALL write what it checked (`platform-pave/releases`): healthy in staging, who read each change, what Porthos says, how much may still fail, and whether the apps it calls let it in. A change of two apps is two requests, the called app first.

#### Scenario: Leila asks for v1.1.0

- **WHEN** Leila types `pave release promote refunds`
- **THEN** there is a pull request "Release refunds v1.1.0 to production" that changes only `apps/refunds/production.yaml`
- **AND** it shows Sofia the version, the image, `REFUND_WINDOW_DAYS` from 90 to 120, and the copies of `api` from 2 to 3

### Requirement: No merge without the check, for anybody

GitHub SHALL merge a pull request here only with the check `approval`, set by the App `pave-approval` on exactly this commit. Pave can't set it, and nobody may go around it. Who has to say yes: `security-guardrails/approval`.

#### Scenario: Sofia says yes

- **WHEN** Sofia gives the second factor on the page of `pave-approval`
- **THEN** Pave merges, and leaves in Git: "Asked by Leila Haddad. Read and approved by Sofia Marques. Image sha256:9f2c61d4…e07b. Run record R-1077."

#### Scenario: Somebody holds Pave

- **WHEN** somebody who controls Pave tries to merge a request for an image of their own
- **THEN** GitHub refuses: `approval` is missing

### Requirement: An old request never wins

A yes SHALL count for the file as it was when the request was made. When it changes, `pave-approval` SHALL take its check back within a minute, and Pave SHALL close the request and make a new one, which needs its own yes. One app has one open request for production at a time.

#### Scenario: A night in between

- **WHEN** a request on top of v1.2.0 waits, and Chloe goes back to v1.1.0 at 03:12
- **THEN** that request is closed, and a new one waits for Sofia

### Requirement: Going back waits for nobody

Bringing back one of the last two healthy versions, or stopping something, SHALL pass at once: without a second person, and by itself when a release does worse (`platform-pave/releases`).

#### Scenario: 03:12

- **WHEN** Chloe types `pave release rollback refunds`
- **THEN** the pull request is merged without anybody else, and names R-1093

### Requirement: Development and staging ask no person

A change to development or staging SHALL be a pull request too. `approval` SHALL pass it by itself only when Pave opened it from a branch here, it changes one such file, and the image was built from `main` of the app's own repository. One that touches production, or takes a file out, never passes by itself, except going back, stopping, starting again, and a practice app (`platform-golden-paths/paths`).

#### Scenario: A stranger sends one

- **WHEN** a stranger's pull request puts an older image of refunds into `staging.yaml`
- **THEN** `approval` waits, and nobody can merge it

### Requirement: GitHub shows what is live

GitHub's view of deployments, in the app's own repository, SHALL show each change as under way, live or failed. Live means healthy with all calls.

#### Scenario: Ben wants to know

- **WHEN** Ben looks there while v1.1.0 of refunds has half the calls
- **THEN** v1.1.0 is under way, and v1.0.0 is live
