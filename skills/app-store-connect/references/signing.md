# Bundle IDs, certificates, devices and profiles

With automatic signing, Xcode and Xcode Cloud manage all of this. Ask before creating things by
hand for a project that uses it.

## Bundle IDs and capabilities

```sh
app-store-connect bundle-ids list --filter-identifier com.example.app --include bundleIdCapabilities,profiles
app-store-connect bundle-ids create --identifier com.example.app --name "Example" --platform IOS
app-store-connect bundle-id-capabilities create --bundle-id <bundle id> --capability-type PUSH_NOTIFICATIONS
app-store-connect bundle-id-capabilities delete <capability>
```

The filter also matches longer identifiers, so compare the whole value. `<bundle id>` is the `id`
in the answer, not `com.example.app`. Changing capabilities makes the existing profiles of the
bundle ID `INVALID`; create these again. Some capabilities take `--settings`, such as Sign in with
Apple:

```sh
app-store-connect bundle-id-capabilities create --bundle-id <bundle id> --capability-type APPLE_ID_AUTH --settings '[{"key":"APPLE_ID_AUTH_APP_CONSENT","options":[{"key":"PRIMARY_APP_CONSENT"}]}]'
```

App Groups, iCloud containers and associated merchant IDs can be switched on here, but choosing
which ones is only possible at https://developer.apple.com/account.

## Certificates

```sh
app-store-connect certificates list --fields-certificates displayName,certificateType,serialNumber,expirationDate --all
openssl req -new -newkey rsa:2048 -nodes -keyout distribution.key -out distribution.csr -subj "/CN=Example Distribution"
app-store-connect certificates create --certificate-type DISTRIBUTION --csr-content "$(cat distribution.csr)" > certificate.json
jq -r .data.attributes.certificateContent certificate.json | base64 --decode > distribution.cer
```

The private key is a secret that Apple does not have: never print it, keep it out of Git, and ask
the user where it must be stored. A team can only have a few distribution certificates. Without
the private key an existing one is useless here, so ask the user for the `.p12` before creating
another.

`certificates delete` revokes. Every profile with that certificate stops working, for everyone in
the team, so list them first with `profiles list --include certificates --all`. Apps in the App
Store keep working; apps signed with an in-house certificate stop.

## Devices

```sh
app-store-connect devices list --filter-status ENABLED --fields-devices name,udid,platform,deviceClass --all
app-store-connect devices create --name "Test iPhone" --platform IOS --udid <udid>
app-store-connect devices update <device> --status DISABLED
```

There is a yearly maximum per kind of device, and a disabled device still counts.

## Profiles

```sh
app-store-connect profiles list --filter-profile-state INVALID --all
app-store-connect profiles create --name "Example App Store" --profile-type IOS_APP_STORE --bundle-id <bundle id> --certificates <certificate> > profile.json
app-store-connect profiles create --name "Example Ad Hoc" --profile-type IOS_APP_ADHOC --bundle-id <bundle id> --certificates <certificate> --devices <device>,<device> > profile.json
jq -r .data.attributes.profileContent profile.json | base64 --decode > Example.mobileprovision
```

A profile cannot be changed. To renew it or add a device, create a new one and delete the old one,
with the same name when a build script refers to that.

## Apple Pay and Wallet

```sh
app-store-connect merchant-ids create --identifier merchant.com.example --name "Example"
app-store-connect certificates create --certificate-type APPLE_PAY --merchant-id <merchant id> --csr-content "$(cat payment.csr)"
app-store-connect pass-type-ids create --identifier pass.com.example --name "Example"
app-store-connect certificates create --certificate-type PASS_TYPE_ID --pass-type-id <pass type id> --csr-content "$(cat pass.csr)"
app-store-connect certificates update <certificate> --activated
```

A payment processing certificate comes from the payment provider's CSR and uses an ECC key.
Activating a new one replaces the one in use, which stops payments when the provider does not have
it yet.
