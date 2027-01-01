# Subscriptions

A subscription belongs to a group; a customer has one subscription per group at a time. As with
in-app purchases, names, descriptions and images are in a version, and the version goes to App
Review. Groups without `-v2` for localizations and images, `subscription-submissions`,
`subscription-group-submissions` and `subscription-availabilities` are deprecated.

```sh
app-store-connect apps list-subscription-groups <app> --include subscriptions --fields-subscriptions name,productId,state,subscriptionPeriod,groupLevel
app-store-connect subscriptions list-versions <subscription>
app-store-connect subscriptions list-prices <subscription> --include territory,subscriptionPricePoint --all
```

## Create

```sh
app-store-connect subscription-groups create --app <app> --reference-name "Premium"
app-store-connect subscription-group-versions create --subscription-group <group>
app-store-connect subscription-group-localizations-v2 create --version <group version> --locale en-US --name "Premium"
app-store-connect subscriptions create --group <group> --name "Premium monthly" --product-id com.example.app.premium.monthly --subscription-period ONE_MONTH --group-level 1
app-store-connect subscription-versions create --subscription <subscription>
app-store-connect subscription-localizations-v2 create --version <version> --locale en-US --name "Premium" --description "..."
app-store-connect subscription-plan-availabilities create --subscription <subscription> --plan-type UPFRONT --available-in-new-territories --available-territories NLD,BEL
app-store-connect subscription-app-store-review-screenshots create --subscription <subscription> --file-name review.png --file-size "$(wc -c < review.png)" | app-store-connect upload review.png
app-store-connect subscription-app-store-review-screenshots update <screenshot> --uploaded --source-file-checksum <sourceFileChecksum>
```

An image, needed to promote the subscription or a win-back offer in the App Store, belongs to the
version: `subscription-images-v2 create --version <version>`, upload, then `update <image>
--uploaded`.

The product id is permanent and can never be used again. Level 1 is the highest: moving to a lower
number is an upgrade, which starts immediately. `UPFRONT` is the normal plan, paid per period;
`MONTHLY` is a 12-month commitment paid per month. List existing groups and versions before
creating: a group or subscription may already have a version in `PREPARE_FOR_SUBMISSION`.

## Prices

Each country has its own price. Pick a price point in one country and let Apple convert it:

```sh
app-store-connect subscriptions list-price-points <subscription> --filter-territory NLD --fields-subscription-price-points customerPrice --all
app-store-connect subscription-prices create --subscription <subscription> --subscription-price-point <price point>
app-store-connect subscription-price-points list-equalizations <price point> --include territory --all > points.json
```

The equalizations leave out the country you started from, so the second command sets that one.
Then set the others in one request:

```sh
jq '[.data | to_entries[] | {type: "subscriptionPrices", id: "${p\(.key)}", attributes: {startDate: null}, relationships: {subscriptionPricePoint: {data: {type: "subscriptionPricePoints", id: .value.id}}}}]' points.json > prices.json
app-store-connect subscriptions update <subscription> --prices "$(jq -r 'map(.id) | join(",")' prices.json)" --included @prices.json
```

`startDate` null sets the price right away; a planned change takes a date. The subscription must
be available in a country first, or the request fails with `UNSUPPORTED_TERRITORY`: when it is not
sold everywhere, limit the equalizations with `--filter-territory`.

Before changing the price of a subscription that has subscribers, preview what happens to them,
and show the user the result per country:

```sh
app-store-connect subscription-price-change-previews create --subscription <subscription> --proposed-changes '[{"territoryId":"NLD","startDate":"<yyyy-mm-dd>","basePricePointId":"<price point>"}]'
```

- `INCREASE_PRESERVABLE`: with `--preserve-current-price` on `subscription-prices create`, current
  subscribers keep their price. Without it they pay more from the next renewal, and Apple may need
  their consent; a subscription ends for those who do not give it. Ask the user which they want.
- `DECREASE_NOT_PRESERVABLE`: everyone pays the lower price from the next renewal.

A price that is in effect cannot be reverted or deleted, only followed by a new one. A country has
one planned price at a time: `subscription-prices delete <price>` removes it.

For lower prices per seat, use `--additional-price-tiers` with `subscriptionPriceTiers` in
`--included` and convert them with `subscription-price-tier-equalizations create`. Who can buy
several seats is `subscriptions update --multi-seat-status` and `--market-settings`.

## Submit

As in `in-app-purchases.md`, including that the first one goes through the website, with these
items:

```sh
app-store-connect review-submission-items create --review-submission <submission> --subscription-version <version>
app-store-connect review-submission-items create --review-submission <submission> --subscription-group-version <group version>
```

The group's texts go along with a subscription in it; the second command is for when only those
changed.

## Offers

| Offer | For | Command |
| --- | --- | --- |
| Introductory | New subscribers, applied automatically | `subscription-introductory-offers create` |
| Promotional | Current and former subscribers, shown by the app | `subscription-promotional-offers create` |
| Offer code | Anyone with a code | `subscription-offer-codes create` |
| Win-back | Former subscribers, shown by the App Store | `win-back-offers create` |
| Retention | Subscribers who are about to cancel | `retention-offers create` |

```sh
app-store-connect subscription-introductory-offers create --subscription <subscription> --territory NLD --offer-mode FREE_TRIAL --duration ONE_WEEK --number-of-periods 1
app-store-connect subscription-promotional-offers create --subscription <subscription> --name "Half price" --offer-code half_price --offer-mode PAY_AS_YOU_GO --duration ONE_MONTH --number-of-periods 3 --prices '${nld}' --included '[{"type":"subscriptionPromotionalOfferPrices","id":"${nld}","relationships":{"territory":{"data":{"type":"territories","id":"NLD"}},"subscriptionPricePoint":{"data":{"type":"subscriptionPricePoints","id":"<price point>"}}}}]'
app-store-connect subscription-offer-codes create --subscription <subscription> --name "Spring" --customer-eligibilities NEW --customer-eligibilities EXPIRED --offer-eligibility STACK_WITH_INTRO_OFFERS --offer-mode PAY_UP_FRONT --duration THREE_MONTHS --number-of-periods 1 --prices '${nld}' --included '[{"type":"subscriptionOfferCodePrices","id":"${nld}","relationships":{"territory":{"data":{"type":"territories","id":"NLD"}},"subscriptionPricePoint":{"data":{"type":"subscriptionPricePoints","id":"<price point>"}}}}]'
app-store-connect win-back-offers create --subscription <subscription> --reference-name "Come back" --offer-id come_back --offer-mode PAY_UP_FRONT --duration SIX_MONTHS --period-count 1 --customer-eligibility-paid-subscription-duration-in-months 6 --customer-eligibility-time-since-last-subscribed-in-months '{"minimum":2,"maximum":24}' --start-date <yyyy-mm-dd> --priority NORMAL --promotion-intent NOT_PROMOTED --prices '${nld}' --included '[{"type":"winBackOfferPrices","id":"${nld}","relationships":{"subscriptionPricePoint":{"data":{"type":"subscriptionPricePoints","id":"<price point>"}}}}]'
```

- Add one entry to `--prices` and `--included` per country. An introductory offer takes one
  country per command; a paid one also needs `--subscription-price-point`.
- Countries and prices of an existing offer cannot change, except for promotional offers. Create a
  new offer instead.
- The app must sign promotional offers, so tell the user the `--offer-code` they need in the code.
- Codes for an offer code work as in `in-app-purchases.md`, with
  `subscription-offer-code-custom-codes` and `subscription-offer-code-one-time-use-codes`.
- List them with `subscriptions list-introductory-offers`, `list-promotional-offers`,
  `list-offer-codes`, `list-win-back-offers` and `list-retention-offers`.

## Retention messages

Shown when someone starts to cancel. The header has at most 66 characters, the body 144.

```sh
app-store-connect retention-messages create --app <app> --reference-name "Stay"
app-store-connect retention-message-versions create --retention-message <message>
app-store-connect retention-message-localizations create --retention-message-version <version> --locale en-US --header "..." --body "..."
app-store-connect review-submission-items create --review-submission <submission> --retention-message-version <version>
app-store-connect subscriptions set-retention-message <subscription> --id <message>
app-store-connect subscriptions add-retention-message-offers <subscription> --id <retention offer>
```

A subscription has one message, so `set-` replaces it. A retention offer is created like a
win-back offer, without the dates, priority and time since last subscribed, and with
`retentionOfferPrices`; customers only see it after the last command.

## Grace period

Keeps access while Apple retries a failed payment. It counts for all subscriptions of the app, and
the app must support it:

```sh
app-store-connect apps get-subscription-grace-period <app>
app-store-connect subscription-grace-periods update <grace period> --opt-in --sandbox-opt-in --duration SIXTEEN_DAYS --renewal-type ALL_RENEWALS
```

Server notifications of purchases go to the URL in `apps update <app> --subscription-status-url
<url> --subscription-status-url-version V2`, and the same flags ending in `-for-sandbox`.
