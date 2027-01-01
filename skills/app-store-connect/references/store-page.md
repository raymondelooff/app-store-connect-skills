# Store page and marketing

Everything here except tags, search keywords and nominations goes through App Review, as an item
of a review submission. It can go without an app version. Create the submission and submit it as in
`SKILL.md`, and use the item command of each section.

## Asset library

Every image and video is uploaded once to the library of the app, as under Screenshots in
`SKILL.md`, and then placed. The surfaces differ in the category, the placement type and the flag
for the target:

| Surface | `--category` | `--placement-type` | Target of the placement |
| --- | --- | --- | --- |
| Screenshot | `APP_SCREENSHOTS_AND_PREVIEWS` | `APP_SCREENSHOT` | `--app-store-version-localization` |
| App preview (video) | `APP_SCREENSHOTS_AND_PREVIEWS` | `APP_PREVIEW` | `--app-store-version-localization` |
| Product page header | `CREATIVE_ASSETS` | `PRODUCT_PAGE_HEADER_ASSET` | `--app-store-version-localization` |
| Custom product page | as above | as above | `--app-custom-product-page-localization` |
| Experiment | as above | as above | `--app-store-version-experiment-treatment-localization` |
| In-app event | `CREATIVE_ASSETS` | `EVENT_CARD_ASSET`, `EVENT_DETAILS_PAGE_ASSET` | `--app-event-localization` |
| Retention message | `CREATIVE_ASSETS` | `RETENTION_MESSAGE_ASSET` | `--retention-message-version` |

The reference data gives the sizes, placement groups and limits. Never fill these in from memory:
Apple adds devices without notice.

```sh
app-store-connect app-asset-library-ref-data list --fields-app-asset-library-ref-data features,placementTypes
app-store-connect app-asset-library-ref-data list --fields-app-asset-library-ref-data placementProfileGroups,displayClasses,imageSpecs,videoSpecs
app-store-connect app-asset-library-videos create --asset-library <library> --category APP_SCREENSHOTS_AND_PREVIEWS --preview-frame-time-code 00:00:05:00 --file-name preview.mp4 --file-size "$(wc -c < preview.mp4)" | app-store-connect upload preview.mp4
app-store-connect app-asset-library-videos update <video> --uploaded
app-store-connect app-asset-library-placements create --placement-type APP_PREVIEW --placement-group <group> --video <video> --app-store-version-localization <localization>
```

Follow `features` (the placement types of a surface and the `maxCount` per group), `placementTypes`
(the `specs` a group accepts), then `imageSpecs` or `videoSpecs` (exact pixels, file size, length,
frame rate, whether sound is required). A file that does not match only fails after the upload.

- `acceptsAssetCategories` in `placementTypes` decides which category a placement type takes.
- The category cannot be changed later, and neither can a placement: delete it and create a new one.
- An asset with placements cannot be deleted. Find them with `app-asset-library-images
  list-placements <image>`.
- Clean up uploads that were never finished with `app-asset-libraries list-images <library>
  --filter-state AWAITING_UPLOAD,FAILED`.

## Screenshot sets (deprecated)

Older apps can still have screenshots in sets, one per language and display size. Read both before
deciding that a language has none:

```sh
app-store-connect app-store-version-localizations list-app-screenshot-sets <localization> --include appScreenshots
app-store-connect app-store-version-localizations list-placements <localization> --include image --sort placementGroupPosition
```

The set commands still work (`app-screenshot-sets`, `app-screenshots`, `app-preview-sets`,
`app-previews`; their uploads are confirmed with `--source-file-checksum`), but new uploads belong
in the library. Tell the user before moving an app over, and move all languages of a version
together.

## In-app events

Names have at most 30 characters, short descriptions 50, long ones 120.

```sh
app-store-connect app-events create --app <app> --reference-name "Summer challenge" --badge CHALLENGE --primary-locale en-US --priority NORMAL --purpose APPROPRIATE_FOR_ALL_USERS --purchase-requirement NO_COST_ASSOCIATED --deep-link <url> --territory-schedules '[{"territories":["NLD","BEL"],"publishStart":"2027-06-01T08:00:00Z","eventStart":"2027-06-08T08:00:00Z","eventEnd":"2027-06-15T08:00:00Z"}]'
app-store-connect app-event-localizations create --app-event <event> --locale en-US --name "..." --short-description "..." --long-description "..."
app-store-connect review-submission-items create --review-submission <submission> --app-event <event>
app-store-connect apps list-app-events <app> --fields-app-events referenceName,eventState,territorySchedules
```

`app-events list-localizations <event>` shows whether the primary language already has one. Place a
card and a details page asset per language. An approved event appears by itself on `publishStart`.

