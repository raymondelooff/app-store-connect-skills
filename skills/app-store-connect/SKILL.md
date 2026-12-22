---
name: app-store-connect
description: Manage apps in App Store Connect with the app-store-connect CLI - versions, metadata, localizations, screenshots, builds, TestFlight, customer reviews, in-app purchases, subscriptions, pricing, sales and finance reports, and submitting for App Review. Use for any App Store Connect or TestFlight task.
---

# App Store Connect

`app-store-connect <group> <command> [<id>] [flags]` has a command for every operation of the
App Store Connect API and prints JSON. If it is missing, ask to install it:
`npm install --global @raymondelooff/app-store-connect-cli`.

It reads its API key from the environment. When it reports a missing variable, tell the user
which and stop. Never ask for, read or print the values.

## Flags

- Lists take commas: `--filter-rating 1,2`. Booleans are `--uploaded` or `--no-uploaded`.
- `--sort=-uploadedDate` sorts descending; keep the `=`.
- `--fields-builds version,uploadedDate` keeps output short, `--include build` adds related
  resources, and `--all` fetches every page.
- Commands that link resources (`add-`, `remove-`, `replace-`, `set-`) take the other
  resource as `--id` and print nothing when they succeed.

The commands below are complete, so run them without looking them up. For anything else, go
from group to command to flags:

```sh
app-store-connect --help | grep -i subscription
app-store-connect subscriptions --help
app-store-connect subscriptions create --help | grep -v -- --fields
```

## Before changing anything

Show the user what you will change and wait for a yes; one yes can cover a whole plan. Add
`--dry-run` to see the exact request without sending it. Be explicit about what customers or
testers will notice: submitting, releasing, prices, invitations, review answers, deletions.

## Find the app, version and build

```sh
app-store-connect apps list --filter-bundle-id <bundle id> --fields-apps name,bundleId
app-store-connect apps list-app-store-versions <app> --fields-app-store-versions versionString,platform,appVersionState
app-store-connect builds list --filter-app <app> --filter-pre-release-version-version <x.y.z> --fields-builds version,uploadedDate,processingState,expired --sort=-uploadedDate --all
```

An app's id never changes: use the one in the project's docs, or offer to add it there. The last
command lists every build of a version, also those that are processing, failed or expired, whose
numbers are taken too. For the newest usable build, add `--filter-processing-state VALID
--filter-expired false` and replace `--all` with `--limit 1`.

A new version: `app-store-versions create --app <app> --platform IOS --version-string <x.y.z>`.

## Release overview

The state of a build and its beta review, the beta groups, and the App Store version with its
build and "What's New" texts:

```sh
app-store-connect builds list --filter-app <app> --filter-pre-release-version-version <x.y.z> --filter-version <build number> --fields-builds version,processingState,expired,buildBetaDetail,betaAppReviewSubmission,betaGroups --include buildBetaDetail,betaAppReviewSubmission,betaGroups --fields-build-beta-details internalBuildState,externalBuildState --fields-beta-app-review-submissions betaReviewState --fields-beta-groups name
app-store-connect beta-groups list --filter-app <app> --fields-beta-groups name,isInternalGroup,hasAccessToAllBuilds
app-store-connect apps list-app-store-versions <app> --filter-version-string <x.y.z> --fields-app-store-versions versionString,platform,appVersionState,build,appStoreVersionLocalizations --include build,appStoreVersionLocalizations --fields-builds version --fields-app-store-version-localizations locale,whatsNew --limit-app-store-version-localizations 50
```

The groups in the first answer already have the build. A group with `hasAccessToAllBuilds` gets
every build by itself.

## Texts

Per language, and only while the version is being prepared:

```sh
app-store-connect app-store-versions list-app-store-version-localizations <version>
app-store-connect app-store-version-localizations update <localization> --whats-new "..." --description "..." --keywords "a,b"
```

An app's first version has no `--whats-new`. Name, subtitle and privacy policy URL belong to
the app: `apps list-app-infos <app>`, `app-infos list-app-info-localizations <info>`, then
`app-info-localizations update`.

