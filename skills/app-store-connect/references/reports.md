# Reports and performance

Read-only, apart from requesting analytics. Sales are in `SKILL.md`.

## Other sales reports

`sales-reports list` takes these combinations:

| `--filter-report-type` | `--filter-report-sub-type` | `--filter-frequency` | `--filter-version` |
| --- | --- | --- | --- |
| `SALES` | `SUMMARY` | all | `1_0` |
| `PRE_ORDER` | `SUMMARY` | all | `1_0` |
| `SUBSCRIPTION` (active subscriptions) | `SUMMARY` | `DAILY` | `1_3` |
| `SUBSCRIPTION_EVENT` (starts, renewals, cancellations) | `SUMMARY` | `DAILY` | `1_3` |
| `SUBSCRIBER` (per anonymous subscriber) | `DETAILED` | `DAILY` | `1_3` |
| `SUBSCRIPTION_OFFER_CODE_REDEMPTION` | `SUMMARY` | `DAILY` | `1_0` |
| `WIN_BACK_ELIGIBILITY` | `SUMMARY` | `DAILY` | `1_0` |
| `FIRST_ANNUAL` | `SUMMARY`, `DETAILED` | `YEARLY`, `DAILY` | `1_0` |

`INSTALLS` has had no new data since 4 November 2026; use analytics for downloads and deletions.
Give a month as `yyyy-mm` and a year as `yyyy`; if the API refuses that, use a full date. A report
without sales gives a 404 that says so, which is not a failure.

## Financial reports

What Apple pays, per fiscal month of Apple, which is not a calendar month:

```sh
app-store-connect finance-reports list --filter-vendor-number <number> --filter-report-type FINANCIAL --filter-region-code ZZ --filter-report-date <yyyy-mm>
app-store-connect finance-reports list --filter-vendor-number <number> --filter-report-type FINANCE_DETAIL --filter-region-code Z1 --filter-report-date <yyyy-mm>
```

`ZZ` is all regions together; the detailed report only exists as `Z1`. The first month of Apple's
fiscal year is October, so `2027-01` is October 2026. The API key needs the Finance role.

## Analytics

Store page views, downloads, sessions, crashes and more, also by source. Reports come from a
request, which has to exist first:

```sh
app-store-connect apps list-analytics-report-requests <app>
app-store-connect analytics-report-requests create --app <app> --access-type ONGOING
```

`ONGOING` gives new data every day, `ONE_TIME_SNAPSHOT` all past data once. Only an Admin key can
create a request, and the first reports take one or two days: tell the user and stop, do not wait.
A request with `stoppedDueToInactivity` needs a new one. Then go from report to file:

```sh
app-store-connect analytics-report-requests list-reports <request> --filter-category APP_STORE_ENGAGEMENT --fields-analytics-reports name,category --all
app-store-connect analytics-reports list-instances <report> --filter-granularity WEEKLY --all
app-store-connect analytics-report-instances list-segments <instance> --all > segments.json
jq -r '.data[].attributes.url' segments.json | while read -r url; do curl -fsSL "$url" | gunzip; done > report.tsv
```

The categories are `APP_STORE_ENGAGEMENT`, `COMMERCE`, `APP_USAGE`, `FRAMEWORK_USAGE` and
`PERFORMANCE`. With several segments each has its own header line. An instance can correct earlier
days, so let the newest `processingDate` win per date. Usage only includes customers who share it
with developers, and small numbers are left out.

## Performance and crashes in the App Store

```sh
app-store-connect apps list-performance-overviews <app>
app-store-connect apps list-perf-power-metrics <app> --filter-metric-type LAUNCH,HANG,MEMORY
app-store-connect builds list-perf-power-metrics <build> --filter-metric-type TERMINATION
app-store-connect builds list-diagnostic-signatures <build> --filter-diagnostic-type HANGS --fields-diagnostic-signatures diagnosticType,signature,weight,insight
app-store-connect diagnostic-signatures list-logs <signature> --limit 5
```

Start with `insights` in the metrics, which names regressions between versions. `weight` is the
share of a signature in all its reports, and a log holds the call stacks. It takes some days and
enough users before there is data. Crash logs of the App Store are only in Xcode; for those of
testers, see `testflight.md`.

## Review summary

```sh
app-store-connect apps list-customer-review-summarizations <app> --filter-platform IOS --filter-territory USA
```

Apple's own summary of the reviews, for apps with enough of them.
