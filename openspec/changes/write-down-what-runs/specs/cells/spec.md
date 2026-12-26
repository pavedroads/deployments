# Spec Delta

## Purpose

One place that says what runs where: which files are here, who can write them, and what their history tells. What stands inside a file is the contract `company-specs/cell-file`.

## ADDED Requirements

### Requirement: One file for each app and place

An app that runs in an environment SHALL have the file `apps/<app>/<environment>.yaml`, for development, staging and production. No file means that it is not there. A preview has none (`platform-workflows/previews`).

#### Scenario: What runs in production

- **WHEN** Daniel opens the files called `production.yaml`
- **THEN** there is one for each app that is live, and it says which version, which image and which run record

#### Scenario: Staging and production side by side

- **WHEN** Leila compares `staging.yaml` and `production.yaml` of refunds
- **THEN** they see that staging is one version ahead

### Requirement: Only Pave writes here

Everybody of ours SHALL be able to read every file. Only the App `pave` can change one, and only by a pull request. No person, team or workflow has a right to write. While Pave is down, the two owners of the organisation (`company-org/strong-accounts`) can bring one in together, with `record: none`, and the check and the permit of the approval machine. A change on main that did not come from Pave SHALL be told to Security within a minute: an owner or a thief was here.

#### Scenario: Tom wants to help

- **WHEN** Tom tries to change the copies of payouts here by hand
- **THEN** GitHub refuses
- **AND** the README says that this line comes from `app.yaml` in payouts

#### Scenario: An owner goes around it

- **WHEN** one owner alone switches the rule off, and changes a file
- **THEN** within a minute Amara and Daniel know which file, and whose account it was

### Requirement: The history is the log

Each change SHALL say in its message who asked, who read and agreed, which image, and which run record. Nobody SHALL be able to rewrite or delete it, not even an owner while the rules are on. A version counts as healthy once a newer release took its place, and never when somebody went back from it.

#### Scenario: What ran that night

- **WHEN** the auditor asks what refunds ran in production at 03:00 on the night of INC-209
- **THEN** the history of one file answers: v1.2.0, live for two days, asked by Owen, agreed by Sofia
- **AND** the next change says that Chloe went back at 03:12, with R-1093

### Requirement: A file leaves only when its app is retired

A file SHALL be taken out only by the change that belongs to `pave app retire`, one app at a time. Any other pull request that takes a file out SHALL NOT be merged.

#### Scenario: A script goes wrong

- **WHEN** a mistake in Pave opens a pull request that takes out the files of three apps
- **THEN** it is not merged, Platform is told, and the three apps go on

### Requirement: Nothing here helps a thief

Beside the cell files the repository SHALL hold only a README, the licence, these specs, and two files that every repository has: the check (`platform-workflows/app-build`) and the settings for updates (`company-org/dependency-updates`). Nothing here runs with a right to write. A secret stands here by its name, never by its value. No file holds a customer's data.

#### Scenario: Somebody copies everything

- **WHEN** a stranger reads every file and the whole history
- **THEN** they find the name `CARD_PROCESSOR_KEY`, and its value nowhere
