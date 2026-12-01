# 🩺 TODO: bottle subsystem and release 1.37.3

**Dates:** analysis of the bottle subsystem — 2026-11-26. Fixes — 2026-11-27. Release 1.37.3 and the CI matrix — 2026-11-30. Fix of the limit of the parallel jobs, the fix of the dispatch and the setting of the fork — 2026-12-01.

**Updated:** 2026-12-01 16:29 MSK

**Branches:** `feat/github-packages` holds the bottle subsystem. `feat/release-1.37.3` holds the release 1.37.3 and the CI matrix.

**Status:** TODO-1 through TODO-7 are fixed, committed, and pushed. The pull request #6 waits for a green CI run. The run `46623952025` of 2026-12-01 ended with a failure. The pool of the macOS arm64 runners served one job of ten in two and a half hours. The limit of the parallel jobs works, but the limit does not stop the cancellations. The run is repeated until the pool serves all the jobs. The upstream pull request #6 stays open and the upstream is not touched. The manual dispatch and the publication are blocked: the workflow files of the bottle subsystem lie only in the branch of the fork, and GitHub registers a workflow with the event `workflow_dispatch` only when the file lies on the default branch. The merge of the pull request #4 of the fork is blocked too: the branch carries a regression of the file `CHANGES.md` and five junk files. The details are in the section 11.

**Account:** push and comment only as `freeunitx`. The account `phpclub` has no write rights in `freeunitorg/*`.

## 🧠 1. What I checked incorrectly

I checked the syntax and the access rights. I did not check the logic of the whole publish chain.

Actionlint and zizmor passed without findings. These tools do not check the matrix content, the artifact names, or the run selection in `brew pr-pull`.

The test of `environment.js` had only one formula. It did not show a rebuild of several formulae in each matrix job.

I did not open a pull request with several formulae. Therefore I did not see the conflict of the artifact names.

I did not walk the manual publish path from the dispatch to GHCR. Therefore I did not see the lock on the label `build-complete`.

I took green linters as proof of readiness. This was wrong.

## 🚑 2. TODO-1: remove the conflict of the artifact names

Priority: **P0**. Status: **fixed**.

Files:

- `.github/workflows/main.yml:70` — the field `artifact` in the matrix.
- `.github/workflows/main.yml:227` — `runner: ${{ matrix.artifact }}` in `post-build`.

### What was wrong

`post-build` took `runner: ${{ matrix.os }}` and named the artifacts `logs_${runner}` and `bottles_${runner}`. Different formulae on one system got the same names.

`actions/upload-artifact` does not allow a second write to one artifact. The CI failed on the second formula.

### 🩹 The fix

- [x] Add the field `artifact` to every element of the matrix.
- [x] Put the name of the system and the name of the formula without the tap into `artifact`.
- [x] Replace every character outside `[A-Za-z0-9._-]` with `-`.
- [x] Pass `runner: ${{ matrix.artifact }}` to `post-build`.

The names stay readable: `bottles_ubuntu-24.04_unit-php-8.4`. `brew pr-pull` searches for the artifacts by the pattern `bottles{,_*}`. The suffix does not stop it.

### 🧪 The checks

- [x] Run a local dry-run of the matrix script. Two formulae on three systems give 6 tasks and 6 unique names.
- [ ] Open a pull request with the changes of `unit` and `unit-php@8.4`.
- [ ] Make sure that each formula and system has a unique artifact in the CI.
- [ ] Make sure that the CI does not report an error about a second write to an artifact.

## 🧬 3. TODO-2: return the formula of the current matrix job

Priority: **P0**. Status: **fixed**.

Files:

- `.github/workflows/main.yml:176-204` — the build step.
- `.github/scripts/environment.js:20-27` — the common arguments.

### What was wrong

The common arguments held the full `--testing-formulae`. Each matrix job built all formulae of the pull request instead of its own formula.

### 🩹 The fix

