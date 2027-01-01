# In-app purchases

For auto-renewable subscriptions, read `subscriptions.md` as well.

The purchase itself holds the product id, type, price and availability. Its names, descriptions
and image are in a version, and the version is what goes to App Review. Use the groups ending in
`-v2` for these; the ones without, and `in-app-purchase-submissions`, are deprecated.

```sh
app-store-connect apps list-in-app-purchases-v2 <app> --fields-in-app-purchases name,productId,inAppPurchaseType,state --all
app-store-connect in-app-purchases-v2 list-versions <purchase>
app-store-connect in-app-purchase-versions list-localizations <version>
```

## Create

```sh
app-store-connect in-app-purchases-v2 create --app <app> --name "100 coins" --product-id com.example.app.coins100 --in-app-purchase-type CONSUMABLE --review-note "..."
app-store-connect in-app-purchase-versions create --in-app-purchase <purchase>
app-store-connect in-app-purchase-localizations-v2 create --version <version> --locale en-US --name "100 coins" --description "..."
app-store-connect in-app-purchase-availabilities create --in-app-purchase <purchase> --available-in-new-territories --available-territories NLD,BEL
app-store-connect in-app-purchase-app-store-review-screenshots create --in-app-purchase-v2 <purchase> --file-name review.png --file-size "$(wc -c < review.png)" | app-store-connect upload review.png
app-store-connect in-app-purchase-app-store-review-screenshots update <screenshot> --uploaded --source-file-checksum <sourceFileChecksum>
```

The type and the product id are permanent, and a product id can never be used again, not even
after deleting the purchase. `--name` here is internal; customers see the localization. Only App
Review sees the screenshot. `territories list --all` has every country.

An image for promoting the purchase belongs to the version: `in-app-purchase-images-v2 create
--version <version>`, upload, then `update <image> --uploaded`.

## Price

```sh
app-store-connect in-app-purchases-v2 list-price-points <purchase> --filter-territory NLD --fields-in-app-purchase-price-points customerPrice --all
app-store-connect in-app-purchase-price-schedules create --in-app-purchase <purchase> --base-territory NLD --manual-prices '${price}' --included '[{"type":"inAppPurchasePrices","id":"${price}","attributes":{"startDate":null},"relationships":{"inAppPurchasePricePoint":{"data":{"type":"inAppPurchasePricePoints","id":"<price point>"}}}}]'
```

This works like the app price in `SKILL.md`: the new schedule replaces the old one, so first read
`in-app-purchase-price-schedules list-manual-prices <purchase> --include
inAppPurchasePricePoint,territory`. For a planned change, send two prices: the current one with an
`endDate` and the new one with the same day as `startDate`.

## Submit

The very first purchase or subscription of an app must be submitted together with an app version
on the website. After that:

```sh
app-store-connect review-submissions create --app <app> --platform IOS
app-store-connect review-submission-items create --review-submission <submission> --in-app-purchase-version <version>
app-store-connect review-submissions update <submission> --submitted
```

The purchase must be `READY_TO_SUBMIT`. `MISSING_METADATA` means that a localization, price,
availability or review screenshot is missing. Several items, also an app version, can share one
submission.

To change a name, description or image later, create a new version and submit that. Prices and
availability change without review.

## Offer codes

```sh
app-store-connect in-app-purchase-offer-codes create --in-app-purchase <purchase> --name "Spring" --customer-eligibilities NON_SPENDER --customer-eligibilities CHURNED_SPENDER --prices '${nld}' --included '[{"type":"inAppPurchaseOfferPrices","id":"${nld}","relationships":{"territory":{"data":{"type":"territories","id":"NLD"}},"pricePoint":{"data":{"type":"inAppPurchasePricePoints","id":"<price point>"}}}}]'
app-store-connect in-app-purchase-offer-code-custom-codes create --offer-code <offer> --custom-code SPRING --number-of-codes 1000 --expiration-date <yyyy-mm-dd>
app-store-connect in-app-purchase-offer-code-one-time-use-codes create --offer-code <offer> --number-of-codes 500 --expiration-date <yyyy-mm-dd> --environment PRODUCTION
app-store-connect in-app-purchase-offer-code-one-time-use-codes get-values <codes>
```

`get-values` prints the codes as CSV: each one is worth money, so write it to a file and do not
repeat it. Stop an offer or a batch with `update <id> --no-active`; that cannot be undone.

## Promote on the product page

```sh
app-store-connect promoted-purchases create --app <app> --in-app-purchase-v2 <purchase> --visible-for-all-users --enabled
app-store-connect apps list-promoted-purchases <app>
app-store-connect apps replace-promoted-purchases <app> --id <first>,<second>
```

Use `--subscription` for a subscription. The last command sets the order and must name all
promoted purchases.