## TestFlight

```sh
app-store-connect beta-groups list --filter-app <app> --fields-beta-groups name,isInternalGroup,hasAccessToAllBuilds
app-store-connect builds list-beta-build-localizations <build>
app-store-connect beta-build-localizations update <localization> --whats-new "What to test"
app-store-connect beta-groups add-builds <group> --id <build>
app-store-connect beta-testers create --email <email> --first-name <name> --last-name <name> --beta-groups <group>
app-store-connect beta-app-review-submissions create --build <build>
```

Without a localization for the language, use `beta-build-localizations create --build <build>
--locale en-US --whats-new "..."`. Only external groups need the beta review.

## Screenshots

A set holds the screenshots of one language and display size. `APP_IPHONE_67` is for 6.9 and
6.7 inch iPhones, `APP_IPAD_PRO_3GEN_129` for 13 inch iPads.

```sh
app-store-connect app-store-version-localizations list-app-screenshot-sets <localization> --include appScreenshots
app-store-connect app-screenshot-sets create --app-store-version-localization <localization> --screenshot-display-type APP_IPHONE_67
app-store-connect app-screenshots create --app-screenshot-set <set> --file-name home.png --file-size "$(wc -c < home.png)" | app-store-connect upload home.png
app-store-connect app-screenshots update <id> --uploaded --source-file-checksum <sourceFileChecksum>
app-store-connect app-screenshots delete <old screenshot>
```

`upload` prints the `id` and `sourceFileChecksum` for the `update` after it. Upload in display
order, check that every `assetDeliveryState` becomes `COMPLETE`, and only then delete the old
ones; a set holds at most 10. Previews and other images work the same; leave the checksum out
when the `--help` of their `update` does not list it.

## Submit for App Review

```sh
app-store-connect app-store-versions update <version> --build <build> --release-type MANUAL
app-store-connect app-store-version-phased-releases create --app-store-version <version> --phased-release-state INACTIVE
app-store-connect review-submissions create --app <app> --platform IOS
app-store-connect review-submission-items create --review-submission <submission> --app-store-version <version>
app-store-connect review-submissions update <submission> --submitted
```

`AFTER_APPROVAL` releases without waiting for the user. The second command is only for a
gradual rollout, which starts by itself on release. Reuse a submission that is still
`READY_FOR_REVIEW` in `apps list-review-submissions <app>`. Later: `review-submissions update
<submission> --canceled` withdraws it, and `app-store-version-release-requests create
--app-store-version <version>` releases an approved version.

## Customer reviews

```sh
app-store-connect apps list-customer-reviews <app> --filter-rating 1,2 --no-exists-published-response --sort=-createdDate
app-store-connect customer-review-responses create --review <review> --response-body "..."
```

## Sales

```sh
app-store-connect sales-reports list --filter-vendor-number <number> --filter-report-type SALES --filter-report-sub-type SUMMARY --filter-frequency WEEKLY --filter-report-date <yyyy-mm-dd>
```

This prints tab-separated text. Ask the user for the vendor number; it is not in the API. A
week is named by the Sunday that ends it. In `Product Type Identifier`, codes with a 1 are
first downloads, with a 3 redownloads and with a 7 updates.

## App price

```sh
app-store-connect apps list-app-price-points <app> --filter-territory NLD --fields-app-price-points customerPrice --all
app-store-connect app-price-schedules create --app <app> --base-territory NLD --manual-prices '${price}' --included '[{"type":"appPrices","id":"${price}","attributes":{"startDate":null},"relationships":{"appPricePoint":{"data":{"type":"appPricePoints","id":"<price point>"}}}}]'
```

Send `${price}` literally: it ties the two flags together. The new schedule replaces the whole
old one, including planned price changes and prices set per country, so read
`app-price-schedules list-manual-prices <app>` first and repeat what must stay. Other
countries follow the base territory.

## Not in the API

Creating, transferring or deleting an app, the App Privacy questionnaire, and agreements, tax
and banking. Send the user to https://appstoreconnect.apple.com for these.