- [x] Remove `--testing-formulae` from the common arguments of `environment.js`.
- [x] Return the expansion of the dependencies through `case` in the step `build ${{ matrix.formulae }}`.
- [x] Add `--testing-formulae="${formula}"` after the expansion of the dependencies.
- [x] Keep `--added-formulae` and `--deleted-formulae` in the common arguments.
- [x] Keep the dependencies `php-embed` and `unit` for the modules of PHP.

The step reads `${{ matrix.formulae }}` through the variable `FORMULA` of the environment. The script does not read it.

### 🧪 The checks

- [x] Run a local dry-run of the step with a stub of `brew`:

| `matrix.formulae` | The result of `--testing-formulae` |
|---|---|
| `freeunitx/unit/unit` | `freeunitx/unit/unit` |
| `freeunitx/unit/unit-php@8.4` | `freeunitx/unit/php-embed@8.4`, `freeunitx/unit/unit`, `freeunitx/unit/unit-php@8.4` |
| `freeunitx/unit/unit-ruby` | `freeunitx/unit/unit`, `freeunitx/unit/unit-ruby` |

- [ ] Make sure that each matrix job builds only its own group in the CI.
- [ ] Make sure that two neighbor tasks do not build the same group again.

## 💉 4. TODO-3: unblock the publication of the dispatch

Priority: **P0**. Status: **fixed**. Variant A was chosen.

File: `.github/workflows/publish-commit-bottles.yml:60`.

### What was wrong

`precheck` always required the label `build-complete`. Only `main.yml` sets this label. The files `dispatch-build-bottle.yml` and `dispatch-rebottle.yml` do not set it. The manual build did not pass `precheck`.

### 🩹 The fix

- [x] Require `build-complete` only for `WORKFLOW == main.yml`.
- [x] Keep the check of the green pull request, the successful run, and the artifacts for the dispatch.

Variant B was rejected. The dispatch workflow has no context of the pull request. The number of the pull request and the right `pull-requests: write` in the build workflow complicate the chain and add rights.

### 🧪 The checks

- [ ] Remove `build-complete` from the test pull request.
- [ ] Run `dispatch-build-bottle.yml` for `unit` at the HEAD of the test pull request.
- [ ] Run `publish-commit-bottles.yml` with `workflow=dispatch-build-bottle.yml`.
- [ ] Make sure that `precheck` passes after the fix.
- [ ] Make sure that a red check stops the publication.

## 🩻 5. TODO-4: publish the artifacts of the verified run

Priority: **P1**. Status: **fixed**.

Files:

- `.github/workflows/publish-commit-bottles.yml:43-44` — the outputs `run-id` and `head-sha`.
- `.github/workflows/publish-commit-bottles.yml:70-86` — the selection of the run in `precheck`.
- `.github/workflows/publish-commit-bottles.yml:131-146` — the second check in `upload`.
- `.github/workflows/publish-commit-bottles.yml:172` — `--head-sha` in `brew pr-pull`.

### What was wrong

`precheck` wrote `run-id`, but the job `upload` did not use it. `brew pr-pull` selects the last check suite itself. The check and the publication can refer to different runs.

### What the source of Homebrew 7.0.16 confirms

- `brew pr-pull` has no option with the number of the run. It has only `--head-sha`.
- `GitHub.get_workflow_run` reads the last commit of the pull request and its check suites.
- `GitHub.get_artifact_urls` takes the artifacts from the **last** check suite. The conclusion of this run can be any value.
- If the HEAD of the pull request differs, the command with `--head-sha` stops.

### 🩹 The fix

- [x] Make `precheck` select the last **completed** run and require `success`.
- [x] Make `precheck` pass `head-sha` and `run-id` to `upload`.
- [x] Make `upload` select the last completed run again. If the run differs from `run-id`, the publication stops.
- [x] Pass `--head-sha="${HEAD_SHA}"` to `brew pr-pull`.
- [ ] Download the artifacts without `pr-pull` and publish them. This check is not done. It changes the model of the publication.

