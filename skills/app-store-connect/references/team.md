# Users, sandbox testers and webhooks

## Users

```sh
app-store-connect users list --fields-users username,firstName,lastName,roles,allAppsVisible --all
app-store-connect user-invitations list --all
app-store-connect user-invitations create --email <email> --first-name <name> --last-name <name> --roles DEVELOPER --no-all-apps-visible --visible-apps <app>
app-store-connect users update <user> --roles APP_MANAGER
app-store-connect users add-visible-apps <user> --id <app>
app-store-connect users delete <user>
```

This is access to the whole company's apps: name the person, the role and the apps when asking for
a yes, and suggest the smallest role that fits. `--roles` replaces all roles, so include those
that must stay, each with its own `--roles`. `--provisioning-allowed` gives access to certificates
and profiles. An invitation expires after three days; delete it and create a new one to send it
again. API keys and the account holder are only on the website. `actors list --filter-id <actor>`
names who did something, for example the `submittedByActor` of a review submission.

## Sandbox testers

Test accounts for purchases. Creating and deleting them is only possible on the website.

```sh
app-store-connect sandbox-testers-v2 list --all
app-store-connect sandbox-testers-v2 update <tester> --territory NLD --subscription-renewal-rate MONTHLY_RENEWAL_EVERY_FIVE_MINUTES
app-store-connect sandbox-testers-v2 update <tester> --interrupt-purchases
app-store-connect sandbox-testers-clear-purchase-history-request-v2 create --sandbox-testers <tester>
```

Clearing the history makes introductory offers available again. Changes to products can take an
hour to reach the sandbox.

## Webhooks

App Store Connect calls a URL when something changes, which replaces checking again and again:

```sh
app-store-connect apps list-webhooks <app>
app-store-connect webhooks create --app <app> --name "Releases" --url <url> --secret "$APP_STORE_CONNECT_WEBHOOK_SECRET" --enabled --event-types APP_STORE_VERSION_APP_VERSION_STATE_UPDATED --event-types BUILD_UPLOAD_STATE_UPDATED
app-store-connect webhook-pings create --webhook <webhook>
app-store-connect webhooks list-deliveries <webhook> --filter-delivery-state FAILED --include event
app-store-connect webhook-deliveries create --template <delivery>
```

Let the user put the secret in the environment, and do not add `--dry-run` to that command, which
would print it. The receiver checks the `x-apple-signature` header: the HMAC-SHA256 of the body
with this secret. The last command sends a delivery again. `webhooks create --help` lists the
events: app version states, build uploads, beta states, beta feedback, background assets and
alternative distribution. Xcode Cloud has its own webhooks, which are set on the website.
