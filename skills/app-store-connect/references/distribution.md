# Background assets and alternative distribution

## Apple-hosted background assets

Asset packs that the app downloads outside its binary, and that can change without a new app
version:

```sh
app-store-connect apps list-background-assets <app> --include appStoreVersion,externalBetaVersion,internalBetaVersion
app-store-connect background-assets create --app <app> --asset-pack-identifier Tutorial
app-store-connect background-asset-versions create --background-asset <asset>
app-store-connect background-asset-upload-files create --background-asset-version <version> --asset-type ASSET --file-name Tutorial.aar --file-size "$(wc -c < Tutorial.aar)" | app-store-connect upload Tutorial.aar
app-store-connect background-asset-upload-files update <file> --uploaded
app-store-connect background-asset-versions get <version>
app-store-connect review-submission-items create --review-submission <submission> --background-asset-version <version>
```

Upload the manifest first with `--asset-type MANIFEST` to have it checked. `stateDetails` says what
went wrong in a `FAILED` version. A processed version is available to internal testers at once. It
only reaches customers after review, and then replaces the earlier one for every app version that
is live. Give external testers a version through the website: the beta review command only takes
builds.

## Alternative distribution

Distribution outside the App Store, through a marketplace or the developer's own website, in
countries where Apple allows it. The account holder must have accepted the terms on the website.
The key pair signs the apps, so its private key is a secret that only the user keeps:

```sh
openssl ecparam -name prime256v1 -genkey -noout -out private_key.pem
openssl ec -in private_key.pem -pubout -out public_key.pem
app-store-connect alternative-distribution-keys create --app <app> --public-key "$(cat public_key.pem)"
app-store-connect alternative-distribution-domains create --domain example.com --reference-name "Website"
```

The domain counts for all apps of the account. After approval there is a package per app version,
made automatically for versions that are reviewed after this setup:

```sh
app-store-connect app-store-versions get-alternative-distribution-package <version>
app-store-connect alternative-distribution-packages create --app-store-version <version>
app-store-connect alternative-distribution-packages list-versions <package> --filter-state COMPLETED
app-store-connect alternative-distribution-package-versions list-variants <package version> --all
```

A version that only goes outside the App Store is created with `app-store-versions create
--review-type NOTARIZATION`. For changes, use the `ALTERNATIVE_DISTRIBUTION_…` events of the
webhooks in `team.md`; `marketplace-webhooks` is deprecated.

Only for the app of a marketplace itself: `marketplace-search-details create --app <app>
--catalog-url <url>` makes its apps findable in Spotlight.