### 🧪 The checks

- [ ] Run a second build between `precheck` and `upload`.
- [ ] Make sure that a new run stops the publication.
- [ ] Make sure that a new HEAD of the pull request stops the publication.
- [ ] Make sure that the SHA of the artifacts equals the HEAD of the pull request.

## 🧪 6. TODO-5: fix the reading of the list of the formulae

Priority: **P0**. Status: **fixed**. The error was found in the dry-run after the fixes of TODO-1.

File: `.github/workflows/main.yml:80`.

### What was wrong

`brew test-bot --only-formulae-detect` writes the names in one line with commas. The script replaced the commas with spaces and read the list through `while IFS= read -r formula`. The command `read` reads the line as a whole. A pull request with several formulae gave one task per system. The name of the task held several formulae.

The original code of the upstream divided the list by words through `for formula in $(...)`. The change of the intern broke this path. One formula in the test did not show the error.

### 🩹 The fix

- [x] Replace `tr ',' ' '` with `tr ',' '\n'`. One formula gives one line.

### 🧪 The checks

- [x] Run a local dry-run. The pair `unit-php@8.4,unit` gives 6 tasks. One formula gives 3. An empty list gives 0.

## 💊 7. TODO-6: expand the dependencies in dispatch-build-bottle

Priority: **P1**. Status: **fixed**.

File: `.github/workflows/dispatch-build-bottle.yml:84-99`.

The step `Build bottle` passes only `"${TAP}/${DISPATCH_BUILD_BOTTLE_FORMULA}"`. This is enough for `unit`. The module `unit-php@8.4` needs `php-embed@8.4` and `unit` of this tap. Homebrew has no bottles for them. The task builds the module without bottles of the dependencies.

### 🩹 The fix

- [x] Add the same `case` as in `main.yml:184-200` to the step.
- [x] Pass the result through `--testing-formulae="${formula}"`.
- [ ] Build `unit-php@8.4` through the dispatch in the fork.

The commit `4360119` of the branch `feat/github-packages` holds the fix. The commit is pushed to the fork on 2026-12-01.

The local dry-run with a stub of `brew` gives the right list:

| Input of the dispatch | `--testing-formulae` |
|---|---|
| `unit` | `freeunitx/unit/unit` |
| `unit-php` | `freeunitx/unit/php-embed`, `freeunitx/unit/unit`, `freeunitx/unit/unit-php` |
| `unit-php@8.4` | `freeunitx/unit/php-embed@8.4`, `freeunitx/unit/unit`, `freeunitx/unit/unit-php@8.4` |
| `unit-ruby` | `freeunitx/unit/unit`, `freeunitx/unit/unit-ruby` |

Actionlint and zizmor report no finding on the file.

## 🏥 8. TODO-7: enable auto-merge or replace the step

Priority: **P1**. Status: **fixed** in the fork.

File: `.github/workflows/publish-commit-bottles.yml:181`.

The step `gh pr merge --auto --delete-branch --rebase` requires the setting **Allow auto-merge**. The setting is off in `freeunitx/homebrew-unit`. The API of the repository returns `allow_auto_merge: false` on 2026-11-30. GitHub rejects the activation of auto-merge. The step fails after ten attempts. The push does not happen. The bottles are already in GHCR.

### 🩹 The fix

- [x] Enable **Settings → General → Pull Requests → Allow auto-merge** in the fork. The API of the repository returns `allow_auto_merge: true` on 2026-12-01. The account `freeunitx` owns the fork.
- [x] Do not touch the upstream. The setting of the upstream stays off. The publication runs in the fork.
- [ ] Run the step on a test pull request.

## 📦 9. The release 1.37.3

Status: **done**. Branch: `feat/release-1.37.3`. Commit: `5a0832f`.

The release 1.37.3 was published on 2026-11-27. The tag `1.37.3` points to the commit `b8796ec7f3f4049a14469d75fccdbf42de347487`. This commit is the head of the branch `1.37`.

