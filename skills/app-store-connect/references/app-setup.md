# App setup

What an app needs besides its texts and screenshots before it can go to App Review.

## Categories and age rating

These belong to the app info that is being prepared. `apps list-app-infos <app>` can also list the
live one; take the one in state `PREPARE_FOR_SUBMISSION`.

```sh
app-store-connect app-categories list --filter-platforms IOS --no-exists-parent --include subcategories --all
app-store-connect app-infos update <info> --primary-category TRAVEL --secondary-category LIFESTYLE
app-store-connect app-infos get-age-rating-declaration <info>
app-store-connect age-rating-declarations update <declaration> --no-gambling --no-loot-box --no-unrestricted-web-access --no-user-generated-content --violence-realistic NONE
app-store-connect app-infos list-territory-age-ratings <info> --all
```

The answers to the age rating are a statement by the developer: ask the user about each one that
the app does not make obvious. `--help` lists them all. Use `NONE`, `INFREQUENT` or `FREQUENT`;
the `…_OR_…` values are deprecated. Apple calculates the rating per country.

## Contact and demo account for App Review

```sh
app-store-connect app-store-versions get-app-store-review-detail <version>
app-store-connect app-store-review-details create --app-store-version <version> --contact-first-name <name> --contact-last-name <name> --contact-phone <phone> --contact-email <email> --notes "..."
app-store-connect app-store-review-details update <detail> --demo-account-required --demo-account-name <name> --demo-account-password "$DEMO_ACCOUNT_PASSWORD"
app-store-connect app-store-review-attachments create --app-store-review-detail <detail> --file-name demo.mp4 --file-size "$(wc -c < demo.mp4)" | app-store-connect upload demo.mp4
app-store-connect app-store-review-attachments update <attachment> --uploaded --source-file-checksum <sourceFileChecksum>
```

Let the user put the password in an environment variable. Do not add `--dry-run` to that command,
and leave `demoAccountPassword` out of `--fields-app-store-review-details` when reading: both
would print it.

## Export compliance

A build in `MISSING_EXPORT_COMPLIANCE` waits for an answer about encryption. Only using HTTPS and
the encryption of the system is exempt, but it is a legal statement, so let the user confirm:

```sh
app-store-connect builds update <build> --no-uses-non-exempt-encryption
```

`ITSAppUsesNonExemptEncryption` set to `false` in the app's `Info.plist` answers it for every next
build. An app that does use its own encryption needs a declaration:

```sh
app-store-connect app-encryption-declarations list --filter-app <app>
app-store-connect app-encryption-declarations create --app <app> --app-description "..." --contains-proprietary-cryptography --no-contains-third-party-cryptography --no-available-on-french-store
app-store-connect app-encryption-declaration-documents create --app-encryption-declaration <declaration> --file-name ccats.pdf --file-size "$(wc -c < ccats.pdf)" | app-store-connect upload ccats.pdf
app-store-connect app-encryption-declaration-documents update <document> --uploaded --source-file-checksum <sourceFileChecksum>
app-store-connect builds set-app-encryption-declaration <build> --id <declaration>
```

## Countries and pre-orders

```sh
app-store-connect apps get-app-availability-v2 <app>
app-store-connect app-availabilities-v2 list-territory-availabilities <availability> --include territory --all
app-store-connect territory-availabilities update <territory availability> --no-available
```

The last command takes the app off sale in one country, per country. Setting the availability of a
new app takes one entry per country:

```sh
app-store-connect app-availabilities-v2 create --app <app> --available-in-new-territories --territory-availabilities '${nld}' --included '[{"type":"territoryAvailabilities","id":"${nld}","attributes":{"available":true},"relationships":{"territory":{"data":{"type":"territories","id":"NLD"}}}}]'
```

A pre-order is `territory-availabilities update <territory availability> --pre-order-enabled
--release-date <yyyy-mm-dd>`, before the app is released for the first time.
`end-app-availability-pre-orders create --territory-availabilities <ids>` releases it right away.

## Other app settings

```sh
app-store-connect apps update <app> --content-rights-declaration DOES_NOT_USE_THIRD_PARTY_CONTENT --primary-locale en-US
app-store-connect end-user-license-agreements create --app <app> --territories NLD,BEL --agreement-text "$(cat eula.txt)"
app-store-connect routing-app-coverages create --app-store-version <version> --file-name coverage.geojson --file-size "$(wc -c < coverage.geojson)" | app-store-connect upload coverage.geojson
app-store-connect android-to-ios-app-mapping-details create --app <app> --package-name com.example.app --app-signing-key-public-certificate-sha256-fingerprints <fingerprint>
```

Without an agreement of its own, an app uses Apple's standard one. A coverage file is only for
apps that give directions; confirm its upload with `update <coverage> --uploaded
--source-file-checksum`. The Android mapping tells Apple which Android app is the same app.

## Accessibility

What the product page says the app supports, per device. Only claim what the user has tested.

```sh
app-store-connect apps list-accessibility-declarations <app>
app-store-connect accessibility-declarations create --app <app> --device-family IPHONE --supports-voiceover --supports-larger-text --supports-dark-interface
app-store-connect accessibility-declarations update <declaration> --publish
app-store-connect apps update <app> --accessibility-url <url>
```