## Custom product pages

Other versions of the product page, each with its own URL for ads and links.

```sh
app-store-connect app-custom-product-pages create --app <app> --name "Families" --app-custom-product-page-versions '${version}' --included '[{"type":"appCustomProductPageVersions","id":"${version}","relationships":{"appCustomProductPageLocalizations":{"data":[{"type":"appCustomProductPageLocalizations","id":"${en}"}]}}},{"type":"appCustomProductPageLocalizations","id":"${en}","attributes":{"locale":"en-US","promotionalText":"..."}}]'
app-store-connect app-custom-product-pages get <page> --include appCustomProductPageVersions
app-store-connect app-custom-product-page-versions list-app-custom-product-page-localizations <page version>
app-store-connect review-submission-items create --review-submission <submission> --app-custom-product-page-version <page version>
app-store-connect app-custom-product-pages update <page> --visible
```

To start from existing content, use `--app-store-version-template <version>` or
`--custom-product-page-template <page>`. The `url` is in the page. To change an approved page,
create a new version with `app-custom-product-page-versions create`.

## Product page optimization (A/B test)

Tests up to three treatments against the current page. `--traffic-proportion` is the percentage of
visitors that sees a treatment, divided over the treatments.

```sh
app-store-connect app-store-version-experiments-v2 create --app <app> --platform IOS --name "New screenshots" --traffic-proportion 50
app-store-connect app-store-version-experiment-treatments create --app-store-version-experiment-v2 <experiment> --name "Dark"
app-store-connect app-store-version-experiment-treatment-localizations create --app-store-version-experiment-treatment <treatment> --locale en-US
app-store-connect review-submission-items create --review-submission <submission> --app-store-version-experiment-v2 <experiment>
app-store-connect app-store-version-experiments-v2 update <experiment> --started
app-store-connect app-store-version-experiments-v2 update <experiment> --no-started
app-store-connect app-store-version-promotions create --app-store-version <version> --app-store-version-experiment-treatment <treatment>
```

Place the assets on the treatment localization before submitting. Another icon
(`--app-icon-name`) must be in the live build. A stopped experiment cannot be started again. The
last command makes a treatment the normal page. The results are only on the website.

## Search keywords and tags

```sh
app-store-connect apps list-search-keywords <app> --filter-locale en-US --all
app-store-connect app-custom-product-page-localizations add-search-keywords <localization> --id <keyword>,<keyword>
app-store-connect apps list-app-tags <app> --all
app-store-connect app-tags update <tag> --no-visible-in-app-store
```

The second command makes a custom product page show up for these keywords in search. They must be in
the app's own keywords. Apple makes the tags; you can only hide or show them.

## Nominations

Tell Apple's editors about a launch or update, preferably weeks before. `--no-submitted` keeps a
draft:

```sh
app-store-connect nominations create --name "..." --type APP_ENHANCEMENTS --description "..." --publish-start-date <yyyy-mm-ddThh:mm:ssZ> --related-apps <app> --no-submitted
app-store-connect nominations update <nomination> --submitted
app-store-connect nominations list --filter-state DRAFT,SUBMITTED --filter-related-apps <app>
```

## App Clips

The App Clip itself comes with a build. The default experience is the card for the app's own link:

```sh
app-store-connect apps list-app-clips <app>
app-store-connect app-clip-default-experiences create --app-clip <clip> --action OPEN --release-with-app-store-version <version>
app-store-connect app-clip-app-store-review-details create --app-clip-default-experience <experience> --invocation-urls <url>
app-store-connect app-clip-default-experience-localizations create --app-clip-default-experience <experience> --locale en-US --subtitle "..."
app-store-connect app-clip-header-images create --app-clip-default-experience-localization <localization> --file-name header.png --file-size "$(wc -c < header.png)" | app-store-connect upload header.png
app-store-connect app-clip-header-images update <image> --uploaded --source-file-checksum <sourceFileChecksum>
```

It goes to review with the app version. `--app-clip-default-experience-template` copies an earlier
experience. Advanced experiences, for other links or a physical place, need an uploaded
`app-clip-advanced-experience-images` first, and include their texts:

```sh
app-store-connect app-clip-advanced-experiences create --app-clip <clip> --link <url> --default-language EN --no-is-powered-by --action VIEW --header-image <image> --localizations '${en}' --included '[{"type":"appClipAdvancedExperienceLocalizations","id":"${en}","attributes":{"language":"EN","title":"...","subtitle":"..."}}]'
```

Remove one with `update <experience> --removed`. For a problem with the link, see
`build-bundles get-app-clip-domain-debug-status <build bundle>`.