- All 10 formulae use the tag `1.37.3` and the revision `b8796ec7f3f4049a14469d75fccdbf42de347487`. The formulae used the branch `1.37` and the revision `56ab4a5baf518b501a1afabc6b1a8c7216805b91` before.
- The formulae do not have the line `version "1.37.3"`. Homebrew takes the version from the tag. The audit reports a redundant version otherwise.
- The resource `unitctl` uses the version 1.37.3. The binary of the tool comes with the release of the server.
- `eol/check.py` reads the tag of the formula. The script read the branch before.
- `eol/eol.json` holds the version 1.37.3, the revision `b8796ec7f3f4049a14469d75fccdbf42de347487`, and the status `matches_upstream_release`.
- `Aliases/unit@1.37.2` is removed. The alias pointed at the formula of the current release.
- `README.md` documents the alias `unit@1.37.3`.

The local checks passed. A manual build of `unit` from the tag took 54 seconds. The audit and the linkage check passed.

## 🏗 10. The CI matrix and the macOS runners

Status: the change is pushed. The runs of 2026-11-30 and of 2026-12-01 failed. The cause is found and fixed. The run `46623952025` of 2026-12-01 checked the fix and ended with a failure. The limit works. The pool of the arm64 runners still cancels the jobs.

### What was wrong

The build matrix held a job for every formula on every system. The matrix started all 20 jobs at once.

The pool of the macOS arm64 runners was full. GitHub cancelled the jobs that did not get a runner. The error was `The job was not acquired by Runner of type hosted even after multiple attempts`.

Seven of the ten macOS jobs were cancelled in the run of 2026-11-30. Each job waited 25 to 35 minutes in the queue. Each job had zero steps and no runner.

The limit `max-parallel: 3` was not enough. Two of the three macOS jobs were cancelled 15 minutes after the dispatch.

The last green run of the upstream served the macOS jobs from 2025-11-25 to 2025-11-26. The run took 8.5 hours. No job was cancelled in that run.

The limit of the parallel jobs did not work. The matrix of the called workflow ignored the limit from the input. All ten macOS jobs of the run of 2026-11-30 were created at the same time, at 16:17:51Z. Nine of them were cancelled with the error of the runner. The job `unit` got a runner only at 18:49Z, after two and a half hours in the queue.

The run of 2026-12-01 failed the same way. Four of the ten macOS jobs passed: `unit-java`, `unit-perl`, `unit-php` and `unit-php@8.3`. Six jobs were cancelled. The test of `unit-java` passed with the timeout of 300 seconds.

The limit in the caller works now. The matrix of the macOS jobs grows one job at a time. The pool of the arm64 runners still gives a job 15 minutes to get a runner, and the job is cancelled after that. The pool of the `macos-15` runners is free. The run of 2026-11-30 in the fork served eight jobs on `macos-15` without a cancellation and cancelled four jobs on `macos-26`.

The user keeps `macos-26` in the release CI on 2026-12-01. The check of arm64 must stay. The strategy is a new attempt after the old run empties the queue of the arm64 runners.

The run `46623952025` of 2026-12-01 confirms the new limit. The matrix of the macOS jobs grows one job at a time, and every job waits for a runner alone. The run ended with a failure at 12:39Z. Nine of the ten jobs were cancelled after 15 minutes without a runner. One job passed.

| Job | Result | Runner | Time |
|---|---|---|---|
| `unit-java` | cancelled | none | 15 min |
| `unit-perl` | cancelled | none | 15 min |
| `unit-php` | cancelled | none | 15 min |
| `unit-php@8.3` | cancelled | none | 15 min |
| `unit-php@8.4` | cancelled | none | 15 min |
| `unit-php@8.5` | cancelled | none | 15 min |
| `unit-python3` | success | `GitHub Actions 1000125190` | 10 min |
| `unit-ruby` | cancelled | none | 15 min |
| `unit-wasm` | cancelled | none | 15 min |
| `unit` | cancelled | none | 15 min |

