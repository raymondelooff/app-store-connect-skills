# TestFlight: groups, public links and feedback

Giving a build to a group and the beta review are in `SKILL.md`.

## Test information

Needed once per app before the first external test:

```sh
app-store-connect apps list-beta-app-localizations <app>
app-store-connect beta-app-localizations create --app <app> --locale en-US --description "..." --feedback-email <email>
app-store-connect apps get-beta-app-review-detail <app>
app-store-connect beta-app-review-details update <detail> --contact-first-name <name> --contact-last-name <name> --contact-phone <phone> --contact-email <email>
app-store-connect apps get-beta-license-agreement <app>
app-store-connect beta-license-agreements update <agreement> --agreement-text "$(cat license.txt)"
```

A demo account works as in `app-setup.md`, with the same care for the password.

## Groups and public links

```sh
app-store-connect beta-groups create --app <app> --name "Beta" --no-is-internal-group --feedback-enabled
app-store-connect beta-groups update <group> --public-link-enabled --public-link-limit-enabled --public-link-limit 500
app-store-connect beta-groups get <group> --fields-beta-groups name,publicLink,publicLinkLimit
app-store-connect beta-recruitment-criterion-options list
app-store-connect beta-recruitment-criteria create --beta-group <group> --device-family-os-version-filters '[{"deviceFamily":"IPHONE","minimumOsInclusive":"18.0"}]'
app-store-connect beta-groups get-public-link-usages-metrics <group>
```

Anyone with a public link can join, so name that when asking for a yes. Criteria limit it to
devices and versions. An internal group can only hold members of the team, and with
`--has-access-to-all-builds`, which can only be set when creating it, gets every build.

## Testers

```sh
app-store-connect beta-testers list --filter-email <email> --filter-apps <app> --include betaGroups
app-store-connect beta-groups add-beta-testers <group> --id <tester>
app-store-connect beta-groups remove-beta-testers <group> --id <tester>
app-store-connect apps remove-beta-testers <app> --id <tester>
app-store-connect beta-tester-invitations create --app <app> --beta-tester <tester>
app-store-connect beta-groups get-beta-tester-usages-metrics <group> --period P30D --group-by betaTesters --all
```

The invitation is sent by itself; the command for it sends it again. `beta-testers delete` removes
someone from all apps, so prefer one of the two `remove-` commands. The metrics show sessions,
crashes and feedback per tester. Names and email addresses are personal data: only show those that
the question is about.

## Builds

```sh
app-store-connect builds add-individual-testers <build> --id <tester>
app-store-connect build-beta-details update <build beta detail> --no-auto-notify-enabled
app-store-connect build-beta-notifications create --build <build>
app-store-connect builds update <build> --expired
app-store-connect builds get-beta-build-usages-metrics <build>
```

Without automatic notification, testers only hear about a build from the third command. Expiring a
build stops it on the devices of all testers and cannot be undone.

## Feedback and crashes

```sh
app-store-connect apps list-beta-feedback-screenshot-submissions <app> --filter-build <build> --sort=-createdDate --limit 20
app-store-connect apps list-beta-feedback-crash-submissions <app> --filter-build-pre-release-version <pre-release version> --sort=-createdDate --limit 20
app-store-connect beta-feedback-crash-submissions get-crash-log <submission> | jq -r .data.attributes.logText
```

`apps list-pre-release-versions <app>` gives the id of a version such as 1.2.0 for that filter.
Screenshots are temporary download URLs in `screenshots`. Leave `email` out of
`--fields-beta-feedback-screenshot-submissions` unless the user wants to answer a tester.

## Upload a build without Xcode

Xcode, Xcode Cloud and Transporter do this too. For an `.ipa` that is already signed:

```sh
app-store-connect build-uploads create --app <app> --platform IOS --cf-bundle-short-version-string <x.y.z> --cf-bundle-version <build number>
app-store-connect build-upload-files create --build-upload <upload> --asset-type ASSET --uti com.apple.ipa --file-name App.ipa --file-size "$(wc -c < App.ipa)" | app-store-connect upload App.ipa
app-store-connect build-upload-files update <file> --uploaded
app-store-connect build-uploads get <upload> --include build
```

Version and build number must be the same as in the app. `state` holds the errors and warnings of
the processing; a `.pkg` for the Mac uses `com.apple.pkg`. `apps list-build-uploads <app>` also
shows uploads that failed and never became a build.

## App Clip invocations

The links that testers can open in TestFlight:

```sh
app-store-connect builds get <build> --include buildBundles
app-store-connect beta-app-clip-invocations create --build-bundle <build bundle> --url <url> --beta-app-clip-invocation-localizations '${en}' --included '[{"type":"betaAppClipInvocationLocalizations","id":"${en}","attributes":{"locale":"en-US","title":"..."}}]'
```
