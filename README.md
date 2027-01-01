# app-store-connect-skills

An agent skill for managing apps in App Store Connect with
[app-store-connect-cli](https://github.com/raymondelooff/app-store-connect-cli).

It covers releases, TestFlight, Xcode Cloud, in-app purchases and subscriptions, the store page,
signing, reports, Game Center, users and webhooks. The everyday tasks are in `SKILL.md`; the rest is
in `references/`, which the agent only reads when a task needs it.

## Install

```sh
npm install --global @raymondelooff/app-store-connect-cli
npx skills add raymondelooff/app-store-connect-skills
```

Then set the CLI's [credentials](https://github.com/raymondelooff/app-store-connect-cli#credentials)
in the environment.

## License

MIT