Every cancelled job has zero steps and an empty `runner_name`. Such a job never started. The limit of the caller works. The pool of the arm64 runners gives no runner even to a single job. The limit of the parallel jobs does not stop the cancellations. The pool served one job of ten in two and a half hours.

### 🩹 The fix

- [x] Move the build steps to the reusable workflow `.github/workflows/build-formulae.yml`.
- [x] Give every system its own list of the formulae. The job `check-generate` outputs `formulae-macos` and `formulae-linux`.
- [x] Run the macOS jobs one at a time. The job `build-formulae-macos` sets `max-parallel: 1` in its own matrix. The reusable workflow takes one system and one formula now.
- [x] Run the Linux jobs in parallel. The job `build-formulae-linux` sets `max-parallel: 10`.

The macOS part of the run takes about 3 hours. The Linux part takes about 20 minutes. Both jobs run at the same time.

### The test of the java module

The test of `unit-java` failed on macOS. The request to the control socket timed out after 120 seconds. The log of the server shows the start of the JVM.

The start of the JVM takes more than 120 seconds on a macOS runner with a cold cache.

- [x] Raise the timeout of the requests of the test to 300 seconds in `Formula/unit-java.rb`.

The formulae `unit`, `unit-perl`, `unit-php`, `unit-php@8.3`, `unit-php@8.4`, `unit-php@8.5`, `unit-python3`, and `unit-ruby` use the same timeout of 120 seconds. Their modules start faster than the java module. A change of these formulae needs a separate approval.

### 🧪 The checks

- [x] Run actionlint on the three workflow files in the container.
- [x] Run the local check suite of the tap in the container.
- [x] Run a local dry-run of the script of the matrix. Both matrices hold every formula of the system.
- [x] Run a local dry-run of the new script of the list of the formulae. One formula, two formulae and ten formulae give a valid array of the strings. An empty list gives an empty array.
- [x] Run actionlint on the new workflow files in the container. No findings.
- [x] Run zizmor on the new workflow files in the container. The count of the findings fell from 16 to 14. No new finding.
- [x] Make sure that the test of `unit-java` passes on macOS. The job passed in the run of 2026-12-01.
- [ ] Run the CI and make sure that all 10 macOS jobs pass. The run `46623952025` of 2026-12-01 ended with a failure. Nine of the ten macOS jobs were cancelled. A new attempt needs a new commit in the branch `feat/release-1.37.3` of the fork.

The commits `36cd8d1` and `162f072` of the branch `feat/release-1.37.3` hold the fix. The commits are pushed to the fork on 2026-12-01. The pull request #6 holds them now.

## 🔀 11. The pull requests

| Pull request | Branch | State | Notes |
|---|---|---|---|
| `freeunitorg/homebrew-unit#6` | `freeunitx:feat/release-1.37.3` → `master` | OPEN, MERGEABLE | The release 1.37.3 and the CI matrix. The run `46623952025` of 2026-12-01 ended with a failure. The upstream is not touched. |
| `freeunitx/homebrew-unit#4` | `feat/github-packages` → `master` | OPEN, MERGEABLE | The bottle subsystem. The base `master` of the fork was synced with the upstream on 2026-11-30. The merge is blocked by the regression of `CHANGES.md` and by the junk files. See the section 11. |

The merge commit `cfff0ce` holds the tree of `upstream/master`. The parents are `2b3c213` and `d8766f6`. The push to the `master` of the fork was a fast-forward. The history of the fork is intact.

The branches `feat/github-packages` and `feat/release-1.37.3` hold the same formulae as the upstream. The alias `Aliases/php-embed@8.5` and the alias `Aliases/unit-php@8.5` are removed. These aliases repeated real formulae. The command `brew readall` reported the error `Formula duplicating alias`.

### The content of the pull request #4 of the fork (2026-12-01)

