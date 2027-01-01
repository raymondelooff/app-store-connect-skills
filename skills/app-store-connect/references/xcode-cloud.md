# Xcode Cloud

A product (one per app or framework) has workflows, a workflow has build runs, and a build run
has actions (build, test, analyze, archive) with their issues, test results and artifacts.

## Find the product, workflow and repository

```sh
app-store-connect apps get-ci-product <app>
app-store-connect ci-products list-workflows <product> --fields-ci-workflows name,isEnabled,lastModifiedDate --all
app-store-connect ci-products list-primary-repositories <product> --fields-scm-repositories ownerName,repositoryName
```

Without a product, the app is not on Xcode Cloud yet. The first setup, which connects the Git
provider, is only possible in Xcode or on the website.

## Start a build

Look up the id of the branch or tag. For a pull request, use `scm-repositories
list-pull-requests <repository>` and `--pull-request`.

```sh
app-store-connect scm-repositories list-git-references <repository> --fields-scm-git-references name,kind,isDeleted --all
app-store-connect ci-build-runs create --workflow <workflow> --source-branch-or-tag <git reference>
app-store-connect ci-build-runs create --build-run <build run>
```

The last command builds an earlier run again. Add `--clean` for a build without cached data.

## Follow a build and find out why it failed

```sh
app-store-connect ci-workflows list-build-runs <workflow> --sort=-number --limit 10 --fields-ci-build-runs number,executionProgress,completionStatus,startReason,sourceCommit,issueCounts
app-store-connect ci-build-runs get <build run> --fields-ci-build-runs number,executionProgress,completionStatus,cancelReason,issueCounts
app-store-connect ci-build-runs list-actions <build run> --fields-ci-build-actions name,actionType,executionProgress,completionStatus,isRequiredToPass,issueCounts
app-store-connect ci-build-actions list-issues <action> --all
app-store-connect ci-build-actions list-test-results <action> --all
```

`executionProgress` goes from `PENDING` to `RUNNING` to `COMPLETE`; only then is there a
`completionStatus`: `SUCCEEDED`, `FAILED`, `ERRORED`, `CANCELED` or `SKIPPED`. Go from the run to
the action that did not succeed, then to its issues of type `ERROR` or `TEST_FAILURE`, which name
the file and line. A test that is `MIXED` passed on some destinations and failed on others. A
build takes minutes, so wait at least a minute between checks.

`ci-build-runs list-builds <build run>` shows the TestFlight builds that an archive delivered.

## Logs and artifacts

When the issues do not explain it, download the logs:

```sh
app-store-connect ci-build-actions list-artifacts <action> --fields-ci-artifacts fileName,fileType,fileSize
app-store-connect ci-artifacts get <artifact> | jq -r .data.attributes.downloadUrl | xargs curl -fsSL -o logs.zip
```

`LOG_BUNDLE` holds the logs, `RESULT_BUNDLE` the `.xcresult` with screenshots and coverage,
`ARCHIVE_EXPORT` the signed app. Anyone with a download URL can use it while it lasts, so do not
share or print it.

## Change a workflow

```sh
app-store-connect ci-workflows get <workflow> --include repository,xcodeVersion,macOsVersion
app-store-connect ci-workflows update <workflow> --no-is-enabled
app-store-connect ci-workflows update <workflow> --xcode-version <xcode version> --mac-os-version <macos version>
```

Read the workflow first: `--actions` and every `--…-start-condition` replace the whole value, so
send back what must stay. Remove a start condition with null:

```sh
app-store-connect ci-workflows update <workflow> --json '{"data": {"attributes": {"scheduledStartCondition": null}}}'
```

Versions come from `ci-xcode-versions list --include macOsVersions`. An Xcode version only runs
on the macOS versions it lists. Its `testDestinations` are the simulators for a test action.

## Create a workflow

Copying the attributes of a similar workflow is the safest start.

```sh
app-store-connect ci-workflows create --product <product> --repository <repository> --xcode-version <xcode version> --mac-os-version <macos version> --name "Release" --description "Archive for the App Store" --container-file-path App.xcodeproj --is-enabled --no-clean --actions @actions.json --branch-start-condition @branch.json
```

`actions.json`, here with tests and an archive:

```json
[
  {
    "name": "Test - iOS",
    "actionType": "TEST",
    "scheme": "App",
    "platform": "IOS",
    "isRequiredToPass": true,
    "testConfiguration": {
      "kind": "USE_SCHEME_SETTINGS",
      "testDestinations": [
        {
          "kind": "SIMULATOR",
          "deviceTypeName": "<name>",
          "deviceTypeIdentifier": "<identifier>",
          "runtimeName": "<name>",
          "runtimeIdentifier": "<identifier>"
        }
      ]
    }
  },
  {
    "name": "Archive - iOS",
    "actionType": "ARCHIVE",
    "scheme": "App",
    "platform": "IOS",
    "buildDistributionAudience": "APP_STORE_ELIGIBLE",
    "isRequiredToPass": true
  }
]
```

`INTERNAL_ONLY` builds can never go to external testers or the App Store. `BUILD` and `ANALYZE`
actions take a `destination` such as `ANY_IOS_SIMULATOR`.

`branch.json`; without `filesAndFoldersRule` every change starts a build:

```json
{
  "source": { "isAllMatch": false, "patterns": [{ "pattern": "release/", "isPrefix": true }] },
  "autoCancel": true
}
```

The other conditions are `--tag-start-condition`, `--pull-request-start-condition` (also takes a
`destination` like `source`), `--scheduled-start-condition` (`{"source": {"isAllMatch": true},
"schedule": {"frequency": "WEEKLY", "days": ["MONDAY"], "hour": 6, "minute": 0, "timezone":
"Europe/Amsterdam"}}`) and `--manual-branch-start-condition`, `--manual-tag-start-condition` and
`--manual-pull-request-start-condition`, which only take a `source`, and a `destination` for pull
requests.

## Deleting

`ci-workflows delete` also deletes its builds and artifacts, and `ci-products delete` deletes all
workflows with their history. Neither can be undone. Offer `--no-is-enabled` instead.

## Not in the API

Canceling a build, environment variables and secrets, post-actions (TestFlight delivery,
notifications), and connecting a Git provider or repository. These are in Xcode and on the
website.
