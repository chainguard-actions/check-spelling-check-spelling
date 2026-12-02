<!-- markdownlint-disable -->

# Hardening Report: check-spelling--check-spelling/v0.0.27

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **check-spelling--check-spelling/v0.0.27** was hardened automatically. 12 finding(s) were identified and resolved across 3 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Parse alternate engine' step puts `${{ inputs.alternate_engine }}` straight into the run script, inside single quotes: `echo "repo=$(echo '${{ inputs.alternate_engine }}' | perl -pe 's/\@.*//')" >> "$GITHUB_OUTPUT"`. Line 422 does the same for the branch. A value that contains a single quote breaks out of the quoting and runs arbitrary shell commands. Fix: pass the input through an env: variable and use it double-quoted.

Locations:

- `action.yml:421`
- `action.yml:422`

### github-env-injection (severity: high)

The 'Parse alternate engine' step writes values taken from `inputs.alternate_engine` to $GITHUB_OUTPUT as repo=... and branch=... without first running `printf '%s' ... | tr -d '\n\r'`. A value containing a newline can add extra step outputs. These outputs set the repository and ref used to check out the alternate engine.

Locations:

- `action.yml:421`

### github-env-injection (severity: high)

The 'Shim path and local actions' step writes `echo "THIS_GITHUB_JOB_ID=$THIS_GITHUB_JOB_ID" >> "$GITHUB_ENV"`. THIS_GITHUB_JOB_ID comes from `${{ github.job }}` and is not passed through the `printf '%s' | tr -d '\n\r'` step first.

Locations:

- `action.yml:437`

### github-env-injection (severity: high)

The 'Save SHA' step builds PRIVATE_CHECKOUT_REF="refs/pull/$PR_NUMBER/merge" from PR_NUMBER (`${{ github.event.pull_request.number }}`). It then writes `echo "PRIVATE_CHECKOUT_REF=$PRIVATE_CHECKOUT_REF"` to $GITHUB_ENV without the `printf '%s' | tr -d '\n\r'` step.

Locations:

- `action.yml:537`

### script-injection (severity: high)

Rule (b): in the 'Report failure status because SARIF upload failed' step, `exit $result_code` expands the env var result_code without quotes. A composite action inherits env from the calling workflow, so this value is workflow-controllable. Quote it: `exit "$result_code"`.

Locations:

- `action.yml:679`

### unpinned-uses (severity: high)

A uses: reference is pinned to a tag instead of a full commit SHA: `uses: actions/checkout@v7`.

Locations:

- `actions/checkout/action.yml:111`

### unpinned-uses (severity: high)

A uses: reference is pinned to a branch instead of a full commit SHA: `uses: check-spelling/gh-program-downloader@prerelease`.

Locations:

- `actions/gh-program-downloader/action.yml:20`

### unpinned-uses (severity: high)

A uses: reference is pinned to a branch instead of a full commit SHA: `uses: check-spelling/publish-coverage@main`.

Locations:

- `actions/publish-coverage/action.yml:28`

### unpinned-uses (severity: high)

A uses: reference is pinned to a tag instead of a full commit SHA: `uses: actions/upload-artifact@v7`.

Locations:

- `actions/upload-artifact/action.yml:38`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.alternate_engine }}" appears directly in run: block of step "Parse alternate engine"; move to env: map

Locations:

- `action.yml:421`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.alternate_engine }}" appears directly in run: block of step "Parse alternate engine"; move to env: map

Locations:

- `action.yml:422`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $THIS_GITHUB_JOB_ID in step "Shim path and local actions" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:437`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, unpinned-uses, static-inline-injection, static-unsanitized-env-write

**Notes:**

action.yml: the 'Parse alternate engine' step now gets inputs.alternate_engine through an env var (ALTERNATE_ENGINE) and keeps it double-quoted. The value and the repo/branch parsed from it go through tr -d '\n\r' before they are written to GITHUB_OUTPUT. THIS_GITHUB_JOB_ID has newlines stripped before it is written to GITHUB_ENV. Save SHA strips newlines from PR_NUMBER when it builds PRIVATE_CHECKOUT_REF, and again when it writes the value to GITHUB_ENV. 'exit $result_code' is now quoted. Pinned to commit SHAs, with the original ref kept in a trailing comment: actions/checkout@v7, check-spelling/gh-program-downloader@prerelease, check-spelling/publish-coverage@main and actions/upload-artifact@v7. A follow-up search found no other non-local uses: refs left unpinned. Nothing was run or tested.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

Fixed the script-injection finding in the 'Wait for SARIF processing' step of actions/upload-sarif/action.yml. I haven't run the action to test this.

The step now checks that STATUS_CHECK_TIMEOUT_MILLISECONDS and STATUS_CHECK_FREQUENCY_MILLISECONDS contain only digits (^[0-9]+$) before doing any arithmetic with them. If a value is anything else, the step prints a warning and uses the usual default instead: 120000 ms for the timeout and 5000 ms for the check interval. Upstream would have hit a bash arithmetic error on a bad value, so this is a small change in behaviour. The arithmetic uses the 10# prefix, so a value with leading zeros (like 0050) is read as a normal decimal number, not octal. I also quoted $deadline, $(date +%s) and $check_interval where they are used in [ ] and sleep.

### Iteration 3

**Fixes applied:** script-injection

**Notes:**

Quoted $THIS_ACTION_PATH in the chmod and perl commands of the 'Shim act for Windows' step, leaving only the globs unquoted.