The pull request #4 must be cleaned before the merge. The merge is the way to put the workflow files of the bottle subsystem on the default branch of the fork, and the dispatch and the publication need them there.

Two problems were found in the tree of the branch `feat/github-packages`. The base `master` of the fork is the same as `upstream/master`, so the merge of the pull request moves these problems into the default branch of the fork.

#### The regression of the file `CHANGES.md`

The file `CHANGES.md` of the branch is an old copy. It does not hold the record of the PHP 8.6 series and of the release 1.37.3.

| Source | The mentions of `8.6` | The mentions of `1.37.3` |
|---|---|---|
| `upstream/master` | 5 | 3 |
| `feat/github-packages` | 0 | 0 |

The cause is the commit `8ea6762` with the subject `fix: restore bottle CI fixes after conflict resolution`. The commit changed the file with 8 inserted lines and 30 deleted lines. The commit was meant to restore the fixes of the CI, and it took an old copy of `CHANGES.md` with it. The merge commit `d2a02ad` `Merge upstream/master into feat/github-packages` kept the copy of the branch side, and the loss stayed.

The fix is to take the file `CHANGES.md` of `upstream/master`. The file of the upstream is the correct one, and the merge with the upstream must not change it.

#### The junk files

Five files of the branch do not exist in `upstream/master`. They are files of a work in progress.

| File | Kind |
|---|---|
| `.github/scripts/environment.js.new` | A copy of a script next to the script |
| `.github/workflows/main.yml.fixed` | A copy of a workflow next to the workflow |
| `.github/workflows/main.yml.new` | A copy of a workflow next to the workflow |
| `.github/workflows/manual.yml.new` | A copy of a workflow next to the workflow |
| `QWEN.md` | A file of the assistant, not a file of the tap |

The files are already deleted in the working tree. The deletion must go into a commit of the branch, or the merge of the pull request puts them into the default branch of the fork.

Two more files of the branch are new and are not junk. The file `PLAN.ru.md` holds the plan of the bottle subsystem in Russian: the goal, the chain `PR → build → checks → artifacts → build-complete → publish-commit-bottles.yml`, and the steps of the work. The file `TODO.md` holds this list. Both files must be kept in the default branch of the fork. The plan is not mentioned in the sections of this list, and it must get a line in the section 14.

#### The files of the repository that the upstream does not have

The branch adds seven files of the repository. The tree of `upstream/master` and the tree of the `master` of the fork hold only the folder `.github/workflows`. The command `GET /repos/freeunitorg/homebrew-unit/contents/.github` returns the name `workflows` only. The same command for the fork returns the same name.

| File | Kind |
|---|---|
| `.github/CONTRIBUTING.md` | A guide for the contributors |
| `.github/SECURITY.md` | A guide for the reports of the problems |
| `.github/PULL_REQUEST_TEMPLATE.md` | A template of a pull request |
| `.github/ISSUE_TEMPLATE/bug_report.md` | A template of a report of a problem |
| `.github/ISSUE_TEMPLATE/feature_request.md` | A template of a report of a feature |
| `.github/dependabot.yml` | The updates of the actions |
| `.github/zizmor.yml` | The settings of the check of the workflows |

These files are not junk. They came with the commit `874a2b4` together with the workflows of the bottle subsystem. They are useful in the fork. They widen the scope of the pull request, and they must not go to the upstream with the bottle subsystem without a separate decision.

#### The requirement for the final file `main.yml`

The two branches hold two different files `main.yml`. The final file of the default branch must have the properties of both.

| Property | `feat/github-packages` | `feat/release-1.37.3` | The final file |
|---|---|---|---|
| The limit `max-parallel: 1` for macOS | No | Yes | Yes |
| The limit `max-parallel: 10` for Linux | No | Yes | Yes |
| The step `post-build` | Yes | No | Yes |
| The job `label` | Yes | No | Yes |
| The systems | `macos-26`, `macos-15`, `ubuntu-24.04` | `macos-26`, `ubuntu-24.04` | `macos-26`, `macos-15`, `ubuntu-24.04` |

Without the limits, the matrix of the bottle subsystem starts all the jobs of all the formulae at once. The run of the release showed that the pool of the arm64 cancels such jobs. The limit does not stop the cancellations. The run of 2026-12-01 cancelled nine jobs of ten with the limit in place. The limit keeps the queue of the tap small. Without the step `post-build`, no artifact is written, and the publication has nothing to read.

The user chose the reactive strategy on 2026-12-01. The test pull request runs the current file `main.yml` of the branch `feat/github-packages` first. The merge of the two files `main.yml` needs a separate approval. The merge happens only if the test pull request shows new cancellations of the macOS arm64 jobs.

This change is a significant change. It needs a separate approval.

## 🧪 12. The checks to run after the fixes

Do not repeat the earlier error. Green linters are not a sufficient check.

- [x] Run actionlint and zizmor in the containers without findings (2026-11-27).
- [x] Run `node --check .github/scripts/environment.js`.
- [x] Run a local dry-run of the matrix and of the build step.
- [x] Run `docker run --rm -v "$PWD:/mnt/homebrew-unit:ro" homebrew-unit-test`.
- [ ] Open a pull request with several formulae on all systems.
- [ ] Make sure that all artifacts have unique names.
- [ ] Run the manual dispatch without a label before.
- [ ] Make sure that the publication selects the exact run.
- [ ] Publish only `unit` in `freeunitx/homebrew-unit` first.
- [ ] Install the published bottle in a clean container.
- [ ] Make sure that the line `Pouring` is in the log of the installation.
- [ ] Run `brew linkage --test` after the installation.

### The blockers of the checks (2026-12-01)

The manual dispatch and the publication cannot run yet.

- [ ] The workflow files of the bottle subsystem lie only in the branch `feat/github-packages`. GitHub registers a workflow with the event `workflow_dispatch` only when the file lies on the default branch. The command `gh workflow run dispatch-build-bottle.yml --repo freeunitx/homebrew-unit` returns `HTTP 404: Not Found`. The merge of the pull request #4 of the fork puts the files on the default branch of the fork.
- [ ] The label `build-complete` did not exist in the fork. The job `label` of the workflow `main.yml` adds the label to the pull request. Without the label the job fails. The label was created in the fork on 2026-12-01 through the REST API. The upstream has no such label, and the upstream is not touched.
- [ ] The command `gh pr edit --add-label` does not work with the local client. The version 2.46.0 asks GraphQL for the removed field `projectCards`, the API returns an error, and the label is not added. The REST API of the labels works. The client on the runner of GitHub is newer and sends no such request.
- [ ] The pull request #4 of the fork does not change the formulae. The matrix of the build stayed empty, and the jobs of the build were skipped. A test pull request must change the formulae of `unit` and `unit-php@8.4`.
- [ ] The pull request #4 of the fork must be cleaned before the merge. The branch carries a regression of the file `CHANGES.md` and five junk files. The merge without the cleaning puts them into the default branch of the fork. The details are in the section 11.
- [ ] The final file `main.yml` must have the limits of the parallel jobs and the step `post-build` and the job `label`. The two branches hold two different files. The details are in the section 11.

### The facts found in the sources of Homebrew (2026-12-01)

- `brew pr-pull` reads the workflow through the REST registry of the repository. The name of the workflow is the name of the file. The command `GET /repos/freeunitx/homebrew-unit/actions/workflows/dispatch-build-bottle.yml` returns the code 404. The file must lie on the default branch of the fork.
- `brew pr-pull` skips the artifacts when the pull request changes no file of the folder `Formula`. The message is `Skipping artifacts for #N as the formulae don't need bottles`. The test pull request must change a formula.
- `brew pr-pull` takes the check suite of the workflow for the last commit of the pull request and takes the artifacts from it. The names of the artifacts are grouped, and the last artifact of each name is taken. The names `bottles_<system>_<formula>` are all different, so all of them are taken.
- The pattern `bottles{,_*}` of Homebrew matches the names `bottles_ubuntu-24.04_unit` and `bottles_macos-26_unit-php-8.4`. The check ran in the container of Homebrew with the ruby of the image. The names of the logs do not match the pattern.
- `setup-homebrew` makes the tap of the repository when the name of the repository starts with `homebrew-`. The tap of the fork is `freeunitx/unit`, and the folder is `Library/Taps/freeunitx/homebrew-unit`. The workflow of the publication uses the same name and the same URL of the root `https://ghcr.io/v2/freeunitx/unit`.
- The action `post-build` uses the input `runner` only for the names of the artifacts and for the names of the steps. It does not read the system from the input. The name of the artifact can hold the name of the formula.
- The command `brew pr-pull` runs the command `brew pr-upload`. That command runs `brew bottle --merge --write` and writes the block `bottle` into the formula, and then it commits the file. The block `bottle` is absent in all formulae of the fork now. The first publication writes it.
- The package of the bottles does not exist yet. The package of the fork is `freeunit`, and the expected package is `freeunitx/unit`. The publication creates it.

### The limits of the checks (2026-12-01)

- The job `precheck` of the publication runs the command `gh pr checks`. The command fails when a check of the pull request failed or is still running. The pull request of the test must have all its checks green. The check of the macOS runner of the arm64 has the same limit as the run of the release.
- The matrix of the branch `feat/github-packages` has three systems and no limit of the parallel jobs. It starts all the jobs of all the formulae at once. The run of the release found that the pool of the arm64 cancels such jobs. The matrix of the branch `feat/release-1.37.3` has the limit, but it has no step `post-build` and it writes no artifacts.
- The two branches have two different files `main.yml`. The branch of the bottle subsystem has the step `post-build` and the job `label`, and it has no limit. The branch of the release has the limit and no step `post-build`. The final file must have both.

## ⚕️ 13. Forbidden actions until the end of the TODOs

- [ ] Do not mark the bottle subsystem as ready on green linters alone.
- [ ] Do not disable `precheck` to make the publication pass.
- [ ] Do not delete artifacts to hide the conflict of the names.
- [ ] Do not publish packages in the upstream before the check in the fork.
- [ ] Do not open a pull request in the upstream with this work before the end of all TODOs.
- [ ] Do not touch the upstream. Do not change its settings, do not publish there, and do not comment there. The work happens in the fork `freeunitx/homebrew-unit`.
- [ ] Do not close and reopen the pull request #6 in the upstream. It changes the state of the pull request. A new run of the CI starts with a new commit in the branch of the fork.
- [ ] Do not merge the pull request #4 of the fork before the cleaning of `CHANGES.md` and of the junk files. The merge puts them into the default branch of the fork.
- [ ] Do not commit and push without the explicit word "banzai".

## 💊 14. Deliberate limits

The workflow `autopublish.yml` has only a manual start. The schedule is off until the first successful publication. Do not enable it during the fix of these errors.

The workflow `manual.yml` keeps the previous build of FreeUnit. The changes touch only the access rights and the transfer of `TAP` through the environment.

The file `PLAN.ru.md` holds the plan of the bottle subsystem in Russian. The file `TODO.md` holds the list of the checks in English. The two files describe the same work. The plan is the design, and this list is the state of the work.

## 🏥 15. The criterion of readiness

The work is ready only after the end of all TODOs. The bottle `unit` from GHCR must install in a clean container.

The pull request #6 is ready only after a green CI run. The 20 jobs must pass. The pool of the macOS arm64 runners gives a job 15 minutes, so the run may need several attempts. The run of 2026-12-01 served one job of ten in two and a half hours. Each attempt starts with a new commit in the branch `feat/release-1.37.3` of the fork. The new commit starts a new run of the CI of the pull request. The method `gh pr close 6 && gh pr reopen 6` is not used: it changes the state of the pull request in the upstream, and the upstream is not touched.
